---
title: 组合写法下多类型相同接口的统一调用方式
description: 使用CPP17中的variant共用体及配套的visit函数模板统一调用接口。
categories: [CPP]
tags: [共用体]
update_time: 2026-12-24
file_name: Unified_calling_method_for_multiple_types_of_the_same_interface_under_combinatorial_writing
---

# 组合写法下多类型相同接口的统一调用方式

GoF《设计模式：可复用面向对象软件的基础》（1994）这本书中提出过一条设计原则：

>   "Favor object composition over class inheritance."
>
>   优先使用对象组合，而非类继承。

这一设计原则如今被开发者广泛认可，但此处不深入探讨原因，我们来探讨另一个话题：在对象组合写法下，当大量类型具有相同的外部调用接口时，该如何编码使得可以简便地对所有对象的接口实现统一调用？

举个例子，给定以下情景：在一款幸存者类游戏中，同时存在的敌人对象的数量级可以达到 $10 ^ 3$，而这些敌人对象来自若干个不同类型，但已知所有敌人类型都具有相同的基本数据以及移动等行为逻辑。在每帧（$\frac{1}{60}$ 秒）内需要对所有 $10 ^ 3$ 个敌人对象分别调用其公开的 `move()` 逻辑，该如何在兼具代码简洁和运行效率的前提下实现代码编写？

## 继承写法

首先来看传统的继承写法，这里提到一个基础知识：基类指针可以使用派生类的指针进行赋值，并可通过基类的非私有接口调用派生类对象对这些接口的个性化实现。

那么答案显而易见了，在基类 `Enemy` 中定义所有敌人类型共有的基本数据及行为逻辑接口，并让每个具体的敌人类型继承自该基类并实现对应接口，完成各敌人类型的实现。

```cpp
// 基本敌人类型，定义所有敌人共有的数据和逻辑接口
struct Enemy
{
    /* ... Enemy Datas ...  */

    virtual void move() = 0;

    virtual ~Enemy() = default;
};
// 史莱姆敌人类型
struct Slime : public Enemy
{ void move() override { print("Slime move\n"); } };
// 哥布林敌人类型
struct Goblin : public Enemy
{ void move() override { print("Goblin move\n"); } };
// 鬼魂敌人类型
struct Ghost : public Enemy
{ void move() override { print("Ghost move\n"); } };
```

之后在记录敌人对象时，使用一个内部元素为基类指针的数组，将每个派生类对象的指针均交由数组中的基类指针管理，遍历敌人对象时，使用每个基类指针各自调用其派生类对象对接口的实现即可。

```cpp
vector<unique_ptr<Enemy>> enemies;
enemies.emplace_back(make_unique<Slime>());
enemies.emplace_back(make_unique<Goblin>());
enemies.emplace_back(make_unique<Ghost>());

for (auto&& enemy : enemies) { enemy->move(); }
```

然而继承写法下，大量的派生类对象导致需要生成大量的虚指针和虚表，同时数组中仅记录了各敌人类型的指针，实际的数据存放位置不联系，导致运行性能并不是很好。

那么组合写法下，就主要思考如何解决这两个问题以提升程序性能。

## 组合写法

组合写法下，我们将敌人类型之间完全相同的共有数据提取到一个接口类；因各敌人类型的行为逻辑不同，需将其在各敌人类型内部独立实现。

```cpp
// 敌人共有基本数据接口
struct EnemyData{ /* ... */ };
// 各具体敌人类内部封装基本数据接口并实现共有行为逻辑
struct Slime
{
    EnemyData data;
    void move(){ print("Slime move\n"); }
};
struct Goblin
{
    EnemyData data;
    void move(){ print("Goblin move\n"); }
};
struct Ghost
{
    EnemyData data;
    void move() { print("Ghost move\n"); }
};
```

此时这些类型看上去接口完全相同，但实际上完全不相干，没办法视为统一类型统一调用。

这时候就要提到 C++17 中加入的一种共用体数据类型 `std::variant`（详见 [std::variant - cppreference.com](https://zh.cppreference.com/cpp/utility/variant)），其可以存储多种数据类型的对象，但同时只持有一种。可以使用该模板类型实现一个包含所有敌人类型的共用体类型。

```cpp
using Enemy = variant<Slime, Goblin, Ghost>;
```

这时再要存储若干敌人对象，只需声明一个共用体类型的数组，并将每个敌人对象直接存入数组中即可。

```cpp
vector<Enemy> enemies{ Slime(), Goblin(), Ghost() };
```

但这时候数组中的元素都是共用体类型，并不知道每个元素的具体类型，因此以下代码无法通过编译：

```cpp
for (auto&& enemy : enemies){ enemy.move(); }
// 报错信息给出：类 "std::variant<
//      std::unique_ptr<Slime, std::default_delete<Slime>>,
//      std::unique_ptr<Goblin, std::default_delete<Goblin>>,
//      std::unique_ptr<Ghost, std::default_delete<Ghost>>
//  >" 没有成员 "move"。
```

共用体对象不能直接调用其内部存储对象的成员函数，似乎没办法实现对共有接口的统一调用……吗？

当然不是！

接下来介绍一个专门服务于 `std::variant` 的函数模板：`std::visit()`（详见 [std::visit - cppreference.com](https://zh.cppreference.com/cpp/utility/variant/visit2)），其可在对象类型未知的情况下，根据传入类型为每种可能的对象类型分别生成一份对应代码，从而实现一份接口多类型调用。

```cpp
for (auto& enemy : enemies) { std::visit([](auto&& e) { e.move(); }, enemy); }
```

以上代码根据传入 `std::visit()` 的第二个参数 `enemy` 的类型，为所有可能的类型分别生成了一份专属代码以供调用。

---

在这种组合写法下，不仅没有了继承导致的大量虚指针分配开销，且所有对象直接存储在数组中，对缓存及其友好。

唯一的缺点是当敌人类型所占的空间大小不同时，共用体类型会按照最大的空间大小进行分配，会导致额外的空间消耗。但这种情况完全可以避免，普通的敌人类型所拥有的数据和接口应该是完全相同的，而对于额外的特殊敌人，将其单独处理即可。

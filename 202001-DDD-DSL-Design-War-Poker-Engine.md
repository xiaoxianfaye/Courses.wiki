- [1 Problem](#1-Problem)
- [2 Showcase & Discuss](#2-Showcase--Discuss)
- [3 Analysis](#3-Analysis)
  - [3.1 List of Concepts](#31-List-of-Concepts)
  - [3.2 Understanding of Rules](#32-Understanding-of-Rules)
- [4 Design & Implementation](#4-Design--Implementation)
  - [4.1 Computing](#41-Computing)
  - [4.2 What Shall We Start?](#42-What-Shall-We-Start)
    - [4.2.1 How to Formalize a Hand User-friendly?](#421-How-to-Formalize-a-Hand-User-friendly)
    - [4.2.2 How to Formalize a Hand Program-friendly?](#422-How-to-Formalize-a-Hand-Program-friendly)
    - [4.2.3 Poker Engine UI & Poker Engine](#423-Poker-Engine-UI--Poker-Engine)
  - [4.3 Wishful Thinking](#43-Wishful-Thinking)
  - [4.4 Poker Engine UI or Poker Engine, Which One First?](#44-Poker-Engine-UI-or-Poker-Engine-Which-One-First)
  - [4.5 Poker Engine](#45-Poker-Engine)
    - [4.5.1 Wishful Thinking - "run" Method](#451-Wishful-Thinking---%22run%22-Method)
    - [4.5.2 Wishful Thinking - "max" Method](#452-Wishful-Thinking---%22max%22-Method)
    - [4.5.3 Wishful Thinking - HandRankCalculator and HandRankComparator](#453-Wishful-Thinking---HandRankCalculator-and-HandRankComparator)
    - [4.5.4 What does "???" mean?](#454-What-does-%22%22-mean)

# 1 Problem
给定多手牌，按照规则找出获胜者。

一手牌(hand)由5张牌组成，每张牌有自己的花色(suit)和分值(rank)。根据下表的规则计算出每手牌的分值(hand rank)，分值最高的那手牌即为获胜者。

一手牌的类型 | 中文别名 | 一手牌的分值
:- | :- | :-: |
High Card | 散牌 | 0 |
One Pair (two-kind) | 一个对子 | 1 |
Two Pairs (Two two-kinds) | 两个对子 | 2 |
Three of a Kind | 三张一样 | 3 |
Straight | 顺子 | 4 |
Flush | 同花 | 5 |
Full House (three-kind + two-kind) | 三带二| 6 |
Four of a Kind | 四张一样 | 7 |
Straight Flush | 同花顺 | 8 |

请编写一个程序来模拟这个游戏。

# 2 Showcase & Discuss
请学员展示自己之前的设计思路和实现方式，大家可以互相点评、讨论。以学员为主，讲师为辅。

# 3 Analysis
**分析**：定义清楚问题是什么。

## 3.1 List of Concepts
概念清单：
* hand：一手牌，由5张牌组成。
* card：一张牌。例如：方块5，花色是方块，分值是5。
  * suit：花色
  * rank：分值
* hand rank：一手牌的分值。

## 3.2 Understanding of Rules
规则解读，更加明确有哪些基本因素决定了一手牌的分值：
* Kind：种类，指一手牌中具有同样分值的那些牌。例如：有2张分值都为3的牌，就是two-kind。
* Straight：顺子，一手牌的分值是连续的，花色无所谓。例如：一张方块5，一张红桃6，一张黑桃7，一张梅花8，一张方块9。
* Flush：同花，一手牌的花色全部是一样的，分值无所谓。例如：5张牌全部都是红桃。

# 4 Design & Implementation
**设计**：问题分析清楚以后，提出解决问题的逻辑框架。

**实现**：选择实现技术把逻辑框架的软件模型实现出来。

在实际开发过程中，设计和实现往往不会分得那么清楚。这次想展现一个设计实现交替前进的过程。

## 4.1 Computing
设计就是把问题变成可计算的。

系统框图：

![design computing](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Poker%20Engine/Images/design_computing.jpg)

## 4.2 What Shall We Start?
我们该从哪里开始呢？

这里有个关键的问题要先解决，我们应该如何形式化地表达一手牌？换句话说，我们应该用什么样的数据结构来表示一手牌？

建议从两个方面考虑：
* 对外：用户使用友好
* 对内：数据处理简便

### 4.2.1 How to Formalize a Hand User-friendly?
**Question**：如何**用户友好**地形式化地表达一手牌：黑桃J、方块J、黑桃2、梅花2、红桃7？

```java
"JS JD 2S 2C 7H"
```

说明：
* 以“JS”为例，第一个字符J表示分值，后面的S表示花色。
* 分值集合为：{2, 3, 4, 5, 6, 7, 8, 9, T, J, Q, K, A}。大于9的分值用字母表示，表达更友好，解析更方便。
* 花色集合为：{S, D, C, H}。S是黑桃(Spade)，D是方块(Diamond)，C是梅花(Club)，H是红桃(Heart)。
* 字符串对用户来说是很友好的，也便于测试。
* 这里暂不考虑规格化和合法性校验。

![formalizing hand user friendly](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Poker%20Engine/Images/formalizing_hand_user_friendly.jpg)

### 4.2.2 How to Formalize a Hand Program-friendly?
**Question**：如何**程序友好**地形式化表达一手牌：黑桃J、方块J、黑桃2、梅花2、红桃7？

```java
[(11, S), (11, D), (2, S), (2, C), (7, H)]
```

说明：
* 一手牌有5张牌，需要用Collection来表示。
* 是用List还是Set？关键在于元素是否一定要不重复。在这个问题领域里，不太需要这种严格性，而且如果多于一副牌，可能会出现一手牌有两个“JS”的情况。所以用List。
* 列表元素为一张牌，由分值和花色组成。

![formalizing hand program friendly](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Poker%20Engine/Images/formalizing_hand_program_friendly.jpg)

让我们来换一种有“品味”一点的说法，其实上面的讨论就是DDD的核心，构造出与问题领域根本需求相匹配的计算模型。计算模型包括数据结构和算法。

### 4.2.3 Poker Engine UI & Poker Engine
根据上面的设计思考，我们可以将原来的Poker Engine分成Poker Engine UI和PokerEngine两个层次：
* 由Poker Engine UI负责用户友好的数据结构和程序友好的数据结构之间的转换。
* 由Poker Engine负责从多手牌中找出分值最高的那手牌的主要业务逻辑。

![poker engine ui and poker engine](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Poker%20Engine/Images/poker_engine_ui_and_poker_engine.jpg)

## 4.3 Wishful Thinking
我们应该如何以**Problem-solving**为导向，识别出问题的核心，围绕核心问题的解决来演化以及延伸出整个解决方案呢？

这里用到的思维模式可以称之为**Wishful Thinking**。Wishful Thinking可以帮助我们**从问题本身层面而不是从实现层面思考如何表达问题**。

我们可以假定所有需要的、辅助的东东，有个神一样的助手都帮我们做好了。这样，我们就可以以**声明性**的方式来描述问题的解决方法，比如：“做这个，做那个...”而不是“如何做这个，如何做那个...”。

在应用这种方法时，我们将需要解决的问题用声明性的、简短的话来描述，然后看看我们手边、使用的语言中是不是有称手的工具来帮助我们表述这个问题，有就拿来用，没有就自己制造。

在这个课程里，我们会看到无处不在的Wishful Thinking。

## 4.4 Poker Engine UI or Poker Engine, Which One First?
**Question**：先设计Poker Engine UI还是Poker Engine？

从风险、端到端交付等维度选择关键路径。先设计Poker Engine。

## 4.5 Poker Engine
### 4.5.1 Wishful Thinking - "run" Method
Poker Engine的入口方法命名为run()，大概长成下面这个样子：
```java
    List<Card> run(List<List<Card>> hand)
    {
        return ...
    }
```
这里声明性的简短描述就是：返回多手牌中分值最高的那手牌。

用Card表示一张牌，包含分值(rank)和花色(suit)两个属性，大概长成下面这个样子：
```java
    int rank;
    Suit suit;
```

Suit是个枚举类型，大概长成下面这个样子：
```java
    enum Suit {S, H, C, D};
```

### 4.5.2 Wishful Thinking - "max" Method
**Question**：Java语言的JDK中，有哪个方法能够返回列表中排名最高的元素？

java.util.Collections.max。max接受一个Collection，返回该Collection中排名最高的那个元素。例如：
```java
max(asList(1, 3, 8, 2)) => 8
max(asList("ab", "cd", "ef", "ca")) => "ef" //lexicographical order 字典序
```

除了Collection，max还可以接受另外一个参数Comparator，用于指定比较规则。Comparator是一个函数接口，提供了comparing系列静态方法。例如：
```java
max(asList(-1, 7, -8), Comparator.comparing(Math::abs)) => 8
```
将“Math::abs”方法依次作用于Collection中的每个元素，对它们的返回值进行比较，返回Collection中“Math::abs”方法返回值最大的那个元素。

“Math::abs”其实是一个KeyExtractor，用于从列表元素中提取可比较的用于排序的Key。除了KeyExtractor，Comparator.comparing()还可以接受一个KeyComparator参数，用于指定Key的比较规则。
```java
public class Person
{
    private String name;
    private int age;

    public Person(String name, int age)
    {
        this.name = name;
        this.age = age;
    }

    public String getName()
    {
        return name;
    }

    public int getAge()
    {
        return age;
    }

    @Override
    public String toString()
    {
        return String.format("name = %s, age = %d", name, age);
    }
}

List<Person> persons = asList(new Person("Candy", 18), new Person("Alan", 19), new Person("Tom", 20));
max(persons, Comparator.comparing(Person::getAge)) => name = Tom, age = 20
max(persons, Comparator.comparing(Person::getName)) => name = Tom, age = 20
max(persons, Comparator.comparing(Person::getName, Comparator.comparing(String::length))) => name = Candy, age = 18
```

### 4.5.3 Wishful Thinking - HandRankCalculator and HandRankComparator
**Question**：如何用max来解决run(hands)？

我们需要计算每一手牌的分值(hand rank)，再比较这些分值，并求取最大值。

关于一手牌，如果我们有一个分值计算器和一个分值比较器，run()方法就变成下面这个样子：
```java
    List<Card> run(List<List<Card>> hand)
    {
        return Collections.max(hands, Comparator.comparing(HandRankCalculator::calculate, HandRankComparator::compare));
    }
```
将“HandRankCalculator::calculate”方法依次作用hands的每一个元素(一手牌)，计算每一手牌的分值(hand rank)，由“HandRankComparator::compare”指定分值的比较规则，最终得到分值最高的那手牌。

HandRankCalculator的calculate()方法用于计算一手牌的分值，大概长成下面这个样子：
```java
    ??? calculate(List<Card> hand)
    {
        return ...
    }
```
这里返回类型待定。

HandRankComparator的compare()方法用于指定两手牌分值的比较规则，，大概长成下面这个样子：
```java
    int compare(??? handRank1, ??? handRank2)
    {
        return ...
    }
```
这里参数类型待定。这里的参数类型和HandRankCalculator的calculate()方法的返回值类型是一样的。

### 4.5.4 What does "???" mean?

- [1 Problem](#1-Problem)
- [2 Showcase & Discuss](#2-Showcase--Discuss)
- [3 Analysis](#3-Analysis)
  - [3.1 List of Concepts](#31-List-of-Concepts)
  - [3.2 Understanding of Rules](#32-Understanding-of-Rules)
- [4 Design & Implementation](#4-Design--Implementation)
  - [4.1 Computing](#41-Computing)
  - [4.2 Where Shall We Start?](#42-Where-Shall-We-Start)
    - [4.2.1 How to Formalize a Hand User-friendly?](#421-How-to-Formalize-a-Hand-User-friendly)
    - [4.2.2 How to Formalize a Hand Program-friendly?](#422-How-to-Formalize-a-Hand-Program-friendly)
    - [4.2.3 Poker Engine UI & Poker Engine](#423-Poker-Engine-UI--Poker-Engine)
  - [4.3 Wishful Thinking](#43-Wishful-Thinking)
  - [4.4 Poker Engine UI or Poker Engine, Which One First?](#44-Poker-Engine-UI-or-Poker-Engine-Which-One-First)
  - [4.5 Poker Engine](#45-Poker-Engine)
    - [4.5.1 Wishful Thinking - "run" Method](#451-Wishful-Thinking---%22run%22-Method)
    - [4.5.2 Wishful Thinking - "max" Method](#452-Wishful-Thinking---%22max%22-Method)
    - [4.5.3 Wishful Thinking - HandRankCalculator and HandRankComparator](#453-Wishful-Thinking---HandRankCalculator-and-HandRankComparator)
    - [4.5.4 What Does "???" Mean?](#454-What-Does-%22%22-Mean)
    - [4.5.5 How to Formalize "Hand Rank"?](#455-How-to-Formalize-%22Hand-Rank%22)
    - [4.5.6 How to Calculate "Hand Rank"?](#456-How-to-Calculate-%22Hand-Rank%22)
    - [4.5.7 How to Compare "Hand Rank"?](#457-How-to-Compare-%22Hand-Rank%22)
    - [4.5.8 How to Improve the Formalization of "?HandRank"?](#458-How-to-Improve-the-Formalization-of-%22HandRank%22)
      - [4.5.8.1 Inheritance](#4581-Inheritance)
      - [4.5.8.2 Composition](#4582-Composition)
    - [4.5.9 HandRankCalculator or HandRankComparator, Which One First?](#459-HandRankCalculator-or-HandRankComparator-Which-One-First)
    - [4.5.10 Implementation - HandRankCalculator](#4510-Implementation---HandRankCalculator)
      - [4.5.10.1 Card](#45101-Card)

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
Full House (three-kind + two-kind) | 三带二 | 6 |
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

在实际设计开发过程中，设计和实现往往不会分得那么清楚。这次想展现一个设计实现交替前进的过程。

## 4.1 Computing
设计就是把问题变成可计算的。

系统框图：

![design computing](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Poker%20Engine/Images/design_computing.jpg)

## 4.2 Where Shall We Start?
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

让我们来换一种有“品位”一点的说法，其实上面的讨论就是DDD的核心，构造出与问题领域根本需求相匹配的计算模型。计算模型包括数据结构和算法。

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
    List<Card> run(List<List<Card>> hands)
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
    List<Card> run(List<List<Card>> hands)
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

HandRankComparator的compare()方法用于指定两手牌分值的比较规则，大概长成下面这个样子：
```java
    int compare(??? handRank1, ??? handRank2)
    {
        return ...
    }
```
这里参数类型待定，但这里的参数类型和HandRankCalculator的calculate()方法的返回值类型是一样的。

### 4.5.4 What Does "???" Mean?
**Question**：HandRankCalculator的calculate()方法和HandRankComparator的compare()方法签名中的“???”是什么意思？

“???”的含义是一手牌的分值，即hand rank。

**Question**：如何比较“hand rank”？

规则表中每种类型的一手牌都对应了一个整型分值，可用于比较多手牌的分值。

**Question**：仅用这些整型分值来比较多手牌的分值，是否足够？

对于不同类型的两手牌来说，因为每个类型对应不同的整型分值，通过比较整型分值的数值大小可以比较出两手牌的分值大小。但是对于同一类型的两手牌来说，仅仅使用整型分值就不够了，需要更多的信息用于比较。

**Question**："6C 7C 8C 9C TC"和"8C 9C TC JC QC"，哪一手牌大？

都是Straight Flush，两手牌的整型分值都是8。但是，第一手牌从6开始，第二手牌从8开始。后者胜出。

**Question**："TC TH TD 2C 2D"和"9D 9C 9H 3D 3S"，哪一手牌大？

都是Full House，两手牌的整型分值都是6。但是，第一手牌三个一样的分值是10、对子的分值是2，第二手牌三个一样的分值是9、对子的分值是3。前者胜出。

我们希望这些用于比较的信息都能体现在每手牌的分值信息中。

**Question**：将一手牌的5张牌的分值表示为ranks，从方便比较的角度，可以尝试表示出所有类型的一手牌的分值信息吗？

* Straight Flush: (8, max(ranks))
* Four of a Kind: (7, 4-kind rank, rest rank)
* Full House: (6, 3-kind rank, 2-kind rank)
* Flush: (5, ranks)
* Straight: (4, max(ranks))
* Three of a Kind: (3, 3-kind rank, rest ranks)
* Two Pairs: (2, two-pair ranks, rest rank)
* One Pair: (1, 2-kind rank, rest ranks)
* High Card: (0, ranks)

**Question**：从方便比较的角度，对ranks有什么要求吗？

以High Card来说，一手牌为"6C 8C 3S 2C 1D"，另一手牌为"6D 8H 4S 2C 1D"，整型分值都是0，还需要逐个比较每张牌的大小，怎么比较呢？

当然是希望将每手牌的分值由大到小排列，然后逐个比较。所以，ranks应该是按照分值降序排序的。

### 4.5.5 How to Formalize "Hand Rank"?
**Question**：如何形式化地表达一手牌的分值信息？

用StraightFlushHandRank表示Straight Flush对应的分值信息，大概长成下面这个样子：
```java
    int typeRank = 8;
    int maxRank;
```

用FourKindHandRank表示Four of a Kind对应的分值信息，大概长成下面这个样子：
```java
    int typeRank = 7;
    int fourKindRank;
    int restRank;
```

用FullHouseHandRank表示Full House对应的分值信息，大概长成下面这个样子：
```java
    int typeRank = 6;
    int threeKindRank;
    int twoKindRank;
```

用FlushHandRank表示Flush对应的分值信息，大概长成下面这个样子：
```java
    int typeRank = 5;
    List<Integer> ranks;
```

用StraightHandRank表示Straight对应的分值信息，大概长成下面这个样子：
```java
    int typeRank = 4;
    int maxRank;
```

用ThreeKindHandRank表示Three of a Kind对应的分值信息，大概长成下面这个样子：
```java
    int typeRank = 3;
    int threeKindRank;
    List<Integer> restRanks;
```

用TwoPairsHandRank表示Two Pairs对应的分值信息，大概长成下面这个样子：
```java
    int typeRank = 2;
    List<Integer> twoPairsRanks;
    int restRank;
```

用OnePairHandRank表示One Pair对应的分值信息，大概长成下面这个样子：
```java
    int typeRank = 1;
    int onePairRank;
    List<Integer> restRanks;
```

用HighCardHandRank表示High Card对应的分值信息，大概长成下面这个样子：
```java
    int typeRank = 0;
    List<Integer> ranks;
```

### 4.5.6 How to Calculate "Hand Rank"?
**Question**：如何计算一手牌的分值信息？

由HandRankCalculator的calculate()方法负责计算一手牌的分值信息，大概长成下面这个样子：
```java
    ?HandRank calculate(List<Card> hand)
    {
        List<Integer> ranks = extractDescentRanks(hand);
        if straightFlush(hand)
            return calcStraightFlush(ranks);
        else if fourKind(hand)
            return calcFourKind(ranks);
        else if fullHouse(hand)
            return calcFullHouse(ranks);
        ...
        else if highCard(hand)
            return calcHighCard(ranks);
        ...
    }
```
这里返回类型是某一种HandRank。实现逻辑是：先根据hand判断一手牌的类型，再根据类型调用对应的方法计算出对应的分值信息。需要注意的是，根据hand判断一手牌的类型需要按照“straightFlush -> fourKind -> fullHouse -> ... -> highCard”的顺序判断。这样实现起来比较简单，否则每个判断方法都需要更严格。

### 4.5.7 How to Compare "Hand Rank"?
**Question**：如何比较两手牌的分值信息？

由HandRankComparator的compare()方法负责比较两手牌的分值信息，大概长成下面这个样子：
```java
    int compare(?HandRank handRank1, ?HandRank handRank2)
    {
        return handRank1.typeRank != handRank2.typeRank
                ? handRank1.typeRank - handRank2.typeRank
                : compareInSameType(handRank1, handRank2);
    }
```
这里输入参数类型是某两种HandRank。实现逻辑是：先比较两手牌的类型对应的整型分值，如果不相等，则已决出胜负；如果两手牌的类型对应的整型分值相等，则继续比较其他更详细的分值信息。

```java
    int compareInSameType(?HandRank handRank1, ?HandRank handRank2)
    {
        if straightFlush(handRank1)
            return compareStraightFlush(handRank1, handRank2);
        if fourKind(handRank1)
            return compareFourKind(handRank1, handRank2);
        if fullHouse(handRank1)
            return compareFullHouse(handRank1, handRank2);
        ...
        if highCard(handRank1)
            return compareHighCard(handRank1, handRank2);
        ...
    }
```
这里输入参数类型是某两种HandRank。实现逻辑是：先根据handRank1判断一手牌的类型，再根据类型调用对应的方法得到比较结果。需要注意的是，这里根据handRank1判断一手牌的类型不需要按照“straightFlush -> fourKind -> fullHouse -> ... -> highCard”的顺序判断，避免逻辑重复。另外，用handRank1或handRank2判断一手牌的类型都可以，因为已经进入compareInSameType()方法，两手牌的类型一定是一样的。

### 4.5.8 How to Improve the Formalization of "?HandRank"?
**Question**：如何改进一手牌的分值信息的形式化表达，才能达到上述目标？

有两种方法：继承和组合。

#### 4.5.8.1 Inheritance
用Java语言实现，比较容易想到的是用继承。

父类HandRank，大概长成下面这个样子：
```java
class HandRank
{
    int typeRank;
}
```

子类StraightFlushHandRank，大概长成下面这个样子：
```java
class StraightFlushHandRank extends HandRank
{
    int maxRank;
}
```

子类FourKindHandRank，大概长成下面这个样子：
```java
class FourKindHandRank extends HandRank
{
    int fourKindRank;
    int restRank;
}
```

子类FullHouseHandRank，大概长成下面这个样子：
```java
class FullHouseHandRank extends HandRank
{
    int threeKindRank;
    int twoKindRank;
}
```

剩下的子类不再一一列举。

这样一来，我们可以确定，HandRankCalculator的calculate()方法的返回值类型为HandRank。每种一手牌的类型对应的计算方法的返回值类型为对应的HandRank的子类。
```java
    HandRank calculate(List<Card> hand)
    {
        List<Integer> ranks = extractDescentRanks(hand);
        if straightFlush(hand)
            return calcStraightFlush(ranks);
        else if fourKind(hand)
            return calcFourKind(ranks);
        else if fullHouse(hand)
            return calcFullHouse(ranks);
        ...
        else if highCard(hand)
            return calcHighCard(ranks);
        ...
    }
```

我们也可以确定，HandRankComparator的compare()方法的输入参数类型为HandRank：
```java
    int compare(HandRank handRank1, HandRank handRank2)
    {
        return handRank1.typeRank != handRank2.typeRank
                ? handRank1.typeRank - handRank2.typeRank
                : compareInSameType(handRank1, handRank2);
    }
```

compareInSameType()方法的输入参数类型也为HandRank：
```java
    int compareInSameType(HandRank handRank1, HandRank handRank2)
    {
        if straightFlush(handRank1)
            return compareStraightFlush(handRank1, handRank2);
        if fourKind(handRank1)
            return compareFourKind(handRank1, handRank2);
        if fullHouse(handRank1)
            return compareFullHouse(handRank1, handRank2);
        ...
        if highCard(handRank1)
            return compareHighCard(handRank1, handRank2);
        ...
    }
```
这里可以根据handRank的具体类型或类型分值判断一手牌的类型，且不需要按照“straightFlush -> fourKind -> fullHouse -> ... -> highCard”的顺序判断，再根据类型调用对应的方法得到比较结果。

#### 4.5.8.2 Composition
如果不想利用Java语言的面向对象编程特性，我们可以用组合。

HandRank，大概长成下面这个样子：
```java
class HandRank
{
    int typeRank;
    T content;
}
```
这里typeRank是一手牌的类型对应的整型分值(type rank)。content是分值信息的内容，不同类型的一手牌的content类型是不一样的。

Straight Flush对应的content，大概长成下面这个样子：
```java
class StraightFlushHandRankContent
{
    int maxRank;
}
```

Four of a Kind对应的content，大概长成下面这个样子：
```java
class FourKindHandRankContent
{
    int fourKindRank;
    int restRank;
}
```

Full House对应的content，大概长成下面这个样子：
```java
class FullHouseHandRankContent
{
    int threeKindRank;
    int twoKindRank;
}
```

剩下的HandRankContent不再一一列举。

这样一来，我们可以确定，HandRankCalculator的calculate()方法的返回值类型为HandRank。每种一手牌的类型对应的计算方法的返回值HandRank中包含一手牌的类型分值和分值内容。
```java
    HandRank calculate(List<Card> hand)
    {
        List<Integer> ranks = extractDescentRanks(hand);
        if straightFlush(hand)
            return calcStraightFlush(ranks);
        else if fourKind(hand)
            return calcFourKind(ranks);
        else if fullHouse(hand)
            return calcFullHouse(ranks);
        ...
        else if highCard(hand)
            return calcHighCard(ranks);
        ...
    }
```

我们也可以确定，HandRankComparator的compare()方法的输入参数类型为HandRank：
```java
    int compare(HandRank handRank1, HandRank handRank2)
    {
        return handRank1.typeRank != handRank2.typeRank
                ? handRank1.typeRank - handRank2.typeRank
                : compareInSameType(handRank1, handRank2);
    }
```

compareInSameType()方法的输入参数类型也为HandRank：
```java
    int compareInSameType(HandRank handRank1, HandRank handRank2)
    {
        if straightFlush(handRank1)
            return compareStraightFlush(handRank1, handRank2);
        if fourKind(handRank1)
            return compareFourKind(handRank1, handRank2);
        if fullHouse(handRank1)
            return compareFullHouse(handRank1, handRank2);
        ...
        if highCard(handRank1)
            return compareHighCard(handRank1, handRank2);
        ...
    }
```
这里可以根据handRank的类型分值判断一手牌的类型，且不需要按照“straightFlush -> fourKind -> fullHouse -> ... -> highCard”的顺序判断，再根据类型调用对应的方法得到比较结果。

### 4.5.9 HandRankCalculator or HandRankComparator, Which One First?
**Question**：HandRankCalculator或HandRankComparator，先实现哪一个？

根据依赖关系，先实现HandRankCalculator。

### 4.5.10 Implementation - HandRankCalculator
#### 4.5.10.1 Card
定义Card数据类。

poker.first.entity.Card
```java

```
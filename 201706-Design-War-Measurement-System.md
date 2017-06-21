# 1 Problem
## 需求一
实现一个长度(Length)库。通过这个库，用户可以以Mile为单位来表示一个长度，精度为1 Mile。可以对比两个长度的相等性：
```
3 Mile == 3 Mile
3 Mile != 2 Mile
3 Mile != 4 Mile
```

## 需求二
用户除了可以使用Mile为单位来表示长度之外，还可以使用Yard为单位来表示长度。
* 当以Mile为单位来表示一个长度时，精度为1 Mile；
* 当以Yard为单位来表示一个长度时，精度为1 Yard。

可以对比任意两个长度的相等性：
```
1 Mile == 1760 Yard
3 Yard == 3 Yard 
1 Mile != 1761 Yard
3 Yard != 4 Yard
```

## 需求三
增加两个新的长度单位：Feet和Inch，用户可以使用它们为单位来表现一个长度。
* 当以Feet为单位来表示一个长度时，精度为1 Feet；
* 当以Inch为单位来表示一个长度时，精度为1 Inch。

可以对比任意两个长度的相等性：
```
1 Yard == 3 Feet
1 Feet == 12 Inch
```

## 需求四
这套库发布之后，用户只能使用既有单位(Mile、Yard、Feet、Inch)，而不应该有能力创建新的单位。以避免用户由于某些原因创建一些现实中不存在的单位，从而让系统变得不可理解。

## 需求五
任意两个长度可以进行加法运算。例如：
```
13 Inch + 11 Inch = 2 Feet
3 Feet + 2 Yard = 3 Yard
```

## 需求六
实现一个容量(Volume)库。通过这个库，用户可以使用TSP(茶匙)、TBSP(汤匙)、OZ(盎司)为单位来表示一个容量。
* 当以TBSP为单位来表示一个容量时，精度为1 TBSP；
* 当以TSP为单位来表示一个容量时，精度为1 TSP；
* 当以OZ为单位来表示一个容量时，精度为1 OZ。

可以对比任意两个容量的相等性：
```
1 TBSP = 3 TSP
1 OZ = 2 TBSP
```
只允许用户使用现有的三个容量单位来表示容量。两个容量可以相加。

## 需求七
基于调试等目的需要，可以将一个长度对象输出到屏幕上。输入格式的规则如下：
* 如果一个对象的“基准单位数量”在一个更大的单位上的倍数非0，则显示此对象在此单位上的倍数，以及此单位的名字；
* 如果一个对象的“基准单位数量”在一个更大的单位上的倍数为0，则无须显示此对象在此单位上的倍数，以及此单位的名字；
* 如果余数在一个较小的单位上倍数非0，则显示此对象在此单位上的倍数，以及此单位的名字；
* 如果余数在一个较小的单位上倍数为0，则无须显示此对象在此单位上的倍数，以及此单位的名字；
* 如果一个对象的“基准单位数量”为0，则显示0，以及基准单位的名字；
* 如果存在多个“数量＋单位”组合，则按照单位大小，从左向右排列；
* 数量和单位之间，由一个空格分开；
* “数量＋单位”之间由一个空格分开。

## 需求八
增加一种新的长度对象输出格式，以Inch为单位输出任何Length对象。数量和单位之间以一个空格分隔。

# 2 Showcase & Discuss
先请学员展示自己之前的设计思路和实现方式，大家可以互相点评、讨论。以学员为主，讲师为辅。

# 3 Analysis
**分析**：定义清楚问题是什么。

* 需求一到需求五是英制长度计量系统的相关需求，要实现长度的相等性和加法运算；
* 需求六是英制容量计量系统的相关需求，要实现容量的相等性和加法运算；
* 需求七是计量系统的规格化表达需求；
* 需求八是计量系统的基准化表达需求。

# 4 Design
**设计**：问题分析清楚以后，提出解决问题的逻辑框架。

## 4.1 Thinking with Tiny Steps
### 4.1.1 Quantity
```
1 Mile，2 Yard，3 Feet，4 Inch，…
1 Mile 2 Yard，1765 Yard 40 Inch，…
1 Mile 2 Yard 3 Feet 4 Inch，…
```
Q：What are these?

**Length** in **Imperial Length** Measurement System (英制长度计量系统中的长度)

```
1 OZ 2 TBSP 3 TSP，…
15 TSP，…
```
Q：What are these?

**Volume** in **Imperial Volume** Measurement System (英制容量计量系统中的容量)

Q：Can we give them an abstract name?

**Quantity** in Measurement System (计量系统中的数量)

既然是数量，我们就可以比较它们的大小(Equality)，对它们进行加、减运算(Add)。

### 4.1.2 Equality
#### 4.1.2.1 Quiz
以英制长度计量系统为例 (In Imperial Length Measurement System)，先来一个小测验(Quiz)。

**这里有一个容易犯错的地方：单位层级完全相同的情况下，对应层级单位的量值相等，一定相等；对应层级单位的量值不同，不一定不相等，因为“进位”的缘故。**

Why? How? 仔细体会一下大脑的计算过程，慢下来。

##### Q1
```
3 Mile == 3 Mile ?  √
3 Yard == 4 Yard ?  ×
```
* 特点：相同层级、一级单位。
* 方法：两个长度的一级单位完全相同，且无需进位处理，直接判断对应层级单位的量值，量值相等则相等，反之则不等。

##### Q2
```
3 Yard 4 Feet == 3 Yard 4 Feet ?    √
3 Yard 4 Feet == 4 Yard 1 Feet ?    √
```
* 特点：相同层级、多级单位、可以进位。
* 方法：两个长度的多级单位完全相同，需要进位处理。有两种方法。

方法一：先自右向左进行进位处理，再判断对应层级单位的量值，量值相等则相等，反之则不等。
```
3 Yard 4 Feet -> 4 Yard 1 Feet
```

方法二：先自左向右换算成较小层级的单位，再判断较小层级单位的量值，量值相等则相等，反之则不等。
```
3 Yard 4 Feet -> 13 Feet
4 Yard 1 Feet -> 13 Feet
3 Yard 4 Feet == 4 Yard 1 Feet
```

##### Q3
```
1 Mile 2 Yard 3 Feet 4 Inch == 1 Mile 2 Yard 3 Feet 4 Inch ?    √
1 Mile 2 Yard 3 Feet 4 Inch == 1 Mile 3 Yard 0 Feet 4 Inch ?    √
```
* 特点：相同的、完整的层级单位、可以进位。
* 方法：两个长度都是完整的单位层级，需要进位处理。两种方法同上，只是方法二中的较小层级单位略有不同，这里就是基准层级单位(最小层级单位)。

方法一：
```
1 Mile 2 Yard 3 Feet 4 Inch -> 1 Mile 3 Yard 0 Feet 4 Inch
```

方法二：
```
1 Mile 2 Yard 3 Feet 4 Inch -> (1 * 1760 * 3 * 12) Inch + (2 * 3 * 12) Inch + (3 * 12) Inch + 4 Inch -> 63472 Inch

1 Mile 3 Yard 0 Feet 4 Inch -> (1 * 1760 * 3 * 12) Inch + (3 * 3 * 12) Inch + (0 * 12) Inch + 4 Inch -> 63472 Inch
```

以上都是单位层级相同的情况。下面再看一下单位层级不同的情况。

##### Q4
```
1 Mile 2 Yard == 1762 Yard ?    √
1 Mile 2 Yard == 2 Mile ?       ×
```

* 特点：不同层级但未包含基准层级、多个单位。
* 方法：有两种方法。

方法一：先按照较小层级的单位对齐单位层级，再进行自右向左的进位处理，然后再判断对应层级单位的量值，量值相等则相等，反之则不等。
```
1762 Yard -> 0 Mile 1762 Yard -> 1 Mile 2 Yard
```

方法二：先自左向右换算成较小层级的单位，再判断较小层级单位的量值，量值相等则相等，反之则不等。
```
1 Mile 2 Yard -> (1 * 1760) Yard + 2 Yard -> 1762 Yard
```

##### Q5
```
1 Mile 2 Yard 3 Feet 4 Inch == 63472 Inch ?     √
1765 Yard 40 Inch == 1 Mile 6 Yard 4 Inch ?     √
```
* 特点：不同层级且包含基准层级、多个单位。
* 方法：两种方法同上，只是方法二中的较小层级单位略有不同，这里就是基准层级单位。

方法一：
```
1 Mile 2 Yard 3 Feet 4 Inch -> 1 Mile 3 Yard 0 Feet 4 Inch

63472 Inch -> 0 Mile 0 Yard 0 Feet 63472 Inch -> 1 Mile 3 Yard 0 Feet 4 Inch

1765 Yard 40 Inch -> 0 Mile 1765 Yard 0 Feet 40 Inch -> 1 Mile 6 Yard 0 Feet 4 Inch

1 Mile 6 Yard 4 Inch -> 1 Mile 6 Yard 0 Feet 4 Inch
```

方法二：
```
1 Mile 2 Yard 3 Feet 4 Inch -> (1 * 1760 * 3 * 12) Inch + (2 * 3 * 12) Inch + (3 * 12) Inch + 4 Inch -> 63472 Inch

1765 Yard 40 Inch -> (1765 * 3 * 12) Inch + 40 Inch -> 63580 Inch

1 Mile 6 Yard 4 Inch -> (1 * 1760 * 3 * 12) Inch + (6 * 3 * 12) Inch + 4 Inch -> 63580 Inch
```

##### 4.1.2.2 Equaling Process
Can we unify and simplify this process?

方法一：先按照基准层级的单位对齐单位层级，再进行自右向左的进位处理，然后再判断对应层级单位的量值，量值相等则相等，反之则不等。

方法二：先自左向右换算成基准层级的单位，再判断基准层级单位的量值，量值相等则相等，反之则不等。

这些方法不仅适用于英制长度计量系统，而且也适用于英制容量计量系统、甚至其它计量系统。

### 4.1.3 Something hidden before is coming up
**Conversion of Units** of Measurement System (计量系统的单位换算体系)

每个计量系统都有自己的单位换算体系。例如：

* Imperial Length Measurement System
```
System Units：Mile，Yard，Feet，Inch
Conversion of Units：1 Mile = 1760 Yard，1 Yard = 3 Feet，1 Feet = 12 Inch
```

* Imperial Volume Measurement System
```
System Units：OZ，TBSP，TSP
Conversion of Units：1 OZ = 2 TBSP，1 TBSP = 3 TSP
```

### 4.1.4 Add
#### 4.1.4.1 Quiz
以英制长度计量系统为例 (In Imperial Length Measurement System)，再来一个小测验(Quiz)。

Why? How? 仔细体会一下大脑的计算过程，慢下来。

##### Q1
```
1 Mile + 2 Mile = ? 
3 Feet + 4 Feet = ?
1 Yard 1 Feet + 2 Yard 2 Feet = ?
1 Mile 2 Yard 1 Feet 13 Inch + 1 Mile 2 Yard 1 Feet 11 Inch = ?
```
* 特点：相同层级、一级或多级单位，可以进位。
* 方法：在单位层级相同的情况下，先将对应层级单位的量值相加，再进行自右向左的进位处理。

```
1 Mile + 2 Mile = 3 Mile

3 Feet + 4 Feet = 7 Feet -> 2 Yard 1 Feet

1 Yard 1 Feet + 2 Yard 2 Feet = 3 Yard 3 Feet -> 4 Yard

1 Mile 2 Yard 1 Feet 13 Inch + 1 Mile 2 Yard 1 Feet 11 Inch = 2 Mile 4 Yard 2 Feet 24 Inch -> 2 Mile 5 Yard 1 Feet
```

以上都是单位层级相同的情况。下面再看一下单位层级不同的情况。

##### Q2
```
1 Mile + 2 Yard = ? 
3 Feet + 2 Yard = ? 
```
* 特点：不同层级但未包含基准层级、多个单位。
* 方法：有两种方法。

方法一：先按照较小层级的单位对齐单位层级，再将对应层级单位的量值相加，然后再进行自右向左的进位处理。
```
1 Mile -> 1 Mile 0 Yard
2 Yard -> 0 Mile 2 Yard
1 Mile + 2 Yard = 1 Mile 0 Yard + 0 Mile 2 Yard = 1 Mile 2 Yard

3 Feet -> 0 Yard 3 Feet
2 Yard -> 2 Yard 0 Feet
3 Feet + 2 Yard = 0 Yard 3 Feet + 2 Yard 0 Feet = 2 Yard 3 Feet -> 3 Yard
```

方法二：先自左向右换算成较小层级的单位，再将较小层级单位的量值相加，然后再进行自右向左的进位处理。
```
1 Mile + 2 Yard = 1760 Yard + 2 Yard = 1762 Yard -> 1 Mile 2 Yard
3 Feet + 2 Yard = 3 Feet + 6 Feet = 9 Feet -> 3 Yard
```

##### Q3
```
1 Mile 3 Feet + 2 Yard 4 Inch ?
```
* 特点：不同层级且包含基准层级、多个单位。
* 方法：两种方法同上，只是方法二中的较小层级单位略有不同，这里就是基准层级单位。

方法一： 
```
1 Mile 3 Feet + 2 Yard 4 Inch 
= 1 Mile 0 Yard 3 Feet 0 Inch + 0 Mile 2 Yard 0 Feet 4 Inch 
= 1 Mile 2 Yard 3 Feet 4 Inch -> 1 Mile 3 Yard 4 Inch
```

方法二： 
```
1 Mile 3 Feet + 2 Yard 4 Inch = 63396 Inch + 76 Inch = 63472 Inch = 1 Mile 3 Yard 4 Inch
```

##### 4.1.4.2 Adding Process
Can we unify and simplify this process?

方法一：先按照基准层级的单位对齐单位层级，再将对应层级单位的量值相加，然后再进行自右向左的进位处理。

方法二：先自左向右换算成基准层级的单位，再将基准层级单位的量值相加，然后再进行自右向左的进位处理。

这些方法不仅适用于英制长度计量系统，而且也适用于英制容量计量系统、甚至其它计量系统。

## 4.2 Core Concepts
经过上述的思考，问题领域中的核心概念如下图所示：

![Core concepts imperial length](https://github.com/xiaoxianfaye/Courses/blob/master/Design%20War%20Measurement%20System/Images/core_concepts_imperial_length.jpg)

![Core concepts imperial volume](https://github.com/xiaoxianfaye/Courses/blob/master/Design%20War%20Measurement%20System/Images/core_concepts_imperial_volume.jpg)

上面两张图可以“抽象”为：

![Core concepts imperial volume](https://github.com/xiaoxianfaye/Courses/blob/master/Design%20War%20Measurement%20System/Images/core_concepts_abstraction.jpg)

**核心概念**包括：
* Quantity (数量)
* Conversion of Units (单位换算体系)
* 对Quantity的操作：
    * equal (相等)、add (相加)
    * normalize (规格化)、base (基准化)

其中equal和add来自于外部功能需求，normalize和base是为了满足外部功能需求而抽取的内部概念。这里的base当作动词用。

## 4.3 Semantics
设计的第一步：找到合适的语义。

如何找到合适的语义呢？

我们在做领域驱动设计时，首先考虑是否能将问题领域映射到一个熟悉的同构领域。如果能，就可以借用那个领域的机制来表达问题领域的概念，而不是重新发明。如果能找到这样一种同构领域，应该是一个最好的结果，如果实在找不到，再自己发明。但一般来说，最终一定能在数学层面上找到一个同构领域，有可能只是没找到而已。

### 4.3.1 What does Quantity mean?
```
In Imperial Length Measurement System,
    1 Mile 2 Yard 3 Feet 4 Inch
    1 Mile 2 Yard
    3 Yard 6 Inch

In Imperial Volume Measurement System,
    1 OZ 2 TBSP 3 TSP
    15 TSP
```

**Quantity**可以映射为**行向量(Row Vector)**。行向量的维数是计量系统的单位层级数。行向量的分量(Component)自左向右对应的单位层级从大到小。

虽然向量在数学领域有严格的定义，但是在这里我们可以给出一个最直接的定义：把数值罗列起来就是向量。横着罗列就是行向量，竖着罗列就是列向量。

```
1 Mile 2 Yard 3 Feet 4 Inch -> (1, 2, 3, 4)
1 Mile 2 Yard -> (1, 2, 0, 0)
3 Yard 6 Inch -> (0, 3, 0, 6)

1 OZ 2 TBSP 3 TSP -> (1, 2, 3)
15 TSP -> (0, 0, 15)
1 OZ 2 TSP -> (1, 0, 2)
```

后续equal、add、normalize、base等操作的语义都基于向量化的Quantity定义。向量化的Quantity以下简称为Quantity向量。

### 4.3.2 What does Conversion of Units mean?
```
In Imperial Length Measurement System,
    1 Mile = 1760 Yard，1 Yard = 3 Feet，1 Feet = 12 Inch

In Imperial Volume Measurement System,
    1 OZ = 2 TBSP，1 TBSP = 3 TSP
```

计量系统的单位换算体系可以分成两个部分：一系列转换因子(Factor)和一系列单位(Unit)。

**Factors**可以映射为**列向量(Column Vector)**。列向量的维数设计为计量系统的单位层级数。列向量的分量自上向下对应的单位层级从大到小。

Factors有两种计算方法：一种是步进式(Step-Factors)，一种是基准式(Base-Factors)。

```
1 Mile = 1760 Yard，1 Yard = 3 Feet，1 Feet = 12 Inch ->
    Step-Factors: (0x7fffffff, 1760, 3, 12)T
    Base-Factors: (1760 * 3 * 12, 3 * 12, 12, 1)T

1 OZ = 2 TBSP，1 TBSP = 3 TSP -> 
    Step-Factors: (0x7fffffff, 2, 3)T
    Base-Factors: (2 * 3, 3, 1)T
```

这里的T是Transpose(转置)的首字母。

### 4.3.3 What does Base mean?


# 5 Implementation

# 6 Summary

# 7 Homework

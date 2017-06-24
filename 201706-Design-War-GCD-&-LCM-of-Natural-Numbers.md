# 1 Problem
求任意n个自然数的最大公因数和最小公倍数。这个题目来自于小学四年级奥数。

数学求解步骤是：
* 将n个自然数逐个分解质因数；
* 从这n个自然数的质因数中取出**共同**质因数，将这些质因数的**最小**次幂运算的结果乘起来得到这n个自然数的**最大公因数**；
* 从这n个自然数的质因数中取出**所有不重复的**质因数，将这些质因数的**最大**次幂运算的结果乘起来得到这n个自然数的**最小公倍数**。

# 2 Showcase & Discuss
请学员展示自己之前的设计思路和实现方式，大家可以互相点评、讨论。以学员为主，讲师为辅。

# 3 Analysis
**分析**：定义清楚问题是什么。

这个问题本身不复杂，把数学求解过程整理清楚了，这个问题就分析清楚了。

下面以三个自然数“90、420、9450”为例，求出它们的最大公因数(GCD: Greatest Common Divisor)和最小公倍数(LCM: Least Common Multiple)。

1. 将n个自然数逐个分解质因数

```
90   = 2*3*3*5       = 2*(3^2)*5 
420  = 2*2*3*5*7     = (2^2)*3*5*7    
9450 = 2*3*3*3*5*5*7 = 2*(3^3)*(5^2)*7

^表示幂，例如，3^2表示3的2次幂
```

采用**短除法**分解质因数。

以“90”为例，90除以2得到45, 45再除以3得到15, 15再除以3得到5, 5是质数，无法再分解。所有的除数和最后的商就是90的质因数。
```
2|90
3|45
3|15
  5 

90 = 2*3*3*5
```

2. 求最大公因数 (GCD: Greatest Common Divisor)

从这n个自然数的质因数中取出**共同**质因数，将这些质因数的**最小**次幂运算的结果乘起来得到这n个自然数的**最大公因数**

在这个例子中，共有2、3、5、7四个不重复的质因数。2是共同质因数，最小次幂是1。3是共同质因数，最小次幂是1。5是共同质因数，最小次幂是1。7不是共同质因数。所以三个自然数“90、420、9450”的最大公因数为：
```
(2^1) * (3^1) * (5^1) = 30
```

3. 求最小公倍数 (LCM: Least Common Multiple)

从这n个自然数的质因数中取出**所有不重复的**质因数，将这些质因数的**最大**次幂运算的结果乘起来得到这n个自然数的**最小公倍数**。

在这个例子中，一共有2、3、5、7四个不重复的质因数。2的最大次幂是2, 3的最大次幂是3，5的最大次幂是2, 7的最大次幂是1。所以三个自然数“90、420、9450”的最小公倍数为：
```
(2^2) * (3^3) * (5^2) * (7^1) = 18900
```

# 4 Design
**设计**：问题分析清楚以后，提出解决问题的逻辑框架。

## 4.1 Computing
**设计**就是把问题变成可计算的。这个问题的可计算化比较简单。输入一组自然数，输出它们的最大公因数**或/和**最小公倍数。“或/和”在这里并不重要，先“或”，再“和”也很容易。

![Design computing](https://github.com/xiaoxianfaye/Courses/blob/master/Design%20War%20GCD%20%26%20LCM%20of%20Natural%20Numbers/Images/design_computing.jpg)

形式化地表达如下：
```
gcd_lcm: [number] -> {gcd, lcm}

[]: list, {}: tuple
```

仍以三个自然数“90、420、9450”为例：
```
gcd_lcm: [90, 420, 9450] -> {30, 18900}
```

## 4.2 Core Concepts
**核心概念**包括：
* Prime Factor (质因数)
* 围绕Prime Factor(质因数)有以下操作：
    * Prime factorize (质因数分解) 
    * Extract common prime factors (提取共同质因数)
    * Product of minimum power operation on common prime factors (求共同质因数的最小次幂运算结果的乘积)
    * Extract all non-repetitive prime factors (提取所有不重复的质因数)
    * Product of maximum power operation on all non-repetitive prime factors (求所有不重复的质因数的最大次幂运算结果的乘积)

## 4.3 Unified Process
其实，求最大公因数和求最小公倍数的过程是可以**统一**的。

**统一过程**如下：
1. Prime factorize (质因数分解)
2. Extract prime factors according to the specification (按规格说明提取质因数)
3. Power operation on the extracted prime factors according to the specification (按规格说明对提取出的质因数做幂运算)
4. Product of power results (幂运算结果的乘积)

## 4.4 Specification
统一过程中的某些步骤需要按照**规格说明**执行。

目前，规格说明主要涉及到两处：**提取质因数**和**幂运算**，可形式化地表达如下：
```
{
    gcd: {extract: common, power: minimum}}
    lcm: {extract: all_nonrepetitive, power: maximum}
}

{key:value}: key mapping value
```

## 4.5 Semantics and Formalization
**设计**或者说**建模**，一般分为两个步骤：
1. 找到合适的同构语义领域；
2. 用同构语义领域的语言精确地形式化地表达语义。

我们在做领域驱动设计时，首先考虑是否能将问题领域映射到一个熟悉的同构领域。如果能，就可以借用那个领域的机制来表达问题领域的概念，而不是重新发明。如果能找到这样一种同构领域，应该是一个最好的结果，如果实在找不到，再自己发明。但一般来说，最终一定能在数学层面上找到一个同构领域，有可能只是没找到而已。

语义(Semantics)需要形式化地表达(Formalize)，否则没法可计算化。一旦要表达，就必须选择一种记法，用符号来表达。可能有很多种表达方式，选择的记法一定要是可计算的，可以教给计算机去做的，而且语义层次还要高。注意先不要考虑如何实现。

接下来对**统一过程**的4个步骤逐一进行**设计**。

### 4.5.1 Prime Factorize
**质因数分解**本身是一个很基本的数学领域问题，不用再映射到其他数学领域了。

#### 4.5.1.1 Algorithm
回顾前面描述的“短除法”。

人脑对90进行质因数分解：90除以2得到45, 45再除以3得到15, 15再除以3得到5, 5是质数，无法再分解。所有的除数和最后的商就是90的质因数。

让计算机对90进行质因数分解：从最小的质数2开始尝试整除，90可以被2整除得到45，分解出第一个质因数2。但接下来，计算机不会像人脑一样一下子跳到质因数3，它还是要从最小的质数2开始尝试整除，45不能被2整除，尝试下一个质数3，45可以被3整除得到15，分解出第二个质因数3，……，直到整除的商为1。

其实人脑也是这么计算的，只不过人脑运转得太快了，不容易感觉到。

#### 4.5.1.2 Data Structure
这里有一个问题需要仔细考虑，如何表达对一个自然数进行质因数分解后的结果？

一般情况下，一个自然数会被分解成多个质因数。以“90”为例，质因数分解的结果可以表达为：
```
90 => [2, 3, 3, 5]

[]: list
```

根据前面描述的数学求解过程，为了方便后续计算，质因数分解的结果可以进一步表达为：
```
90 => (2, 3^2, 5) => ({2, 1}, {3, 2}, {5, 1})

(): set, {}: tuple, pf: prime factor, p: power
```

一个自然数的质因数分解，可以形式化地表达如下：
```
prime_factorize: number -> ({pf, p})

(): set, {}: tuple, pf: prime factor, p: power
```

根据前面描述的数学求解过程，为了方便后续计算，n个自然数的质因数分解结果，可以形式化地表达如下：
```
prime_factorize_list: [number] -> {[(pf)], [({pf, p})]}

{}: tuple, []: list, (): set, pf: prime factor, p: power
```
这里的输出包括两个部分：质因数集合的列表、由质因数和幂构成的元组的集合的列表。

仍以三个自然数“90、420、9450”为例：
```
prime_factorize_list: [90, 420, 9450] -> {
                            [(2, 3, 5), (2, 3, 5, 7), (2, 3, 5, 7)],
                            
                            [({2, 1}, {3, 2}, {5, 1}), 
                             ({2, 2}, {3, 1}, {5, 1}, {7, 1}), 
                             ({2, 1}, {3, 3}, {5, 2}, {7, 1})]
                        }
```

### 4.5.2 Extract Prime Factors According to the Specification
#### 4.5.2.1 Extract Common Prime Factors
从这n个自然数的质因数中取出**共同**质因数，可以映射为数学领域的**求集合的交集**。

形式化地表达如下：
```
extract_common_prime_factors: [(pf)] -> (pf)

[]: list, (): set, pf: prime factor
```

### 4.5.2.2 Extract All Non-repetitive Prime Factors
从这n个自然数的质因数中取出**所有不重复的**质因数，可以映射为数学领域的**求数学集合的并集**。

形式化地表达如下：
```
extract_all_np_prime_factors: [(pf)] -> (pf)

[]: list, (): set, np: non-repetitive, pf: prime factor
```

这样，我们就把问题领域的**提取共同质因数和所有非不重复的质因数**映射到了数学领域的**求集合交集和并集**的语义领域。

### 4.5.3 Power operation According to the Specification
**幂运算**本身是一个很基本的数学领域问题，不用再映射到其他数学领域了。

第一步**质因数分解**的输出包括两个部分：质因数集合的列表、由质因数和幂构成的元组的集合的列表，即{[(pf)], [({pf, p})]}。

第二步**提取质因数**的输出是满足规格说明的质因数集合，即(pf)。

从由质因数和幂构成的元组的集合的列表中取出每个质因数的幂列表，根据规格说明求最小次幂或最大次幂，最终输出一个列表，列表中的每个元素是质因数和它的最小次幂或最大次幂。

形式化的表达如下：
```
power_of_prime_factors: ((pf), [({pf, p})]) -> [{pf, mp}]

( , ) ->: input parameters
(): set, {}: tuple, []: list
pf: prime factor, p: power, mp: mininum or maximum of power
```

### 4.5.4 Product of Power Results
**求积**本身是一个很基本的数学领域问题，不用再映射到其他数学领域了。

第三步**幂运算**的输出是一个列表，列表的每个元素由质因数和它的幂组成，作为这一步的输入，输出是一个数。

形式化地表达如下：
```
product_prime_powers: [{pf, p}] -> result
```

## 4.6 Summary

![Design unified process](https://github.com/xiaoxianfaye/Courses/blob/master/Design%20War%20GCD%20%26%20LCM%20of%20Natural%20Numbers/Images/design_unified_process.jpg)

# 5 Implementation
**实现**：选择实现技术把逻辑框架的软件模型实现出来。

这里选用Erlang语言实现并详细讲解实现过程。其他语言的实现过程是一样的，只是落实到实现语言层面的语言细节略有不同。

## 5.1 Specification
先来定义一下规格说明。


统一过程中的某些步骤需要按照**规格说明**执行。

目前，规格说明主要涉及到两处：**提取质因数**和**幂运算**，可形式化地表达如下：
```
{
    gcd: {extract: common, power: minimum}}
    lcm: {extract: all_nonrepetitive, power: maximum}
}

{key:value}: key mapping value
```


## 5.2 Unified Process
接下来对**统一过程**的4个步骤逐一进行**实现**。

### 5.2.1 Prime Factorize

### 5.2.2 Extract Prime Factors According to the Specification

### 5.2.3 Power operation According to the Specification

### 5.2.4 Product of Power Results


# 6 Summary

    
# 1 Review
## 1.1 Problem
你是一名体育老师，在某次课距离下课还有五分钟时，你决定搞一个游戏。此时有100名学生在上课。游戏的规则是：

1. 设定三个不同的特殊数：3、5、7。

2. 让所有学生排成一队，然后按顺序报数。

3. 学生报数时，如果所报数字是第一个特殊数(3)的倍数，那么不能说该数字，而要说Fizz；如果所报数字是第二个特殊数(5)的倍数，那么要说Buzz；如果所报数字是第三个特殊数(7)的倍数，那么要说Whizz。

4. 学生报数时，如果所报数字同时是两个特殊数的倍数情况下，也要特殊处理，比如第一个特殊数和第二个特殊数的倍数，那么不能说该数字，而是要说FizzBuzz, 以此类推。如果同时是三个特殊数的倍数，那么要说FizzBuzzWhizz。

5. 学生报数时，如果所报数字包含了第一个特殊数，那么也不能说该数字，而是要说相应的单词，比如本例中第一个特殊数是3，那么要报13的同学应该说Fizz。 如果数字中包含了第一个特殊数，那么忽略规则3和规则4，比如要报35的同学只报Fizz，不报BuzzWhizz。

请编写一个程序来模拟这个游戏。

## 1.2 Design
### 1.2.1 Step1: Semantics
**设计的第一步：找到合适的语义。**

**What is Semantics?**  

* 在解决一个问题的时候，经常问“What does this mean?”；
* 既能够被精确清晰地表达出来，又能够教给计算机去做。

**How to find an appropriate Semantics?**  

* 首先考虑是否能将问题领域映射到一个熟悉的同构领域。如果能，就可以借用那个领域的机制来表达问题领域的概念，而不是重新发明。
* 最好是映射到数学领域。一般来说，最终一定能在数学层面上找到一个同构领域，有可能只是没找到而已。

![design domain mapping](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20FizzBuzzWhizz/Images/design_domain_mapping.jpg)

把问题领域映射到了数学上的布尔代数的语义领域。

### 1.2.2 Step 2: Formalization
**设计的第二步：形式化地表达语义。**

**语义(Semantics)**需要**形式化地表达(Formalization)**，否则没法可计算化。

一旦要表达，就必须选择一种记法，用符号来表达。这种记法：  

* 一定要是可计算的;
* 语义层次要高。

注意：先不要考虑如何实现。

与实现语言无关的DSL Specification：
```
r1_3 atom times 3 to_Fizz
r1_5 atom times 5 to_Buzz
r1_7 atom times 7 to_Whizz

r1 or r1_3 r1_5 r1_7

r1_357 and r1_3 r1_5 r1_7
r1_35 and r1_3 r1_5
r1_37 and r1_3 r1_7
r1_57 and r1_5 r1_7

r2 or r1_357 r1_35 r1_37 r1_57

r3 atom contains 3 to_Fizz

rd atom always_true, to_Str

spec or r3 r2 r1 rd
```

Java API Specification：
```java
public static Rule spec()
{
    Rule r1_3 = atom(times(3), toFizz());
    Rule r1_5 = atom(times(5), toBuzz());
    Rule r1_7 = atom(times(7), toWhizz());

    Rule r1 = or3(r1_3, r1_5, r1_7);
    Rule r2 = or4(and3(r1_3, r1_5, r1_7),
                  and(r1_3, r1_5),
                  and(r1_3, r1_7),
                  and(r1_5, r1_7));
    Rule r3 = atom(contains(3), toFizz());
    Rule rd = atom(alwaysTrue(), toStr());
    
    return or4(r3, r2, r1, rd);
}
```

这里的Specification是精确无二义的，而且是可计算的，因为布尔代数本身就是精确、可计算的。

### 1.2.3 Design Summary
以上都是语义(Semantics)层面的。不考虑实现，只考虑语义。

找到一个跟FizzBuzzWhizz问题领域完全同构的布尔代数领域，把问题领域映射到布尔  代数领域，用布尔代数领域的语言(AND、OR)形式化地表达问题领域的整个语义模型。

设计的两个步骤：

1. 找到合适的同构语义领域；
2. 用同构语义领域的语言精确地形式化地表达语义。

这就是“建模”的本质。

## 1.3 Implementations
在语义层面设计好以后，接下来就是选择合适的编程语言实现。

### 1.3.1 OO Implementation —— Interfaces & Objects
在实现层面，用一系列“接口”、“对象”来实现语义。

#### 1.3.1.1 Specification
```java
public static Rule spec()
{
    Rule r1_3 = atom(times(3), toFizz());
    Rule r1_5 = atom(times(5), toBuzz());
    Rule r1_7 = atom(times(7), toWhizz());

    Rule r1 = or3(r1_3, r1_5, r1_7);
    Rule r2 = or4(and3(r1_3, r1_5, r1_7),
                  and(r1_3, r1_5),
                  and(r1_3, r1_7),
                  and(r1_5, r1_7));
    Rule r3 = atom(contains(3), toFizz());
    Rule rd = atom(alwaysTrue(), toStr());
    
    return or4(r3, r2, r1, rd);
}
```

#### 1.3.1.2 Interfaces & Objects
![summary global view](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20FizzBuzzWhizz/Images/summary_global_view.jpg)

代码包路径：fayelab.ddd.fbwreloaded.oo

### 1.3.2 Functional Implementation - High-order Functions
在实现层面，用一系列“函数”来实现语义。

代码包路径：fayelab.ddd.fbwreloaded.functional

#### 1.3.2.1 Functions
##### 1.3.2.1.1 Predication Functions
FizzBuzzWhizzTest.java
```java
package fayelab.ddd.fbwreloaded.functional;

import java.util.function.Predicate;

import junit.framework.TestCase;

import static fayelab.ddd.fbwreloaded.functional.FizzBuzzWhizz.*;

public class FizzBuzzWhizzTest extends TestCase
{
    public void test_times()
    {
        Predicate<Integer> times3 = times(3);
        assertTrue(times3.test(3));
        assertTrue(times3.test(6));
        assertFalse(times3.test(5));
        
        Predicate<Integer> times5 = times(5);
        assertTrue(times5.test(5));
        assertTrue(times5.test(10));
        assertFalse(times5.test(7));
        
        Predicate<Integer> times7 = times(7);
        assertTrue(times7.test(7));
        assertTrue(times7.test(14));
        assertFalse(times7.test(3));
    }
}
```

FizzBuzzWhizz.java
```java
package fayelab.ddd.fbwreloaded.functional;

import java.util.function.Predicate;

public class FizzBuzzWhizz
{
    public static Predicate<Integer> times(int base)
    {
        return n -> n % base == 0;
    }
}
```

##### 1.3.2.1.2 Action Functions
FizzBuzzWhizzTest.java
```java

```

FizzBuzzWhizz.java
```java

```

##### 1.3.2.1.3 Rule Functions
FizzBuzzWhizzTest.java
```java

```

FizzBuzzWhizz.java
```java

```

##### 1.3.2.1.3 Other Functions
FizzBuzzWhizzTest.java
```java

```

FizzBuzzWhizz.java
```java

```

#### 1.3.2.2 Specification
```java

```




# 2 Stop to Think

# 3 Interpreter

# 4 Interpreter & Compiler

# 5 Summary

# 6 Homework


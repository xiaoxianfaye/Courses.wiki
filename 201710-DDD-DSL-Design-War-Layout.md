# 1 Problem
需求一：请先编写一个迷你计算器的外观程序，如图1所示。注意仅需要编写外观程序，不需要编写控件事件响应和具体计算逻辑。

![problem layout 1](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/problem_layout_1.jpg)

需求二：请将所有数字以及操作按钮按照横向和纵向各2%进行留白，如图2所示：

![problem layout 2](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/problem_layout_2.jpg)

请具体分析一下，在需求一的基础上，为了满足需求二，修改了哪些代码？有没有减少代码修改量的方法？

# 2 Showcase & Discuss
请学员展示自己之前的设计思路和实现方式，大家可以互相点评、讨论。以学员为主，讲师为辅。

# 3 Copyright Statement
本课程的主体内容均来自于孙鸣、邓辉发布在IBM论坛上的文章《基于Java的界面布局DSL的设计与实现》。  
[https://www.ibm.com/developerworks/cn/java/j-lo-uidsl/](https://www.ibm.com/developerworks/cn/java/j-lo-uidsl/)

# 4 About Layout
* Do you like UI design? Creative or Boring?
* Why do you feel creative or boring?
* What procedures are involved in UI design?
    * Creative Design: UI Layout Style & Interaction with Users
    * Boring Implementation

此时，你头脑中那些清晰、完整的设计概念开始变得琐碎，你不得不和那些低层次的坐标位置打交道。

更糟糕的是，当你好不容易做好了一个界面，但是发现其中某些元素的布局需要做一些调整时，这个你本应认为是一个很简单的改变却造成大量重复的低层次坐标位置更改时，你肯定会认为做界面非常机械和乏味。

* What is the root cause of the problem?
    *  Gap between Creative Design and Implementation Language

问题的根本原因在于：界面设计创意和实现这些创意概念的语言之间存在很大的断层。因为这个断层的存在，在具体实现时，你就必须得把这些清晰、完整的布局样式降级成一些琐碎的、没有什么意义的低层次的坐标值，使得实现语言能够理解。

这个过程不仅乏味，而且最终的实现也非常的脆弱。一个在布局样式层面非常简单的更改，就会造成实现层面的巨大变动。比如，现在要把一组元素同时按比例缩小10%，在座的各位肯定都知道这个更改意味着什么……。

* What are the existing "solutions"?
    * Visual UI Design Tool
    * Layout Manager  
Do any of them fundamentally solve the problem?

可视化界面设计工具确实避免了不少繁琐的界面元素摆放工作，但是对于专业的界面设计来说，通过拖放设计出来的界面在准确度和规范性上都有待提高。事实上，在座的各位已经很少用可视化界面设计工具了吧？

此外还有更为重要一点，那就是存在于设计者头脑中的布局样式仍然没有被明确地描述出来，而是被降级成一个个摆放在一起的零散的组件，虽然这些组件本身是可视的。这个语义断层的存在同样会使得通过可视化界面设计工具设计出来的界面非常的脆弱。

布局管理器试图通过提供一些常用的布局样式来解决这个问题。但是，这种做法非常的僵化，也就是说你只能使用现有的布局管理器，如果它们无法满足你的要求，你也无法自己定制。此外，这些布局管理器仅仅适合于一些简单的情况。对于一些复杂的布局样式来说，它们的描述能力就显得非常得不足。在座的各位应该都和GridBagLayout斗争过吧？

* Can we do better?

在这次课程中，我们会带着大家设计出一种更好的解决方案。

我们不去试图把界面设计者头脑中的设计概念和样式逐步降级、分解成所使用的实现语言能够理解的低层概念，也不是提供一些已经完成的、确定的、但难以扩充和更改的布局样式库供界面设计者使用。

我们会开发一种专门用于描述高层界面设计样式的语言。通过这种语言，界面设计者可以直接、明确地描述出他们头脑中的布局设计样式；通过这种语言，界面设计者可以自己方便、灵活地制定自己需要的布局样式。也就是说，本来仅存在于界面设计者头脑中的抽象布局样式现在也变得可描述、可编程了。

# 5 Analysis
**分析**：定义清楚问题是什么。

这个问题大家都很熟悉，而且问题本身也是比较清楚的，因此分析阶段就略过了。

# 6 Design
**设计**：问题分析清楚以后，提出解决问题的逻辑框架。

## 6.1 Core Concepts
![design core concepts](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/design_core_concepts.jpg)

Component(组件)和Position Relation(组件之间的位置关系)，是这个领域的核心概念。

## 6.2 What does a Component mean?
一个Component是什么意思？什么是一个Component？Component的语义(Semantics)是什么？

Component是一种基本的布局元素，可以对Component进行平移和伸缩，使其和给定容器(Container)中的一个布局空间Rectangle匹配。

比如，对于Button这个Component来讲，它具有传统按钮的外观，但是它在布局上所占的实际空间则是由为其指定的Rectangle决定的。此外，Component最终要在界面上显示出来，就必须有一个物理上的Container。

也就是说，只要给定了一个Rectangle和一个Container，一个Component就可以在界面上指定的布局位置呈现出来。

![design rectangle](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/design_rectangle.jpg)

例如，给定一个Rectangle(0, 0, 200, 60)和一个Container，将一个Button摆放到Rectangle中，描述如下：
```
button.at(0, 0, 200, 60).in(container)
```

布局展现如下：  
![design layout component](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/design_layout_component.jpg)

显然，仅仅提供Component这样一种基本的布局元素是不够的。

## 6.3 What does a Position Relation mean?
Component与Component之间还存在Position Relation(相对位置关系)。

### 6.3.1 What are the Core Position Relations?
有哪几种最基本、最核心的Position Relation呢？  
beside和above。

![design layout beside](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/design_layout_beside.jpg)

![design layout above](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/design_layout_above.jpg)

### 6.3.2 What does Beside or Above mean?
那么，beside和above到底是什么意思？什么是beside或above？beside和above的语义(Semantics)是什么？

beside和above用来定义Component之间的Position Relation。它们都由两个Component以及一个Ratio(比例)构造出来，构造出来还是一个Component。只要给定了一个Rectangle和一个Container，beside或above生成的Component就可以在界面上指定的布局位置呈现出来。

在beside中，按照给定的比例把第一个Component摆放在第二个Component的左边。在above中，按照给定的比例把第一个Component摆放在第二个Component的上边。beside和above被称为“组合子Component”(Combination Components: beside, above)。

例如，给定一个Rectangle(0, 0, 300, 60)和一个Container，将一个TextField和一个Button水平顺序摆放到Rectangle中，且TextField占据80%的比例，描述如下：
```
beside(textField, button, 0.8).at(0, 0, 300, 60).in(container)
```

布局展现如下：  
![design layout beside components](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/design_layout_beside_components.jpg)

同样，给定一个Rectangle(0, 0, 300, 60)和一个Container，将一个TextField和一个Button垂直顺序摆放到Rectangle中，且TextField占据50%的比例，描述如下：
```
above(textField, button, 0.5).at(0,0,300,60).in(container)
```

布局展现如下：  
![design layout above components](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/design_layout_above_components.jpg)

### 6.3.3 The components' world is Closed
Components在beside和above操作下是封闭的。也就是说，两个Component用 “beside”或者“above”组合以后还是一个Component，就可以和其它的Component再次进行“beside”或者“above”组合。这样，我们就可以使用这两个简单的操作生成更加复杂的Component，从而完成复杂的界面布局。

例如，下面这段描述：
```
above(beside(textField, button1, 0.8), button2, 0.5).at(0, 0, 300, 60).in(container)
```

布局展现如下：  
![design layout closed](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/design_layout_closed.jpg)

组合子满足封闭性非常重要，因为只有满足封闭性，组合子才能和其它原子或者组合子再组合……。可以想象，如果一个语言提供的组合手段是能够封闭的，那么它就能够高效地帮助你构建出非常复杂的东西。

## 6.4 Special Component - Empty
如何描述界面布局中的空白？

我们增加一种特殊的原子元素：Empty。它的作用只是占据一定的布局空间。

例如，给定一个Rectangle(0, 0, 300, 60)和一个Container，将一个Button放在右半边并占据50%的比例，左半边空置，描述如下：
```
beside(empty, button, 0.5).at(0, 0, 300, 60).in(container)
```

布局展现如下：  
![design layout empty](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/design_layout_empty.jpg)

后面会看到，正是这个Empty以及beside和above操作的闭包性质为我们描述任意复杂的布局样式提供了可能。

## 6.5 Language of Geometric Positions
界面布局位置描述语言：

* Primitive Components：Empty Button TextField ...
* Combinator Components：beside above
* Rectangle：at
* Container：in

# 7 Implementation - Language of Geometric Positions
**实现**：选择实现技术把逻辑框架的软件模型实现出来。

## 7.1 Overview
### 7.1.1 Based on Java Swing
我们基于Java Swing来实现界面布局位置描述语言。以后大家可以根据自己的需要在其它的语言和界面开发工具包上去实现该界面布局语言。

### 7.1.2 About Test
关于测试，一部分代码只能通过肉眼观察布局展现来验证，另一部分代码可以通过TDD测试用例验证。

因此，我们要准备一个用于测试的Test Frame。代码详见[TestFrm(Modify Package).java](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Reference/TestFrm(Modify%20Package).java)。需要注意的是：

* 可能需要修改包路径；
* 因为JPanel自带布局，因此要通过下面的语句，将自带布局去掉。
```java
this.container.setLayout(null);
```

运行起来，如下图所示：  
![impl layout test framework](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/impl_layout_test_framework.jpg)

### 7.1.3 Fluent Interface
API的写法采用“Fluent Interface”风格。

“Fluent Interface”是由《Domain Driven Design》的作者Eric Evans提出的概念。

在这种风格中，为了能够将调用形成一个句子，每个调用在结束时都返回了this。另外，在给方法起名时也有不同的考虑，不只是关注该方法的职责和功能，而且更关注该方法名在整个句子的上下文中是否通顺、是否更富表达力。

### 7.1.4 Steps
实现步骤：

1. 实现Component；
2. 实现beside；
3. 实现above；
4. 实现Empty。

## 7.2 Coding
### 7.2.1 Component
在前面的小节中，举过下面这个例子，现在我们来实现它。

给定一个Rectangle(0, 0, 200, 60)和一个Container，将一个Button摆放到Rectangle中，描述如下：
```
button.at(0, 0, 200, 60).in(container)
```

布局展现如下：  
![design layout component](https://github.com/xiaoxianfaye/Courses/blob/master/DDD%20DSL/DDD%20DSL%20Design%20War%20Layout/Images/design_layout_component.jpg)

#### 7.2.1.1 TestFrm

#### 7.2.1.2 LayoutTool

#### 7.2.1.3 Button

#### 7.2.1.4 Component

#### 7.2.1.5 Running Result of TestFrm

### 7.2.2 beside

#### 7.2.2.1 TestFrm

#### 7.2.2.2 LayoutTool

#### 7.2.2.3 TextField

#### 7.2.2.4 Beside

#### 7.2.2.4.1 Beside After Fast Compiled

#### 7.2.2.4.2 Beside Test & ComponentStub

#### 7.2.2.4.3 Beside After TDD

#### 7.2.2.5 Running Result of TestFrm

### 7.2.3 above

#### 7.2.3.1 TestFrm

#### 7.2.3.2 LayoutTool

#### 7.2.3.3 TextField

#### 7.2.3.4 Above

#### 7.2.3.4.1 Above After Fast Compiled

#### 7.2.3.4.2 Above Test & ComponentStub

#### 7.2.3.4.3 Above After TDD

#### 7.2.3.5 Running Result of TestFrm

#### 7.2.3.6 Refactoring

##### 7.2.3.6.1 Product Code

##### 7.2.3.6.2 Test Code

#### 7.2.3.7 Beside & Above

### 7.2.4 Empty
#### 7.2.4.1 TestFrm

#### 7.2.4.2 LayoutTool

#### 7.2.4.3 Empty

#### 7.2.4.4 Above





# 8 Summary

# 9 Homework
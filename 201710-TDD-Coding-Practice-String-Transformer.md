# 1 Problem
实现一个基于GUI的应用——字符串转换器。 

用户在“Source String(源字符串)”文本框中输入一个英文字符串，然后选择所需要的转换器，点击“Apply(应用)”按钮，系统会按照用户所选择的转换器链对输入字符串进行转换，并将结果显示在“Result String(结果字符串)”文本框中。  

目前有3个转换器：Upper(转换为大写)、Lower(转换为小写)和TrimPrefixSpaces(去除前缀空格)。

举个例子，用户输入“    hello, world.”，并选择了Upper和TrimPrefixSpaces转换器，点击“Apply(应用)”按钮后的界面可参考下图：

![string transformer](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/string_transformer.jpg)

# 2 Showcase & Discuss
请学员展示自己之前的设计思路和实现方式，大家可以互相点评、讨论。以学员为主，讲师为辅。

# 3 Guide
**《The Test Bus Imperative: Architectures That Support Automated Acceptance Testing》**  
Author: Robert C. Martin

Robert C. Martin也是《Clean Code》、《Agile Software Development, Principles, Patterns, and Practices》等书的作者。

**《测试总线势在必行——设计支持自动化验收测试的架构》**  
译者：孙鸣

邓辉、孙鸣同时也是《Agile Software Development, Principles, Patterns, and Practices》、 《Balancing Agility and Discipline》、《Erlang In Anger》、《Learning You Some Erlang for Great Good！》等书的中文译者。

* 《Agile Software Development, Principles, Patterns, and Practices》：《敏捷软件开发：原则、模式与实践》
* 《Balancing Agility and Discipline》：《平衡敏捷与规范》
* 《Erlang In Anger》：《硝烟中的Erlang》
* 《Learning You Some Erlang for Great Good！》：《Erlang趣学指南》

## 3.1 Preface
### 3.1.1 自动化验收测试
敏捷方法，特别是测试驱动开发实践，已经唤醒了软件业对于自动化验收测试的认识。人们现在已经知道，在版本发布冲刺阶段的进度压力下，让大量的测试人员疯狂地手工运行那些枯燥乏味的测试脚本是根本不能保证软件质量的。

### 3.1.2 基于UI的自动化测试
市面上可以买到很多工具，这些工具可以帮助测试者编写通过用户界面来进行系统测试的自动化脚本。这样的工具就像一个机器人，它们被编程用来模拟测试人员——它们揿下按钮，选择菜单项，勾上复选框，在文本框里输入数据，然后观察屏幕。

这种自动化测试方法的问题在于：

* 测试运行缓慢，无法频繁运行。
* 测试是用一种和码字类似的语言写出来的，使得测试难以理解。
* 测试非常脆弱，界面上每个微小的改变都会造成多个测试的失败或者无法运行。

### 3.1.3 测试总线
大概一个世纪以前，电话公司设计了包含内置测试装置的电话交换机，解决了类似的问题。这样的装置，又称作测试总线，能够让电话公司在晚间自动测试每条电话线，这样远在用户发现问题前，他们就把故障和对服务质量的影响给消除了。

软件开发商也开始采用类似的策略，用内置的测试总线来构架软件系统。他们使用类似Fit以及FitNesse ([www.fitnesse.org](www.fitnesse.org))这样的工具，用一种业务人员易于理解的说明性语言来描述测试。

不过，要想构建出这样的自动化验收测试，在架构设计层面，至少要做到三个主要的隔离：

* 绕过UI 
* 隔离测试总线 
* 隔离数据库

## 3.2 Three Major Architectural Separations
### 3.2.1 Bypassing the UI

**在软件系统中，测试总线指的是一组API，通过这组API能够方便地编写单元测试和验收测试**。这些测试描述了系统行为。单元测试描述了模块行为，而验收测试描述了功能特性行为。

**测试总线的存在意味着系统中存在一些相应的结构，能够让测试去访问一些承载它们所描述行为的模块和子系统**。例如，想要编写绕过UI去操作底层业务规则的测试，就得有这样一个API，UI 和测试都可以使用这个API调用业务规则。此外，这个API必须还要独立于UI。

![test bus bypassing ui 1](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/test_bus_bypassing_ui_1.jpg)

在上图中，我们可以清晰地看到，**测试和UI是可以互换的**。它们使用同样的API，因此，测试可以通过所有的真实操作去驱动系统并指明所要求的行为细节。

![test bus bypassing ui 2](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/test_bus_bypassing_ui_2.jpg)

然而，有些UI富含逻辑，很容易将业务规则包含进去。例如，有些系统会在UI中校验数据或者执行一些重要计算。在客户-服务器以及基于WEB的系统中，这种情况尤其普遍。此时，采用一般的设计策略往往会使得业务规则难以测试。不过，如果开发团队**把可测试性作为一种强制的架构要求**，那么他们就必须得提供能够让测试访问业务规则的机制。一种常见的解决方案就是**在UI中创建另一个API来把校验、计算规则与UI的底层细节隔离**。

显然，这种API会约束UI的设计方式以及设计者使用客户端工具(例如JavaScript)的方式。设计者必须找到一种使得测试可以方便地访问客户端业务规则的方法，这种方法就是：**把客户端业务规则和UI进行隔离，使得测试总线API可以调用这些业务规则**。分离UI和业务规则一直以来都是一个好的设计目标：“模型—视图隔离原则告诉我们，模型(领域)对象不应当和视图对象有直接的依赖关系”。**强制的测试总线要求会把好的设计目标变成一个必须要实现的需求**。

### 3.2.2 Isolating the Test Bus
**基于每个API写的测试应当仅仅测试该API所涵盖的东西**。针对Presentation API编写的测试不应该直接测试业务规则API涵盖的内容。原因和不要通过UI去测试业务逻辑一样。如果你通过Presentation API去测试业务规则，那么Presentation 层就会变得难以改变，因为这些改变会破坏测试。

这里，我们再一次看到，**把测试总线当成一种强制要求会迫使我们达成好的设计目标**。在子系统和层级间进行解耦一直以来都是良好设计的特征，不过当我们用自动化测试来明确系统的行为时，这种解耦就变成了一个需求，而不仅仅只是一个设计目标。

通过被隔离的API(而不是UI)运行这些测试极大地加快了测试的运行速度，使得测试可以在每次构建后都运行，一天能运行很多次。

### 3.2.3 Separating the Database
数据库是测试运行慢的另外一个原因。在大型数据库上的操作会比较慢，而同样的操作在小型数据库上就可能快很多。这里有一个简单的加速测试的策略，就是在一系列小型的、预先准备好的数据库上运行测试。测试系统只在每次测试前创建这些数据库，测试运行完毕即删除它。

即便是小型数据库，也需要通过磁头的旋转从磁盘上读写数据。这些磁盘操作和RAM上的同样操作相比，慢得不是一个数量级。所以，另外一个加速测试运行的策略就是从应用中将数据库分离出去，在测试中用一个只在RAM中存在的数据库替换它。

![test bus separating database](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/test_bus_separating_database.jpg)

上图展示了我们可以**创建另外一个API来达到这个目标，业务规则可以使用这个API，无论是真实的数据库还是RAM中的数据库都来实现这个API**。

**速度不是这种隔离带来的唯一好处。在RAM中运行测试用例能够让测试完全控制数据库中的内容**。测试首先使用一个空白的数据库，调用特定的启动函数将RAM 数据库设置到一个已知的状态。而且，如果测试在一个RAM 数据库上运行，那么它们对数据的修改是不会持久化的，这使得测试既是独立的又是可重复运行的。**对测试速度，测试可重复性以及测试独立性的要求使得这个分离成为了一个至关重要的架构需求。**

## 3.3 Separation in the Small
在一个真实的测试驱动环境中，对隔离的要求会延伸到更低的层次，从主要的子系统到模块，到类，甚至到方法。作为编写验收测试的业务分析师，质量保证专家，和测试人员，以及编写单元测试的开发人员，将软件隔离成测试可以独立访问和操作的单元，已经成为一个急迫的需求。而这又进一步要求架构师，设计人员以及开发人员具有更高、更好的面向对象设计技能。面向对象的设计为我们提供了工具，原则以及模式，使得以上提到的自动化测试需要的那些隔离能够达成。

**当我们把可测试性作为一个强制的架构设计要求时，它会迫使我们去遵循好的设计原则并降低我们系统的耦合**。

# 4 Analysis
**分析**：定义清楚问题是什么。

Problem Domain：String Transformer based on UI

* 字符串转换器：String Transformer
* 源字符串：Source String
* 结果字符串：Result String
* 可用转换器：Available Transformers，Upper|Lower|TrimPrefixSpaces，单选
* 转换器链：Transformer Chain，从上到下的顺序，单选
* 构造转换器链：  
    * Add：在可用转换器中选择一个转换器，点击Add按钮，转换器链增加选中的转换器到列表末尾，可用转换器保持不变。如果添加了转换器链中已存在的转换器，不做任何反应。
    * Remove：在转换器链中选择一个转换器，点击Remove按钮，转换器链中去除选中的转换器，可用转换器保持不变。
    * Remove All：直接从转换器链中去除所有转换器，可用转换器保持不变。
    * 以上操作方式只是当前的选择，可以根据项目统一界面风格或规范做出别的选择，保证用户操作友好和逻辑严密即可。
* 应用转换器链：Apply，当源字符串不为空且转换器链不为空时，点击Apply按钮，按照转换器链中从上到下的顺序依次应用转换器到源字符串上，得到最终的结果字符串。

# 5 Design
**设计**：问题分析清楚以后，提出解决问题的逻辑框架。

## 5.1 Layered System
根据《测试总线势在必行》“Bypassing the UI”一节中的Figure 2，设计如下：

![design layered system](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/design_layered_system.jpg)

* View(视图层)：Layout、Accept User Input / Output to User
* Presenter(表示层)：Client-side Presentation、Validation、Calculation
* Business Logic(业务逻辑层)：Business Logic

## 5.2 OOD
### 5.2.1 Presenter
#### 5.2.1.1 Test Scenario
![design presenter test scenario](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/design_presenter_test_scenario.jpg)

#### 5.2.1.2 Product Scenario
![design presenter product scenario](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/design_presenter_product_scenario.jpg)

### 5.2.2 BusinessLogic
![design businesslogic](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/design_businesslogic.jpg)

### 5.2.3 Global View
![design global view](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/design_global_view.jpg)

# 6 Implementation
## 6.1 Instructions
1. TDD三步军规、小步。
2. 测试：  
    * 始终选择当前最有价值的测试用例；  
    * 测试三步曲：Environment、Action、Verify；  
    * 不要忘了测试代码也需要重构；  
    * 合理使用TestSuite。
3. 规范：  
    * 代码目录规范：testsrc、src；  
    * 类名命名规范：XyzTest、Xyz。
4. 每次修改代码，都运行一下测试用例，注意**红绿绿**的节奏。
5. 写代码应做到：  
    * 简洁明了：概念定义清晰、准确；简明清晰地表达语义；  
    * 表达到位：层次分明、表现意图；跟问题领域的概念、规则相吻合；  
    * 安全可靠：状态、时序管理得当；具有必要的测试安全网络。
6. 开始写一个测试用例前，先让学员思考如何写测试、如何验证。

## 6.2 Presenter
### 6.2.1 Test Cases
```
1. test_init
2. test_add_a_transformer 
3. test_remove_a_transformer
4. test_apply_a_transformer
5. test_remove_all_transformers 
6. test_add_two_same_transformers
7. test_apply_when_source_string_is_empty
8. test_apply_when_chain_is_empty
```

### 6.2.2 Coding
#### 6.2.2.1 Test Case 1：test_init
由BusinessLogic提供的AllTransIds经由Presenter推送给View。在View这一层验证View拿到的availableTransIds是否和BusinessLogic提供的AllTransIds一样。

##### 6.2.2.1.1 Add a Test
```java
import junit.framework.TestCase;

import static java.util.Arrays.asList;

public class PresenterTest extends TestCase
{
    public void test_init()
    {
        ViewStub viewStub = new ViewStub();
        BusinessLogicStub businessLogicStub = new BusinessLogicStub();
        Presenter presenter = new Presenter(viewStub, businessLogicStub);
        
        presenter.init();
        
        assertEquals(asList("Upper", "Lower", "TrimPrefixSpaces"), viewStub.getAvailableTransIds());
    }
}
```

* 根据之前的设计，在测试场景下，用viewStub和businessLogicStub构造Presenter。
* 要在view这一层验证availableTransIds是否正确，如果只在Presenter这一层判断，无法验证Presenter和View是否正确地进行了交互。
* viewStub.getAvailableTransIds()是测试辅助方法，不是View接口方法。可以这样思考，假设viewStub.getAvailableTransIds()是View接口方法，View接口是给Presenter使用的，那么站在Presenter的角度是否需要使用View接口的这个方法呢？Presenter需要从View获取availableTransIds吗？不需要。

##### 6.2.2.1.2 Write the Code


##### 6.2.2.1.3 Refactor the Code

#### 6.2.2.2 Test Case 2：test_add_a_transformer
#### 6.2.2.3 Test Case 3：test_remove_a_transformer
#### 6.2.2.4 Test Case 4：test_apply_a_transformer
#### 6.2.2.5 Test Case 5：test_remove_all_transformers
#### 6.2.2.6 Test Case 6：test_add_two_same_transformers
#### 6.2.2.7 Test Case 7：test_apply_when_source_string_is_empty
#### 6.2.2.8 Test Case 8：test_apply_when_chain_is_empty

# 7 Summary
请学员先总结一下。

1. TDD三步军规、小步。
2. 测试：  
    * 始终选择当前最有价值的测试用例；  
    * 测试三步曲：Environment、Action、Verify；  
    * 不要忘了测试代码也需要重构；  
    * 合理使用TestSuite。
3. 规范：  
    * 代码目录规范：testsrc、src；  
    * 类名命名规范：XyzTest、Xyz。
4. 每次修改代码，都运行一下测试用例，注意**红绿绿**的节奏。
5. 写代码应做到：  
    * 简洁明了：概念定义清晰、准确；简明清晰地表达语义；  
    * 表达到位：层次分明、表现意图；跟问题领域的概念、规则相吻合；  
    * 安全可靠：状态、时序管理得当；具有必要的测试安全网络。

代码包路径：fayelab.tdd.stringtransformer.original

# 8 Homework
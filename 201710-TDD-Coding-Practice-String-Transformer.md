# 1 Problem
实现一个基于GUI的应用——字符串转换器。 

用户在“Source String(源字符串)”文本框中输入一个英文字符串，然后选择所需要的转换器，点击“Apply(应用)”按钮，系统会按照用户所选择的转换器链对输入字符串进行转换，并将结果显示在“Result String(结果字符串)”文本框中。  

目前有3个转换器：Upper(转换为大写)、Lower(转换为小写)和TrimPrefixSpaces(去除前缀空格)。

举个例子，用户输入“    hello, world.  ”，并选择了Upper和TrimPrefixSpaces转换器，点击“Apply(应用)”按钮后的界面可参考下图：

[TODO 换图]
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
    * 测试三段式：Assign、Act、Assert；   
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
[TODO 增加测试用例]
```
1.  test_init
2.  test_add_a_transformer 
3.  test_remove_a_transformer
4.  test_apply_transformer_chain
5.  test_remove_all_transformers 
6.  test_add_two_same_transformers
7.  test_apply_transformer_chain_when_source_string_is_empty
8.  test_apply_transformer_chain_when_chain_is_empty
9.  test_add_a_transformer_when_available_transId_not_specified
10. test_remove_a_transformer_when_chain_is_empty
11. test_remove_a_transformer_when_chain_transId_not_specified
```

### 6.2.2 Coding
#### 6.2.2.1 Test Case 1：test_init
由BusinessLogic提供的AllTransIds经由Presenter推送给View显示，“Available Transformers”列表选中第0项，“Transformer Chain”为空，无选中项。

在View这一层验证：View拿到的availableTransIds是否和BusinessLogic提供的AllTransIds一样，以及View拿到的selectedAvailableTransIdIndex是否是0。

##### 6.2.2.1.1 Add a Test
1. 根据之前的设计，在测试场景下，用viewStub和businessLogicStub构造Presenter。
2. 要在View这一层验证availableTransIds和selectedAvailableTransIdIndex是否正确，如果只在Presenter这一层判断，无法验证Presenter和View是否正确地进行了交互。

```java
public class PresenterTest extends TestCase
{
    public void test_init()
    {
        ViewStub viewStub = new ViewStub();
        BusinessLogicStub businessLogicStub = new BusinessLogicStub();
        Presenter presenter = new Presenter(viewStub, businessLogicStub);
        
        presenter.init();
        
        assertEquals(asList("Upper", "Lower", "TrimPrefixSpaces"), viewStub.getAvailableTransIds());
        assertEquals(0, viewStub.getSelectedAvailableTransIdIndex());
    }
}
```

##### 6.2.2.1.2 Write the Code
首先，让代码编译通过。

1. 增加ViewStub、BusinessLogicStub测试桩类。
2. 增加Presenter类。
3. 增加Presenter类的构造方法，注意构造参数应该是“View view”和“BusinessLogic businessLogic”，而不是“ViewStub viewStub”和“BusinessLogicStub businessLogicStub”。可以从两个方面来思考这个问题。一方面，Presenter其实是不知道自己身处测试场景还是产品场景，它看到的只是View和BusinessLogic；另一方面，Presenter是产品代码，不能引用测试代码。
4. 增加View和BusinessLogic接口类。
5. 让ViewStub测试桩类实现View接口，让BusinessLogicStub测试桩类实现BusinessLogic接口。
6. 在Presenter类中增加init()方法。
7. getAvailableTransIds()是ViewStub测试桩类中的测试辅助方法，不是View接口方法。可以这样思考，假设viewStub.getAvailableTransIds()是View接口方法，View接口是给Presenter使用的，那么站在Presenter的角度是否需要使用View接口的这个方法呢？Presenter需要从View获取availableTransIds吗？不需要。同理，getSelectedAvailableTransIdIndex()也是ViewStub测试桩类中的测试辅助方法。

ViewStub测试桩类：
```java
public class ViewStub implements View
{
    public List<String> getAvailableTransIds()
    {
        return null;
    }

    public int getSelectedAvailableTransIdIndex()
    {
        return -1;
    }
}
```

BusinessLogicStub测试桩类：
```java
public class BusinessLogicStub implements BusinessLogic
{
}
```

Presenter类：
```java
public class Presenter
{
    public Presenter(View view, BusinessLogic businessLogic)
    {
    }

    public void init()
    {
    }
}
```

View接口：
```java
public interface View
{
}
```

BusinessLogic接口：
```java
public interface BusinessLogic
{
}
```

再让测试快速通过。

Presenter类，由BusinessLogic提供的AllTransIds经由Presenter推送给View显示。Presenter告诉View选中“Available Transformers”列表的第0项。
```java
public class Presenter
{
    private View view;
    private BusinessLogic businessLogic;

    public Presenter(View view, BusinessLogic businessLogic)
    {
        this.view = view;
        this.businessLogic = businessLogic;
    }

    public void init()
    {
        view.presentAvailableTransIds(businessLogic.getAllTransIds(), 0);
    }
}
```

View接口增加presentAvailableTransIds()方法。
```java
public interface View
{
    void presentAvailableTransIds(List<String> transIds, int selectedTransIdIndex);
}
```

ViewStub测试桩类需要实现View接口的新方法presentAvailableTransIds()，把该方法传入的transIds和selectedTransIdIndex分别保存到availableTransIds和selectedAvailableTransIdIndex，并在getAvailableTransIds()方法中直接返回availableTransIds，在getSelectedAvailableTransIdIndex()方法中直接返回selectedAvailableTransIdIndex。这是一种打桩的方法，证明presentAvailableTransIds()方法确实被Presenter产品代码调用过。
```java
public class ViewStub implements View
{
    private List<String> availableTransIds;
    private int selectedAvailableTransIdIndex;

    @Override
    public void presentAvailableTransIds(List<String> transIds, int selectedTransIdIndex)
    {
        this.availableTransIds = transIds;
        this.selectedAvailableTransIdIndex = selectedTransIdIndex;
    }
    
    public List<String> getAvailableTransIds()
    {
        return availableTransIds;
    }

    public int getSelectedAvailableTransIdIndex()
    {
        return selectedAvailableTransIdIndex;
    }
}
```

BusinessLogic接口增加getAllTransIds()方法。
```java
public interface BusinessLogic
{
    List<String> getAllTransIds();
}
```

BusinessLogicStub测试桩类需要实现BusinessLogic接口的新方法getAllTransIds()。看上去BusinessLogicStub.getAllTransIds()似乎做了产品代码要做的事情。但这里其实还是打桩。因为allTransIds有可能来自于分布式的服务端、数据库或者文件。在TDD开发时，这些耦合都要解除，否则无法测试。
```java
public class BusinessLogicStub implements BusinessLogic
{
    @Override
    public List<String> getAllTransIds()
    {
        return asList("Upper", "Lower", "TrimPrefixSpaces");
    }
}
```

##### 6.2.2.1.3 Refactor the Code
无。

#### 6.2.2.2 Test Case 2：test_add_a_transformer
模拟用户在“Available Transformers”中选中了一个条目，并点击“Add>>”按钮，在“Transformer Chain”中应出现该条目并被选中，同时清除“Available Transformers”列表中的选择。

##### 6.2.2.2.1 Add a Test
```java
    public void test_add_a_transformer()
    {
        ViewStub viewStub = new ViewStub();
        BusinessLogicStub businessLogicStub = new BusinessLogicStub();
        Presenter presenter = new Presenter(viewStub, businessLogicStub);
        presenter.init();
        
        viewStub.setSelectedAvailableTransId("Upper");

        presenter.addTransformer();
        
        assertEquals(asList("Upper"), viewStub.getChainTransIds());
        assertEquals(0, viewStub.getSelectedChainTransIdIndex());
        assertEquals(-1, viewStub.getSelectedAvailableTransIdIndex());
    }
```

setSelectedAvailableTransId()、getChainTransIds()、getSelectedChainTransIdIndex()和getSelectedAvailableTransIdIndex()和都是ViewStub测试桩类中的测试辅助方法，不是View接口方法。

##### 6.2.2.2.2 Write the Code
Presenter类增加addTransformer()方法，增加chainTransIds成员变量，将选中的availableTransId加入其中，并将chainTransIds推送给View显示，并选中“Transformer Chain”列表的相应项，同时清除“Available Transformers”列表中的选择，即选中“Available Transformers”列表的第-1项。
```java
    private List<String> chainTransIds = new ArrayList<>();

    public void addTransformer()
    {
        String selectedAvailableTransId = view.getSelectedAvailableTransId();
        chainTransIds.add(selectedAvailableTransId);
        view.presentChainTransIds(chainTransIds, chainTransIds.indexOf(selectedAvailableTransId), -1);
    }
```

View接口增加getSelectedAvailableTransId()和presentChainTransIds()方法。
```java
    String getSelectedAvailableTransId();

    void presentChainTransIds(List<String> transIds, 
        int selectedChainTransIdIndex, int selectedAvailableTransIdIndex);
```

ViewStub测试桩类需要实现View接口的新方法getSelectedAvailableTransId()和presentChainTransIds()。在getSelectedAvailableTransId()方法中返回在setSelectedAvailableTransId()方法中保存下来的selectedAvailableTransId成员变量。把presentChainTransIds()方法中传入的transIds、selectedChainTransIdIndex和selectedAvailableTransIdIndex分别保存到chainTransIds、selectedChainTransIdIndex和selectedAvailableTransIdIndex，并在getChainTransIds()中直接返回chainTransIds，在getSelectedChainTransIdIndex()中直接返回selectedChainTransIdIndex，在getSelectedAvailableTransIdIndex()中直接返回selectedAvailableTransIdIndex。这还是一种打桩的方法，证明getSelectedAvailableTransId()方法和presentChainTransIds()方法确实被Presenter产品代码调用过。
```java
    private String selectedAvailableTransId;
    private List<String> chainTransIds;
    private int selectedChainTransIdIndex;

    @Override
    public String getSelectedAvailableTransId()
    {
        return selectedAvailableTransId;
    }

    public void setSelectedAvailableTransId(String transId)
    {
        this.selectedAvailableTransId = transId;
    }

    @Override
    public void presentChainTransIds(List<String> transIds, 
            int selectedChainTransIdIndex, int selectedAvailableTransIdIndex)
    {
        this.chainTransIds = transIds;
        this.selectedChainTransIdIndex = selectedChainTransIdIndex;
        this.selectedAvailableTransIdIndex = selectedAvailableTransIdIndex;
    }

    public List<String> getChainTransIds()
    {
        return chainTransIds;
    }

    public int getSelectedChainTransIdIndex()
    {
        return selectedChainTransIdIndex;
    }
```

##### 6.2.2.2.3 Refactor the Code
重构测试代码。PresenterTest类抽取setUp()方法。
```java
public class PresenterTest extends TestCase
{
    private ViewStub viewStub;
    private BusinessLogicStub businessLogicStub;
    private Presenter presenter;

    @Override
    protected void setUp()
    {
        viewStub = new ViewStub();
        businessLogicStub = new BusinessLogicStub();
        presenter = new Presenter(viewStub, businessLogicStub);

        presenter.init();
    }
    
    public void test_init()
    {        
        assertEquals(asList("Upper", "Lower", "TrimPrefixSpaces"), viewStub.getAvailableTransIds());
        assertEquals(0, viewStub.getSelectedAvailableTransIdIndex());
    }
    
    public void test_add_a_transformer()
    {
        viewStub.setSelectedAvailableTransId("Upper");

        presenter.addTransformer();
        
        assertEquals(asList("Upper"), viewStub.getChainTransIds());
        assertEquals(0, viewStub.getSelectedChainTransIdIndex());
        assertEquals(-1, viewStub.getSelectedAvailableTransIdIndex());
    }
}
```

#### 6.2.2.3 Test Case 3：test_remove_a_transformer
首先要Add一个Transformer到“Transformer Chain”中，然后模拟用户在“Transformer Chain”中选中了一个条目，并点击“Remove<<”按钮，“Transformer Chain”中应不再有该条目，且无选中项，同时选中“Available Transformers”列表中的该条目。

##### 6.2.2.3.1 Add a Test
```java
    public void test_remove_a_transformer()
    {
        viewStub.setSelectedAvailableTransId("Upper");
        presenter.addTransformer();
        
        viewStub.setSelectedChainTransId("Upper");
        
        presenter.removeTransformer();
        
        assertEquals(asList(), viewStub.getChainTransIds());
        assertEquals(-1, viewStub.getSelectedChainTransIdIndex());
        assertEquals(0, viewStub.getSelectedAvailableTransIdIndex());
    } 
```

setSelectedChainTransId()是ViewStub测试桩类中的测试辅助方法，不是View接口方法。

##### 6.2.2.3.2 Write the Code
Presenter类增加removeTransformer()方法，从chainTransIds中去除选中的chainTransId，再将chainTransIds推送给View显示。清除“Transformer Chain”列表中的选择，即选中“Transformer Chain”列表的第-1项，同时选中“Available Transformers”列表的相应选项。
```java
    private List<String> availableTransIds = null;

    public void init()
    {
        availableTransIds = businessLogic.getAllTransIds();
        view.presentAvailableTransIds(availableTransIds, 0);
    }

    public void removeTransformer()
    {
        String selectedChainTransId = view.getSelectedChainTransId();
        chainTransIds.remove(selectedChainTransId);
        view.presentChainTransIds(chainTransIds, -1, availableTransIds.indexOf(selectedChainTransId));
    }
```

View接口增加getSelectedChainTransId()方法。
```java
    String getSelectedChainTransId();
```

ViewStub测试桩类需要实现View接口的新方法getSelectedChainTransId()。在getSelectedChainTransId()方法中返回在setSelectedChainTransId()方法中保存下来的selectedChainTransId成员变量，证明getSelectedChainTransId()方法和presentChainTransIds()方法确实被Presenter产品代码调用过。
```java
    private String selectedChainTransId;

    @Override
    public String getSelectedChainTransId()
    {
        return selectedChainTransId;
    }

    public void setSelectedChainTransId(String transId)
    {
        selectedChainTransId = transId;
    }
```

##### 6.2.2.3.3 Refactor the Code
无。

#### 6.2.2.4 Test Case 4：test_apply_transformer_chain
首先要Add一个Transformer到“Transformer Chain”中，然后模拟用户输入源字符串，并点击“Apply”按钮，View中应该可以看到转换后的结果字符串。

##### 6.2.2.4.1 Add a Test
```java
    public void test_apply_transformer_chain()
    {
        viewStub.setSelectedAvailableTransId("Upper");
        presenter.addTransformer();
        viewStub.setSourceStr("Hello, world!");
        
        presenter.applyTransformerChain();
        
        assertEquals("HELLO, WORLD!", viewStub.getResultStr());
    }
```

setSourceStr()和getResultStr()是ViewStub测试桩类中的测试辅助方法，不是View接口方法。

##### 6.2.2.4.2 Write the Code
Presenter类增加applyTransformerChain()方法，从View获取源字符串，跟chainTransIds一起传给BusinessLogic进行转换，并将转换后的结果字符串推送给View显示。
```java
    public void applyTransformerChain()
    {
        view.presentResultStr(businessLogic.transform(view.getSourceStr(), chainTransIds));
    }
```

View接口增加getSourceStr()和presentResultStr()方法。
```java
    String getSourceStr();

    void presentResultStr(String str);
```

ViewStub测试桩需要实现View接口的新方法getSourceStr()和presentResultStr()。在getSourceStr()方法中返回在setSourceStr()方法中保存下来的sourceStr成员变量。在getResultStr()方法中返回在presentResultStr()方法中保存下来的resultStr成员变量。证明getSourceStr()方法和presentResultStr()方法确实被Presenter产品代码调用过。
```java
    private String sourceStr;
    private String resultStr;

    @Override
    public String getSourceStr()
    {
        return sourceStr;
    }
    
    public void setSourceStr(String str)
    {
        sourceStr = str;
    }

    @Override
    public void presentResultStr(String str)
    {
        resultStr = str;
    }

    public String getResultStr()
    {
        return resultStr;
    }
```

BusinessLogic接口增加transform()方法。
```java
    String transform(String sourceStr, List<String> chainTransIds);
```

BusinessLogicStub测试桩类需要实现BusinessLogic接口的新方法transform()。这里容易出现两类问题：  
第一类：把转换逻辑写在了Presenter中。这是不对的，因为根据前面的设计，真正的转换逻辑应该在BusinessLogicImpl中实现。但此时也不应该在BusinessLogicImpl中写转换逻辑，因为现在是在测试驱动开发Presenter，所以只需要在BusinessLogicStub中打桩就可以了，不需要实现真正的转换逻辑。而且转换逻辑有可能在分布式的服务端实现。在TDD开发时，这些耦合都要解除，否则无法测试。  
第二类：把转换逻辑写在了BusinessLogicStub中。这也是不对的。因为真正的转换逻辑是产品代码，不应该写在测试代码中。
```java
    @Override
    public String transform(String sourceStr, List<String> chainTransIds)
    {
        return "HELLO, WORLD!";
    }
```

##### 6.2.2.4.3 Refactor the Code
无。

#### 6.2.2.5 Test Case 5：test_remove_all_transformers
首先要Add一个或多个Transformer到“Transformer Chain中”，然后模拟用户点击“Remove All”按钮，“Transformer Chain”应为空，且无选中项，同时选中“Available Transformers”列表的第0项。

##### 6.2.2.5.1 Add a Test
```java
    public void test_remove_all_transformers()
    {
        viewStub.setSelectedAvailableTransId("Upper");
        presenter.addTransformer();
        viewStub.setSelectedAvailableTransId("Lower");
        presenter.addTransformer();
        
        presenter.removeAllTransformers();
        
        assertEquals(asList(), viewStub.getChainTransIds());
        assertEquals(-1, viewStub.getSelectedChainTransIdIndex());
        assertEquals(0, viewStub.getSelectedAvailableTransIdIndex());
    }
```

##### 6.2.2.5.2 Write the Code
Presenter类增加removeAllTransformers()方法，清空chainTransIds，再将chainTransIds推送给View显示。清除“Transformer Chain”列表中的选择，即选中“Transformer Chain”列表的第-1项，同时选中“Available Transformers”列表的第0项。
```java
    public void removeAllTransformers()
    {
        chainTransIds.clear();
        view.presentChainTransIds(chainTransIds, -1, 0);
    }
```

##### 6.2.2.5.3 Refactor the Code
无。

到这里，Presenter的主要、正常逻辑已完成。下面来看一些异常处理逻辑。

#### 6.2.2.6 Test Case 6：test_add_two_same_transformers
先Add一个Transformer到“Transformer Chain”中，再Add一个同样的Transformer到“Transformer Chain”中，“Transformer Chain”中的条目和选中项均应保持不变，同时清除“Available Transformers”列表中的选择。

##### 6.2.2.6.1 Add a Test
```java
    public void test_add_two_same_transformers()
    {
        viewStub.setSelectedAvailableTransId("Upper");
        presenter.addTransformer();
        viewStub.setSelectedAvailableTransId("Upper");
        
        presenter.addTransformer();
        
        assertEquals(asList("Upper"), viewStub.getChainTransIds());
        assertEquals(0, viewStub.getSelectedChainTransIdIndex());
        assertEquals(-1, viewStub.getSelectedAvailableTransIdIndex());
    }
```

##### 6.2.2.6.2 Write the Code
```java
    public void addTransformer()
    {
        String selectedAvailableTransId = view.getSelectedAvailableTransId();
        if(!chainTransIds.contains(selectedAvailableTransId))
        {
            chainTransIds.add(selectedAvailableTransId);
        }
        view.presentChainTransIds(chainTransIds, chainTransIds.indexOf(selectedAvailableTransId), -1);
    }
```

##### 6.2.2.6.3 Refactor the Code
提取notExistedInChain()方法。
```java
    public void addTransformer()
    {
        String selectedAvailableTransId = view.getSelectedAvailableTransId();
        if(notExistedInChain(selectedAvailableTransId))
        {
            chainTransIds.add(selectedAvailableTransId);
        }
        view.presentChainTransIds(chainTransIds, chainTransIds.indexOf(selectedAvailableTransId), -1);
    }

    private boolean notExistedInChain(String selectedAvailableTransId)
    {
        return !chainTransIds.contains(selectedAvailableTransId);
    }
```

#### 6.2.2.7 Test Case 7：test_apply_transformer_chain_when_source_string_is_empty
模拟用户未输入源字符串，点击“Apply”按钮，View中应该收到源字符串为空的通知消息，结果字符串为空。

##### 6.2.2.7.1 Add a Test
```java
    public void test_apply_transformer_chain_when_source_string_is_empty()
    {
        viewStub.setSelectedAvailableTransId("Upper");
        presenter.addTransformer();
        viewStub.setSourceStr("");
        
        presenter.applyTransformerChain();
        
        assertTrue(viewStub.isEmptySourceStrInputNotified());
        assertNull(viewStub.getResultStr());
    }
```

isEmptySourceStrInputNotified()是ViewStub测试桩类中的测试辅助方法，不是View接口方法。

##### 6.2.2.7.2 Write the Code
Presenter类，如果源字符串为空，调用View的onEmptySourceStrInput()方法通知View。
```java
    public void applyTransformerChain()
    {
        String sourceStr = view.getSourceStr();
        if(sourceStr.isEmpty())
        {
            view.onEmptySourceStrInput();
            return;
        }
        
        view.presentResultStr(businessLogic.transform(sourceStr, chainTransIds));
    }
```

View接口增加onEmptySourceStrInput()方法。
```java
    void onEmptySourceStrInput();
```

ViewStub测试桩类需要实现View接口的新方法onEmptySourceStrInput()。如果Presenter产品代码调用过view.onEmptySourceStrInput()方法，isEmptySourceStrNotified会被设置为true，否则就是false。
```java
    private boolean isEmptySourceStrInputNotified;

    @Override
    public void onEmptySourceStrInput()
    {
        isEmptySourceStrInputNotified = true;
    }

    public boolean isEmptySourceStrInputNotified()
    {
        return isEmptySourceStrInputNotified;
    }
```

##### 6.2.2.7.3 Refactor the Code
无。

#### 6.2.2.8 Test Case 8：test_apply_transformer_chain_when_chain_is_empty
“Transformer Chain”为空，模拟用户输入源字符串，点击“Apply”按钮，View中应该收到转换器链为空的通知消息，结果字符串为空。

##### 6.2.2.8.1 Add a Test
```java
    public void test_apply_transformer_chain_when_chain_is_empty()
    {
        viewStub.setSourceStr("Hello, world!");
        
        presenter.applyTransformerChain();
        
        assertTrue(viewStub.isEmptyChainInputNotified());
        assertNull(viewStub.getResultStr());
    }
```

isEmptyChainInputNotified()是ViewStub测试桩类中的测试辅助方法，不是View接口方法。

##### 6.2.2.8.2 Write the Code
Presenter类，如果转换器链为空，调用View的onEmptyChainInput()方法通知View。
```java
    public void applyTransformerChain()
    {
        String sourceStr = view.getSourceStr();
        if(sourceStr.isEmpty())
        {
            view.onEmptySourceStrInput();
            return;
        }
        
        if(chainTransIds.isEmpty())
        {
            view.onEmptyChainInput();
            return;
        }
        
        view.presentResultStr(businessLogic.transform(sourceStr, chainTransIds));
    }
```

View接口增加onEmptyChainInput()方法。
```java
    void onEmptyChainInput();
```

ViewStub测试桩类需要实现View接口的新方法onEmptyChainInput()。如果Presenter产品代码调用过view.onEmptyChainInput()方法，isEmptyChainInputNotified会被设置为true，否则就是false。
```java
    private boolean isEmptyChainInputNotified;

    @Override
    public void onEmptyChainInput()
    {
        isEmptyChainInputNotified = true;
    }

    public boolean isEmptyChainInputNotified()
    {
        return isEmptyChainInputNotified;
    }
```

##### 6.2.2.8.3 Refactor the Code
重构Presenter类的applyTransformerChain()方法，抽取checkInput()方法。
```java
    public void applyTransformerChain()
    {
        String sourceStr = view.getSourceStr();

        if(!checkInput(sourceStr, chainTransIds))
        {
            return;
        }
        
        view.presentResultStr(businessLogic.transform(sourceStr, chainTransIds));
    }

    private boolean checkInput(String sourceStr, List<String> chain)
    {
        return checkSourceStr(sourceStr) && checkChain(chain);
    }

    private boolean checkSourceStr(String str)
    {
        if(str.isEmpty())
        {
            view.onEmptySourceStrInput();
            return false;
        }
        
        return true;
    }

    private boolean checkChain(List<String> chain)
    {
        if(chain.isEmpty())
        {
            view.onEmptyChainInput();
            return false;
        }
        
        return true;
    }
```

进一步用Java8的函数式编程特性重构checkInput代码。
```java
    @SuppressWarnings("rawtypes")
    private boolean checkInput(String sourceStr, List<String> chain)
    {
        List<ParamCheckRule> paramCheckRules = asList(
                new ParamCheckRule<String>(sourceStr, str -> str.isEmpty(), () -> view.onEmptySourceStrInput()),
                new ParamCheckRule<List<String>>(chain, list -> list.isEmpty(), () -> view.onEmptyChainInput()));
                
        for(ParamCheckRule paramCheckRule : paramCheckRules)
        {
            if(!paramCheckRule.check())
            {
                return false;
            }
        } 
        
        return true;
    }
    
    class ParamCheckRule<T>
    {
        private T param;
        private Predicate<T> predication;
        private Runnable action;
        
        public ParamCheckRule(T param, Predicate<T> predication, Runnable action)
        {
            this.param = param;
            this.predication = predication;
            this.action = action;
        }
        
        public boolean check()
        {
            if(predication.test(param))
            {
                action.run();
                return false;
            }
            
            return true;
        }

        public T getParam()
        {
            return param;
        }

        public Predicate<T> getPredication()
        {
            return predication;
        }

        public Runnable getAction()
        {
            return action;
        }
    }
```

#### 6.2.2.9 Test Case 9：test_add_a_transformer_when_available_transId_not_specified [Unfinished]
先Add一个Transformer到“Transformer Chain”中，此时“Available Transformers”处于未选中状态，直接点击“Add”按钮，View中应该收到未指定转换器的通知消息，清除“Transformer Chain”列表中的选择，即选中“Transformer Chain”列表的第-1项，同时选中“Available Transformers”列表的第0项。

##### 6.2.2.9.1 Add a Test
```java
    public void test_add_a_transformer_when_available_transId_not_specified()
    {
        viewStub.setSelectedAvailableTransId("Upper");
        presenter.addTransformer();
        viewStub.setSelectedAvailableTransId(null);
        
        presenter.addTransformer();
        
        assertTrue(viewStub.isAvailableTransIdNotSpecified());
        assertEquals(asList("Upper"), viewStub.getChainTransIds());
//        assertEquals(-1, viewStub.getSelectedChainTransIdIndex()); // Temporally
        assertEquals(0, viewStub.getSelectedAvailableTransIdIndex());
    }
```

##### 6.2.2.9.2 Write the Code
Presenter类的addTransformer()方法增加selectedAvailableTransId是否为空的判断逻辑，如果为空，View中应该收到未指定转换器的通知消息，清除“Transformer Chain”列表中的选择，即选中“Transformer Chain”列表的第-1项，同时选中“Available Transformers”列表的第0项。
```java
    public void addTransformer()
    {
        String selectedAvailableTransId = view.getSelectedAvailableTransId();
        if(selectedAvailableTransId == null)
        {
            view.onAvailableTransIdNotSpecified();
            view.presentAvailableTransIds(availableTransIds, 0); // Temporally
            return;
        }
        
        if(notExistedInChain(selectedAvailableTransId))
        {
            chainTransIds.add(selectedAvailableTransId);
        }
        view.presentChainTransIds(chainTransIds, chainTransIds.indexOf(selectedAvailableTransId), -1);
    }
```

View接口增加onAvailableTransIdNotSpecified()方法。
```java
    void onAvailableTransIdNotSpecified();
```

ViewStub测试桩类需要实现View接口的新方法onAvailableTransIdNotSpecified()。如果Presenter产品代码调用过view.onAvailableTransIdNotSpecified()方法，isAvailableTransIdNotSpecified会被设置为true，否则就是false。
```java
    private boolean isAvailableTransIdNotSpecified;

    @Override
    public void onAvailableTransIdNotSpecified()
    {
        isAvailableTransIdNotSpecified = true;
    }

    public boolean isAvailableTransIdNotSpecified()
    {
        return isAvailableTransIdNotSpecified;
    }
```

##### 6.2.2.9.3 Refactor the Code
提取isAvailableTransIdNotSpecified()方法。
```java
    public void addTransformer()
    {
        String selectedAvailableTransId = view.getSelectedAvailableTransId();
        if(notSpecified(selectedAvailableTransId))
        {
            view.onAvailableTransIdNotSpecified();
            view.presentAvailableTransIds(availableTransIds, 0); // Temporally
            return;
        }
        
        if(notExistedInChain(selectedAvailableTransId))
        {
            chainTransIds.add(selectedAvailableTransId);
        }
        view.presentChainTransIds(chainTransIds, chainTransIds.indexOf(selectedAvailableTransId), -1);
    }

    private boolean notSpecified(String selectedAvailableTransId)
    {
        return selectedAvailableTransId == null;
    }
```

#### 6.2.2.10 Test Case 10：test_remove_a_transformer_when_chain_transId_not_specified [Unfinished]
“Transformer Chain”为空，点击“Remove<<”按钮，View中应该收到未指定转换器的通知消息，清除“Transformer Chain”列表中的选择，即选中“Transformer Chain”列表的第-1项，同时选中“Available Transformers”列表的第0项。

[TODO]


##### 6.2.2.9.1 Add a Test
```java
    public void test_add_a_transformer_when_available_transId_not_specified()
    {
        viewStub.setSelectedAvailableTransId("Upper");
        presenter.addTransformer();
        viewStub.setSelectedAvailableTransId(null);
        
        presenter.addTransformer();
        
        assertTrue(viewStub.isAvailableTransIdNotSpecified());
        assertEquals(asList("Upper"), viewStub.getChainTransIds());
//        assertEquals(-1, viewStub.getSelectedChainTransIdIndex()); // Temporally
        assertEquals(0, viewStub.getSelectedAvailableTransIdIndex());
    }
```

##### 6.2.2.9.2 Write the Code
Presenter类的addTransformer()方法增加selectedAvailableTransId是否为空的判断逻辑，如果为空，View中应该收到未指定转换器的通知消息，清除“Transformer Chain”列表中的选择，即选中“Transformer Chain”列表的第-1项，同时选中“Available Transformers”列表的第0项。
```java
    public void addTransformer()
    {
        String selectedAvailableTransId = view.getSelectedAvailableTransId();
        if(selectedAvailableTransId == null)
        {
            view.onAvailableTransIdNotSpecified();
            view.presentAvailableTransIds(availableTransIds, 0); // Temporally
            return;
        }
        
        if(notExistedInChain(selectedAvailableTransId))
        {
            chainTransIds.add(selectedAvailableTransId);
        }
        view.presentChainTransIds(chainTransIds, chainTransIds.indexOf(selectedAvailableTransId), -1);
    }
```

View接口增加onAvailableTransIdNotSpecified()方法。
```java
    void onAvailableTransIdNotSpecified();
```

ViewStub测试桩类需要实现View接口的新方法onAvailableTransIdNotSpecified()。如果Presenter产品代码调用过view.onAvailableTransIdNotSpecified()方法，isAvailableTransIdNotSpecified会被设置为true，否则就是false。
```java
    private boolean isAvailableTransIdNotSpecified;

    @Override
    public void onAvailableTransIdNotSpecified()
    {
        isAvailableTransIdNotSpecified = true;
    }

    public boolean isAvailableTransIdNotSpecified()
    {
        return isAvailableTransIdNotSpecified;
    }
```

##### 6.2.2.9.3 Refactor the Code
提取isAvailableTransIdNotSpecified()方法。
```java
    public void addTransformer()
    {
        String selectedAvailableTransId = view.getSelectedAvailableTransId();
        if(notSpecified(selectedAvailableTransId))
        {
            view.onAvailableTransIdNotSpecified();
            view.presentAvailableTransIds(availableTransIds, 0); // Temporally
            return;
        }
        
        if(notExistedInChain(selectedAvailableTransId))
        {
            chainTransIds.add(selectedAvailableTransId);
        }
        view.presentChainTransIds(chainTransIds, chainTransIds.indexOf(selectedAvailableTransId), -1);
    }

    private boolean notSpecified(String selectedAvailableTransId)
    {
        return selectedAvailableTransId == null;
    }
```


到这里，Presenter类已完成。

## 6.3 BusinessLogicImpl
实现字符串转换业务逻辑。

### 6.3.1 Test Cases
```
1. test_transform_upper
2. test_transform_lower
3. test_transform_trimPrefixSpaces
4. test_transform
5. test_get_all_transIds
```

### 6.3.2 Coding
#### 6.3.2.1 Test Case 1：test_transform_upper
字符串转大写。

##### 6.3.2.1.1 Add a Test
```java
public class BusinessLogicImplTest extends TestCase
{
    public void test_transform_upper()
    {
        BusinessLogicImpl impl = new BusinessLogicImpl();
        assertEquals("HELLO, WORLD!", impl.transform("Hello, world!", asList("Upper")));
    }
}
```

##### 6.3.2.1.2 Write the Code
```java
public class BusinessLogicImpl
{
    public String transform(String sourceStr, List<String> transIds)
    {
        return sourceStr.toUpperCase();
    }
}
```

##### 6.3.2.1.3 Refactor the Code
无。

#### 6.3.2.2 Test Case 2：test_transform_lower
字符串转小写。

##### 6.3.2.2.1 Add a Test
```java
    public void test_transform_lower()
    {
        BusinessLogicImpl impl = new BusinessLogicImpl();
        assertEquals("hello, world!", impl.transform("Hello, world!", asList("Lower")));
    }
```

##### 6.3.2.2.2 Write the Code
```java
    public String transform(String sourceStr, List<String> transIds)
    {
        String resultStr = sourceStr;
        
        String transId = transIds.get(0);
        if("Upper".equals(transId))
        {
            resultStr = sourceStr.toUpperCase();
        }
        else if("Lower".equals(transId))
        {
            resultStr = sourceStr.toLowerCase();
        }
            
        return resultStr;
    }
```

##### 6.3.2.2.3 Refactor the Code
重构测试代码。BusinessLogicImplTest类抽取setUp()方法。
```java
public class BusinessLogicImplTest extends TestCase
{
    private BusinessLogicImpl impl;

    @Override
    protected void setUp()
    {
        impl = new BusinessLogicImpl();
    }
    
    public void test_transform_upper()
    {
        assertEquals("HELLO, WORLD!", impl.transform("Hello, world!", asList("Upper")));
    }
    
    public void test_transform_lower()
    {
        assertEquals("hello, world!", impl.transform("Hello, world!", asList("Lower")));
    }
}
```

#### 6.3.2.3 Test Case 3：test_transform_trimPrefixSpaces
字符串去除前缀空格。

##### 6.3.2.3.1 Add a Test
```java
    public void test_transform_trimPrefixSpaces()
    {
        assertEquals("Hello, world!  ", impl.transform("  Hello, world!  ", asList("TrimPrefixSpaces")));
        assertEquals("", impl.transform("  ", asList("TrimPrefixSpaces")));
        assertEquals("Hello, world!  ", impl.transform("Hello, world!  ", asList("TrimPrefixSpaces")));
    }
```

##### 6.3.2.3.2 Write the Code
```java
    public String transform(String sourceStr, List<String> transIds)
    {
        String resultStr = sourceStr;
        
        String transId = transIds.get(0);
        if("Upper".equals(transId))
        {
            resultStr = sourceStr.toUpperCase();
        }
        else if("Lower".equals(transId))
        {
            resultStr = sourceStr.toLowerCase();
        }
        else if("TrimPrefixSpaces".equals(transId))
        {
            int firstNonSpaceCharIdx = -1;
            for(int i = 0; i < sourceStr.length(); i++)
            {
                if(sourceStr.charAt(i) != ' ')
                {
                    firstNonSpaceCharIdx = i;
                    break;
                }
            }
            
            resultStr = firstNonSpaceCharIdx == -1 ? "" : sourceStr.substring(firstNonSpaceCharIdx);
        }
            
        return resultStr;
    }
```

##### 6.3.2.3.3 Refactor the Code
1. 先抽取upper()、lower()和trimPrefixSpaces()三个转换方法，以及findFirstNonSpaceCharIdx()方法。
```java
    public String transform(String sourceStr, List<String> transIds)
    {
        String resultStr = sourceStr;
        
        String transId = transIds.get(0);
        if("Upper".equals(transId))
        {
            resultStr = upper(sourceStr);
        }
        else if("Lower".equals(transId))
        {
            resultStr = lower(sourceStr);
        }
        else if("TrimPrefixSpaces".equals(transId))
        {
            resultStr = trimPrefixSpaces(sourceStr);
        }
            
        return resultStr;
    }

    private String lower(String str)
    {
        return str.toLowerCase();
    }

    private String upper(String str)
    {
        return str.toUpperCase();
    }

    private String trimPrefixSpaces(String str)
    {
        int firstNonSpaceCharIdx = findFirstNonSpaceCharIdx(str);
        return firstNonSpaceCharIdx == -1 ? "" : str.substring(firstNonSpaceCharIdx);
    }

    private int findFirstNonSpaceCharIdx(String str)
    {
        int firstNonSpaceCharIdx = -1;
        for(int i = 0; i < str.length(); i++)
        {
            if(str.charAt(i) != ' ')
            {
                firstNonSpaceCharIdx = i;
                break;
            }
        }
        return firstNonSpaceCharIdx;
    }
```

2. 再定义一个transId和转换方法的映射。upper()、lower()和trimPrefixSpaces()三个转换方法以及findFirstNonSpaceCharIdx()方法都要改为static的。transform()方法代码变得非常简洁。
```java
    private static Map<String, Function<String, String>> TRANSID_FUNC_MAP = null;
    
    static
    {
        TRANSID_FUNC_MAP = new HashMap<>();
        TRANSID_FUNC_MAP.put("Upper", str -> upper(str));
        TRANSID_FUNC_MAP.put("Lower", str -> lower(str));
        TRANSID_FUNC_MAP.put("TrimPrefixSpaces", str -> trimPrefixSpaces(str));
    }
    
    public String transform(String sourceStr, List<String> transIds)
    {
        return TRANSID_FUNC_MAP.get(transIds.get(0)).apply(sourceStr);
    }
```

#### 6.3.2.4 Test Case 4：test_transform
根据转换器链进行转换。

##### 6.3.2.4.1 Add a Test
```java
    public void test_transform()
    {
        assertEquals("hello, world!  ", 
                     impl.transform("  Hello, world!  ", asList("Upper", "Lower", "TrimPrefixSpaces")));
    }
```

##### 6.3.2.4.2 Write the Code
```java
    public String transform(String sourceStr, List<String> transIds)
    {
        String resultStr = sourceStr;
        
        for(String transId : transIds)
        {
            resultStr = TRANSID_FUNC_MAP.get(transId).apply(resultStr);
        }
        
        return resultStr;
    }
```

##### 6.3.2.4.3 Refactor the Code
用Java8的Stream特性重构transform()方法。
```java
    public String transform(String sourceStr, List<String> transIds)
    {
        return transIds.stream().reduce(sourceStr, 
                (resultStr, transId) -> TRANSID_FUNC_MAP.get(transId).apply(resultStr));
    }
```

#### 6.3.2.5 Test Case 5：test_get_all_transIds
获得所有转换器ID。

##### 6.3.2.5.1 Add a Test
```java
    public void test_get_all_transIds()
    {
        assertEquals(asList("Upper", "Lower", "TrimPrefixSpaces"), impl.getAllTransIds());
    }
```

##### 6.3.2.5.2 Write the Code
```java
    public List<String> getAllTransIds()
    {
        return TRANSID_FUNC_MAP.keySet().stream().collect(Collectors.toList());
    }
```

##### 6.3.2.5.3 Refactor the Code
无。

#### 6.3.2.6 Let BusinessLogicImpl Implement BusinessLogic Interface
让BusinessLogicImp实现BusinessLogic接口，是为了把BusinessLogicImpl和Presenter联系起来。在transform()和getAllTransIds()方法签名上方加上“@Override”即可。

```java
public class BusinessLogicImpl implements BusinessLogic
{
    ...

    @Override
    public String transform(String sourceStr, List<String> transIds)
    {
        return transIds.stream().reduce(sourceStr, 
                (resultStr, transId) -> TRANSID_FUNC_MAP.get(transId).apply(resultStr));
    }

    @Override
    public List<String> getAllTransIds()
    {
        return TRANSID_FUNC_MAP.keySet().stream().collect(Collectors.toList());
    }

    ...
}
```

到这里，BusinessLogicImpl类已完成。

## 6.4 Test Suite
```java
import junit.framework.Test;
import junit.framework.TestSuite;

public class AllTests
{
    public static Test suite()
    {
        TestSuite suite = new TestSuite(AllTests.class.getName());
        //$JUnit-BEGIN$
        suite.addTestSuite(BusinessLogicImplTest.class);
        suite.addTestSuite(PresenterTest.class);
        //$JUnit-END$
        return suite;
    }
}
```

## 6.5 ViewImpl
### 6.5.1 ViewImpl containing layout only
代码详见[ViewImpl(Only Layout, Modify Package).java](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Reference/ViewImpl(Only%20Layout%2C%20Modify%20Package).java)。注意可能需要修改包路径。运行起来，如下图所示：

![viewimpl only layout](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/viewimpl_only_layout.jpg)

### 6.5.2 Let ViewImpl Implement View Interface
```java
public class ViewImpl extends JFrame implements View
{
    ...

    @Override
    public void presentAvailableTransIds(List<String> transIds, int selectedTransIdIndex)
    {
        lstAvailableTransformers.setListData(transIds.toArray(new String[] {}));
        
        lstAvailableTransformers.setSelectedIndices(new int[] {});
        if(selectedTransIdIndex > -1)
        {
            lstAvailableTransformers.setSelectedIndex(selectedTransIdIndex);
        }
    }

    @Override
    public String getSelectedAvailableTransId()
    {
        return lstAvailableTransformers.getSelectedValue();
    }

    @Override
    public void presentChainTransIds(List<String> transIds, int selectedChainTransIdIndex,
            int selectedAvailableTransIdIndex)
    {
        lstTransformerChain.setListData(transIds.toArray(new String[] {}));
     
        lstTransformerChain.setSelectedIndices(new int[] {});
        if(selectedChainTransIdIndex > -1)
        {
            lstTransformerChain.setSelectedIndex(selectedChainTransIdIndex);
        }
        
        lstAvailableTransformers.setSelectedIndices(new int[] {});
        if(selectedAvailableTransIdIndex > -1)
        {
            lstAvailableTransformers.setSelectedIndex(selectedAvailableTransIdIndex);
        }
    }

    @Override
    public String getSelectedChainTransId()
    {
        return lstTransformerChain.getSelectedValue();
    }

    @Override
    public String getSourceStr()
    {
        return txtSourceStr.getText();
    }

    @Override
    public void presentResultStr(String str)
    {
        txtResultStr.setText(str);
    }

    @Override
    public void onEmptySourceStrInput()
    {
        JOptionPane.showMessageDialog(this, "Enter a source string, please.");
        txtSourceStr.requestFocus();
    }

    @Override
    public void onEmptyChainInput()
    {
        JOptionPane.showMessageDialog(this, "Specify the transformer chain, please.");
    }

    ...
}
```

选中列表条目有重复，重构一下。
```java
    @Override
    public void presentAvailableTransIds(List<String> transIds, int selectedTransIdIndex)
    {
        lstAvailableTransformers.setListData(transIds.toArray(new String[] {}));
        setListSelectedIndex(lstAvailableTransformers, selectedTransIdIndex);
    }

    @Override
    public void presentChainTransIds(List<String> transIds, int selectedChainTransIdIndex,
            int selectedAvailableTransIdIndex)
    {
        lstTransformerChain.setListData(transIds.toArray(new String[] {}));
        setListSelectedIndex(lstTransformerChain, selectedChainTransIdIndex);
        setListSelectedIndex(lstAvailableTransformers, selectedAvailableTransIdIndex);
    }

    private void setListSelectedIndex(JList<String> lst, int index)
    {
        lst.setSelectedIndices(new int[] {});
        if(index > -1)
        {
            lst.setSelectedIndex(index);
        }
    }    
```

### 6.5.3 Implement Event Action Methods of ViewImpl
ViewImpl的各个事件响应方法的实现都是简单委托给Presenter来做。  

通过set方式将Presenter注入到ViewImpl中。之所以不直接在ViewImpl的构造方法中创建Presenter，是因为创建Presenter对象需要有View和BusinessLogic。如果直接在ViewImpl的构造方法中创建Presenter，View就要知道BusinessLogic，而View本来是不需要知道BusinessLogic的。

在Presenter的构造方法中调用view.setPresenter()方法，真正建立Presenter和View的联系。而Presenter只知道View接口，因此setPresenter()是View的接口方法。ViewStub也需要增加一个setPresenter()接口方法的空实现。

在ViewImpl类中增加setPresenter()方法注入Presenter，并实现各个事件响应方法。
```java
    private Presenter presenter;

    @Override
    public void setPresenter(Presenter presenter)
    {
        this.presenter = presenter;
    }

    private void btnAdd_actionPerformed(ActionEvent e)
    {
        presenter.addTransformer();
    }

    private void btnRemove_actionPerformed(ActionEvent e)
    {
        presenter.removeTransformer();
    }

    private void btnRemoveAll_actionPerformed(ActionEvent e)
    {
        presenter.removeAllTransformers();
    }

    private void btnApply_actionPerformed(ActionEvent e)
    {
        presenter.applyTransformerChain();
    }
```

在View接口中增加setPresenter()方法。
```java
    void setPresenter(Presenter presenter);
```

ViewStub测试桩类需要实现View接口的新方法setPresenter()，实现为空方法即可。
```java
    @Override
    public void setPresenter(Presenter presenter)
    {
    }
```

在Presenter类的构造方法中调用View接口的setPresenter()方法，把自己注入到View中，真正建立Presenter和View的联系。
```java
    public Presenter(View view, BusinessLogic businessLogic)
    {
        this.view = view;
        this.businessLogic = businessLogic;
        
        this.view.setPresenter(this);
    }
```

### 6.5.4 Assembly
```java
    public static void main(String[] args)
    {
        ViewImpl viewImpl = new ViewImpl();
        BusinessLogic businessLogicImpl = new BusinessLogicImpl();
        Presenter presenter = new Presenter(viewImpl, businessLogicImpl);
        presenter.init();
        
        centerShow(viewImpl);
    }
```

到这里，ViewImpl类已完成。整个字符串转换器也全部完成。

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
1. 【必选】字符串转换器支持“Reverse”转换。举个例子：
    ```
    “Hello, world!”-- Reverse -->“!dlrow , olleH”。
    ```
2. 【必选】增加“Add All”(添加所有转换器)功能。不需要在界面上添加按钮，只需要添加逻辑即可。

# 9 My Homework
## 9.1 Reverse
字符串转换器支持“Reverse”转换。

只需要修改BusinessLogicImpl即可。

代码包路径：fayelab.tdd.stringtransformer.reverse

### 9.1.1 Test Code
```java
    public void test_get_all_transIds()
    {
        assertEquals(asList("Upper", "Lower", "Reverse", "TrimPrefixSpaces"), impl.getAllTransIds());
    }
    
    public void test_transform_reverse()
    {
        assertEquals("  !dlrow ,olleH  ", impl.transform("  Hello, world!  ", asList("Reverse")));
    }
```

注意test_get_all_transIds()中期望值的顺序是HashMap的内建顺序，不是put的顺序。

### 9.1.2 Product Code
```java
    private static Map<String, Function<String, String>> transIdAndFuncMap = null;
    
    static
    {
        transIdAndFuncMap = new HashMap<>();
        transIdAndFuncMap.put("Upper", str -> upper(str));
        transIdAndFuncMap.put("Lower", str -> lower(str));
        transIdAndFuncMap.put("TrimPrefixSpaces", str -> trimPrefixSpaces(str));
        transIdAndFuncMap.put("Reverse", str -> reverse(str));
    }

    private static String reverse(String str)
    {
        return new StringBuffer(str).reverse().toString();
    }
```

### 9.1.3 Run
运行效果如下图所示：

![viewimpl reverse](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/viewimpl_reverse.jpg)

## 9.2 Add All
增加“Add All”(添加所有转换器)功能。不需要在界面上添加按钮，只需要添加逻辑即可。

只需要修改Presenter即可。

代码包路径：fayelab.tdd.stringtransformer.addall

### 9.2.1 Test Code
```java
    public void test_add_all_transformers_when_chain_is_empty()
    {
        presenter.addAllTransformers();
        assertEquals(asList("Upper", "Lower", "TrimPrefixSpaces"), viewStub.getChainTransIds());
    }
    
    public void test_add_all_transformers_when_chain_is_not_empty()
    {
        viewStub.setSelectedAvailableTransId("Upper");
        presenter.addTransformer();
        
        presenter.addAllTransformers();
        assertEquals(asList("Upper", "Lower", "TrimPrefixSpaces"), viewStub.getChainTransIds());
    }
```

### 9.2.2 Product Code
```java
    private List<String> availableTransIds;
    
    public void init()
    {
        availableTransIds = businessLogic.getAllTransIds();
        view.presentAvailableTransIds(availableTransIds);
    }

    public void addAllTransformers()
    {
        chainTransIds.clear();
        chainTransIds.addAll(availableTransIds);
        view.presentChainTransIds(chainTransIds);
    }
```
------------------------------------------------------------

PresenterTest.java
```java
package fayelab.tdd.stringtransformer.original;

import junit.framework.TestCase;

import java.util.Map;

import fayelab.tdd.stringtransformer.original.Param.Name;
import fayelab.tdd.stringtransformer.original.Presenter;
import fayelab.tdd.stringtransformer.original.Transformer;

import static java.util.Arrays.asList;
import static fayelab.tdd.stringtransformer.original.Param.Name.*;
import static fayelab.tdd.stringtransformer.original.Transformer.*;
import static fayelab.tdd.stringtransformer.original.DataBuilder.build;
import static fayelab.tdd.stringtransformer.original.Presenter.SELECTED_INDEX_NONE;

public class PresenterTest extends TestCase
{
    private ViewStub viewStub;
    private BusinessLogicStub businessLogicStub;
    private Presenter presenter;

    @Override
    protected void setUp()
    {
        viewStub = new ViewStub();
        businessLogicStub = new BusinessLogicStub();
        presenter = new Presenter(viewStub, businessLogicStub);
        
        presenter.init();
    }
    
    public void test_init()
    {
        Map<Name, Object> expected = build(
                new Param<>(AVAILABLE_TRANSNAMES, getNames(asList(Transformer.values()))),
                new Param<>(AVAILABLE_SELECTED_INDEX, 0));
        assertEquals(expected, viewStub.getOnInitData());
    }
    
    public void test_add_first_transformer()
    {
        viewStub.setAddData(build(new Param<>(AVAILABLE_SELECTED_TRANSNAME, UPPER.getName())));

        presenter.addTransformer();
        
        Map<Name, Object> expected = build(
                new Param<>(CHAIN_TRANSNAMES, getNames(asList(UPPER))),
                new Param<>(CHAIN_SELECTED_INDEX, 0),
                new Param<>(AVAILABLE_SELECTED_INDEX, 1));
        assertEquals(expected, viewStub.getOnAddData());
    }
    
    public void test_add_last_transformer()
    {
        viewStub.setAddData(build(new Param<>(AVAILABLE_SELECTED_TRANSNAME, TRIM_PREFIX_SPACES.getName())));

        presenter.addTransformer();
        
        Map<Name, Object> expected = build(
                new Param<>(CHAIN_TRANSNAMES, getNames(asList(TRIM_PREFIX_SPACES))),
                new Param<>(CHAIN_SELECTED_INDEX, 0),
                new Param<>(AVAILABLE_SELECTED_INDEX, 0));
        assertEquals(expected, viewStub.getOnAddData());
    }
    
    public void test_remove_first_transformer_when_chain_has_more_than_one_transformers()
    {
        viewStub.setAddData(build(new Param<>(AVAILABLE_SELECTED_TRANSNAME, UPPER.getName())));
        presenter.addTransformer();
        viewStub.setAddData(build(new Param<>(AVAILABLE_SELECTED_TRANSNAME, LOWER.getName())));
        presenter.addTransformer();
        viewStub.setRemoveData(build(new Param<>(CHAIN_SELECTED_TRANSNAME, UPPER.getName())));
        
        presenter.removeTransformer();
        
        Map<Name, Object> expected = build(
                new Param<>(CHAIN_TRANSNAMES, getNames(asList(LOWER))),
                new Param<>(CHAIN_SELECTED_INDEX, 0),
                new Param<>(AVAILABLE_SELECTED_INDEX, 0));
        assertEquals(expected, viewStub.getOnRemoveData());
    }
    
    public void test_remove_last_transformer_when_chain_has_more_than_one_transformers()
    {
        viewStub.setAddData(build(new Param<>(AVAILABLE_SELECTED_TRANSNAME, LOWER.getName())));
        presenter.addTransformer();
        viewStub.setAddData(build(new Param<>(AVAILABLE_SELECTED_TRANSNAME, TRIM_PREFIX_SPACES.getName())));
        presenter.addTransformer();
        viewStub.setRemoveData(build(new Param<>(CHAIN_SELECTED_TRANSNAME, TRIM_PREFIX_SPACES.getName())));
        
        presenter.removeTransformer();
        
        Map<Name, Object> expected = build(
                new Param<>(CHAIN_TRANSNAMES, getNames(asList(LOWER))),
                new Param<>(CHAIN_SELECTED_INDEX, 0),
                new Param<>(AVAILABLE_SELECTED_INDEX, 2));
        assertEquals(expected, viewStub.getOnRemoveData());  
    }
    
    public void test_remove_last_transformer_when_chain_has_only_one_transformer()
    {
        viewStub.setAddData(build(new Param<>(AVAILABLE_SELECTED_TRANSNAME, LOWER.getName())));
        presenter.addTransformer();
        
        viewStub.setRemoveData(build(new Param<>(CHAIN_SELECTED_TRANSNAME, LOWER.getName())));
        
        presenter.removeTransformer();
        
        Map<Name, Object> expected = build(
                new Param<>(CHAIN_TRANSNAMES, getNames(asList())),
                new Param<>(CHAIN_SELECTED_INDEX, SELECTED_INDEX_NONE),
                new Param<>(AVAILABLE_SELECTED_INDEX, 1));
        assertEquals(expected, viewStub.getOnRemoveData());
    }
    
    public void test_remove_all_transformers()
    {
        viewStub.setAddData(build(new Param<>(AVAILABLE_SELECTED_TRANSNAME, UPPER.getName())));
        presenter.addTransformer();
        viewStub.setAddData(build(new Param<>(AVAILABLE_SELECTED_TRANSNAME, LOWER.getName())));
        presenter.addTransformer();
        
        presenter.removeAllTransformers();
        
        Map<Name, Object> expected = build(
                new Param<>(CHAIN_TRANSNAMES, getNames(asList())),
                new Param<>(CHAIN_SELECTED_INDEX, SELECTED_INDEX_NONE),
                new Param<>(AVAILABLE_SELECTED_INDEX, 0));
        assertEquals(expected, viewStub.getOnRemoveAllData());
    }
    
    public void test_apply_transformer_chain()
    {
        viewStub.setAddData(build(new Param<>(AVAILABLE_SELECTED_TRANSNAME, UPPER.getName())));
        presenter.addTransformer();
        viewStub.setApplyData(build(new Param<>(SOURCESTR, "Hello, world.")));
        
        presenter.applyTransformerChain();
        
        Map<Name, Object> expected = build(new Param<>(RESULTSTR, "HELLO, WORLD."));
        assertEquals(expected, viewStub.getOnApplyData());
    }
}
```

ViewStub.java
```java
package fayelab.tdd.stringtransformer.original;

import java.util.Map;

import fayelab.tdd.stringtransformer.original.Param.Name;
import fayelab.tdd.stringtransformer.original.Presenter;
import fayelab.tdd.stringtransformer.original.View;

public class ViewStub implements View
{
    private Map<Name, Object> onInitData;
    private Map<Name, Object> addData;
    private Object onAddData;
    private Map<Name, Object> removeData;
    private Map<Name, Object> onRemoveData;
    private Map<Name, Object> onRemoveAllData;
    private Map<Name, Object> applyData;
    private Map<Name, Object> onApplyData;

    @Override
    public void onInitData(Map<Name, Object> data)
    {
        onInitData = data;
    }
    
    public Map<Name, Object> getOnInitData()
    {
        return onInitData;
    }

    @Override
    public Map<Name, Object> collectAddData()
    {
        return addData;
    }

    public void setAddData(Map<Name, Object> data)
    {
        addData = data;
    }

    @Override
    public void onAddTransformer(Map<Name, Object> data)
    {
        onAddData = data;
    }

    public Object getOnAddData()
    {
        return onAddData;
    }

    @Override
    public Map<Name, Object> collectRemoveData()
    {
        return removeData;
    }

    public void setRemoveData(Map<Name, Object> data)
    {
        removeData = data;
    }

    @Override
    public void onRemoveTransformer(Map<Name, Object> data)
    {
        onRemoveData = data;
    }
    
    public Map<Name, Object> getOnRemoveData()
    {
        return onRemoveData;
    }

    public Map<Name, Object> getOnRemoveAllData()
    {
        return onRemoveAllData;
    }

    @Override
    public void onRemoveAllTransformers(Map<Name, Object> data)
    {
        onRemoveAllData = data;
    }

    @Override
    public Map<Name, Object> collectApplyData()
    {
        return applyData;
    }

    public void setApplyData(Map<Name, Object> data)
    {
        applyData = data;
    }
    
    public Map<Name, Object> getOnApplyData()
    {
        return onApplyData;
    }
    
    @Override
    public void onApplyTransformerChain(Map<Name, Object> data)
    {
        onApplyData = data;
    }

    @Override
    public void setPresenter(Presenter presenter)
    {
    }
}
```

BusinessLogicStub.java
```java
package fayelab.tdd.stringtransformer.original;

import java.util.List;

import fayelab.tdd.stringtransformer.original.BusinessLogic;
import fayelab.tdd.stringtransformer.original.Transformer;

import static java.util.Arrays.asList;

public class BusinessLogicStub implements BusinessLogic
{
    @Override
    public List<Transformer> getAllTransformers()
    {
        return asList(Transformer.values());
    }

    @Override
    public String transform(String sourceStr, List<Transformer> transformers)
    {
        return "HELLO, WORLD.";
    }
}
```
Presenter.java
```java
package fayelab.tdd.stringtransformer.original;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

import fayelab.tdd.stringtransformer.original.Param.Name;

import static fayelab.tdd.stringtransformer.original.Param.Name.*;
import static fayelab.tdd.stringtransformer.original.Transformer.*;
import static fayelab.tdd.stringtransformer.original.DataBuilder.*;

public class Presenter
{
    static final int SELECTED_INDEX_NONE = -1;
    
    private View view;
    private BusinessLogic businessLogic;
    
    private List<Transformer> availableTransformers = null;
    private List<Transformer> chainTransformers = new ArrayList<>();
    
    public Presenter(View view, BusinessLogic businessLogic)
    {
        this.view = view;
        this.businessLogic = businessLogic;
        
        this.view.setPresenter(this);
    }

    public void init()
    {
        availableTransformers = businessLogic.getAllTransformers();
        view.onInitData(build(
                new Param<>(AVAILABLE_TRANSNAMES, Transformer.getNames(availableTransformers)),
                new Param<>(AVAILABLE_SELECTED_INDEX, 0)));
    }

    public void addTransformer()
    {
        Map<Name, Object> data = view.collectAddData();
        Transformer availableSelectedTransformer = getTransformer(toStr(data.get(AVAILABLE_SELECTED_TRANSNAME)));
        chainTransformers.add(availableSelectedTransformer);
        List<String> chainTransNames = Transformer.getNames(chainTransformers);
        int chainSelectedIndex = chainTransformers.indexOf(availableSelectedTransformer);
        int availableSelectedIndex = calcAvailableSelectedIndex(availableSelectedTransformer);
        view.onAddTransformer(build(
                new Param<>(CHAIN_TRANSNAMES, chainTransNames),
                new Param<>(CHAIN_SELECTED_INDEX, chainSelectedIndex), 
                new Param<>(AVAILABLE_SELECTED_INDEX, availableSelectedIndex)));
    }

    private int calcAvailableSelectedIndex(Transformer availableSelectedTransformer)
    {
        int selectedIndex = availableTransformers.indexOf(availableSelectedTransformer);
        return selectedIndex == availableTransformers.size() - 1 ? 0 : selectedIndex + 1;
    }

    public void removeTransformer()
    {
        Map<Name, Object> data = view.collectRemoveData();
        Transformer selectedChainTransformer = Transformer.getTransformer(toStr(data.get(CHAIN_SELECTED_TRANSNAME)));
        int chainSelectedIndex = calcChainSelectedIndex(selectedChainTransformer);
        chainTransformers.remove(selectedChainTransformer);
        List<String> chainTransNames = Transformer.getNames(chainTransformers);
        int availableSelectedIndex = availableTransformers.indexOf(selectedChainTransformer);
        view.onRemoveTransformer(build(
                new Param<>(CHAIN_TRANSNAMES, chainTransNames),
                new Param<>(CHAIN_SELECTED_INDEX, chainSelectedIndex), 
                new Param<>(AVAILABLE_SELECTED_INDEX, availableSelectedIndex)));
    }

    private int calcChainSelectedIndex(Transformer selectedChainTransformer)
    {
        int selectedIndex = chainTransformers.indexOf(selectedChainTransformer);
        return chainTransformers.size() == 1 ? SELECTED_INDEX_NONE 
                : (selectedIndex == chainTransformers.size() - 1 ? 0 : selectedIndex);
    }

    public void removeAllTransformers()
    {
        chainTransformers.clear();
        List<String> chainTransNames = Transformer.getNames(chainTransformers);
        view.onRemoveAllTransformers(build(
                new Param<>(CHAIN_TRANSNAMES, chainTransNames),
                new Param<>(CHAIN_SELECTED_INDEX, SELECTED_INDEX_NONE), 
                new Param<>(AVAILABLE_SELECTED_INDEX, 0)));
    }

    public void applyTransformerChain()
    {
        Map<Name, Object> data = view.collectApplyData();
        String sourceStr = toStr(data.get(SOURCESTR));
        String resultStr = businessLogic.transform(sourceStr, chainTransformers);
        view.onApplyTransformerChain(build(new Param<>(RESULTSTR, resultStr)));
    }
}
```

BusinessLogic.java
```java
package fayelab.tdd.stringtransformer.original;

import java.util.List;

public interface BusinessLogic
{
    List<Transformer> getAllTransformers();

    String transform(String sourceStr, List<Transformer> transformers);
}
```

BusinessLogicImpl.java
```java
package fayelab.tdd.stringtransformer.original;

import static java.util.Arrays.asList;

import java.util.List;

public class BusinessLogicImpl implements BusinessLogic
{
    @Override
    public List<Transformer> getAllTransformers()
    {
        //TODO
        return asList(Transformer.values());
    }

    @Override
    public String transform(String sourceStr, List<Transformer> transformers)
    {
        //TODO
        return "HELLO, WORLD.";
    }
}
```

DataBuilder.java
```java
package fayelab.tdd.stringtransformer.original;

import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.stream.Stream;

import fayelab.tdd.stringtransformer.original.Param.Name;

public class DataBuilder
{
    static Map<Name, Object> build(Param<?>...params)
    {
        Map<Name, Object> result = new HashMap<>();
        Stream.of(params).forEach(param -> result.put(param.getName(), param.getValue()));
        return result;
    }
    
    @SuppressWarnings("unchecked")
    static String[] toStringArray(Object value)
    {
        return ((List<String>)value).toArray(new String[] {});
    }
    
    static int toInt(Object value)
    {
        return ((Integer)value).intValue();
    }
    
    static String toStr(Object value)
    {
        return (String)value;
    }
}

class Param<T>
{
    enum Name
    {
        AVAILABLE_TRANSNAMES, AVAILABLE_SELECTED_INDEX, AVAILABLE_SELECTED_TRANSNAME,
        CHAIN_TRANSNAMES, CHAIN_SELECTED_INDEX, CHAIN_SELECTED_TRANSNAME,
        SOURCESTR, RESULTSTR
    };
    
    private Name name;
    private T value;
    
    public Param(Name name, T value)
    {
        this.name = name;
        this.value = value;
    }

    public Name getName()
    {
        return name;
    }

    public T getValue()
    {
        return value;
    }
}
```

Transformer.java
```java
package fayelab.tdd.stringtransformer.original;

import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public enum Transformer
{
    UPPER("Upper"), LOWER("Lower"), TRIM_PREFIX_SPACES("TrimPrefixSpaces");
    
    private String name;
    
    private Transformer(String name)
    {
        this.name = name;
    }

    public String getName()
    {
        return name;
    }
    
    public static List<String> getNames(List<Transformer> transformers)
    {
        return transformers.stream().map(trans -> trans.getName()).collect(Collectors.toList());
    }
    
    public static Transformer getTransformer(String name)
    {
        return Stream.of(values())
                     .filter(trans -> name.equals(trans.getName()))
                     .findFirst()
                     .orElse(null);
    }
}
```

View.java
```java
package fayelab.tdd.stringtransformer.original;

import java.util.Map;

import fayelab.tdd.stringtransformer.original.Param.Name;

public interface View
{
    void onInitData(Map<Name, Object> data);

    Map<Name, Object> collectAddData();

    void onAddTransformer(Map<Name, Object> data);

    Map<Name, Object> collectRemoveData();

    void onRemoveTransformer(Map<Name, Object> data);

    void onRemoveAllTransformers(Map<Name, Object> data);

    Map<Name, Object> collectApplyData();

    void onApplyTransformerChain(Map<Name, Object> build);
    
    void setPresenter(Presenter presenter);
}
```

ViewImpl.java
```java
package fayelab.tdd.stringtransformer.original;

import java.awt.BorderLayout;
import java.awt.Dimension;
import java.awt.FlowLayout;
import java.awt.GridLayout;
import java.awt.Toolkit;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import java.util.Map;

import javax.swing.BorderFactory;
import javax.swing.JButton;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JList;
import javax.swing.JPanel;
import javax.swing.JScrollPane;
import javax.swing.JTextField;
import javax.swing.ListSelectionModel;

import fayelab.tdd.stringtransformer.original.Param.Name;
import static fayelab.tdd.stringtransformer.original.Param.Name.*;
import static fayelab.tdd.stringtransformer.original.DataBuilder.*;
import static fayelab.tdd.stringtransformer.original.Presenter.SELECTED_INDEX_NONE;

public class ViewImpl extends JFrame implements View
{
    private Presenter presenter;

    public ViewImpl()
    {
        this.initUI();
    }

    @Override
    public void onInitData(Map<Name, Object> data)
    {
        setListData(lstAvailableTransformers, data, AVAILABLE_TRANSNAMES);
        setListSelectedItem(lstAvailableTransformers, data, AVAILABLE_SELECTED_INDEX);
    }

    @Override
    public Map<Name, Object> collectAddData()
    {
        return build(getListSelectedItem(lstAvailableTransformers, AVAILABLE_SELECTED_TRANSNAME));
    }

    @Override
    public void onAddTransformer(Map<Name, Object> data)
    {
        updateBothLists(data);
    }

    @Override
    public Map<Name, Object> collectRemoveData()
    {
        return build(getListSelectedItem(lstTransformerChain, CHAIN_SELECTED_TRANSNAME));
    }

    @Override
    public void onRemoveTransformer(Map<Name, Object> data)
    {
        updateBothLists(data);
    }

    @Override
    public void onRemoveAllTransformers(Map<Name, Object> data)
    {
        updateBothLists(data);
    }

    @Override
    public Map<Name, Object> collectApplyData()
    {
        return build(new Param<>(SOURCESTR, txtSourceStr.getText()));
    }

    @Override
    public void onApplyTransformerChain(Map<Name, Object> data)
    {
        txtResultStr.setText(toStr(data.get(RESULTSTR)));
    }

    private void updateBothLists(Map<Name, Object> data)
    {
        setListData(lstTransformerChain, data, CHAIN_TRANSNAMES);
        setListSelectedItem(lstTransformerChain, data, CHAIN_SELECTED_INDEX);
        setListSelectedItem(lstAvailableTransformers, data, AVAILABLE_SELECTED_INDEX);
    }
    
    private void setListData(JList<String> lst, Map<Name, Object> data, Name name)
    {
        lst.setListData(toStringArray(data.get(name)));
    }
    
    private void setListSelectedItem(JList<String> lst, Map<Name, Object> data, Name name)
    {
        int selectedIndex = toInt(data.get(name));
        if(selectedIndex == SELECTED_INDEX_NONE)
        {
            lst.clearSelection();
        }
        else
        {
            lst.setSelectedIndex(selectedIndex);
        }
    }
    
    private Param<String> getListSelectedItem(JList<String> lst, Name name)
    {
        return new Param<>(name, lst.getSelectedValue());
    }
    
    @Override
    public void setPresenter(Presenter presenter)
    {
        this.presenter = presenter;
    }
    
    private void initUI()
    {
        this.setTitle("String Transformer");
        this.setSize(560, 410);        
        this.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        
        this.getContentPane().add(pnParent, BorderLayout.CENTER);
        pnParent.setBorder(BorderFactory.createEmptyBorder(12, 6, 12, 6));
        pnParent.setLayout(new BorderLayout(0, 6));
        
        pnParent.add(pnSouth, BorderLayout.SOUTH);
        pnSouth.setLayout(new BorderLayout(12, 0));
        pnSouth.add(pnSLeft, BorderLayout.CENTER);
        pnSLeft.setLayout(new BorderLayout(6, 0));
        pnSouth.add(pnSRight, BorderLayout.EAST);
        pnSRight.setLayout(new FlowLayout(FlowLayout.RIGHT, 6, 0));
        pnSRight.add(btnApply);
        btnApply.setText("Apply");
        btnApply.setPreferredSize(new Dimension(90, 23));
        btnApply.setMnemonic('A');
        btnApply.addActionListener(new ActionListener()
        {
            public void actionPerformed(ActionEvent e)
            {
                btnApply_actionPerformed(e);
            }
        });
        pnSRight.add(btnExit);
        btnExit.setText("Exit");
        btnExit.setPreferredSize(new Dimension(90, 23));
        btnExit.setMnemonic('E');
        btnExit.addActionListener(new ActionListener()
        {
            public void actionPerformed(ActionEvent e)
            {
                btnExit_actionPerformed(e);
            }
        });
        
        pnParent.add(pnNorth, BorderLayout.NORTH);
        pnNorth.setBorder(BorderFactory.createEmptyBorder(12, 6, 12, 6));
        pnNorth.setLayout(new BorderLayout(6, 0));
        pnNorth.add(pnNWest, BorderLayout.WEST);        
        pnNorth.add(pnNCenter, BorderLayout.CENTER);
        pnNWest.setLayout(new GridLayout(2, 1, 0, 6));
        pnNWest.add(lblSourceStr);
        lblSourceStr.setText("Source String");
        pnNWest.add(lblResultStr);
        lblResultStr.setText("Result String");
        pnNCenter.setLayout(new GridLayout(2, 1, 0, 6));
        pnNCenter.add(txtSourceStr);
        txtResultStr.setEditable(false);
        pnNCenter.add(txtResultStr);
        
        pnParent.add(pnCenter, BorderLayout.CENTER);
        pnCenter.setLayout(new BorderLayout(6, 0));
        
        pnCenter.add(pnCWest, BorderLayout.WEST);
        pnCWest.setPreferredSize(new Dimension(200, 0));
        pnCWest.setBorder(BorderFactory.createEmptyBorder(12, 6, 12, 6));
        pnCWest.setLayout(new BorderLayout(0, 6));
        lblAvailableTransformers.setText("Available Transformers");
        pnCWest.add(lblAvailableTransformers, BorderLayout.NORTH);
        pnCWest.add(scrPnAvailableTransformers, BorderLayout.CENTER);
        scrPnAvailableTransformers.getViewport().add(lstAvailableTransformers);
        lstAvailableTransformers.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
        
        pnCenter.add(pnCEast, BorderLayout.EAST);
        pnCEast.setPreferredSize(new Dimension(200, 0));
        pnCEast.setBorder(BorderFactory.createEmptyBorder(12, 6, 12, 6));
        pnCEast.setLayout(new BorderLayout(0, 6));
        lblTransformerChain.setText("Transformer Chain");
        pnCEast.add(lblTransformerChain, BorderLayout.NORTH);
        pnCEast.add(scrPnTransformerChain, BorderLayout.CENTER);
        scrPnTransformerChain.getViewport().add(lstTransformerChain);
        lstTransformerChain.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
        
        pnCenter.add(pnCCenter, BorderLayout.CENTER);
        pnCCenter.setLayout(new GridLayout(8, 1));
        pnCCenter.add(new JPanel());
        pnCCenter.add(new JPanel());
        pnCCenter.add(pnBtnAdd);        
        pnCCenter.add(new JPanel());
        pnCCenter.add(pnBtnRemove);
        pnCCenter.add(new JPanel());
        pnCCenter.add(pnBtnRemoveAll);
        pnCCenter.add(new JPanel());
        
        pnBtnAdd.setLayout(new BorderLayout());
        btnAdd.setText("Add >>");
        btnAdd.setPreferredSize(new Dimension(120, 23));
        btnAdd.addActionListener(new ActionListener()
        {
            public void actionPerformed(ActionEvent e)
            {
                btnAdd_actionPerformed(e);
            }
        });
        pnBtnAdd.add(btnAdd, BorderLayout.NORTH);
        
        pnBtnRemove.setLayout(new BorderLayout());
        btnRemove.setText("Remove <<");
        btnRemove.setPreferredSize(new Dimension(120, 23));
        btnRemove.addActionListener(new ActionListener()
        {
            public void actionPerformed(ActionEvent e)
            {
                btnRemove_actionPerformed(e);
            }
        });
        pnBtnRemove.add(btnRemove, BorderLayout.NORTH);
        
        pnBtnRemoveAll.setLayout(new BorderLayout());
        btnRemoveAll.setText("Remove All");
        btnRemoveAll.setPreferredSize(new Dimension(120, 23));
        btnRemoveAll.addActionListener(new ActionListener()
        {
            public void actionPerformed(ActionEvent e)
            {
                btnRemoveAll_actionPerformed(e);
            }
        });
        pnBtnRemoveAll.add(btnRemoveAll, BorderLayout.NORTH);        
    }
    
    private void btnAdd_actionPerformed(ActionEvent e)
    {
        presenter.addTransformer();
    }

    private void btnRemove_actionPerformed(ActionEvent e)
    {
        presenter.removeTransformer();
    }

    private void btnRemoveAll_actionPerformed(ActionEvent e)
    {
        presenter.removeAllTransformers();
    }

    private void btnApply_actionPerformed(ActionEvent e)
    {
        presenter.applyTransformerChain();
    }

    private void btnExit_actionPerformed(ActionEvent e)
    {
        System.exit(0);
    }
    
    private static void centerShow(ViewImpl impl)
    {
        Toolkit tk = Toolkit.getDefaultToolkit();
        impl.setLocation((tk.getScreenSize().width - impl.getWidth()) / 2,
                (tk.getScreenSize().height - impl.getHeight()) / 2);
        impl.setVisible(true);
    }
    
    public static void main(String[] args)
    {
        ViewImpl viewImpl = new ViewImpl();
        BusinessLogic businessLogicImpl = new BusinessLogicImpl();
        Presenter presenter = new Presenter(viewImpl, businessLogicImpl);
        presenter.init();
        
        centerShow(viewImpl);
    }
    
    private JPanel pnParent = new JPanel();
    private JPanel pnSouth = new JPanel();
    private JPanel pnSLeft = new JPanel();
    private JPanel pnSRight = new JPanel();
    private JButton btnApply = new JButton();
    private JButton btnExit = new JButton();    
    private JPanel pnNorth = new JPanel();
    private JPanel pnNWest = new JPanel();
    private JLabel lblSourceStr = new JLabel();
    private JLabel lblResultStr = new JLabel();
    private JPanel pnNCenter = new JPanel();
    private JTextField txtSourceStr = new JTextField();
    private JTextField txtResultStr = new JTextField();
    private JPanel pnCenter = new JPanel();
    private JPanel pnCWest = new JPanel();
    private JPanel pnCCenter = new JPanel();
    private JPanel pnCEast = new JPanel();    
    private JLabel lblAvailableTransformers = new JLabel();
    private JLabel lblTransformerChain = new JLabel();
    private JScrollPane scrPnAvailableTransformers = new JScrollPane();
    private JList<String> lstAvailableTransformers = new JList<>();
    private JScrollPane scrPnTransformerChain = new JScrollPane();
    private JList<String> lstTransformerChain = new JList<String>();
    private JPanel pnBtnAdd = new JPanel();
    private JButton btnAdd = new JButton();
    private JPanel pnBtnRemove = new JPanel();
    private JButton btnRemove = new JButton();
    private JPanel pnBtnRemoveAll = new JPanel();
    private JButton btnRemoveAll = new JButton();
    
    private static final long serialVersionUID = 1L;
}
```

------------------------------------------------------------------------
一、 string_transformer.jpg 图片需要更换

二、ViewImpl onlyLayout代码要加ScrollPanel

    import javax.swing.JScrollPane;

    pnCWest.add(scrPnAvailableTransformers, BorderLayout.CENTER);
    scrPnAvailableTransformers.getViewport().add(lstAvailableTransformers);
    lstAvailableTransformers.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);

    pnCEast.add(scrPnTransformerChain, BorderLayout.CENTER);
    scrPnTransformerChain.getViewport().add(lstTransformerChain);
    lstTransformerChain.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);
    
    private JScrollPane scrPnAvailableTransformers = new JScrollPane();
    private JList<String> lstAvailableTransformers = new JList<>();
    private JScrollPane scrPnTransformerChain = new JScrollPane();
    private JList<String> lstTransformerChain = new JList<String>();

三、Tkinter与Swing不一样
    1. Tkinter 两个ListBox不可能同时显示选中项，哪个在后面设置选中项显示哪个。
    2. Tkinter ListBox选中项用完以后要清一下，否则还能再用一次，但也只能再用一次。
    3. Tkinter 单选模式下的ListBox如果同时选中多项，selection_get()返回None。
    
希望Presenter里的业务逻辑跟View中使用的控件无关

以add_transformer为例，步骤如下：
1. 判断available List有无选中项，如无，提示用户，如有，下一步
2. chain.add
3. present chain to view
4. set chain selected && set available selected

之所以把 set chain selected && set available selected放在一个步骤里，也就是合并为View的一个接口方法
是因为 Tkinter与Swing不一样的第1点，必须最后设置available列表选中，设置chain列表选中其实是不需要的，
即使都设置，也必须先chain再available。
而Java Swing则希望设置available和chain，并无顺序要求。
既然差异是由控件引起，那就把这种差异放到View中去。

再进一步想，如果按上面的思路，add和remove操作对应的设置两个列表选中的方法需要分开。
对于Tkinter来说，add需要最后设置available，不需要设置chain，remove需要最后设置chain，不需要设置available
而JavaSwing，并不需要区分add和remove操作。
所以，这里还是跟控件相关了。

View接口可以这样定义：

onInit(params)
params: available transformers, selectedAvailableTransIndex

onAddTransformer(params)
params: chain, selectedChainTransIndex, selectedAvailableTransIndex

onRemoveTransformer(params)
params: chain, selectedAvailableTransIndex, selectedChainTransIndex 

onApplyTransformer(params)
params: resultStr

------------------------------------------------------------------
init()

addTransformer(params)
params: selectedAvailableTransName

old: view.getSelectedAvailableTransName()

new: view.collectAddParams()


removeTransformer(params)
params: selectedChainTransName

applyTransformer
param: sourceStr

   

二、 分析各种场景

1.  test_init
J availableTransIds selectedAvailableTransIndex:0     focus:sourceStr(auto)
P availableTransIds selectedAvailableTransIndex:0

2. test_add_first_transformer
J chainTransIds selectedChainTransIndex:chainTransIds.index(selectedAvailableTransId) selectedAvailableTransIndex:挪到下一个   focus:add(auto)
P chainTransIds selectedChainTransIndex：不设置 selectedAvailableTransIndex:挪到下一个

3. test_add_last_transformer
J chainTransIds selectedChainTransIndex:chainTransIds.index(selectedAvailableTransId) selectedAvailableTransIndex:0   focus:add(auto)
P chainTransIds selectedChainTransIndex：不设置 selectedAvailableTransIndex:0

4. test_remove_first_transformer_when_chain_has_more_than_one_transformers
J chainTransIds selectedChainTransIndex:挪到下一个 selectedAvailableTransIndex:availableTransIds.index(selectedChainTransId)      focus:remove(auto)
P chainTransIds selectedChainTransIndex:挪到下一个 selectedAvailableTransIndex：不设置

5.  test_remove_last_transformer_when_chain_has_more_than_one_transformers
J chainTransIds selectedChainTransIndex:0 selectedAvailableTransIndex:availableTransIds.index(selectedChainTransId)      focus:remove(auto)
P chainTransIds selectedChainTransIndex:0 selectedAvailableTransIndex：不设置

6.  test_remove_last_transformer_when_chain_has_only_one_transformer
chainTransIds selectedChainTransIndex:不用选 selectedAvailableTransIndex:availableTransIds.index(selectedChainTransId)      focus:remove(auto)
lstTransformerChain.setSelectedIndex(transNameIndex); -1 不报错

7.  test_remove_all_transformers 不用区分chain是否为空，Java的list.clear 和Python 的 delete[:]都不报错
chainTransIds selectedChainTransIndex:不用选 selectedAvailableTransIndex:0    focus:remove_all(auto)

8.  test_apply_transformer_chain 
resultStr   focus:apply(apply)

9.  test_add_two_same_transformers
selectedChainTransIndex:chainTransIds.index(selectedAvailableTransId) selectedAvailableTransIndex:不变   focus:available

10.  test_apply_transformer_chain_when_source_string_is_empty
isEmptySourceStrInputNotified   focus:sourceStr

11.  test_apply_transformer_chain_when_chain_is_empty
isEmptyChainInputNotified       focus:available

12.  test_add_a_transformer_when_available_transId_not_specified  对Java来说可能不需要，因为AvailableList不变，且因为前面的控制始终有选中项
isAvailableTransIdNotSpecifiedNotified selectedAvailableTransIndex:0 selectedChainTransIndex:不变

13. test_remove_a_transformer_when_chain_is_empty
isChainTransIdNotSpecifiedWhenChainIsEmptyNotified selectedAvailableTransIndex:不变 selectedChainTransIndex:不变

14. test_remove_a_transformer_when_chain_transId_not_specified
isChainTransIdNotSpecifiedWhenChainIsNotEmptyNotified selectedAvailableTransIndex:不变 selectedChainTransIndex:0

test_remove_all_transformers_when_chain_transId_not_specified



有两种思路：接口细分型和指令型
可能需要写写才知道
自己写的时候，写完一个场景，就把ViewImpl写了看效果
讲课不按这个顺序

转换器定义成枚举值后，View拿到的是String name还是枚举值本身，也是要考虑的。
完全Dummy，拿到的就是String name

接口细分 + 完全Dummy  dummy 
指令性  instruction

enum Transformer




输入源字符串有效性检查，英文、标点符号、空格。。。 ？？


2. 考虑到参数校验失败的情况比较多，如果每个参数每种情况都在View接口中增加一个接口方法，接口会经常变化，不太好。所以定义一个ValidatingFailedResult类封装了参数名称和失败类型两个属性。当参数校验失败时，无论是哪个参数哪种失败，Presenter都向View发送含ValidatingFailedResult的通知。

Validation部分可参考TDD FAQ讲义ValidationResult的做法。




Java/Python
1. Wiki写清楚index -1的含义
2. onEmptyChainInput lstAvailableTransformers.requestFocus(); 等其他异常流程中焦点的处理
3. 增加Add/Remove前必须选中List条目的逻辑
4. 把presentList和selectList的接口分开，在View中增加接口  
   或者 传递的参数 transId和index应该封装成一个对象，参考js？保证接口稳定  
   类似于onFetchTrapServers onAddTrapServer等

5. 参数检查不通过时通知合并


Python
1. checkParam里，paramRule的数据结构列表改成Class
2. onEmptyChainInput lstAvailableTransformers.requestFocus(); 


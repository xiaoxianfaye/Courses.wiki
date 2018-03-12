# 1 Review
## 1.1 Problem
实现一个基于GUI的应用——字符串转换器。 

用户在“Source String(源字符串)”文本框中输入一个英文字符串，然后选择所需要的转换器，点击“Apply(应用)”按钮，系统会按照用户所选择的转换器链对输入字符串进行转换，并将结果显示在“Result String(结果字符串)”文本框中。  

目前有3个转换器：Upper(转换为大写)、Lower(转换为小写)和TrimPrefixSpaces(去除前缀空格)。

举个例子，用户输入“    hello, world.  ”，并依次添加了Upper和TrimPrefixSpaces转换器到转换器链中，点击Apply按钮后的界面可参考下图：

![python string transformer](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/python_string_transformer.jpg)

## 1.2 Design
在上一次课程中，我们根据《测试总线势在必行——设计支持自动化验收测试的架构》这篇论文中介绍的“Bypassing the UI”的理论方法(下面第1张图)设计出一个分层系统(Layered System，下面第2张图)。

![test bus bypassing ui 2](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/test_bus_bypassing_ui_2.jpg)

![design layered system](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/design_layered_system.jpg)

* View(视图层)：Layout、Accept User Input / Output to User
* Presenter(表示层)：Client-side Presentation、Validation、Calculation
* Business Logic(业务逻辑层)：Business Logic

## 1.3 Implementation
全局类图如下图所示：

![design global view](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/design_global_view.jpg)

# 2 Stop to Think
## 2.1 Problems
我们停下来思考一下。

请学员思考目前的设计与实现是否存在问题？  
Presenter和View的交互接口太过细致，关注的是**交互实现细节**，而不是真正的**交互逻辑**。

这会导致：

1. View接口的频繁变更。
2. Presenter测试代码与产品代码的频繁变更。
3. Presenter实现与界面中使用的控件细节密切相关。

而View接口、Presenter测试代码与产品代码本应是系统中相对稳定的部分，不应也不宜频繁变更，更不应与界面使用的控件细节密切相关。

关于第3点，再详细说明一下。

在之前的实现里，使用了Python自带的Tkinter库实现界面控件和布局，正是由于Tkinter的控件焦点控制机制导致几个细节问题需要特别处理。而其他的界面控件库的焦点控制机制可能跟Tkinter不一样，几个细节问题的特别处理也未必一样甚至可能根本就不需要。

* 由于只有最后设置选中的控件才会高亮显示出选中状态，所以在Presenter产品代码中要特别注意View.set_chain_selected_index()和View.set_avail_selected_index()方法的调用顺序。

如果使用Java Swing库，View.set_chain_selected_index()和View.set_avail_selected_index()方法的先后调用顺序无关紧要。

* 可用转换器列表和转换器链列表可能处于未选中任何转换器的状态，因此必须要增加“添加转换器时未指定可用转换器”和“移除转换器时未指定转换器链列表中的转换器”等异常业务流程的处理。

如果使用Java Swing库，可以使得可用转换器列表和转换器链列表在程序运行期间永远不会处于未选中任何转换器的状态，因此根本就不需要处理以上异常流程。

## 2.2 Directions of Improvement
有以下几个改进方向：

* Presenter应关注**交互逻辑**而不是**交互实现细节**，才能使得View接口、Presenter测试代码及其产品代码都不会因为界面展现细节的变化而频繁变更，保持相对稳定。

* 既然之前的Presenter有实现细节与控件相关，那就把这些实现细节放到ViewImpl中，使得Presenter实现与界面中使用的控件细节无关。

为此，Presenter与View的交互接口采用指令式，将计算描述与执行分离。Presenter计算好交互逻辑所需要的所有数据，封装为指令，传递给View，View根据指令控制界面控件展现细节。

这么实现的话，View不再是纯哑(Dummy)的，View中会有一些实现细节逻辑。需要注意，即便View中包含一些实现细节逻辑，也只能是和界面控件细节相关的逻辑，不能是业务逻辑，而且要尽量简单，简单到一眼就能看出有没有问题。

# 3 Implementation
按照上一次课程中总结的业务流程，还是从交付角度，以一个业务流程为单位，将所有业务流程按端到端(View-Presenter-BusinessLogic)逐一重新实现。
```
1 Init

2 Build Transformer Chain
  2.1 Add a Transformer
      2.1.1 Normal Business Process 1: Add the transformer which is not the last
      2.1.2 Normal Business Process 2: Add the transformer which is the last
      2.1.3 Abnormal Business Process 1: Add a transformer which has been already existed in the chain
      2.1.4 Abnormal Business Process 2: Add a transformer but none of the available transformers is specified
  2.2 Remove a Transformer
      2.2.1 Normal Business Process 1: Remove the transformer which is not the last when the chain has more than one transformers
      2.2.2 Normal Business Process 2: Remove the transformer which is the last when the chain has more than one transformers
      2.2.3 Normal Business Process 3: Remove the transformer when the chain has only one transformer
      2.2.4 Abnormal Business Process 1: Remove a transformer when the chain is not empty but none of the transformers in the chain is specified
      2.2.5 Abnormal Business Process 2: Remove a transformer when the chain is empty
  2.3 Remove All Transformers
      2.3.1 Normal Business Process 1: Remove all transformers when the chain is not empty
      2.3.2 Abnormal Business Process 1: Remove all transformers when the chain is empty

3 Apply Transformer Chain
  3.1 Normal Business Process 1: Apply the transformer chain
  3.2 Abnormal Business Process 1: Apply the transformer chain but the source string is empty
  3.3 Abnormal Business Process 2: Apply the transformer chain but the source string is illegal
  3.4 Abnormal Business Process 3: Apply the transformer chain but the transformer chain is empty
```

上一次课程中提到了只包括界面控件和布局但不包括业务流程的ViewImpl类，这次依然在这个类的基础上实现完整的ViewImpl。

代码详见[view(Only Layout).py](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Reference/view(Only%20Layout).py)。

代码路径：instruction.original

## 3.1 Init
初始化完成后：

* 在可用转换器列表中依次呈现Upper、Lower和TrimPrefixSpaces三个条目，并选中第一个转换器。
* 转换器链列表、源字符串文本框、结果字符串文本框均为空。

### 3.1.1 Presenter
由BusinessLogic提供的所有转换器经由Presenter推送给View显示，可用转换器列表选中索引为0的转换器。

#### 3.1.1.1 Add a Test
test_all.py
```python
import unittest

from tests.test_presenter import TestPresenter

if __name__ == '__main__':
    unittest.main()
```

tests.test_presenter.py TestPresenter Class
```python
import unittest

from presenter import Presenter

from interaction import *
from trans import *

class TestPresenter(unittest.TestCase):
    def setUp(self):
        self.viewstub = ViewStub()
        self.businesslogicstub = BusinessLogicStub()
        self.presenter = Presenter(self.viewstub, self.businesslogicstub)

        self.presenter.init()

    def test_init(self):
        expected = {AVAIL_TRANSES:[UPPER_TRANS, LOWER_TRANS, TRIM_PREFIX_SPACES_TRANS],
                    AVAIL_SELECTED_INDEX:0}

        self.assertEquals(expected, self.viewstub.get_on_init_data())
```

在View这一层验证View拿到的on_init_data是否符合预期。on_init_data包括可用转换器列表和可用转换器列表选中转换器的索引。

#### 3.1.1.2 Write the Code
1 新增ViewStub类。

tests.test_presenter.py ViewStub Class
```python
from view import View

class ViewStub(View):
    def get_on_init_data(self): pass
```

2 ViewStub继承自View，新增View(接口)类。

view.py View (Interface) Class
```python
class View(object): pass
```

3 新增BusinessLogicStub类。

tests.test_presenter.py BusinessLogicStub Class
```python
from businesslogic import BusinessLogic

class BusinessLogicStub(BusinessLogic): pass
```

4 BusinessLogicStub继承自BusinessLogic，新增BusinessLogic(接口)类。

businesslogic.py BusinessLogic (Interface) Class
```python
class BusinessLogic(object): pass
```

5 定义View与Presenter交互用的常量。

interaction.py
```python
AVAIL_TRANSES = 'avail_transes'
AVAIL_SELECTED_INDEX = 'avail_selected_index'
```

6 定义TRANS常量。

trans.py
```python
UPPER_TRANS = 'Upper'
LOWER_TRANS = 'Lower'
TRIM_PREFIX_SPACES_TRANS = 'TrimPrefixSpaces'
```

7 新增Presenter类。

presenter.py Presenter Class
```python
from interaction import *

class Presenter(object):
    def __init__(self, view, businesslogic):
        self.view = view
        self.businesslogic = businesslogic

        self.avail_selected_index = 0

    def init(self):
        self.view.on_init({AVAIL_TRANSES:self.businesslogic.get_all_transes(),
                           AVAIL_SELECTED_INDEX:self.avail_selected_index})
```

在Presenter.init()方法中，将从businesslogic获得的所有转换器和可用转换器列表选中转换器的索引封装为一个映射类型的数据，通过调用View.on_init()方法传递给View。

8 View类新增on_init()方法。

view.py View (Interface) Class
```python
    def on_init(self, data): pass
```

9 ViewStub类实现View新增方法。

tests.test_presenter.py ViewStub Class
```python
    # Override
    def on_init(self, data):
        self.on_init_data = data

    def get_on_init_data(self):
        return self.on_init_data
```

10 BusinessLogic类新增get_all_transes()方法。

businesslogic.py BusinessLogic Class
```python
    def get_all_transes(self): pass
```

11 BusinessLogicStub类实现BusinessLogic新增方法。

tests.test_presenter.py BusinessLogicStub Class
```python
    def get_all_transes(self):
        return [UPPER_TRANS, LOWER_TRANS, TRIM_PREFIX_SPACES_TRANS]
```

#### 3.1.1.3 Refactor the Code
无。

### 3.1.2 BusinessLogicImpl
BusinessLogicImpl提供所有的转换器。

#### 3.1.2.1 Add a Test
test_all.py
```python
from tests.test_businesslogicimpl import TestBusinessLogicImpl
```

tests.test_businesslogicimpl.py TestBusinessLogicImpl Class
```python
import unittest

from businesslogic import BusinessLogicImpl

from trans import *

class TestBusinessLogicImpl(unittest.TestCase):
    def test_get_all_transes(self):
        impl = BusinessLogicImpl()
        self.assertEquals([UPPER_TRANS, LOWER_TRANS, TRIM_PREFIX_SPACES_TRANS], impl.get_all_transes())
```

#### 3.1.2.2 Write the Code
新增BusinessLogicImpl类，继承自BusinessLogic，实现BusinessLogic新增方法。

businesslogic.py BusinessLogicImpl Class
```python
from trans import *

class BusinessLogicImpl(BusinessLogic):
    # Override
    def get_all_transes(self):
        return [UPPER_TRANS, LOWER_TRANS, TRIM_PREFIX_SPACES_TRANS]
```

#### 3.1.2.3 Refactor the Code
无。

### 3.1.3 ViewImpl
ViewImpl继承自View，实现View新增方法。

view.py ViewImpl Class
```python
from interaction import *

class ViewImpl(View):
    ...

    # Override
    def on_init(self, data):
        ViewImpl.set_list_data(self.lstavail, data[AVAIL_TRANSES])
        ViewImpl.set_list_selected_index(self.lstavail, data[AVAIL_SELECTED_INDEX])
```

### 3.1.4 main
在view.py的“main”里构造产品环境中的presenter，并调用presenter.init()方法完成初始化。

view.py
```python
from businesslogic import BusinessLogicImpl
from presenter import Presenter

if __name__ == '__main__':
    viewimpl = ViewImpl()
    businesslogicimpl = BusinessLogicImpl()
    presenter = Presenter(viewimpl, businesslogicimpl)
    presenter.init()

    viewimpl.centershow(560, 400)
    viewimpl.root.mainloop()
```

### 3.1.5 Running Result
运行起来，如下图所示：

![python viewimpl init](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/TDD%20Coding%20Practice%20String%20Transformer/Images/python_viewimpl_init.jpg)

## 3.2 Build Transformer Chain
构建转换器链包括：添加转换器、移除转换器和移除所有转换器。

构建转换器链的代码主要集中在Presenter和View。

### 3.2.1 Add a Transformer
#### 3.2.1.1 Normal Business Process 1: Add the transformer which is not the last
在可用转换器列表中选中不是最后的一个转换器，点击Add按钮，选中的转换器被添加到转换器链列表末尾，转换器链列表选中新添加的转换器。可用转换器列表中的转换器条目不变，选中之前选中的转换器的下一个转换器。

##### 3.2.1.1.1 Presenter
###### 3.2.1.1.1.1 Add a Test
tests.test_presenter.py TestPresenter Class

[TODO]







[TODO]

参数检查不通过时通知合并 ———— 最后再看看是否需要重构成这个样子

考虑到参数校验失败的情况比较多，如果每个参数每种情况都在View接口中增加一个接口方法，接口会经常变化，不太好。所以定义一个ValidatingFailedResult类封装了参数名称和失败类型两个属性。当参数校验失败时，无论是哪个参数哪种失败，Presenter都向View发送含ValidatingFailedResult的通知。
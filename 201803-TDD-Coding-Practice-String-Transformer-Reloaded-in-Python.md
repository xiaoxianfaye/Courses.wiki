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

另外，每个参数的每种校验失败情况都对应了View接口中的一个通知方法，也偏向于“交互实现细节”，而不是真正的“交互逻辑”。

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

* 定义统一的参数校验失败通知方法。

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

另外，上一次课程中介绍过的重构细节、运行结果均不再详细展示。

代码路径：instruction.original

## 3.1 Init
初始化完成后：

* 在可用转换器列表中依次呈现Upper、Lower和TrimPrefixSpaces三个条目，并选中第一个转换器。
* 转换器链列表、源字符串文本框、结果字符串文本框均为空。

### 3.1.1 Presenter
由BusinessLogic提供的所有转换器经由Presenter推送给View显示，可用转换器列表选中索引为0的转换器。

#### 3.1.1.1 Test Code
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

#### 3.1.1.2 Product Code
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

### 3.1.2 BusinessLogicImpl
BusinessLogicImpl提供所有的转换器。

#### 3.1.2.1 Test Code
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

#### 3.1.2.2 Product Code
新增BusinessLogicImpl类，继承自BusinessLogic，实现BusinessLogic新增方法。

businesslogic.py BusinessLogicImpl Class
```python
from trans import *

class BusinessLogicImpl(BusinessLogic):
    # Override
    def get_all_transes(self):
        return [UPPER_TRANS, LOWER_TRANS, TRIM_PREFIX_SPACES_TRANS]
```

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

## 3.2 Build Transformer Chain
构建转换器链包括：添加转换器、移除转换器和移除所有转换器。

构建转换器链的代码主要集中在Presenter和View。

### 3.2.1 Add a Transformer
#### 3.2.1.1 Normal Business Process 1: Add the transformer which is not the last
在可用转换器列表中选中不是最后的一个转换器，点击Add按钮，选中的转换器被添加到转换器链列表末尾，转换器链列表选中新添加的转换器。可用转换器列表中的转换器条目不变，选中之前选中的转换器的下一个转换器。

##### 3.2.1.1.1 Presenter
###### 3.2.1.1.1.1 Test Code
tests.test_presenter.py TestPresenter Class
```python
    def test_add_not_the_last_trans(self):
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:UPPER_TRANS})

        self.presenter.add_trans()

        expected = {CHAIN_TRANSES:[UPPER_TRANS],
                    CHAIN_SELECTED_INDEX:0,
                    AVAIL_SELECTED_INDEX:1}
        self.assertEquals(expected, self.viewstub.get_on_add_trans_data())
```

在View这一层验证View拿到的on_add_trans_data是否符合预期。on_add_trans_data包括转换器链列表、转换器链列表选中转换器的索引和可用转换器列表选中转换器的索引。

###### 3.2.1.1.1.2 Product Code
1 ViewStub

tests.test_presenter.py ViewStub Class
```python
    def set_add_trans_data(self, data): pass

    def get_on_add_trans_data(self): pass
```

2 定义View与Presenter交互用的常量。

interaction.py
```python
AVAIL_SELECTED_TRANS = 'avail_selected_trans'
CHAIN_TRANSES = 'chain_transes'
CHAIN_SELECTED_INDEX = 'chain_selected_index'
```

3 Presenter

presenter.py Presenter Class
```python
    def __init__(self, view, businesslogic):
        self.view = view
        self.businesslogic = businesslogic

        self.avail_selected_index = 0
        self.chain_selected_index = NONE_SELECTED_INDEX
        self.avail_transes = None
        self.chain_transes = []

    def init(self):
        self.avail_transes = self.businesslogic.get_all_transes()
        self.view.on_init({AVAIL_TRANSES:self.avail_transes,
                           AVAIL_SELECTED_INDEX:self.avail_selected_index})

    def add_trans(self):
        avail_selected_trans = self.view.collect_add_trans_data()[AVAIL_SELECTED_TRANS]

        self.chain_transes.append(avail_selected_trans)
        self.update_chain_selected_index_for_add(avail_selected_trans)
        self.update_avail_selected_index_for_add(avail_selected_trans)

        self.view.on_add_trans({CHAIN_TRANSES:self.chain_transes,
                                CHAIN_SELECTED_INDEX:self.chain_selected_index,
                                AVAIL_SELECTED_INDEX:self.avail_selected_index})

    def update_chain_selected_index_for_add(self, avail_selected_trans):
        self.chain_selected_index = self.chain_transes.index(avail_selected_trans)

    def update_avail_selected_index_for_add(self, avail_selected_trans):
        self.avail_selected_index = self.avail_transes.index(avail_selected_trans) + 1  
```

这次将NONE_SELECTED_INDEX定义在interaction.py中，值为-1，表示无选中索引。

interaction.py
```python
NONE_SELECTED_INDEX = -1
```

在Presenter.add_trans()方法中，调用View.collect_add_trans_data()方法从View获取add_trans所需数据，这个映射类型的数据包括选中的可用转换器。将该转换器添加到chain_transes末尾。在Presenter.update_chain_selected_index_for_add()方法中计算转换器链列表选中转换器的索引并更新chain_selected_index。在Presenter.update_avail_selected_index_for_add()方法中计算可用转换器列表选中转换器的索引并更新avail_selected_index。将转换器链列表、转换器链列表选中转换器的索引和可用转换器列表选中转换器的索引封装为一个映射类型的数据，通过调用View.on_add_trans()方法传递给View。

4 View

view.py View (Interface) Class
```python
    def collect_add_trans_data(self): pass

    def on_add_trans(self, data): pass
```

5 ViewStub

tests.test_presenter.py ViewStub Class
```python
    # Override
    def collect_add_trans_data(self):
        return self.add_trans_data

    def set_add_trans_data(self, data):
        self.add_trans_data = data

    # Override
    def on_add_trans(self, data):
        self.on_add_trans_data = data

    def get_on_add_trans_data(self):
        return self.on_add_trans_data
```

##### 3.2.1.1.2 ViewImpl
view.py ViewImpl Class
```python
    # Override
    def collect_add_trans_data(self):
        return {AVAIL_SELECTED_TRANS:ViewImpl.get_list_selected_item(self.lstavail)}

    # Override
    def on_add_trans(self, data):
        ViewImpl.set_list_data(self.lstchain, data[CHAIN_TRANSES])
        ViewImpl.set_list_selected_index(self.lstchain, data[CHAIN_SELECTED_INDEX])
        ViewImpl.set_list_selected_index(self.lstavail, data[AVAIL_SELECTED_INDEX])
```

由于Tkinter的控件焦点控制机制，只有最后设置选中的控件才会高亮显示出选中状态，所以ViewImpl.on_add_trans()方法中要注意先设置转换器链列表选中转换器的索引、后设置可用转换器列表选中转换器的索引。

##### 3.2.1.1.3 Assembly
view.py View (Interface) Class
```python
    def set_presenter(self, presenter): pass
```

view.py ViewImpl Class
```python
    def add_transformer(self):
        self.presenter.add_trans()

    # Override
    def set_presenter(self, presenter):
        self.presenter = presenter
```

tests.test_presenter.py ViewStub Class
```python
    # Override
    def set_presenter(self, presenter): pass
```

presenter.py Presenter Class
```python
    def __init__(self, view, businesslogic):
        self.view = view
        self.businesslogic = businesslogic
        self.view.set_presenter(self)

        ...
```

#### 3.2.1.2 Normal Business Process 2: Add the transformer which is the last
在可用转换器列表中选中最后一个转换器，点击Add按钮，选中的转换器被添加到转换器链列表末尾，转换器链列表选中新添加的转换器。可用转换器列表中的转换器条目不变，选中第一个转换器。

##### 3.2.1.2.1 Presenter
###### 3.2.1.2.1.1 Test Code
tests.test_presenter.py TestPresenter Class
```python
    def test_add_the_last_trans(self):
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:TRIM_PREFIX_SPACES_TRANS})

        self.presenter.add_trans()

        expected = {CHAIN_TRANSES:[TRIM_PREFIX_SPACES_TRANS],
                    CHAIN_SELECTED_INDEX:0,
                    AVAIL_SELECTED_INDEX:0}
        self.assertEquals(expected, self.viewstub.get_on_add_trans_data())
```

###### 3.2.1.2.1.2 Product Code
presenter.py Presenter Class
```python
    def update_avail_selected_index_for_add(self, avail_selected_trans):
        selected_index = self.avail_transes.index(avail_selected_trans)
        self.avail_selected_index = \
            0 if Presenter.is_last_index(selected_index, self.avail_transes) else selected_index + 1

    @staticmethod
    def is_last_index(index, lst):
        return index == len(lst) - 1
```

#### 3.2.1.3 Abnormal Business Process 1: Add a transformer which has been already existed in the chain
在可用转换器列表中选中一个在转换器链列表中已存在的转换器，点击Add按钮，提示“待添加的转换器在转换器链中已存在”。转换器链列表中的转换器条目不变，选中已存在的转换器。可用转换器列表中的转换器条目不变，选中之前选中的转换器。

##### 3.2.1.3.1 Presenter
###### 3.2.1.3.1.1 Test Code
tests.test_presenter.py TestPresenter Class
```python
    def test_add_already_existed_in_chain_trans(self):
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:UPPER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:LOWER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:LOWER_TRANS})

        self.presenter.add_trans()

        self.assertEquals(ValidatingResult.VRFR_ADD_ALREADY_EXISTED_IN_CHAIN_TRANS,
                          self.viewstub.get_on_validating_failed_data())
        expected = {CHAIN_TRANSES:[UPPER_TRANS, LOWER_TRANS],
                    CHAIN_SELECTED_INDEX:1,
                    AVAIL_SELECTED_INDEX:1}
        self.assertEquals(expected, self.viewstub.get_on_add_trans_data())
```

在验证View拿到的on_add_trans_data是否符合预期之前，先验证View是否收到参数校验失败原因为add_already_existed_in_chain_trans的通知。

###### 3.2.1.3.1.2 Product Code
关于参数校验，整体上依然采用之前的设计，但由于定义统一的参数校验失败通知方法，细节跟之前略有不同。

1 ValidatingResult

validator.py ValidatingResult Class
```python
class ValidatingResult(object):
    VRFR_ADD_ALREADY_EXISTED_IN_CHAIN_TRANS = 'validating_result_failed_reason_add_already_existed_in_chain_trans'

    def __init__(self, is_succeeded, failed_reason=None):
        self.is_succeeded = is_succeeded
        self.failed_reason = failed_reason

    @staticmethod
    def succeeded_result():
        return ValidatingResult(True)

    @staticmethod
    def failed_result(failed_reason):
        return ValidatingResult(False, failed_reason)
```

跟之前的ValidatingResult没有区别。

2 ParamValidatingRule

validator.py ParamValidatingRule Class
```python
class ParamValidatingRule(object):
    def __init__(self, param, failed_pred, failed_reason):
        self.param = param
        self.failed_pred = failed_pred
        self.failed_reason = failed_reason
```

跟之前的ParamValidatingRule相比，少了failed_action。由于定义统一的参数校验失败通知方法，所以不再需要各自的failed_action。

3 Validator

validator.py Validator Class
```python
class Validator(object):
    @staticmethod
    def validate_param(param_validating_rule):
        if param_validating_rule.failed_pred(param_validating_rule.param):
            return ValidatingResult.failed_result(param_validating_rule.failed_reason)

        return ValidatingResult.succeeded_result()

    @staticmethod
    def validate(param_validating_rules):
        for rule in param_validating_rules:
            validating_result = Validator.validate_param(rule)
            if not validating_result.is_succeeded:
                return validating_result

        return ValidatingResult.succeeded_result()
```

跟之前的Validator相比，在Validator.validate_param()方法中，如果failed_pred为真，不再调用failed_action。也是因为定义统一的参数校验失败通知方法。

4 ViewStub

tests.test_presenter.py ViewStub Class
```python
    def get_on_validating_failed_data(self): pass
```

5 Presenter

presenter.py Presenter Class
```python
from validator import ValidatingResult, ParamValidatingRule, Validator

    def add_trans(self):
        avail_selected_trans = self.view.collect_add_trans_data()[AVAIL_SELECTED_TRANS]

        validating_result = self.validate(self.build_param_validating_rules_for_add(avail_selected_trans))
        if validating_result.is_succeeded:
            self.chain_transes.append(avail_selected_trans)

        self.update_chain_selected_index_for_add(avail_selected_trans)
        self.update_avail_selected_index_for_add(avail_selected_trans, validating_result.failed_reason)

        self.view.on_add_trans({CHAIN_TRANSES:self.chain_transes,
                                CHAIN_SELECTED_INDEX:self.chain_selected_index,
                                AVAIL_SELECTED_INDEX:self.avail_selected_index})

    def build_param_validating_rules_for_add(self, avail_selected_trans):
        return [ParamValidatingRule(avail_selected_trans,
                                    self.already_existed_in_chain,
                                    ValidatingResult.VRFR_ADD_ALREADY_EXISTED_IN_CHAIN_TRANS)]

    def update_avail_selected_index_for_add(self, avail_selected_trans, validating_result_failed_reason):
        selected_index = self.avail_transes.index(avail_selected_trans)
        if validating_result_failed_reason == ValidatingResult.VRFR_ADD_ALREADY_EXISTED_IN_CHAIN_TRANS:
            self.avail_selected_index = selected_index
        else:
            self.avail_selected_index = \
                0 if Presenter.is_last_index(selected_index, self.avail_transes) else selected_index + 1

    def validate(self, param_validating_rules):
        validating_result = Validator.validate(param_validating_rules)
        if not validating_result.is_succeeded:
            self.view.on_validating_failed(validating_result.failed_reason)
        return validating_result

    def already_existed_in_chain(self, trans):
        return trans in self.chain_transes
```

Presenter.validate()方法根据param_validating_rules进行参数校验。View.on_validating_failed()方法是统一的参数校验失败通知方法，当有参数校验失败时，通过调用这个方法将参数校验失败原因传递给View。

##### 3.2.1.3.2 ViewImpl
view.py ViewImpl Class
```python
import tkMessageBox

from validator import ValidatingResult

class ViewImpl(object):
    VRFR_TIP_MAP = {
        ValidatingResult.VRFR_ADD_ALREADY_EXISTED_IN_CHAIN_TRANS:
            'The transformer to be added has been already existed in the chain.'
    }

    # Override
    def on_validating_failed(self, data):
        tkMessageBox.showinfo('Information', ViewImpl.VRFR_TIP_MAP[data])
```

在ViewImpl类中定义一个参数校验失败原因与提示信息的映射。

#### 3.2.1.4 Abnormal Business Process 2: Add a transformer but none of the available transformers is specified
在可用转换器列表中未选中任何转换器，点击Add按钮，提示“请在可用转换器中指定一个转换器”。转换器链列表中的转换器条目不变，选中之前已经选中的转换器。可用转换器列表中的转换器条目不变，选中第一个转换器。

##### 3.2.1.4.1 Presenter
###### 3.2.1.4.1.1 Test Code
tests.test_presenter.py TestPresenter Class
```python
    def test_add_trans_but_avail_trans_not_specified(self):
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:UPPER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:LOWER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:None})

        self.presenter.add_trans()

        self.assertEquals(ValidatingResult.VRFR_AVAIL_TRANS_NOT_SPECIFIED,
                          self.viewstub.get_on_validating_failed_data())
        expected = {CHAIN_TRANSES:[UPPER_TRANS, LOWER_TRANS],
                    CHAIN_SELECTED_INDEX:1,
                    AVAIL_SELECTED_INDEX:0}
        self.assertEquals(expected, self.viewstub.get_on_add_trans_data())
```

###### 3.2.1.4.1.2 Product Code
1 ValidatingResult

validator.py ValidatingResult Class
```python
    VRFR_AVAIL_TRANS_NOT_SPECIFIED = 'validating_result_failed_reason_avail_trans_not_specified'
```

2 Presenter

presenter.py Presenter Class
```python
    def add_trans(self):
        avail_selected_trans = self.view.collect_add_trans_data()[AVAIL_SELECTED_TRANS]

        validating_result = self.validate(self.build_param_validating_rules_for_add(avail_selected_trans))
        if validating_result.is_succeeded:
            self.chain_transes.append(avail_selected_trans)

        self.update_chain_selected_index_for_add(avail_selected_trans, validating_result.failed_reason)
        self.update_avail_selected_index_for_add(avail_selected_trans, validating_result.failed_reason)

        self.view.on_add_trans({CHAIN_TRANSES:self.chain_transes,
                                CHAIN_SELECTED_INDEX:self.chain_selected_index,
                                AVAIL_SELECTED_INDEX:self.avail_selected_index})

    def build_param_validating_rules_for_add(self, avail_selected_trans):
        return [ParamValidatingRule(avail_selected_trans,
                                    Presenter.trans_not_specified,
                                    ValidatingResult.VRFR_AVAIL_TRANS_NOT_SPECIFIED),
                ParamValidatingRule(avail_selected_trans,
                                    self.already_existed_in_chain,
                                    ValidatingResult.VRFR_ADD_ALREADY_EXISTED_IN_CHAIN_TRANS)]

    def update_chain_selected_index_for_add(self, avail_selected_trans, validating_result_failed_reason):
        if validating_result_failed_reason == ValidatingResult.VRFR_AVAIL_TRANS_NOT_SPECIFIED:
            return

        self.chain_selected_index = self.chain_transes.index(avail_selected_trans)

    def update_avail_selected_index_for_add(self, avail_selected_trans, validating_result_failed_reason):
        if validating_result_failed_reason == ValidatingResult.VRFR_AVAIL_TRANS_NOT_SPECIFIED:
            self.avail_selected_index = 0
            return

        selected_index = self.avail_transes.index(avail_selected_trans)
        if validating_result_failed_reason == ValidatingResult.VRFR_ADD_ALREADY_EXISTED_IN_CHAIN_TRANS:
            self.avail_selected_index = selected_index
        else:
            self.avail_selected_index = \
                0 if Presenter.is_last_index(selected_index, self.avail_transes) else selected_index + 1

    @staticmethod
    def trans_not_specified(trans):
        return trans == None
```

##### 3.2.1.4.2 ViewImpl
view.py ViewImpl Class
```python
    VRFR_TIP_MAP = {
        ValidatingResult.VRFR_AVAIL_TRANS_NOT_SPECIFIED:
            'Specify an available transformer, please.',
        ValidatingResult.VRFR_ADD_ALREADY_EXISTED_IN_CHAIN_TRANS:
            'The transformer to be added has been already existed in the chain.'
    }
```

### 3.2.2 Remove a Transformer
#### 3.2.2.1 Normal Business Process 1: Remove the transformer which is not the last when the chain has more than one transformers
当转换器链列表包含多于一个的转换器时，在转换器链列表中选中不是最后的一个转换器，点击Remove按钮，选中的转换器被移除出转换器链。可用转换器列表中的转换器条目不变，选中被移除的转换器。转换器链列表选中之前选中的转换器的下一个转换器。

##### 3.2.2.1.1 Presenter
###### 3.2.2.1.1.1 Test Code
tests.test_presenter.py TestPresenter Class
```python
    def test_remove_not_the_last_trans_when_chain_has_more_than_one_transes(self):
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:UPPER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:LOWER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:TRIM_PREFIX_SPACES_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_remove_trans_data({CHAIN_SELECTED_TRANS:LOWER_TRANS})

        self.presenter.remove_trans()

        expected = {CHAIN_TRANSES:[UPPER_TRANS, TRIM_PREFIX_SPACES_TRANS],
                    AVAIL_SELECTED_INDEX:1,
                    CHAIN_SELECTED_INDEX:1}
        self.assertEquals(expected, self.viewstub.get_on_remove_trans_data())
```

###### 3.2.2.1.1.2 Product Code
1 ViewStub

tests.test_presenter.py ViewStub Class
```python
    def set_remove_trans_data(self, data): pass

    def get_on_remove_trans_data(self): pass
```

2 定义View与Presenter交互用的常量。

interaction.py
```python
CHAIN_SELECTED_TRANS = 'chain_selected_trans'
```

3 Presenter

presenter.py Presenter Class
```python
    def remove_trans(self):
        chain_selected_trans = self.view.collect_remove_trans_data()[CHAIN_SELECTED_TRANS]

        self.update_chain_selected_index_for_remove(chain_selected_trans)
        self.chain_transes.remove(chain_selected_trans)
        self.update_avail_selected_index_for_remove(chain_selected_trans)

        self.view.on_remove_trans({CHAIN_TRANSES:self.chain_transes,
                                   AVAIL_SELECTED_INDEX:self.avail_selected_index,
                                   CHAIN_SELECTED_INDEX:self.chain_selected_index})

    def update_chain_selected_index_for_remove(self, chain_selected_trans):
        self.chain_selected_index = self.chain_transes.index(chain_selected_trans)

    def update_avail_selected_index_for_remove(self, chain_selected_trans):
        self.avail_selected_index = self.avail_transes.index(chain_selected_trans)
```

4 View

view.py View (Interface) Class
```python
    def collect_remove_trans_data(self): pass

    def on_remove_trans(self, data): pass
```

5 ViewStub

tests.test_presenter.py ViewStub Class
```python
    # Override
    def collect_remove_trans_data(self):
        return self.remove_trans_data

    def set_remove_trans_data(self, data):
        self.remove_trans_data = data

    # Override
    def on_remove_trans(self, data):
        self.on_remove_trans_data = data

    def get_on_remove_trans_data(self):
        return self.on_remove_trans_data
```

##### 3.2.2.1.2 ViewImpl
view.py ViewImpl Class
```python
    def remove_transformer(self):
        self.presenter.remove_trans()

    # Override
    def collect_remove_trans_data(self):
        return {CHAIN_SELECTED_TRANS:ViewImpl.get_list_selected_item(self.lstchain)}

    # Override
    def on_remove_trans(self, data):
        ViewImpl.set_list_data(self.lstchain, data[CHAIN_TRANSES])
        ViewImpl.set_list_selected_index(self.lstavail, data[AVAIL_SELECTED_INDEX])
        ViewImpl.set_list_selected_index(self.lstchain, data[CHAIN_SELECTED_INDEX])
```

#### 3.2.2.2 Normal Business Process 2: Remove the transformer which is the last when the chain has more than one transformers
当转换器链列表包含多于一个的转换器时，在转换器链列表中选中最后一个转换器，点击Remove按钮，选中的转换器被移除出转换器链。可用转换器列表中的转换器条目不变，选中被移除的转换器。转换器链列表选中第一个转换器。

##### 3.2.2.2.1 Presenter
###### 3.2.2.2.1.1 Test Code
tests.test_presenter.py TestPresenter Class
```python
    def test_remove_the_last_trans_when_chain_has_more_than_one_transes(self):
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:UPPER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:LOWER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:TRIM_PREFIX_SPACES_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_remove_trans_data({CHAIN_SELECTED_TRANS:TRIM_PREFIX_SPACES_TRANS})

        self.presenter.remove_trans()

        expected = {CHAIN_TRANSES:[UPPER_TRANS, LOWER_TRANS],
                    AVAIL_SELECTED_INDEX:2,
                    CHAIN_SELECTED_INDEX:0}
        self.assertEquals(expected, self.viewstub.get_on_remove_trans_data())
```

###### 3.2.2.2.1.2 Product Code
presenter.py Presenter Class
```python
    def update_chain_selected_index_for_remove(self, chain_selected_trans):
        selected_index = self.chain_transes.index(chain_selected_trans)
        self.chain_selected_index = \
            0 if Presenter.is_last_index(selected_index, self.chain_transes) else selected_index
```

#### 3.2.2.3 Normal Business Process 3: Remove the transformer when the chain has only one transformer
当转换器链列表仅包含一个转换器时，在转换器链列表中选中这个转换器，点击Remove按钮，选中的转换器被移除出转换器链，转换器链列表为空，无选中项。可用转换器列表中的转换器条目不变，选中被移除的转换器。

##### 3.2.2.3.1 Presenter
###### 3.2.2.3.1.1 Test Code
tests.test_presenter.py TestPresenter Class
```python
    def test_remove_a_trans_when_chain_has_only_one_transes(self):
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:UPPER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_remove_trans_data({CHAIN_SELECTED_TRANS:UPPER_TRANS})

        self.presenter.remove_trans()

        expected = {CHAIN_TRANSES:[],
                    AVAIL_SELECTED_INDEX:0,
                    CHAIN_SELECTED_INDEX:NONE_SELECTED_INDEX}
        self.assertEquals(expected, self.viewstub.get_on_remove_trans_data())
```

###### 3.2.2.3.1.2 Product Code
presenter.py Presenter Class
```python
    def update_chain_selected_index_for_remove(self, chain_selected_trans):
        if len(self.chain_transes) == 1:
            self.chain_selected_index = NONE_SELECTED_INDEX
            return

        selected_index = self.chain_transes.index(chain_selected_trans)
        self.chain_selected_index = \
            0 if Presenter.is_last_index(selected_index, self.chain_transes) else selected_index
```

#### 3.2.2.4 Abnormal Business Process 1: Remove a transformer when the chain is not empty but none of the transformers in the chain is specified
转换器链列表不为空，但在转换器链列表中未选中任何转换器，点击Remove按钮，提示“请在转换器链中指定一个转换器”。可用转换器列表中的转换器条目不变，选中之前已经选中的转换器。转换器链列表中的转换器条目不变，选中第一个转换器。

##### 3.2.2.4.1 Presenter
###### 3.2.2.4.1.1 Test Code
tests.test_presenter.py TestPresenter Class
```python
    def test_remove_trans_when_chain_is_not_empty_but_chain_trans_not_specified(self):
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:UPPER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_remove_trans_data({CHAIN_SELECTED_TRANS:None})

        self.presenter.remove_trans()

        self.assertEquals(ValidatingResult.VRFR_CHAIN_TRANS_NOT_SPECIFIED,
                          self.viewstub.get_on_validating_failed_data())
        expected = {CHAIN_TRANSES:[UPPER_TRANS],
                    AVAIL_SELECTED_INDEX:1,
                    CHAIN_SELECTED_INDEX:0}
        self.assertEquals(expected, self.viewstub.get_on_remove_trans_data())
```

###### 3.2.2.4.1.2 Product Code
1 Validator
validator.py Validator Class
```python
    VRFR_CHAIN_TRANS_NOT_SPECIFIED = 'validating_result_failed_reason_chain_trans_not_specified'
```

2 Presenter

presenter.py Presenter Class
```python
    def remove_trans(self):
        chain_selected_trans = self.view.collect_remove_trans_data()[CHAIN_SELECTED_TRANS]

        validating_result = self.validate(self.build_param_validating_rules_for_remove(chain_selected_trans))

        self.update_chain_selected_index_for_remove(chain_selected_trans, validating_result.failed_reason)
        if validating_result.is_succeeded:
            self.chain_transes.remove(chain_selected_trans)
        self.update_avail_selected_index_for_remove(chain_selected_trans, validating_result.failed_reason)

        self.view.on_remove_trans({CHAIN_TRANSES:self.chain_transes,
                                   AVAIL_SELECTED_INDEX:self.avail_selected_index,
                                   CHAIN_SELECTED_INDEX:self.chain_selected_index})

    def build_param_validating_rules_for_remove(self, chain_selected_trans):
        return [ParamValidatingRule(chain_selected_trans,
                                    Presenter.trans_not_specified,
                                    ValidatingResult.VRFR_CHAIN_TRANS_NOT_SPECIFIED)]

    def update_chain_selected_index_for_remove(self, chain_selected_trans, validating_result_failed_reason):
        if validating_result_failed_reason == ValidatingResult.VRFR_CHAIN_TRANS_NOT_SPECIFIED:
            self.chain_selected_index = 0
            return

        if len(self.chain_transes) == 1:
            self.chain_selected_index = NONE_SELECTED_INDEX
            return

        selected_index = self.chain_transes.index(chain_selected_trans)
        self.chain_selected_index = \
            0 if Presenter.is_last_index(selected_index, self.chain_transes) else selected_index

    def update_avail_selected_index_for_remove(self, chain_selected_trans, validating_result_failed_reason):
        if validating_result_failed_reason == ValidatingResult.VRFR_CHAIN_TRANS_NOT_SPECIFIED:
            return

        self.avail_selected_index = self.avail_transes.index(chain_selected_trans)
```

##### 3.2.2.4.2 ViewImpl
view.py ViewImpl Class
```python
    VRFR_TIP_MAP = {
        ...

        ValidatingResult.VRFR_CHAIN_TRANS_NOT_SPECIFIED:
            'Specify a transformer from the chain, please.'
    }
```

#### 3.2.2.5 Abnormal Business Process 2: Remove a transformer when the chain is empty
转换器链列表为空，无选中项，点击Remove按钮，提示“转换器链为空”。可用转换器列表中的转换器条目不变，选中第一个转换器。

##### 3.2.2.5.1 Presenter
###### 3.2.2.5.1.1 Test Code
tests.test_presenter.py TestPresenter Class
```python
    def test_remove_trans_when_chain_is_empty(self):
        self.presenter.remove_trans()

        self.assertEquals(ValidatingResult.VRFR_CHAIN_EMPTY,
                          self.viewstub.get_on_validating_failed_data())
        expected = {CHAIN_TRANSES:[],
                    AVAIL_SELECTED_INDEX:0,
                    CHAIN_SELECTED_INDEX:NONE_SELECTED_INDEX}
        self.assertEquals(expected, self.viewstub.get_on_remove_trans_data())
```

###### 3.2.2.5.1.2 Product Code
1 ViewStub

tests.test_presenter.py ViewStub Class
```python
    def __init__(self):
        self.remove_trans_data = None
```

如果remove_trans_data从来没有被赋过值，就直接返回，Python会报如下错误信息。所以在构造函数中先赋一个初值。
```
AttributeError: 'ViewStub' object has no attribute 'remove_trans_data'
```

2 Validator

validator.py Validator Class
```python
    VRFR_CHAIN_EMPTY = 'validating_result_failed_reason_chain_empty'
```

3 Presenter

presenter.py Presenter Class
```python
    def remove_trans(self):
        remove_trans_data = self.view.collect_remove_trans_data()
        chain_selected_trans = remove_trans_data[CHAIN_SELECTED_TRANS] if remove_trans_data else None

        validating_result = self.validate(self.build_param_validating_rules_for_remove(chain_selected_trans))

        self.update_chain_selected_index_for_remove(chain_selected_trans, validating_result.failed_reason)
        if validating_result.is_succeeded:
            self.chain_transes.remove(chain_selected_trans)
        self.update_avail_selected_index_for_remove(chain_selected_trans, validating_result.failed_reason)

        self.view.on_remove_trans({CHAIN_TRANSES:self.chain_transes,
                                   AVAIL_SELECTED_INDEX:self.avail_selected_index,
                                   CHAIN_SELECTED_INDEX:self.chain_selected_index})

    def build_param_validating_rules_for_remove(self, chain_selected_trans):
        return [ParamValidatingRule(self.chain_transes,
                                    Presenter.empty_list,
                                    ValidatingResult.VRFR_CHAIN_EMPTY),
                ParamValidatingRule(chain_selected_trans,
                                    Presenter.trans_not_specified,
                                    ValidatingResult.VRFR_CHAIN_TRANS_NOT_SPECIFIED)]

    def update_chain_selected_index_for_remove(self, chain_selected_trans, validating_result_failed_reason):
        if validating_result_failed_reason == ValidatingResult.VRFR_CHAIN_EMPTY:
            self.chain_selected_index = NONE_SELECTED_INDEX
            return

        if validating_result_failed_reason == ValidatingResult.VRFR_CHAIN_TRANS_NOT_SPECIFIED:
            self.chain_selected_index = 0
            return

        if len(self.chain_transes) == 1:
            self.chain_selected_index = NONE_SELECTED_INDEX
            return

        selected_index = self.chain_transes.index(chain_selected_trans)
        self.chain_selected_index = \
            0 if Presenter.is_last_index(selected_index, self.chain_transes) else selected_index

    def update_avail_selected_index_for_remove(self, chain_selected_trans, validating_result_failed_reason):
        if validating_result_failed_reason == ValidatingResult.VRFR_CHAIN_EMPTY:
            self.avail_selected_index = 0
            return

        if validating_result_failed_reason == ValidatingResult.VRFR_CHAIN_TRANS_NOT_SPECIFIED:
            return

        self.avail_selected_index = self.avail_transes.index(chain_selected_trans)

    @staticmethod
    def empty_list(lst):
        return lst == []
```

##### 3.2.2.5.2 ViewImpl
view.py ViewImpl Class
```python
    VRFR_TIP_MAP = {
        ...

        ValidatingResult.VRFR_CHAIN_EMPTY:
            'Specify the transformer chain, please.'
    }
```

### 3.2.3 Remove All Transformers
#### 3.2.3.1 Normal Business Process 1: Remove all transformers when the chain is not empty
转换器链列表不为空，无论转换器链列表是否选中转换器，点击Remove All按钮，所有转换器均被移除出转换器链，转换器链列表为空，无选中项。可用转换器列表中的转换器条目不变，选中第一个转换器。

##### 3.2.3.1.1 Presenter
###### 3.2.3.1.1.1 Test Code
tests.test_presenter.py TestPresenter Class
```python
    def test_remove_all_transes_when_chain_is_not_empty(self):
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:UPPER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:LOWER_TRANS})
        self.presenter.add_trans()

        self.presenter.remove_all_transes()

        expected = {CHAIN_TRANSES:[],
                    AVAIL_SELECTED_INDEX:0,
                    CHAIN_SELECTED_INDEX:NONE_SELECTED_INDEX}
        self.assertEquals(expected, self.viewstub.get_on_remove_all_transes_data())
```

###### 3.2.3.1.1.2 Product Code
1 ViewStub

tests.test_presenter.py ViewStub Class
```python
    def get_on_remove_all_transes_data(self): pass
```

2 Presenter

presenter.py Presenter Class
```python
    def remove_all_transes(self):
        del self.chain_transes[:]
        self.update_chain_selected_index_for_remove_all()
        self.update_avail_selected_index_for_remove_all()

        self.view.on_remove_all_transes({CHAIN_TRANSES:self.chain_transes,
                                         CHAIN_SELECTED_INDEX:self.chain_selected_index,
                                         AVAIL_SELECTED_INDEX:self.avail_selected_index})

    def update_chain_selected_index_for_remove_all(self):
        self.chain_selected_index = NONE_SELECTED_INDEX

    def update_avail_selected_index_for_remove_all(self):
        self.avail_selected_index = 0
```

3 View

view.py View (Interface) Class
```python
    def on_remove_all_transes(self, data): pass
```

4 ViewStub

tests.test_presenter.py ViewStub Class
```python
    # Override
    def on_remove_all_transes(self, data):
        self.on_remove_all_transes_data = data

    def get_on_remove_all_transes_data(self):
        return self.on_remove_all_transes_data
```

##### 3.2.3.1.2 ViewImpl
view.py ViewImpl Class
```python
    def remove_all_transformers(self):
        self.presenter.remove_all_transes()

    # Override
    def on_remove_all_transes(self, data):
        ViewImpl.set_list_data(self.lstchain, data[CHAIN_TRANSES])
        ViewImpl.set_list_selected_index(self.lstchain, data[CHAIN_SELECTED_INDEX])
        ViewImpl.set_list_selected_index(self.lstavail, data[AVAIL_SELECTED_INDEX])
```

#### 3.2.3.2 Abnormal Business Process 1: Remove all transformers when the chain is empty
转换器链列表为空，无选中项，点击Remove All按钮，提示“请指定转换器链”。可用转换器列表中的转换器条目不变，选中之前选中的转换器。

##### 3.2.3.2.1 Presenter
###### 3.2.3.2.1.1 Test Code
tests.test_presenter.py TestPresenter Class
```python
    def test_remove_all_transes_when_chain_is_empty(self):
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:LOWER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_remove_trans_data({CHAIN_SELECTED_TRANS:LOWER_TRANS})
        self.presenter.remove_trans()

        self.presenter.remove_all_transes()

        self.assertEquals(ValidatingResult.VRFR_CHAIN_EMPTY,
                          self.viewstub.get_on_validating_failed_data())
        expected = {CHAIN_TRANSES:[],
                    AVAIL_SELECTED_INDEX:1,
                    CHAIN_SELECTED_INDEX:NONE_SELECTED_INDEX}
        self.assertEquals(expected, self.viewstub.get_on_remove_all_transes_data())
```

###### 3.2.3.2.1.2 Product Code
presenter.py Presenter Class
```python
    def remove_all_transes(self):
        validating_result = self.validate(self.build_param_validating_rules_for_remove_all())
        if validating_result.is_succeeded:
            del self.chain_transes[:]
        self.update_chain_selected_index_for_remove_all()
        self.update_avail_selected_index_for_remove_all(validating_result.failed_reason)

        self.view.on_remove_all_transes({CHAIN_TRANSES:self.chain_transes,
                                         CHAIN_SELECTED_INDEX:self.chain_selected_index,
                                         AVAIL_SELECTED_INDEX:self.avail_selected_index})

    def build_param_validating_rules_for_remove_all(self):
        return [ParamValidatingRule(self.chain_transes,
                                    Presenter.empty_list,
                                    ValidatingResult.VRFR_CHAIN_EMPTY)]

    def update_avail_selected_index_for_remove_all(self, validating_result_failed_reason):
        if validating_result_failed_reason == ValidatingResult.VRFR_CHAIN_EMPTY:
            return

        self.avail_selected_index = 0
```

## 3.3 Apply Transformer Chain
### 3.3.1 Normal Business Process 1: Apply the transformer chain
输入合法的源字符串，构建好非空的转换器链，点击Apply按钮，将转换器链中的转换器从上到下依次应用到源字符串上，得到最终的结果字符串。

#### 3.3.1.1 Presenter
##### 3.3.1.1.1 Test Code
tests.test_presenter.py TestPresenter Class
```python
    def test_apply_trans_chain(self):
        self.viewstub.set_add_trans_data({AVAIL_SELECTED_TRANS:UPPER_TRANS})
        self.presenter.add_trans()
        self.viewstub.set_apply_trans_chain_data({SOURCE_STR:'Hello, world.'})

        self.presenter.apply_trans_chain()

        self.assertEquals({RESULT_STR:'HELLO, WORLD.'}, self.viewstub.get_on_apply_trans_chain_data())
```

##### 3.3.1.1.2 Product Code
1 ViewStub

tests.test_presenter.py ViewStub Class
```python
    def set_apply_trans_chain_data(self, data): pass

    def get_on_apply_trans_chain_data(self): pass
```

2 定义View与Presenter交互用的常量。

interaction.py
```python
SOURCE_STR = 'source_str'
RESULT_STR = 'result_str'
```

3 Presenter

presenter.py Presenter Class
```python
    def __init__(self, view, businesslogic):
        self.view = view
        self.businesslogic = businesslogic
        self.view.set_presenter(self)

        self.avail_selected_index = 0
        self.chain_selected_index = NONE_SELECTED_INDEX
        self.avail_transes = None
        self.chain_transes = []
        self.result_str = None

    def apply_trans_chain(self):
        source_str = self.view.collect_apply_trans_chain_data()[SOURCE_STR]

        self.result_str = self.businesslogic.transform(source_str, self.chain_transes)

        self.view.on_apply_trans_chain({RESULT_STR:self.result_str})
```

4 View

view.py View (Interface) Class
```python
    def collect_apply_trans_chain_data(self): pass

    def on_apply_trans_chain(self, data): pass
```

5 ViewStub

tests.test_presenter.py ViewStub Class
```python
    # Override
    def collect_apply_trans_chain_data(self):
        return self.apply_trans_chain_data

    def set_apply_trans_chain_data(self, data):
        self.apply_trans_chain_data = data

    # Override
    def on_apply_trans_chain(self, data):
        self.on_apply_trans_chain_data = data

    def get_on_apply_trans_chain_data(self):
        return self.on_apply_trans_chain_data
```

6 BusinessLogic

businesslogic.py BusinessLogic (Interface) Class
```python
    def transform(self, source_str, transes): pass
```

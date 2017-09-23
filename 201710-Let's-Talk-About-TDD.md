# About TDD
* Problems We Currently Face
* Definition of TDD
* Conventional Development  vs.  TDD Development
* Three Standard Steps of TDD 
* F.I.R.S.T Principles of TDD
* Refactoring
* JUnit

![dev and test](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/Let's%20Talk%20About%20TDD/Images/dev_and_test.jpg)

# Problems We Currently Face
* 糟糕的代码质量
    - 不理解问题、不了解问题领域
    - 不清楚问题的范围和边界
    - 不动脑筋、缺乏思考：Ctrl + C、Ctrl + V
    - 缺乏设计、过度设计
    - 代码缺乏层次
    - 重复代码
    - Bug层出不穷
    - 效率低下
* 枯燥乏味、没有信心、找不到乐趣

# Definition of TDD
**写代码只为修复失败了的测试**

* Test-Driven Development (TDD) 测试驱动开发 
* 坚持测试先行
* 从使用者的角度考虑设计
* 一种开发和设计技术，小步、增量式地构建系统
* 敏捷开发方法的核心实践

# Conventional Development vs. TDD Development
* Conventional Development

![conventional development](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/Let's%20Talk%20About%20TDD/Images/conventional_development.jpg)

* TDD Development

![TDD development](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/Let's%20Talk%20About%20TDD/Images/tdd_development.jpg)

# Three Standard Steps of TDD
1. 新增**一个**测试用例
2. 添加**恰好足够**的代码使所有(含新增)测试用例**快速**通过
3. **重构**

**小步**

![three standard steps](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/Let's%20Talk%20About%20TDD/Images/three_standard_steps.jpg)

# F.I.R.S.T Principles of TDD ——《Clean Code》Written by Robert C. Martin
* **F**ast  
测试应该能快速运行。测试运行缓慢，你就不会想要频繁地运行它。如果你不频繁地运行测试，就不能尽早发现问题，也无法轻易修正，从而也不能轻而易举地清理代码。最终，代码就会腐坏。
* **I**ndependent  
测试应该相互独立。某个测试不应为下一个测试设定条件。你应该可以单独运行每个测试，及以任何顺序运行测试。当测试相互依赖时，头一个没通过就会导致一连串的测试失败，使问题诊断变得困难，隐藏了下级错误。
* **R**epeatable  
测试应当可以在任何环境中重复通过。当环境条件不具备时，你也会无法运行测试。
* **S**elf-Validating  
测试应该有布尔值输出。无论是通过或失败，你不应该通过查看打印信息来确认测试是否通过，无法自动化。
* **T**imely  
测试应及时编写。单元测试应该恰好在使其通过的产品代码之前编写。如果在编写产品代码之后编写测试，你会发现产品代码难以测试。你可能不会去设计可测试的代码。

# Refactoring
**在不改变代码外在行为的前提下，对代码做出修改，以改进程序的内部结构。**

* 在测试保证下，消除代码坏味道
* 一种有纪律、训练有素、有条不紊的代码整理方法
* 小步改善现有设计、使软件更容易被理解和修改
* 重构时不仅不能引入缺陷，也不能添加新功能
* Clean code matters more

![red green refactor](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/Let's%20Talk%20About%20TDD/Images/red_green_refactor.jpg)

# JUnit
* [https://en.wikipedia.org/wiki/JUnit](https://en.wikipedia.org/wiki/JUnit)  
JUnit is a unit testing framework for the Java programming language. JUnit has been important in the development of test-driven development, and is one of a family of unit testing frameworks which is collectively known as xUnit that originated with Sunit.

* [http://junit.org](http://junit.org)

* JUnit 3

![junit](https://github.com/xiaoxianfaye/Courses/blob/master/TDD/Let's%20Talk%20About%20TDD/Images/junit.jpg)



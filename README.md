实验一 程序组织及验证
一、实验目的
1. 基本掌握本人所选择的集成开发工具的使用方法；
2. 利用给出的指定源代码，在开发工具中组织、初步理解并运行；
3. 理解、掌握创建包的方法；
4. 初步了解类的实例化方法；
5. 在本人实验代码平台撰写 readme 报告，对类进行分析，描写实验过程。
二、实验要求
1. 定义包
2. 组织类
3. 定义类的属性、方法
三、实验内容
（一）源代码阅读与分析
本次实验提供三个 Java 源程序文件，均属于banking包，分别对应银行账户、存款人员和测试类，需先分析其功能及相互间的业务逻辑关系：
1. 源文件一：Account 类（银行账户类）
包声明：文件开头通过package banking;声明该类属于banking包，实现类的模块化管理。
类属性：仅包含一个私有属性private double balance，用于存储银行账户的余额，私有访问修饰符可防止外部直接修改余额，保证数据安全性。
类方法：
构造方法public Account(double bal)：接收一个 double 类型参数bal，并将其赋值给balance，用于初始化账户余额。
余额查询方法public double getBalance()：无参数，返回当前账户的balance值，为外部提供获取账户余额的接口。
存款方法public boolean deposit(double amount)：接收存款金额amount，将其加到balance中，并返回true，表示存款操作完成。
取款方法public boolean withdraw(double amount)：接收取款金额amount，先判断balance是否小于amount，若小于则取款失败，返回false；若不小于则从balance中扣除amount，返回true，表示取款操作完成。
2. 源文件二：Customer 类（存款人员类）
包声明：同样通过package banking;声明属于banking包，与 Account 类处于同一包下，方便类之间的调用。
类属性：包含三个私有属性，分别是private Account account（关联的银行账户对象）、private String firstName（存款人员的名字）、private String lastName（存款人员的姓氏）。
类方法：
构造方法public Customer(String f, String l)：接收名字f和姓氏l两个字符串参数，分别赋值给firstName和lastName，用于初始化存款人员的姓名信息。
姓名获取方法public String getFirstName()和public String getLastName()：分别返回firstName和lastName的值，供外部获取存款人员的姓名。
账户关联方法public void setAccount(Account acct)：接收一个 Account 类型对象acct，将其赋值给account，实现存款人员与特定银行账户的绑定。
账户获取方法public Account getAccount()：返回account对象，供外部通过存款人员获取其关联的银行账户。
3. 源文件三：TestBanking 类（测试类）
包声明与导入：通过package banking;声明属于banking包，同时使用import banking.*;导入banking包下的所有类（虽同包下类可直接访问，此导入语句可增强代码可读性）。
核心功能：该类包含main方法，作为程序的入口，用于测试 Account 类和 Customer 类的功能，模拟银行账户的实际业务操作，具体流程如下：
声明 Customer 类型变量customer和 Account 类型变量account；
输出 “Creating the customer Jane Smith.”，并创建 Customer 对象，传入名字 “Jane” 和姓氏 “Smith”，赋值给customer；
输出 “Creating her account with a 500.00 balance.”，通过customer.setAccount(new Account(500.00))创建初始余额为 500.00 的 Account 对象，并与customer绑定，再通过customer.getAccount()获取该账户对象，赋值给account；
依次执行取款 150.00、存款 22.50、取款 400.00、取款 47.62 操作，每次操作后输出操作结果（true 或 false）；
输出客户姓名（姓氏 + 名字）及账户的最终余额。
（二）在开发环境中组织代码并运行。

步骤三：在理解上述程序的情况下，尝试从头分析并复写该程序。

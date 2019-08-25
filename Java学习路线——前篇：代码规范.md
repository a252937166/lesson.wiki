# 什么是代码规范

代码规范没有统一的定义，简单说来就是开发人员在开发过程中，在保证代码可执行的基础之上，自动遵守的一系列开发准则。比如代码注释的位置，字段、方法的命名规则，缩进和换行的位置，异常日志的打印方式等。

# 为什么需要代码规范

代码规范并不会影响代码执行的结果，对个人来说，甚至没有这些约束，还可以提高开发效率，那么代码规范的意义在哪里呢？
1. 代码并不属于个人，一般来说一个代码对应三个群体：编译者、编写者、维护者。如果作为编写者，只考虑编译者可以正常通过，不考虑维护者的感受，那么这段代码，甚至这个项目，将很难有改进的空间，如要重构，将花费大量的人力财力。
2. 对团队而言，良好的代码规范，并不会降低开发效率，正常情况下，应该是提高开发效率。
举个简单例子，在某项目开发过程中，其中有个需求是要求金额一律保留两位小数点。之前做法，代码如下（简写）
```java
/**
* 接口返回的类
* 需要拿到此类中amout字段的数据，并格式化为两位小数，返回前端
*/
@Data
public class Amount {
	/**
	* 对方的类型为BigDecimal，直接返回前端，不一定保证是两位小数
	* 有可能没有小数，也有可能是十多位小数
	*/
	private BigDecimal amount
}
```
修改之前
```java
/**
* 类
*/
@Data
public class MyAmount {
	/**
	* 要保证一定是两位小数，只能用String类型返回给前端
	*/
	private String amount
}
```
格式转换
```java
//简写调用api
Amount apiAmount = api.getAmount();
myAmount.setAmout(DataUtils.bigDecimalToStr(apiAmount.getAmount()))
//如果有多个需要转换的字段...
myAmount.setAmout1(DataUtils.bigDecimalToStr(apiAmount.getAmount1()))
myAmount.setAmout2(DataUtils.bigDecimalToStr(apiAmount.getAmount2()))
myAmount.setAmout3(DataUtils.bigDecimalToStr(apiAmount.getAmount3()))
...
```
可以看出有多处不便，一是两者字段属性不一样，在BigDecimal转String时，已经精度丢失了。二是如果字段过多，set太多，代码不美观，也容易写错。
改进方法：我自定义了一个注释类：`@BigToStr`（具体实现这里就暂且不谈）
```java
/**
* 类
*/
@Data
public class MyAmount {
    /**
    * 修改之后字段类型和api提供方保持一样
    * 内部计算时并不会出现精度丢失
    * 只有在返回前端展示的时候，才会保留成两位小数
    */
	@BigToStr
	private BigDecimal amount
}
```
格式转换
```java
//简写调用api
Amount apiAmount = api.getAmount();
//由于字段和属性都一样，可以直接使用复制，不管多少字段，都一个方法，代码变得简洁
BeanUtils.copy(myAmout,apiAmount);
...
```
以后所有需要保留两位小数的字段，只需要加上`@BigToStr`，不用手动转换，是不是就方便很多呢。
3. 对个人开发而已，良好的代码规范有助于开发人员理解项目的业务逻辑和架构设计，可以使代码更加有序高效。

# 代码规范准则

代码规范没有固定准则，一般说来每个公司，或者每个团队都有自己的开发准则，但都必须满足一个条件——符合所有人的习惯。
这里列举一些我之前开发过程中的常用规范：
1. 注释规范：方法内的单行注释，不可以注释在句末，而应该在语句上方，便于阅读
```java
pubic void method() {
	int a = 1;//错误位置
	/**
	* 正确位置
	*/
	int b = 2；
}
```
2. 命名规范：包名统一使用小写，点分隔符之间，有且仅有一个自然语义的英语单词。抽象类名使用Abstract或者Base开头，异常类名使用Exception结尾。
3. 缩进和空格规范：不太方便口述，要求地方有点多，这个建议在idea中使用`ctrl+alt+l`对代码进行格式化。
4. 控制语句规范：在使用`if`、`else`、`while`、`do-while`等语句时，必须加上大括号，且嵌套最多不得超过三层，特殊情况应组织讨论后做决定。
5. 代码提交规范：在回顾版本迭代的时候，每次的提交日志是非常重要的参考点，所以代码提交也应该有对应规范，我这里只以git为例。
- 主分支为`master`，测试分支以`develop`开头，开发分支以`feature`开头，后接开发人员姓名，再接功能（比如`feature-ouyang-student`）
- commit时应以type开头，主要type为：

| type|     说明| 
| :-------- | :--------:| 
| feat|   新增功能|  
|feat|新增功能|
|fix|修复bug|
|docs|修改文档|
|refactor|代码重构，未新增任何功能和修复任何bug|
|build|改变构建流程，新增依赖库、工具等（例如maven修改）|
|style|仅仅修改了空格、缩进等，不改变代码逻辑|
|perf|改善性能和体现的修改|
|chore|非src和test的修改|
|test|测试用例的修改|
|ci|自动化流程配置修改|
|revert|回滚到上一个版本|

# 总结

我这次提到的其实只是代码规范中的冰山一角，代码规范对个人而言其实也是一种经验和累积的过程，在开发过程中，不断总结和提高后形成的规范才是最适合个人和团队的。如果想要更详细的了解代码规范的相关内容，可以看阿里出版的《码出高效：Java开发手册》中的《第3章 代码风格》和《第9章 代码规约》。如想要更深层地了解代码，可以阅读《java编程思想》，其中有非常多的实例，教会我们如何高效且优雅地实现代码。
代码的规范，是一条无止境的路，我只能说，其漫漫而修远兮。
代码分支：[feature-lesson7](https://github.com/a252937166/lesson/tree/feature-lesson7)

# aop

## 使用场景

spring的切面，已经是耳熟能详的词汇了，基本概念就无需多说了，直接介绍下使用场景吧。
首先介绍一个最简单的：我们希望所有的controller中的入参和返回，都有详细的日志记录，如果不用切面，那么我们需要在每个方法的开头和结尾，都手动加上`log`日志的代码，关键是，如果以后日志格式需要修改，那么需要找到所有`controller`里面的日志代码逐一修改，非常麻烦。如果有一个切面，切点是所有的`controller`，那么是不是可以少些很多日志代码，整个项目代码看起来也更加简洁。如果以后日志格式有修改的地方，只需要修改切面里面的代码就行了，非常方便。

## 使用方法

### maven依赖

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-aop</artifactId>
        </dependency>
```
这里不需要版本号，版本号由parent控制就好。

### execution

请参考`com.ouyang.lesson.config.LogAop`，它代表一个日志切面，spring-boot中，只需要添加`@Aspect`即可识别。

```java
@Pointcut("execution(* com.ouyang.lesson.controller.*Controller.*(..))")
```

这个代表切点的位置，这里需要讲解一下：
第一个`*`带表修饰符，如`public`，`private`。
`*Controller`代表所有使用`Controller`结尾的文件。
`第二个*代表` `controller`中所有的方法。
`(..)`代表匹配任意入参。

### AOP通知(增强)类型

- before(前置通知)： 在方法开始执行前执行
- after(后置通知)： 在方法执行后执行
- afterReturning(返回后通知)： 在方法返回后执行
- afterThrowing(异常通知)： 在抛出异常时执行
- around(环绕通知)： 在方法执行前和执行后都会执行

### ProceedingJoinPoint

通过`ProceedingJoinPoint`，我们可以获取方法中的参数可以返回结果：
```java
joinPoint.getArgs();
```

```java
Object proceed = joinPoint.proceed();
```

访问``，可以看到控制台已经打印出了日志记录：
```java
execution(LogController.logTest(..))方法入参：tttt;
execution(LogController.logTest(..))方法返回：MyResponse(code=000, msg=成功, data=null)

```

当然，如果有必要我们可以对其进行修改，比如一旦代码执行异常了，如果直接把异常返回到前端很不优雅，我们可以对返回结果进行重新包装，再返回，就要友好很多。

访问`http://localhost:8080/log/error?param=tttt`，前端页面报错，前端开发人员也拿不到`code`和`msg`。修改如下
```java
            e.printStackTrace();
            throw e;
//            return new MyResponse<>(ResponseEnum.FAIL);
```
手动修改返回值：
```java
            //e.printStackTrace();
            //throw e;
            return new MyResponse<>(ResponseEnum.FAIL);
```
这样前端页面就不会报错了。

# 思考

这里讲解了切面的基本用法，毫无疑问，既然切面中可以获取到每个方法的参数和参数的返回值，是不是意味着，可以使用它来做参数验证，并且返回验证结果呢？如果这样可以行，那么具体该如何实现呢？
代码分支：[feature-lesson7](https://github.com/a252937166/lesson/tree/feature-lesson7)

# 参数校验

关于上次提到的参数校验，其实spring早就已经实现了，详细配置请参考`com.ouyang.lesson.config.GlobalExceptionHandler`。

## @RestControllerAdvice

`@RestControllerAdvice`表示监控所有的`controller`，其基本原理当然还是上次提到的切面。该配置会监控所有`@RestController`注解的类中的方法，如果方法入参中有`@Valid`注解，那么就会对入参的类进行验证

## 校验规则

常用的注解如下：
- @AssertFalse 校验false
- @AssertTrue 校验true
- @DecimalMax(value=,inclusive=) 小于等于value，inclusive=true,是小于等于
- @DecimalMin(value=,inclusive=) 与上类似
- @Max(value=) 小于等于value
- @Min(value=) 大于等于value
- @NotNull  检查Null
- @Past  检查日期
- @Pattern(regex=,flag=)  正则
- @Size(min=, max=)  字符串，集合，map限制大小
- @Valid 对po实体类进行校验

# 全局异常

所有的校验，如果校验不通过，`spring`都会以异常的形势，将校验结果抛出，所以我们必须要有一个异常处理机制，来处理校验不通过的情况。

## @ExceptionHandler

使用`@ExceptionHandler`就可以很好地管理相关异常，如`@ExceptionHandler(BindException.class)`，表示捕获`BindException.class`类型的异常，方法中可以提取需要的异常信息，`return`的结果就是返回到前端的结果。
如果有其他无法判断的异常，都可以使用`Exception.class`类型来捕获。
当然，`@ExceptionHandler`只是通常和`@RestControllerAdvice`连用来处理参数异常的情况，但它的使用范围绝不仅限于此，通常情况下，还会用它来处理我们项目中的自定义异常。

# 测试

```java
public class TestRequest {
    @NotEmpty
    private String name;
    @Length(max = 3)
    private String msg;
}
```

我们使用两个字段来测试参数验证是否有效，一个是`name`不为空，另一个是`msg`长度不超过三个字。
访问`http://localhost:8080/valid/get?name=1&msg=12321312`，提示：
```json
{
	"code": "999",
	"msg": "长度需要在0和3之间",
	"data": null
}
```
访问`http://localhost:8080/valid/get?&msg=1`，提示：
```json
{
	"code": "999",
	"msg": "不能为空",
	"data": null
}
```
参数验证成功。

# 总结

参数验证的过程，其实十分复杂，但是在`spring`中使用起来，却让人感觉非常简单，这就是框架的强大之处。那么`spring`是如何把复杂的功能的入口封装的如此便捷呢？毫无疑问依靠的是注解，如何优雅地使用注解功能，之后会根据项目中的实际需求进行讲解和实践。
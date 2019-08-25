代码分支：[feature-lesson1](https://github.com/a252937166/lesson/tree/feature-lesson1)

# spring-boot

概念之类的我就不介绍了，简单说说我的使用感受吧。可以用两个字来概括它——简单。

- 配置简单：`java`开发一般都是网站开发，会使用`spring-mvc`，但是各种`spring.xml`、`web.xml`、`catlina.xml`等等`xml`配置简直是之前开发的噩梦。使用`boot`之后，一切配置都可以集中到`application.properties`这一个配置文件中，无论是配置的编写还是管理都方便很多。
- 部署简单：传统开发方式，需要打成`war`包，丢到对应版本的`tomcat`中，再启动`tomcat`。`boot`只需要运行`main`函数就可以了。既可以直接使用`maven`的`run`命令，也可以打成`jar`包使用`java`的`-jar`命令。
- 开发简单：可以无缝集成到`spring-cloud`架构的项目中去，具体使用感受用了就知道，还有一系列的`spring-boot-starter`的`maven`依赖，使开发变得便捷。
- 监控简单：只需要加入`spring-boot-actuator`你就可以对你的项目情况了如指掌。

之后的项目实例，都会基于`spring-boot`讲解。

# maven项目的搭建

`maven`是`Apache`下的一个纯`Java` 开发的开源项目，是现在构建和管理`Java`项目的不二之选。他的核心是`pom.xml`文件。有两个地方需要特别注意其中`<artifactId>lesson</artifactId>`代表的是项目名，`<dependencies>...</dependencies>`中是本项目依赖的其他项目的`jar`包。

我在项目中使用了`lombok`插件，建议在idea的plugin中安装`lombok`对应插件，不然可能会提示错误，但是不影响代码正常运行。

# 项目结构

## mvc模式

不管是`spring-boot`还是传统`spring-mvc`都会遵循`mvc`模式来开发。
- Model（模型）： 模型代表一个存取数据的对象或 JAVA POJO。它也可以带有逻辑，在数据变化时更新控制器。一般会对应一个数据库的某一张表
- View（视图）：视图代表模型包含的数据的可视化 。现在一般是前后端分离模式，返回一个VO对象到前端。
- Controller（控制器）：  控制器作用于模型和视图上。它控制数据流向模型对象，并在数据变化时更新视图。它使视图与模型分离开。

## 层次划分

- controller层： 主要负责具体业务模块流程的控制，会调用Service层的接口来控制业务逻辑。Controler负责请求转发，接受页面过来的参数，传给Service处理，接到返回值，再传给页面。
- service层：   Service层叫服务层，被称为服务，粗略的理解就是对一个或多个DAO进行的再次封装，封装成一个服务，所以这里也就不会是一个原子操作了，需要事物控制。主要的业务逻辑都应该放到service里面。
serivice一般会定义一个interface，调用人员只需要关系传参和返回即可，开发人员需要实现interface对应的方法，也就是impl结尾的类中的方法。
- dao层：数据访问层，全称为data access object，属于一种比较底层，比较基础的操作，具体到对于某个表的增删改查，也就是说某个DAO一定是和数据库的某一张表一一对应的，其中封装了增删改查基本操作，建议DAO只做原子操作，增删改查。
- model层：一般来说，一个model对应一个数据库的表或者视图
- vo层：对返回的类做进一步的包装，返回给前端，比如数据库中性别查出来为`1`，代表男，那么model中数据应该是`1`，vo中应该返回`男`。

## 代码示例

- controller层：
在类上应有`@RestController`（restful风格）或者`@Controller`代表是一个controller，`@RequestMapping`可以在类上，也可以在方法上，代表请求路径。
- service层：
`@Service`注解应该放到对应的impl类上，此时在controller中，可以使用`@Autowired`将需要的service装配进来，具体原理这里就不做介绍了。
- dao层：使用`@Repository`标签，但是一般dao层会选择对应的DAO框架，比如`mybatis`,可以省略标签，框架自动会将dao层的bean注册到spring容器中。

接下来可以启动项目，观察每个层做了什么。

```java
@RestController
@Slf4j
@RequestMapping("/student")
public class StudentController {

    @Autowired
    private StudentService studentService;

    @RequestMapping("/test")
    public StudentVO test() {
        log.info("进入controller层了");
        return studentService.test();
    }

}
```
上面代码中，有两个`@RequestMapping`，按照从外到内的顺序，所以这`test()`对应的url是`/student/test`，tomacat默认端口是`8080`（可以通过修改配置文件中的`server.port`参数修改端口），访问http://127.0.0.1:8080/student/test，即可访问到controller中的`test()`。

在控制台可以看到如下日志:
```
com.ouyang.lession.controller.StudentController 进入controller层了
com.ouyang.lession.service.impl.StudentServiceImpl 进入service层了
com.ouyang.lession.dao.StudentDAO 进入dao层了
com.ouyang.lession.dao.StudentDAO dao层执行完毕
com.ouyang.lession.service.impl.StudentServiceImpl service层执行完毕
com.ouyang.lession.controller.StudentController controller层执行完毕
```
页面返回：
```
{
id: 1,
name: "测试",
age: 12,
gender: "男",
}
```

如此，一个简单的`mvc`的项目算是有了一个完整的流程。此时DAO还没有正式访问数据库，下次会讲解如何访问数据，及查询。

# 总结

目前最受欢迎的的java版本是`jdk-8`，为了开发和拓展的便捷，新项目一般会选择spring-boot，采用`mvc`的模式开发。关于DAO层，开源社区最受欢迎的无疑是`mybatis`，但是企业级项目中，开发者还是热衷于`hibernate`及基于`hibernate`改造的自己的DAO框架。


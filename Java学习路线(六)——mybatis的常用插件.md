# mybatis-plus

mybatis-plus是国内人气非常高的开源项目，功能相当丰富，除了实现了通用的CRUD接口外，还提供了各种条件构造器，比如eq、between、like、in等等，还有分页插件。
不过呢，随着这个项目越做越大，给我的感觉是太过臃肿了，我能用到的可能连十分之一的功能都不到，所以在熟悉`mybatis`之后，反而放弃使用了，一是因为自己写sql放心一点，包括需要使用强制索引的时候。二是我也不是很清楚，这个框架中，包装sql的过程和效率，以免对项目有不确定的性能损耗。
不过，在项目结构不太复杂，对性能要求不高的时候，使用这个`mybatis-plus`确实可以节省相当多的写sql的时间。

## CRUD

在`pom.xml`中引入
```xml
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-boot-starter</artifactId>
            <version>3.2.0</version>
        </dependency>
```

这里要注意，`mybatis-plus-boot-starter`里面自带了`mybatis`相关的包，所以需要把之前的`mybatis`和分页插件注释掉，不然会有jar包冲突。

我们使用`com.ouyang.lesson.dao.UserDAO`做测试，此时`com.ouyang.lesson.dao.UserDAO`没有对应的xml文件，继承了`BaseMapper`，`BaseMapper`中有常用的CRUD方法。

## 条件构造器

普通的`selectById`，`insert`就不用多讲了，一看就能明白如何使用。稍微多一点查询条件的，需要使用到条件构造器。
在使用`selectOne`、`selectList`的时候，需要传入一个Wrapper：
```java
QueryWrapper<User> userQueryWrapper = new QueryWrapper<>();
userQueryWrapper.in("id",1,2,3,4);
userQueryWrapper.like("name","A");
```
wrapper，有常用的方法，使用这些方法，构造好我们需要的条件，将wapper作为参数传入`selectList`等方法即可查询出我们想要的数据。

具体代码请参照`com.ouyang.lesson.dao.UserDAOTest`。

##其他功能

其他的比如乐观锁插件、分页插件、分布式事务、sql分析打印、动态数据源，这些我都没用在这个框架中用过，作为一个插件框架，我是希望它越小越好，功能太多反而不敢用了。
如有兴趣，可以参考[Mybatis-Plus官网](https://mp.baomidou.com/)。

# mybatis-page-helper

这是我使用过最好用的插件，支持数据库丰富，使用简单无侵入，开发者是《MyBatis 从入门到精通》的作者，我也是在浏览他博客的时候发现的这个实用插件。


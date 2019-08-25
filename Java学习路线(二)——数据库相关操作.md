代码分支：[feature-lesson2](https://github.com/a252937166/lesson/tree/feature-lesson2)

# 初始化数据库

项目中使用的是`mysql`数据库，如果本地还没有`mysql`的话，我个人建议可以使用docker方式安装：
```dockerfile
docker pull mysql
docker run --name mysql -v G:/docker/mysql:/var/lib/mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=123456 -d mysql
```
两句话搞定，而且不用担心破坏本机系统环境，十分方便。

建表相关`sql`，已放至`resources\sql`中，直接执行即可。

# 相关maven依赖

`dependences`中需要加入如下依赖

```xml
        <!-- mybatis start-->

        <!-- druid连接池-->
        <dependency>
            <groupId>com.alibaba</groupId>
            <artifactId>druid-spring-boot-starter</artifactId>
            <version>1.1.10</version>
        </dependency>

        <!-- mybatis -->
        <dependency>
            <groupId>org.mybatis.spring.boot</groupId>
            <artifactId>mybatis-spring-boot-starter</artifactId>
            <version>1.3.2</version>
        </dependency>

        <!-- mybatis分页插件 -->
        <dependency>
            <groupId>com.github.pagehelper</groupId>
            <artifactId>pagehelper-spring-boot-starter</artifactId>
            <version>1.2.10</version>
        </dependency>

        <!-- mysql -->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
        </dependency>

        <!-- mybatis end -->
```
除了`mybatis`的相关依赖以外，jdbc和连接池是必不可少的，所有的dao的相关插件，最后肯定都是对jdbc的相关封装，那也是java对数据库操作的唯一入口。

# 数据库连接池

池化操作是java中必不可少的手段，常听说的比如数据库连接池，线程池。使用数据库连接池来管理数据库的session会话，可以可以利用访问资源，优化数据库的访问性能。数据库连接池多种多样，比如`c3p0`、`dbcp`、`druid`等，那么到底该选哪一个呢？
在`spring-boot2.0`之前，我是毫不犹豫选择`druid`，`druid`本身出自阿里团队，除了更加出色的性能之外，他还提供可视化页面可以监控数据库访问情况，可以说做的非常出色。但到了`spring-boot2.0`，`Hikari`横空出世，号称最快的连接池，就代码量而言，确实十分精简，不到`c3p0`的五分之一，我的上一个项目确实使用的`Hikari`，在高并发下确实表现不错，但对比`druid`也没用发现特别出彩的地方，所以如果不是对性能有十分苛刻的要求，我认为选择`druid`或者`Hikari`完全可以随自己爱好，我对`druid`配置要熟一点，所以这里选择`druid`。

# 相关配置

`spring-boot`最让我感到舒服的，就是只需要一个配置文件，就可以搞定所有配置，不用再需要去配各种xml。
```
server.port=8080


spring.datasource.druid.url=jdbc:mysql://localhost:3306/lesson?characterEncoding=UTF-8
spring.datasource.druid.username=root
spring.datasource.druid.password=123456
spring.datasource.druid.driver-class-name=com.mysql.cj.jdbc.Driver


spring.datasource.druid.initial-size=5
spring.datasource.druid.max-active=100
spring.datasource.druid.min-idle=5
spring.datasource.druid.max-wait=60000
spring.datasource.druid.pool-prepared-statements=true
spring.datasource.druid.max-pool-prepared-statement-per-connection-size=20
spring.datasource.druid.validation-query=SELECT 1 FROM DUAL
spring.datasource.druid.validation-query-timeout=60000
spring.datasource.druid.test-on-borrow=false
spring.datasource.druid.test-on-return=false
spring.datasource.druid.test-while-idle=true
spring.datasource.druid.time-between-eviction-runs-millis=60000
spring.datasource.druid.min-evictable-idle-time-millis=100000

###监控页 begin###
# WebStatFilter
spring.datasource.druid.web-stat-filter.enabled=true
spring.datasource.druid.web-stat-filter.url-pattern=/*
spring.datasource.druid.web-stat-filter.exclusions=*.js,*.gif,*.jpg,*.png,*.css,*.ico,/druid/*
# StatViewServlet
spring.datasource.druid.stat-view-servlet.enabled= true
spring.datasource.druid.stat-view-servlet.url-pattern= /druid/*
spring.datasource.druid.stat-view-servlet.reset-enable= false
spring.datasource.druid.stat-view-servlet.login-username= admin
spring.datasource.druid.stat-view-servlet.login-password= admin
spring.datasource.druid.stat-view-servlet.allow= 127.0.0.1
###监控页 end###

# StatFilter
spring.datasource.druid.filter.stat.db-type=mysql
spring.datasource.druid.filter.stat.log-slow-sql=true
spring.datasource.druid.filter.stat.slow-sql-millis=5000

# WallFilter
spring.datasource.druid.filter.wall.enabled=true
spring.datasource.druid.filter.wall.db-type=mysql
spring.datasource.druid.filter.wall.config.delete-allow=false
spring.datasource.druid.filter.wall.config.drop-table-allow=false

#mybatis xml路径
mybatis.mapper-locations=classpath:mapper/*.xml
#日志
logging.level.com.ouyang.lession.dao=debug
```

# 代码详解

## mapper方式
简单说来，controller和service层都没有变化，dao层变为interface，具体实现对应一个mapper，mapper中主要是sql语句。
比如想要根据`id`查找一个学生信息，根据id查找很常用，可以抽象一个主类，里面有`Model selectByPrimaryKey(PK id);`方法，`studentDAO`继承主类，也拥有了此方法，具体实现，可以查看`StudentDAO.xml`:
```xml
  <sql id="Base_Column_List">
    id, `name`, age, gender
  </sql>
  <select id="selectByPrimaryKey" parameterType="java.lang.Integer" resultMap="BaseResultMap">
    select 
    <include refid="Base_Column_List" />
    from student
    where id = #{id,jdbcType=INTEGER}
  </select>
```
其中`id="selectByPrimaryKey"`对应`studentDAO`中的方法，`refid="Base_Column_List"`对应`id, `name`, age, gender`。
也就是执行`select id, name, age, gender from student where id = #{id,jdbcType=INTEGER}`，id是作为参数，传递到`StudentDAO.xml`中。

## 注解方式

如果觉得写`xml`有些麻烦，可以直接在方法上加注解，比如想要查找全部学生：
```java
@Select("select id, `name`, age, gender from student")
List<Student> findAll();
```
一些简单的查询就可以直接使用注解，但如果遇到复杂的查询，还是建议使用`xml`的方式。

## 完整功能

补充service和controller的代码，实现根据id查找学生、查找全部学生两个功能，启动项目，访问http://localhost:8080/student/findList和http://localhost:8080/student/get?id=1。可以获得学生信息，控制台打印执行的sql：
```sql
com.ouyang.lesson.dao.StudentDAO.findAll ==> Parameters: 
com.ouyang.lesson.dao.StudentDAO.findAll <==      Total: 2
com.ouyang.lesson.dao.StudentDAO.selectByPrimaryKey ==>  Preparing: select id, `name`, age, gender from student where id = ? 
com.ouyang.lesson.dao.StudentDAO.selectByPrimaryKey ==> Parameters: 1(Integer)
com.ouyang.lesson.dao.StudentDAO.selectByPrimaryKey <==      Total: 1

```
sql的日志十分重要，是排查bug的最重要的地方，所以日志一定要打印。

# 思考

本文介绍的是如何查找信息，那么编辑学生信息，该如何处理，如果执行过程中，遇到执行失败该如何处理？

下次将介绍数据库的一些必要知识。
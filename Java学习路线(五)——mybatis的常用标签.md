代码分支：[feature-lesson5](https://github.com/a252937166/lesson/tree/feature-lesson5)

sql文件：mybatis_ref.sql

# namespace和id

每一个`mapper`文件中，`namespace`和`id`是必不可少的元素，在项目启动过程中，mybatis会根据`namespace`+`id`的规则为每段sql语句配置唯一id，所以同一`namespace`下的每个`id`必须是唯一的，也就是说，即使`id`一样，入参不一样，也是不行的，在`mapper`中，没有方法重载的概念。

# resultMap

`resultMap`一般对应某个`java`类的实体，在`resultMap`可以很好地指定数据字段的类型，`jdbcType="xxx"`指定数据库字段类型，`javaType="xx"`，如果不指定，`mybatis`也会自动判断。
最重要的是`column="abc_d" `和`property="abcD"`一定要对应上，这样在查出`abc_d`的值得时候，会自动赋值到`abcD`字段上。
当然，如果字段的类型都是常见类型，也可以不用`resultMap`这个标签，使用`select abc_d as abcD` 然后指定`resultType='xxx'`也是一样的效果。

通常情况下的映射方式：

| mysql|     java|
| :-------- | --------:|
| int|   Integer|
| varchar|   String|
| tinyint|   Boolean|
| datetime|   Date|
| timestamp|   Date|
| bigint|   Long|

tinyint的时候需要注意，只要是非0，都会映射为true。

## 测试

`mapper/MybatisRefDAO.xml`中，`selectById`和`selectByPrimaryKey`分别用`resultMap="BaseResultMap"`和`resultType="com.ouyang.lesson.model.MybatisRef"`两种方式返回，看看得到的数据是否一样。

测试类`com.ouyang.lesson.dao.MybatisRefDAOTest`分别执行`selectById`和`selectByPrimaryKey` ，查看控制台打印数据：
都为：
```
MybatisRef(id=1, stringCol=string列, booleanCol=true, dateCol=Sun Sep 08 05:28:37 CST 2019, timeCol=Sun Sep 08 05:28:39 CST 2019, intCol=10, longCol=100000000)
```
说明两种方式并没有实质区别。

# if

`if`标签用来判断传参的值，一般说来，在更新数据的时候，我们更习惯传递一个实体，保证`id`正确，其他字段实体中有值就更新，没有的就不用更新，那么此时`if`就派上大用场了。
具体代码可以查看`mapper/MybatisRefDAO.xml`中的`updateByPrimaryKeySelective`。

## 测试
测试类`com.ouyang.lesson.dao.MybatisRefDAOTest`执行`updateByPrimaryKeySelective`，然后查看数据库，发现对应字段已经改变。

# foreach

具体代码可以查看`mapper/MybatisRefDAO.xml`中的`selectList`。`collection`对应传参`@Param`，`open="(" separator="," close=")"`，表示自动加上`()`，中间的值用`，`隔开。`index`表示每个List类型的参数中，每个参数的序号，开始值为0。
一般配合`test`标签一起使用。

如果Dao中的返回类型是`List`，mybatis会自动把查到的结果封装为`List`，`resultMap`对应的是List中每一个元素的类型，千万不要把`resultMap`对应成`List`了。

## 测试

测试类`com.ouyang.lesson.dao.MybatisRefDAOTest`执行`selectList`，查看打印sql：
```sql
select id, string_col, boolean_col, date_col, time_col, int_col, long_col from mybatis_ref where 1 = 1 and id in ( ? , ? , ? , ? , ? ) 
```


# 总结

`mybatis`的标签还有很多，常用的就上面几个，当然很多逻辑也可以在java代码中完成，但是灵活使用`mybatis`标签，可以减少工作量，提高开发效率。了解使用方法之后，多写多练，才可以达到灵活使用。
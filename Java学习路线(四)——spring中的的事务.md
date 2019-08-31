代码分支：[feature-lesson3](https://github.com/a252937166/lesson/tree/feature-lesson3)

# Spring的事务隔离级别

- DEFAULT：使用数据库本身使用的隔离级别 （`ORACLE`是`READ_COMMITED`，`MySQL`是`REPEATABLE_READ`，一般在数据库设计阶段，会把`MySQL`的隔离级别设置为`READ_COMMITED`）

- READ_UNCOMITTED：读未提交（脏读）最低的隔离级别，一切皆有可能。

- READ_COMMITED：读已提交，ORACLE默认隔离级别，有幻读以及不可重复读风险。

- REPEATABLE_READ：可重复读，解决不可重复读的隔离级别，但还是有幻读风险。

- ERIALIZABLE：串行化，最高隔离级别，杜绝一切隐患，缺点是效率低。（实际项目中不建议使用，如有需要串行执行的需求，一般采用`Lock`锁或者分布式锁的方式解决）
- 
# Spring的传播属性

- Propagation.REQUIRED（required）：支持当前事务，如果当前有事务， 那么加入事务， 如果当前没有事务则新建一个(默认情况)
- Propagation.NOT_SUPPORTED（not_supported) ： 以非事务方式执行操作，如果当前存在事务就把当前事务挂起，执行完后恢复事务（忽略当前事务）；
- Propagation.SUPPORTS (supports) ：如果当前有事务则加入，如果没有则不用事务。
- Propagation.MANDATORY (mandatory) ：支持当前事务，如果当前没有事务，则抛出异常。（当前必须有事务）
- PROPAGATION_NEVER (never) ：以非事务方式执行，如果当前存在事务，则抛出异常。（当前必须不能有事务）
- Propagation.REQUIRES_NEW (requires_new) ：支持当前事务，如果当前有事务，则挂起当前事务，然后新创建一个事务，如果当前没有事务，则自己创建一个事务。
- Propagation.NESTED (nested 嵌套事务) ：如果当前存在事务，则嵌套在当前事务中。如果当前没有事务，则新建一个事务自己执行（和required一样）。嵌套的事务使用保存点作为回滚点，当内部事务回滚时不会影响外部事物的提交；但是外部回滚会把内部事务一起回滚回去。（这个和新建一个事务的区别）

传播属性作为了解就好，实际项目中，一般使用`Propagation.REQUIRED`，其他属性，我也就在面试的时候才被问到过。当然，了解还是必要的，说不定哪一天也会遇到类似的需求。

# 代码演练

基本概念了解到这里就差不多了，最终还是回归到实际代码中，通过实际效果来感受事务的重要性吧。
>spring中，事务默认是自动提交，在一个service方法执行成功之后，会自动提交，如果想要改为手动提交，可以通过修改`org.springframework.boot.autoconfigure.jdbc.DataSourceTransactionManagerAutoConfiguration`的相关配置实现，目前我暂时还没遇到需要手动修改的场景。

## 准备

执行`wallet.sql`，注意其中`ENGINE = InnoDB`，因为目前spring中事务只支持`InnoDB`引擎。
在启动类上加上`@EnableTransactionManagement`。如此，便表示该项目开启事务控制了。

## 场景设计

账户A对账户B转账，正常顺序是，账户A扣款，账户B进账。现在假设在账户A扣款之后，程序出了异常（手动模拟一个），分别观察有事务和没事务的区别。

## 没有事务的情况

找到`WallectServiceImpl.java`，将`@Transactional(rollbackFor = Exception.class)`注释掉。

在`int a  = 1/0;`处加上断点，访问`http://localhost:8080/wallet/transfer?from=1&to=2&money=20`，
进入断点时，查看数据库，发现客户A的余额为80，说明已经扣款成功。放开断点，前端返回数据为：
```json
{
	success: false,
	balanceA: 80,
	balanceB: 100,
}
```
显然这结果不是我们所期望的。

## 开启事务的情况

将`@Transactional(rollbackFor = Exception.class)`加上。数据库中，将A的余额修改回100。
同样在在`int a  = 1/0;`处加上断点，再次访问`http://localhost:8080/wallet/transfer?from=1&to=2&money=20`，
进入断点时，查看数据库，发现客户A的余额为100，说明此时事务成功开启，并且未提交状态下，数据对其他事务是不可见的。
`mysql`中执行：
```sql
select * from information_schema.innodb_trx;
```
可以查看到当前事务的相关信息。

放开断点，前端页面返回：
```json
{
	success: false,
	balanceA: 100,
	balanceB: 100,
}
```
可以看出，通过设置事务，在程序执行出错的情况下，也保证的数据的准确性。

# 总结

在项目开发中，事务的使用非常普遍，使用也非常简单，大多数人就知道加一个`@Transactional`就成了，但并不了解其中的原理，在真正业务复杂，对数据准确性、业务性能要求较高的时候，就无从下手。
因为乱加事务，导致数据库长事务过多，造成数据库行锁过多和连接池满载往往也是造成项目性能过低的主要原因。
合理运用事务，就必须要知道事务到底能做什么，运行过程中做了什么，这样写出的代码才能做到心中有数，也是保证代码高效的一个重要点。
代码分支：[feature-lesson11](https://github.com/a252937166/lesson/tree/feature-lesson11)

# 缓存使用场景

如今的项目数据愈来愈大，一张表几十万的数据已经是很常见的事。试想，如果每一次数据查询都要访问数据库的话，数据库的压力将非常大，导致sql执行缓慢，整个项目的性能将急剧下降。
所以在大型项目中，我们往往会把单表数据过多，查询条件复杂，使用数据库执行将会很慢的查询使用es代替，这样将会大大提高查询性能。那么，如果是普通查询呢，比如我们常用的用户信息查询，常用的上一页、下一页这些操作，难道每点一次都要进行一次新的查询吗，这样的设计未免效率太低了些，在实时性要求不是特别严格的场景，我们可以将这些数据通通放入缓存中，这样既可以提高查询效率，也可以减轻数据库压力。

# redis

前面提到的数据库，指的是关系型数据库，如：mysql，oracle，SqlServer等。最常用的缓存数据库，当然还是redis。推荐使用docker安装：

```dockerfile
docker run --name redis -p 6379:6379  -d redis
```

这样，本地`6379`端口就是redis的默认端口，暂时没有设置密码。

# spring中使用redis

## maven依赖

`pom.xml`中添加：

```xml
        <!-- redis -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-redis</artifactId>
        </dependency>
```

## 解决冲突

如果之前配置了`elasticsearch`，会在初始化过程中存在依赖，两个组件都会重复调用`io.netty.util.NettyRuntime$AvailableProcessorsHolder.setAvailableProcessors`方法导致项目报错。需要在启动类中加上`System.setProperty("es.set.netty.runtime.available.processors","false");`

## 配置

```java
@Configuration
@EnableCaching
public class RedisConfig extends CachingConfigurerSupport {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {

        RedisTemplate<String, Object> template = new RedisTemplate<>();

        RedisSerializer<String> stringRedisSerializer = new StringRedisSerializer();
        //使用fastJson序列化
        GenericFastJsonRedisSerializer jsonRedisSerializer = new GenericFastJsonRedisSerializer();
        template.setConnectionFactory(factory);
        //key序列化方式
        template.setKeySerializer(stringRedisSerializer);
        template.setHashKeySerializer(stringRedisSerializer);
        //value序列化
        template.setValueSerializer(jsonRedisSerializer);
        //value hashmap序列化
        template.setHashValueSerializer(jsonRedisSerializer);
        return template;
    }

    /**
     * 默认保存30秒
     * @param factory RedisConnectionFactory
     * @return CacheManager
     */
    @Bean
    @Primary
    public CacheManager cacheManager(RedisConnectionFactory factory) {
        RedisSerializer<String> stringRedisSerializer = new StringRedisSerializer();
        //使用fastjson序列化
        GenericFastJsonRedisSerializer jsonRedisSerializer = new GenericFastJsonRedisSerializer();
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofDays(1))
                .serializeKeysWith(RedisSerializationContext.SerializationPair.fromSerializer(stringRedisSerializer))
                .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(jsonRedisSerializer))
                .disableCachingNullValues();
        return RedisCacheManager.builder(factory)
                .cacheDefaults(config)
                .build();
    }

    /**
     * 保存5秒
     * @param factory RedisConnectionFactory
     * @return CacheManager
     */
    @Bean("seconds")
    public CacheManager cacheManagerForMonth(RedisConnectionFactory factory) {
        RedisSerializer<String> stringRedisSerializer = new StringRedisSerializer();
        //使用fastjson序列化
        GenericFastJsonRedisSerializer jsonRedisSerializer = new GenericFastJsonRedisSerializer();
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofSeconds(5))
                .serializeKeysWith(RedisSerializationContext.SerializationPair.fromSerializer(stringRedisSerializer))
                .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(jsonRedisSerializer))
                .disableCachingNullValues();
        return RedisCacheManager.builder(factory)
                .cacheDefaults(config)
                .build();
    }

}
```

配置类中，至少需要一个`CacheManager`，用来管理缓存对象，可以在其中配置好，过期时间、序列化的方式等，这里采用的是`fastJson`，当然还可以使用`jackson`等其他方式。
如果有多重需求，比如有些地方想缓存一天，有些地方需要缓存一个月，那么可以配置多个`manager`，如果有多个`manager`，则需要在其中一个加上`@Primary`注解，表示默认使用。

## 缓存注解

### @Cacheable

`@Cacheable`可以标记在一个方法上，也可以标记在一个类上。当标记在一个方法上时表示该方法是支持缓存的，当标记在一个类上时则表示该类所有的方法都是支持缓存的。对于一个支持缓存的方法，Spring会在其被调用后将其返回值缓存起来，以保证下次利用同样的参数来执行该方法时可以直接从缓存中获取结果，而不需要再次执行该方法。Spring在缓存方法的返回值时是以键值对进行缓存的，值就是方法的返回结果，至于键的话，Spring又支持两种策略，默认策略和自定义策略，这个稍后会进行说明。需要注意的是当一个支持缓存的方法在对象内部被调用时是不会触发缓存功能的。`@Cacheable`可以指定三个属性，value、key和condition。
       

| 参数|     解释|   example|
| :-------- | --------|------|	
|value	|缓存的名称，在 spring 配置文件中定义，必须指定至少一个	|@Cacheable(value=”mycache”)|
|key|缓存的 key，可以为空，如果指定要按照 SpEL 表达式编写，如果不指定，则缺省按照方法的所有参数进行组合|	@Cacheable(value=”testcache”,key=”#userName”)|
|condition|缓存的条件，可以为空，使用 SpEL 编写，返回 true 或者 false，只有为 true 才进行缓存|	@Cacheable(value=”testcache”,condition=”#userName.length()>2”)

### @CachePut

在支持Spring Cache的环境下，对于使用`@Cacheable`标注的方法，Spring在每次执行前都会检查Cache中是否存在相同key的缓存元素，如果存在就不再执行该方法，而是直接从缓存中获取结果进行返回，否则才会执行并将返回结果存入指定的缓存中。`@CachePut`也可以声明一个方法支持缓存功能。与`@Cacheable`不同的是使用`@CachePut`标注的方法在执行前不会去检查缓存中是否存在之前执行过的结果，而是每次都会执行该方法，并将执行结果以键值对的形式存入指定的缓存中。

### @CacheEvict

`@CacheEvict`是用来标注在需要清除缓存元素的方法或类上的。当标记在一个类上时表示其中所有的方法的执行都会触发缓存的清除操作。`@CacheEvict`可以指定的属性有value、key、condition、allEntries和beforeInvocation。其中value、key和condition的语义与`@Cacheable`对应的属性类似。即value表示清除操作是发生在哪些Cache上的（对应Cache的名称）；key表示需要清除的是哪个key，如未指定则会使用默认策略生成的key；condition表示清除操作发生的条件。下面我们来介绍一下新出现的两个属性allEntries和beforeInvocation。

## 代码示例

```java
    @Override
    @Cacheable(value = "students",key = "#pageNo+'_'+#pageSize")
    public PageInfo<Student> getPage(Integer pageNo, Integer pageSize) {
        log.info("使用数据库查询");
        PageHelper.startPage(pageNo,pageSize);
        List<Student> students = studentDAO.findAll();
        Page<Student>  page = new Page<>();
        //获取分页信息
        PageInfo<Student> pageInfo = new PageInfo<>(students);
        return pageInfo;
    }

    @Override
    @CacheEvict(value = "students")
    public Integer insert(Student student) {
        return studentDAO.insert(student);
    }
```

我们这里有一个查询和一个新增方法，都使用`students`作为缓存名称，分页查询的时候，将会把分页信息缓存到redis中，新增student的时候，我们认为，分页数据会发生变化，所以将把`students`相关缓冲清空。`allEntries = true`，表示将所有`students`相关的缓存都清空。

## 测试

controller层相关代码请参照源码。

访问：`127.0.0.1:8080/student/getPage?pageNo=1&pageSize=10`。
控制台打印:
```java
2019-11-03 19:32:04.795 INFO 18220 [http-nio-8080-exec-2] com.ouyang.lesson.service.impl.StudentServiceImpl 使用数据库查询
```
再次访问，控制台没有打印`使用数据库查询`，返回数据不变，说明此次访问是从`redis`缓存里面获取的数据。
使用`post`方法访问`127.0.0.1:8080/student/insert`后，再次访问`127.0.0.1:8080/student/getPage?pageNo=1&pageSize=10`,控制台再次打印`使用数据库查询`，说明缓存已经清空。

# 总结

设计缓存是提升项目性能的重要手段，但是设计过程中一定要注意加入缓存和清楚缓存的时机，如果设计不当，容易造成数据查询延迟，甚至永远查询不到合理数据的后果。
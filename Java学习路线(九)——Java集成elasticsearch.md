代码分支：[feature-lesson8](https://github.com/a252937166/lesson/tree/feature-lesson8)

# 关于elasticsearch

电商和大数据的迅速崛起，使得我们对海量数据和高并发的处理需求与日俱增，使用各种中间件无疑是非常有效的选择，`elasticsearch`在搜索这一块的表现可以说是相当出色的。

## 分布式

`elasticsearch`看名字就知道是为分布式而生的，一般来说构建分布式系统至少需要三台机器，一个作为`master`节点，两个作为`data`节点。其中`master`只负责创建索引、删除索引、分配分片、追踪集群中的节点状态等工作。`data`节点负责数据的存储和相关具体操作，比如索引数据的创建、修改、删除、搜索、聚合。所以，数据节点对机器配置要求比较高，首先需要有足够的磁盘空间来存储数据，其次数据操作对系统CPU、Memory和I/O的性能消耗都很大。
特殊情况下，`elasticsearch`也可以两个节点构成集群，因为`master`节点也可以同时兼任`data`节点，本人亲测有效。

## 分片和副本

分布式的好处除了分担请求压力外，最重要的就是保证数据的可用，`es`在创建索引的时候可以设置分片数和副本数。每个分片本身都是一个功能齐全且独立的“索引”，可以托管在集群中的任何节点上。举个栗子，`es`新增了5条数据，这5条数据或许就会分配到5个不同的分片上。那么副本有什么用呢，顾名思义就是分片的备份，如果副本数是1，那么每个分片都有一个备份，备份和主分片不会在同一台节点上，不然就没有意义了。再举个栗子，有两个数据节点为A和B，都是5个分片，副本数是1，那么A节点上有自己的5个主分片和B节点上的5个主分片的副本，B节点同理，那么在其中任一节点挂掉之后，另外一个节点的副本将会启动，查到的数据仍然是完整的。

## 毫秒级响应

`es`如果只是高可用，那么也不会有现在的竞争力，`es`对外宣称的是亿级数据也可以毫秒级响应，这才是最大的噱头。当然，其性能也在`baidu`上得到了最好的验证，虽然百度搜索引擎是`es`改良后的，不过也足以看出原生`es`的强大了。
可是如此高性能也是有代价的，最主要的就是内存，在`es-2.x`版本，默认内存是`256m`，到了`es-5.x`，默认内存已经是`2g`了。当然，也可以通过修改配合文件的方式修改内存配置，之前在自己服务器上，将内存修改到了`128m`，请求响应也可以达到毫秒级，如果是`centos`运行不久就会自己挂掉，如果是`ubuntu`会导致内存占用过大，达到`99%`后系统会卡死。
所以如果要使用`es`，一定要确保服务器的内存一定要够。

# 启动es

## 本地启动

可以到[elasticesearch官网](https://www.elastic.co/cn/downloads/elasticsearch)下载对应版本，解压直接运行即可。

## 镜像启动

由于打开很慢，我选择的是docker镜像启动，这里选择`5.6-alpine`
拉取镜像：
```bash
docker pull elasticsearch:5.6-alpine
```
单机启动：
```bash
docker run -d --name elasticsearch -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" elasticsearch:5.6-alpine
```
访问`http://127.0.0.1:9200/`，出现
```
{
 name: "ZiCAwjG",
 cluster_name: "elasticsearch",
 cluster_uuid: "xnnZZPSLSViobeTCwJ4Fvg",
 version: {
  number: "5.6.16",
  build_hash: "3a740d1",
  build_date: "2019-03-13T15:33:36.565Z",
  build_snapshot: false,
  lucene_version: "6.6.1",
 },
 tagline: "You Know, for Search",
}
```
说明启动成功。

## elasticsearch-head

一般来说我们希望`es`有个可视化页面，就好像数据库UI工具一样，通常是使用`elasticsearch-head`或者`kibana`，`kiabana`就是著名的`ELK`中的老`K`，`kibana`相对`head`来说功能可拓展，通常还和其他插件一起使用，比如`logstash`，换句话说就是更加重量级，现在我们只介绍`es`，所以`head`是最好的选择。

安装方式：

1.chrome插件安装：使用chrome，访问[谷歌网上应用店](https://chrome.google.com/webstore/category/extensions?hl=zh-CN)，搜索`elasticsearch-head`即可安装。
2.github下载源码：如果不能访问外网，可以下载github上的源码，本地编译启动：
- git clone git://github.com/mobz/elasticsearch-head.git
- cd elasticsearch-head
- npm install
- npm run start
- open http://localhost:9100/
- 
3.镜像方式：
```
docker run -p 9100:9100 mobz/elasticsearch-head:5
```
> 这种方式需要跨域

能看到下图界面说明成功：

<center>![](https://qiniu.ouyanglol.com/es/es1.png)</center>

<center>图(1)</center>

# 基本操作

## 创建索引

索引的概念，就类似一个数据库。一切都是从创建索引开始的：
<center>![enter image description here](https://qiniu.ouyanglol.com/es/es2.png)</center>
<center>图(2)</center>

```json
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0
  }
}
```
number_of_shards:定义一个索引的主分片个数，默认值是 `5`。这个配置在索引创建后不能修改。
number_of_replicas:每个主分片的复制分片个数，默认是 `1`。这个配置可以随时在活跃的索引上修改。
我们这里是单机，所以不用副分片。

## 创建数据

使用`PUT`请求：`http://localhost:9200/test_index/article/1`，
body：
```json
{
  "title": "文章1",
  "desc": "这是文章的内容"
}
```

| 字段      |     含义|
| :-------- |:--------|
| test_index|   索引 |
| article|   类型，可以对比数据表|
| 1|   每条数据的id|
| title|   字段 |
| desc|   字段|

如果不指定id，需要把`PUT`改为`POST`，这样`es`会自动生成id。

## 搜索

es搜索很多，包含的方法也非常复杂，一时半会很难说清楚，这里就像介绍最简单的match查询。
首先仿照上面方法，新增一些数据，然后使用`POST`访问`http://localhost:9200/test_index/article/_search`
body：
```json
{
  "query":{
    "match":{
      "title":"文章1"
    }
  }
}
```
得到如下结果：
```json
{
    "took": 82,
    "timed_out": false,
    "_shards": {
        "total": 1,
        "successful": 1,
        "skipped": 0,
        "failed": 0
    },
    "hits": {
        "total": 6,
        "max_score": 1.4860218,
        "hits": [
            {
                "_index": "test_index",
                "_type": "article",
                "_id": "1",
                "_score": 1.4860218,
                "_source": {
                    "title": "文章1",
                    "desc": "这是文章的内容"
                }
            },
            {
                "_index": "test_index",
                "_type": "article",
                "_id": "AW1S7Luu4Hydnl-lrlzX",
                "_score": 0.13043004,
                "_source": {
                    "title": "文章2",
                    "desc": "这是文章的内容"
                }
            },
            {
                "_index": "test_index",
                "_type": "article",
                "_id": "AW1S7Odp4Hydnl-lrlzY",
                "_score": 0.13043004,
                "_source": {
                    "title": "文章3",
                    "desc": "这是文章的内容"
                }
            },
            {
                "_index": "test_index",
                "_type": "article",
                "_id": "AW1S7Whl4Hydnl-lrlzZ",
                "_score": 0.13043004,
                "_source": {
                    "title": "文章4",
                    "desc": "这是文章的内容"
                }
            },
            {
                "_index": "test_index",
                "_type": "article",
                "_id": "5",
                "_score": 0.13043004,
                "_source": {
                    "title": "文章5",
                    "desc": "这是文章的内容"
                }
            },
            {
                "_index": "test_index",
                "_type": "article",
                "_id": "7",
                "_score": 0.13043004,
                "_source": {
                    "title": "文章3",
                    "desc": "这是文章的内容"
                }
            }
        ]
    }
}
```
可以看出，`es`不止查出了`title`为`文章1`的数据，其他相似数据也查出来了，所有数据根据`_score`排序了，实际场景中我们取所需要的条数就行了。

# java中使用es

## pom.xml

`spring-boot`有`es`自带的starter组件，添加如下依赖，这里必须重写版本，因为最新的`spring-boot`默认`es`版本是`6.x`：
```xml
<dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-elasticsearch</artifactId>
            <version>2.0.5.RELEASE</version>
        </dependency>

        <dependency>
            <groupId>org.springframework.data</groupId>
            <artifactId>spring-data-elasticsearch</artifactId>
            <version>3.0.10.RELEASE</version>
        </dependency>

        <dependency>
            <groupId>org.elasticsearch</groupId>
            <artifactId>elasticsearch</artifactId>
            <version>${elasticsearch.version}</version>
        </dependency>
        <dependency>
            <groupId>org.elasticsearch.client</groupId>
            <artifactId>transport</artifactId>
            <version>${elasticsearch.version}</version>
        </dependency>
        <dependency>
            <groupId>org.elasticsearch.distribution.integ-test-zip</groupId>
            <artifactId>elasticsearch</artifactId>
            <version>${elasticsearch.version}</version>
            <type>zip</type>
        </dependency>
        <dependency>
            <groupId>org.elasticsearch.plugin</groupId>
            <artifactId>transport-netty4-client</artifactId>
            <version>${elasticsearch.version}</version>
        </dependency>
```
```xml    
    <properties>
        <java.version>1.8</java.version>
        <elasticsearch.version>5.5.0</elasticsearch.version>
    </properties>
```

## 配置文件

新增：

```
spring.data.elasticsearch.cluster-name=elasticsearch
spring.data.elasticsearch.cluster-nodes=127.0.0.1:9300
```
注意这里必须使用`9300`，`9300`作为Tcp协议，jar之间就是通过tcp协议通讯。

## 和redis的冲突

如果同时使用redis和es，需要在启动类中加入`System.setProperty("es.set.netty.runtime.available.processors","false");`，以免netty重复初始化启动线程数。

## CURD

请参照`com.example.demo.t.ArticleRepositoryTest`。
基本`curd`都可以用`ElasticsearchRepository`中的方法，比如`findById`、`deleteById`、`existsById`。带条件的差距则需要我们自己封装`QueryBuilder`，基本写法可以参照`getEntitySearchQuery()`。
由于`es`本身查询机制就十分多，所以要掌握所有查询方式很难做到，用千变万化来形容`QueryBuilders`的组合方式也不为过，我也是遇到特定需求的时候才会去查找对应的API，平时掌握基本的查询方式也够用了。

# 总结

`elasticsearch`包含的内容实在太多，可以说我现在在项目中用到的也只是皮毛，本次也只是介绍了最基本的使用方法。集群的搭建、分词插件的安装，字段的settings，这些都略掉了，不然很难一次消化。要把`es`融会贯通，必须要通过实际项目的锻炼才行。
其次，`es`每次的版本差异都比较大，导致它对应`java`的API版本也不能做到兼容，所以每次使用之前，一定要确保`es`和项目中的依赖版本是否一致，不然项目无法启动。
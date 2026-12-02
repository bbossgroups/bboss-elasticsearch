# 快速集成和应用Bboss
[Bboss](https://esdoc.bbossgroups.com/#/README)--高性能Elasticsearch/Easysearch/Opensearch Java RestClient 

![](images\client-Elasticsearch.png)

**主要特点：学习成本低，上手快，代码简洁，安全高效，客户端负载容灾，兼容性好，易于集成**

1. A highlevel http rest client.

2. A high performence o/r mapping rest client.

3. A dsl and sql rest client.

4. Support Elasticsearch 1.x,2.x,5.x,6.x,7.x,8.x,9.x,+

5. Support Easysearch 1.x,2.x,+
6. Support Opensearch 1.x,2.x,+
7. Support Spring boot 1.x,2.x,3.x,+

8. 可在普通maven项目和其他java工程中集成bboss

9. 操作返回的结果可以是原始json报文、PO对象、List集合、Map对象以及分页查询、聚合查询、高亮检索封装对象，可以方便的从结果中获取索引文档id、score等元数据信息

10. 支持多Elasticsearch数据源，每个数据源可以是不同版本的Elasticsearch

11. 学习成本低

   1）无需任何配置即可完成增删改、简单查询操作，复杂的查询才需编写和配置dsl；

   2）通过bboss ClientInterface接口即可完成所有的Elasticsearch操作，只需学习Elasticsearch官方dsl语言，免除额外工具api学习成本，无需引入其他充血、ActiveRecord概念模型；

   3）可以借助kibana devtool调试dsl，调试通过后直接放入bboss dsl配置文件，调整放置检索变量参数即可完成各种复杂的Elasticsearch查询检索操作

   4）bboss完全支持和兼容Elasticsearch各个版本的dsl语法，基于bboss对接各个版本的Elasticsearch，不会对Elasticsearch造成任何的功能损耗，可以说Elasticsearch的既是bboss的，免除Elasticsearch版本升级的后顾之忧。

# bboss兼容性

| bboss | Elasticsearch | Easysearch | Opensearch | spring boot   |
| ----- | ------------- | ---------- | ---------- | ------------- |
| all   | 1.x           | 1.x        | 1.x        | 1.x,2.x,3.x,+ |
| all   | 2.x           | 2.x        | 2.x        | 1.x,2.x,3.x,+ |
| all   | 3.x           |            |            | 1.x,2.x,3.x,+ |
| all   | 5.x           |            |            | 1.x,2.x,3.x,+ |
| all   | 6.x           |            |            | 1.x,2.x,3.x,+ |
| all   | 7.x           |            |            | 1.x,2.x,3.x,+ |
| all   | 8.x           |            |            | 1.x,2.x,3.x,+ |
| all   | 9.x           |            |            | 1.x,2.x,3.x,+ |

# 1.集成应用

## 1.1 maven项目集成

快速集成，导入 BBoss maven 坐标:

```xml
    <dependency>
        <groupId>com.bbossgroups.plugins</groupId>
        <artifactId>bboss-datatran-jdbc</artifactId>
        <version>7.5.7</version>
    </dependency>
```
在spring boot项目中，如需使用spring boot starter来初始化bboss，可以根据spring boot版本，选择对应的starter导入即可

spring boot 1.x,2.x 项目，导入maven坐标:

```xml
    <dependency>
        <groupId>com.bbossgroups.plugins</groupId>
        <artifactId>bboss-elasticsearch-spring-boot-starter</artifactId>
        <version>7.5.7</version>
    </dependency>
```
spring boot 3.x,+ 项目，导入maven坐标:

```xml
    <dependency>
        <groupId>com.bbossgroups.plugins</groupId>
        <artifactId>bboss-elasticsearch-spring-boot3-starter</artifactId>
        <version>7.5.7</version>
    </dependency>
```

spring boot 4.x,+ 项目，导入maven坐标:

```xml
    <dependency>
        <groupId>com.bbossgroups.plugins</groupId>
        <artifactId>bboss-elasticsearch-spring-boot4-starter</artifactId>
        <version>7.5.7</version>
    </dependency>
```



## 1.2 一般java项目集成

一般的java项目集成，直接从百度网盘下载bboss解压，将bboss jar包以及依赖jar文件导入java工程即可

链接：[bboss 7.5.5](https://pan.baidu.com/s/13mw2mFThwRA7oeQVCFgcsw?pwd=sn92)
提取码：sn92

## 1.3 快速配置

快速配置，在 application.properties 文件中增加 Elasticsearch 服务器地址和认证口令(可选)配置即可

```properties
#elasticsearch.rest.hostNames=10.180.211.27:9200,10.180.211.28:9200,10.180.211.29:9200 

elasticsearch.rest.hostNames=10.21.20.168:9200

#x-pack or searchguard security authentication and password configuration

elasticUser=elastic
elasticPassword=changeme
```

spring boot 配置

```properties
spring.elasticsearch.bboss.elasticsearch.rest.hostNames=10.180.211.27:9200
#spring.elasticsearch.bboss.elasticsearch.rest.hostNames=10.180.211.27:9200,10.180.211.28:9200,10.180.211.29:9200 

##support x-pack and searchguard

spring.elasticsearch.bboss.elasticUser=elastic

spring.elasticsearch.bboss.elasticPassword=changeme
```

## 1.4 快速操作和访问Elasticsearch

**一行代码插入/修改**

// 添加 / 修改文档，如果文档 id 存在则修改，不存在则插入

```java
clientUtil.addDocument("agentinfo",//索引名称
				agentInfo);//需添加/修改的索引数据对象
```

**一行代码批量插入/修改文档**

// 添加 / 修改文档，如果文档 id 存在则修改，不存在则插入

```java
List<AgentInfo> agentInfos = ....;
clientUtil.addDocuments("agentinfo",//索引名称
				agentInfos);//需批量添加/修改的索引数据对象集合
```
**一行代码分页 / 高亮检索**

```java
ESDatas<TAgentInfo> data //ESDatas为查询结果集对象，封装了返回的当前查询的List<TAgentInfo>结果集和符合条件的总记录数totalSize
            = clientUtil.searchList("trace-*/_search",//查询操作，查询indices trace-*中符合条件的数据
                                "queryServiceByCondition",//通过名称引用配置文件中的query dsl语句
                                traceExtraCriteria,//查询条件封装对象
                                TAgentInfo.class);//指定返回的po对象类型，po对象中的属性与indices表中的文档filed名称保持一致
//获取当前页结果对象列表
        List<TAgentInfo> demos = data.getDatas();
        //获取总记录数
        long totalSize = data.getTotalSize();
```

**根据文档 id 获取文档**

```java
Demo demo = clientUtil.getDocument("demo",//索引表
      "2",//文档id
      Demo.class);//指定返回对象类型
```

 **根据字段直接获取文档**

```java
String document = clientInterface.getDocumentByField("demo",//索引名称
                  "applicationName.keyword",//字段名称
                  "blackcatdemo2");//字段值
 Map document = clientInterface.getDocumentByField("demo","applicationName.keyword","blackcatdemo2",Map.class);
 DemoPo document = clientInterface.getDocumentByField("demo","applicationName.keyword","blackcatdemo2",DemoPo.class);
```

**一行代码根据字段值进行分页查找**

```java
ESDatas<Map> documents = clientInterface.searchListByField("demo",//索引名名称
                                          "applicationName.keyword", //检索字段名称
                                          "blackcatdemo2",//检索值
                                           Map.class,  //返回结果类型，可以是po对象类型也可以是map类型
                                           0,  //分页起始位置
                                           10); //分页每页记录数
//获取当前页结果对象列表
        List<Map> demos = data.getDatas();
        //获取匹配的总记录数
        long totalSize = data.getTotalSize();
```

**一行代码删除文档**

```java
clientUtil.deleteDocument("demo",//索引表
          "2");//文档id
```

**一行代码批量删除文档**

```java
//批量删除文档
        clientUtil.deleteDocuments("demo",//索引表
                new String[]{"2","3"});//批量删除文档ids
```

**api方法可以指定[特定的Elasticsearch 集群进行操作](https://esdoc.bbossgroups.com/#/development?id=_52-%e5%a4%9aelasticsearch%e6%9c%8d%e5%8a%a1%e5%99%a8%e9%9b%86%e7%be%a4%e6%94%af%e6%8c%81)**

所有 api 可以直接指定 数据源操作，指哪打哪，下面展示了在一段代码里面同时操作两个Elasticsearch集群功能：datasourceName1和datasourceName2 

```java
ESDatas<Demo> esDatas1 = 
            clientUtil.searchListWithCluster(datasourceName1,//指定操作的Elasticsearch集群数据源名称
                  "demo1/_search",//demo为索引表，_search为检索操作action
            "searchDatas",//esmapper/demo7.xml中定义的dsl语句
            params,//变量参数
            Demo.class);//返回的文档封装对象类型

ESDatas<Demo> esDatas2 = 
            clientUtil.searchListWithCluster(datasourceName2,//指定操作的Elasticsearch集群数据源名称
                  "demo2/_search",//demo为索引表，_search为检索操作action
            "searchDatas",//esmapper/demo7.xml中定义的dsl语句
            params,//变量参数
            Demo.class);//返回的文档封装对象类型
```

datasourceName1和datasourceName2 可是两个相同版本的Elasticsearch，亦可以是两个不同版本的Elasticsearch，对Elasticsearch兼容性非常棒。

**简单实用的异步批处理器**

通过简单实用的异步批处理器，可以大大提升Elasticsearch数据写入处理的性能和吞吐量

参考文档：https://esdoc.bbossgroups.com/#/bulkProcessor

# 2.客户端组件ClientInterface实例获取

一般项目通过ElasticSearchHelper获取 elasticsearch rest client api 实例：

```java
//创建加载配置文件的客户端实例，单实例多线程安全
ClientInterface clientUtil = ElasticSearchHelper.getConfigRestClientUtil("esmapper/demo.xml");
//创建直接操作dsl的客户端实例，单实例多线程安全
ClientInterface clientUtil = ElasticSearchHelper.getRestClientUtil() ;
```

Spring boot项目使用BBossESStarter获取 elasticsearch rest client api实例:

```java
@Autowired
private BBossESStarter bbossESStarter;//Create a client tool to load configuration files, single instance multithreaded security
ClientInterface clientUtil = bbossESStarter.getConfigRestClient("esmapper/demo.xml");
    //Build a create/modify/get/delete document client object, single instance multi-thread security
    ClientInterface clientUtil = bbossESStarter.getRestClient();    
```



# 3.配置和使用-进阶

在项目resources目录下修改application.properties文件（如果不存在则新建application.properties文件），根据项目类型做添加相应配置:

## 3.1 普通java和maven 项目配置

```properties
#Cluster addresses are separated by commas

#elasticsearch.rest.hostNames=10.180.211.27:9200,10.180.211.28:9200,10.180.211.29:9200

elasticsearch.rest.hostNames=10.21.20.168:9200
```

如需启用[HTTPS协议](https://esdoc.bbossgroups.com/#/development?id=_265-https%e5%8d%8f%e8%ae%ae%e9%85%8d%e7%bd%ae), 则在elasticsearch地址前面添加https协议头:

```properties

elasticsearch.rest.hostNames=https://10.180.211.27:9280,https://10.180.211.27:9281,https://10.180.211.27:9282
```


如果启用了 x-pack or searchguard 安全认证机制, 则还需在application.properties文件配置认证账号和口令:

```properties
#x-pack or searchguard security authentication and password configuration
elasticUser=elastic
elasticPassword=changeme
```

接下来就可以编写java代码验证集成是否成功:

```java
import org.frameworkset.elasticsearch.ElasticSearchHelper;
import org.frameworkset.elasticsearch.client.ClientInterface;
import org.frameworkset.elasticsearch.entity.ESDatas;
import org.frameworkset.elasticsearch.scroll.HandlerInfo;
import org.frameworkset.elasticsearch.scroll.ScrollHandler;
import org.junit.Test;

import java.util.List;
import java.util.Map;

public class TestInit {
   @Test
   public void init(){

      ClientInterface clientUtil = ElasticSearchHelper.getRestClientUtil();
      //get elasticsearch cluster state
      String result = clientUtil.executeHttp("_cluster/state?pretty",ClientInterface.HTTP_GET);
    
      //check indice twitter and index type tweet exist or not.
      //适用于elasticsearch 6及以下版本有类型，7以上版本无类型
      boolean exist1 = clientUtil.existIndiceType("twitter","tweet");
      System.out.println("twitter  tweet type exist:"+exist1);
      //适用于 Elasticsearch7以上的版本，check indice twitter exist or not，
      exist1 = clientUtil.existIndice("twitter");
      System.out.println("twitter exist:"+exist1);
      //count documents in indice twitter
      long count = clientUtil.countAll("twitter");
      System.out.println(count);
    
      //Get All documents of indice twitter,DEFAULT_FETCHSIZE is 5000
      //返回对象类型为Map，也可以指定为特定的PO对象，适用于记录数量不大的表
      ESDatas<Map> esDatas = clientUtil.searchAll("twitter", Map.class);
      //从esDatas中获取检索到的记录集合
      List<Map> datas = esDatas.getDatas();
      //从esDatas中获取检索到的记录总数
      long totalSize = esDatas.getTotalSize();
    
      //Get All documents of indice twitter,Set fetchsize to 10000, Using ScrollHandler to process each batch of datas.
      //指定批处理器分批次处理数据，适用于记录数量比较大的全表表数据查询
      clientUtil.searchAll("twitter",10000,new ScrollHandler<Map>() {
         public void handle(ESDatas<Map> esDatas, HandlerInfo handlerInfo) throws Exception {
            List<Map> dataList = esDatas.getDatas();
            System.out.println("TotalSize:"+esDatas.getTotalSize());
            if(dataList != null) {
               System.out.println("dataList.size:" + dataList.size());
            }
            else
            {
               System.out.println("dataList.size:0");
            }
            //do something other such as do a db query.
            //SQLExecutor.queryList(Map.class,"select * from td_sm_user");
         }
      },Map.class);
      //Use slice parallel scoll query all documents of indice  twitter by 2 thread tasks. DEFAULT_FETCHSIZE is 5000
      //You can also use ScrollHandler to process each batch of datas on your own.
      esDatas = clientUtil.searchAllParallel("twitter", Map.class,2);
      //指定批处理器分批次处理数据（适用于数据量比较大的表），并行检索和处理表数据源，线程数量为2，
      clientUtil.searchAllParallel("twitter",10000,new ScrollHandler<Map>() {
         public void handle(ESDatas<Map> esDatas, HandlerInfo handlerInfo) throws Exception {
            List<Map> dataList = esDatas.getDatas();
            System.out.println("TotalSize:"+esDatas.getTotalSize());
            if(dataList != null) {
               System.out.println("dataList.size:" + dataList.size());
            }
            else
            {
               System.out.println("dataList.size:0");
            }
            //do something other such as do a db query.
            //SQLExecutor.queryList(Map.class,"select * from td_sm_user");
         }
      },Map.class,2);
   }
}
```
maven project案例下载地址:

https://gitee.com/bboss/eshelloword-booter



## 3.2 spring boot maven 项目配置

```properties
spring.elasticsearch.bboss.elasticsearch.rest.hostNames=127.0.0.1:9200
```


如需启用[HTTPS协议](https://esdoc.bbossgroups.com/#/development?id=_265-https%e5%8d%8f%e8%ae%ae%e9%85%8d%e7%bd%ae), 则在elasticsearch地址前面添加https协议头:

```properties

spring.elasticsearch.bboss.elasticsearch.rest.hostNames=https://10.180.211.27:9280,https://10.180.211.27:9281,https://10.180.211.27:9282
```


如果启用了 x-pack or searchguard 安全认证机制, 则还需在application.properties文件配置认证账号和口令:

```properties
##support x-pack and searchguard
spring.elasticsearch.bboss.elasticUser=elastic
spring.elasticsearch.bboss.elasticPassword=changeme
```


Spring boot 需要使用注解@Autowired 注入一个BBossESStarter对象来获取elasticsearch rest client api 实例对象（每次获取到的实例是单实例多线程安全的）：

```java
@Autowired
private BBossESStarter bbossESStarter;//Create a client tool to load configuration files, single instance multithreaded security
ClientInterface configClientUtil = bbossESStarter.getConfigRestClient(mappath);
    //Build a create/modify/get/delete document client object, single instance multi-thread security
ClientInterface clientUtil = bbossESStarter.getRestClient();    
```
Spring boot 示例代码:

The dsl xml file this example used [esmapper/demo.xml](https://gitee.com/bboss/springboot-elasticsearch/blob/master/src/main/resources/esmapper/demo.xml)
```java
package com.example.esbboss.service;

import com.example.esbboss.entity.Demo;
import com.example.esbboss.entity.DemoSearchResult;
import org.frameworkset.elasticsearch.ElasticSearchException;
import org.frameworkset.elasticsearch.boot.BBossESStarter;
import org.frameworkset.elasticsearch.client.ClientInterface;
import org.frameworkset.elasticsearch.entity.ESDatas;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.text.DateFormat;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.HashMap;
import java.util.List;
import java.util.Map;


@Service
public class DocumentCRUD7 {
   private Logger logger = LoggerFactory.getLogger(DocumentCRUD7.class);
   @Autowired
   private BBossESStarter bbossESStarter;
   //DSL config file path
   private String mappath = "esmapper/demo7.xml";


   public void dropAndCreateAndGetIndice(){
      //Create a client tool to load configuration files, single instance multithreaded security
      ClientInterface clientUtil = bbossESStarter.getConfigRestClient(mappath);
      try {
         //To determine whether the indice demo exists, it returns true if it exists and false if it does not
         boolean exist = clientUtil.existIndice("demo");

         //Delete mapping if the indice demo already exists
         if(exist) {
            String r = clientUtil.dropIndice("demo");
            logger.debug("clientUtil.dropIndice(\"demo\") response:"+r);
    
         }
         //Create index demo
         clientUtil.createIndiceMapping("demo",//The indice name
               "createDemoIndice");//Index mapping DSL script name, defined createDemoIndice in esmapper/demo.xml
         String demoIndice = clientUtil.getIndice("demo");//Gets the newly created indice structure
         logger.info("after createIndiceMapping clientUtil.getIndice(\"demo\") response:"+demoIndice);
      } catch (ElasticSearchException e) {
         // TODO Auto-generated catch block
         e.printStackTrace();
      }

   }



   public void addAndUpdateDocument()  {
      //Build a create/modify/get/delete document client object, single instance multi-thread security
      ClientInterface clientUtil = bbossESStarter.getRestClient();
      //Build an object as index document
      Demo demo = new Demo();
      demo.setDemoId(2l);//Specify the document id, the unique identity, and mark with the @ESId annotation. If the demoId already exists, modify the document; otherwise, add the document
      demo.setAgentStarttime(new Date());
      demo.setAgentStarttimezh(new Date());
      demo.setApplicationName("blackcatdemo2");
      demo.setContentbody("this is content body2");
      demo.setName("liudehua");
      demo.setOrderId("NFZF15045871807281445364228");
      demo.setContrastStatus(2);


      //Add the document and force refresh
      String response = clientUtil.addDocument("demo",//indice name
            demo,"refresh=true");



      logger.debug("Print the result：addDocument-------------------------");
      logger.debug(response);
    
      demo = new Demo();
      demo.setDemoId(3l);//Specify the document id, the unique identity, and mark with the @ESId annotation. If the demoId already exists, modify the document; otherwise, add the document
      demo.setAgentStarttime(new Date());
      demo.setApplicationName("blackcatdemo3");
      demo.setContentbody("this is content body3");
      demo.setName("zhangxueyou");
      demo.setOrderId("NFZF15045871807281445364228");
      demo.setContrastStatus(3);
      demo.setAgentStarttime(new Date());
      demo.setAgentStarttimezh(new Date());
    
      //Add the document and force refresh
      response = clientUtil.addDocument("demo",//indice name
            demo,"refresh=true");
    
      //Get the document object according to the document id, and return the Demo object
      demo = clientUtil.getDocument("demo",//indice name
            "2",//document id
            Demo.class);
    
      //update document
      demo = new Demo();
      demo.setDemoId(2l);//Specify the document id, the unique identity, and mark with the @ESId annotation. If the demoId already exists, modify the document; otherwise, add the document
      demo.setAgentStarttime(new Date());
      demo.setApplicationName("blackcatdemo2");
      demo.setContentbody("this is modify content body2");
      demo.setName("刘德华modify\t");
      demo.setOrderId("NFZF15045871807281445364228");
      demo.setContrastStatus(2);
      demo.setAgentStarttimezh(new Date());
      //Execute update and force refresh
      response = clientUtil.addDocument("demo",//index name
            demo,"refresh=true");


      //Get the modified document object according to the document id and return the json message string
      response = clientUtil.getDocument("demo",//indice name
            "2");//document id
      logger.debug("Print the modified result:getDocument-------------------------");
      logger.debug(response);



   }

   public void deleteDocuments(){
      //Build a create/modify/get/delete document client object, single instance multi-thread security
      ClientInterface clientUtil = bbossESStarter.getRestClient();
      //Batch delete documents
      clientUtil.deleteDocuments("demo",//indice name
            new String[]{"2","3"});//Batch delete document ids
   }

   /**
    * Use slice parallel scoll query all documents of indice demo by 2 thread tasks. DEFAULT_FETCHSIZE is 5000
    */
   public void searchAllPararrel(){
      ClientInterface clientUtil = bbossESStarter.getRestClient();
      ESDatas<Demo> esDatas = clientUtil.searchAllParallel("demo", Demo.class,2);
   }



   /**
    * Search the documents
    */
   public DemoSearchResult search()   {
      //Create a load DSL file client instance to retrieve documents, single instance multithread security
      ClientInterface clientUtil = bbossESStarter.getConfigRestClient(mappath);
      //Set query conditions, pass variable parameter values via map,key for variable names in DSL
      //There are four variables in the DSL:
      //        applicationName1
      //        applicationName2
      //        startTime
      //        endTime
      Map<String,Object> params = new HashMap<String,Object>();
      //Set the values of applicationName1 and applicationName2 variables
      params.put("applicationName1","blackcatdemo2");
      params.put("applicationName2","blackcatdemo3");
      DateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
      //Set the time range, and accept the long value as the time parameter
      try {
         params.put("startTime",dateFormat.parse("2017-09-02 00:00:00").getTime());
      } catch (ParseException e) {
         e.printStackTrace();
      }
      params.put("endTime",new Date().getTime());


      //Execute the query
      ESDatas<Demo> esDatas =  //ESDatas contains a collection of currently retrieved records, up to 1000 records, specified by the size attribute in the DSL
            clientUtil.searchList("demo/_search",//demo as the indice, _search as the search action
            "searchDatas",//DSL statement name defined in esmapper/demo.xml
            params,//Query parameters
            Demo.class);//Data object type Demo returned
      //Gets a list of result objects and returns max up to 1000 records (specified in DSL)
      List<Demo> demos = esDatas.getDatas();

//    String json = clientUtil.executeRequest("demo/_search",//demo as the index table, _search as the search action
//          "searchDatas",//DSL statement name defined in esmapper/demo.xml
//          params);//Query parameters
//    String json = com.frameworkset.util.SimpleStringUtil.object2json(demos);
      //Gets the total number of records
      long totalSize = esDatas.getTotalSize();
      DemoSearchResult demoSearchResult = new DemoSearchResult();
      demoSearchResult.setDemos(demos);
      demoSearchResult.setTotalSize(totalSize);
      return demoSearchResult;
   }


}
```
A spring boot Web demo github url:包含本文案例及dsl xml配置文件demo7.xml

https://gitee.com/bboss/springboot-elasticsearch



# 4.从源码构建Elasticsearch BBoss

首先下载下面的两个源码工程 

https://gitee.com/bboss/bboss-elastic

https://gitee.com/bboss/bboss-elastic-tran

然后通过gradle依次按顺序构建bboss-elasticsearch和bboss-elastic-tran：

```shell
gradle clean publishToMavenLocal
```

Gradle环境搭建和配置教程 

https://esdoc.bbossgroups.com/#/bboss-build

# 5.bboss 开发指南

https://esdoc.bbossgroups.com/#/document-crud

https://esdoc.bbossgroups.com/#/development

参考文档

集成和配置Elasticsearch bboss：

https://esdoc.bbossgroups.com/#/common-project-with-bboss

Spring boot集成和配置Elasticsearch:

https://esdoc.bbossgroups.com/#/spring-booter-with-bboss

Springboot集成bboss Elasticsearch和Apollo:

https://esdoc.bbossgroups.com/#/springboot-bbosses-apollo

nacos配置集成

https://esdoc.bbossgroups.com/#/nacos-config

数据交换作业开发指南

https://esdoc.bbossgroups.com/#/db-es-tool

大数据流处理引擎作业开发指南

https://esdoc.bbossgroups.com/#/etl-metrics

# 6.视频教程

[实战：快速开始Elasticsearch client bboss](https://www.bilibili.com/video/BV1JP411k7sY)

[实战：PO对象查询、元数据获取、文档删除、批量删除](https://www.bilibili.com/video/BV1nP411k7mF)

# 7. 开发交流

QQ交流群：21220580,166471282,3625720,154752521,166471103,166470856

微信交流群：

<img src="images\wxbboss.png" style="zoom:50%;" />


交流社区：

<img src="images/qrcode.jpg"  height="200" width="200"><img src="images/douyin.png"  height="200" width="200"><img src="images/wvidio.png"  height="200" width="200">



# 8.支持我们

如果您正在使用bboss，或是想支持我们继续开发，您可以通过如下方式支持我们：

1.Star并向您的朋友推荐或分享

[bboss elasticsearch client](https://gitee.com/bboss/bboss-elastic)🚀

[数据采集&流批一体化处理](https://gitee.com/bboss/bboss-elastic-tran)🚀

2.通过[爱发电 ](https://afdian.net/a/bbossgroups)直接捐赠，或者扫描下面二维码进行一次性捐款赞助，请作者喝一杯咖啡☕️





<img src="images/alipay.png"  height="200" width="200">

<img src="images/wchat.png" style="zoom:50%;" />

非常感谢您对开源精神的支持！❤您的捐赠将用于bboss社区建设、QQ群年费、网站云服务器租赁费用。
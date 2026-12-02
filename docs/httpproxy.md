# bboss http负载均衡器使用指南

bboss http一个简单而功能强大的、去中心化的http/https负载均衡器以及http rpc框架，基于http/https协议实现客户端-服务端点到点的负载均衡和集群容灾功能，可以基于post/get/put/requestbody等方法对接调用任何基于http协议开发的微服务，包括spring cloud、spring boot、spring mvc以及其他基于http协议开发的微服务；同时还可以非常方便地实现多个文件上传服务器。可基于apollo和nacos管理[服务配置参数和实现服务发现](https://esdoc.bbossgroups.com/#/nacos-config)功能。

本文介绍bboss http使用方法。

![](images\client-server-http.jpg)

项目源码

https://github.com/bbossgroups/bboss-http

https://gitee.com/bboss/bboss-http

httpproxy 案例：

基于apollo进行配置管理、节点自动发现、路由规则自动切换，源码地址

https://github.com/bbossgroups/httpproxy-apollo

https://gitee.com/bboss/httpproxy-apollo

基于nacos进行配置管理、节点自动发现、路由规则自动切换，源码地址

https://gitee.com/bboss/httpproxy-nacos

# 升级bboss http5

bboss http基于httpclient4实现，不支持流式服务调用，也不支持http2协议，不推荐使用，建议升级到基于httpclient5的[bboss http5版本](https://esdoc.bbossgroups.com/#/httpproxy5)，升级方法将bboss-http maven坐标替换为bboss-http5即可：

```xml
<dependency>
   <groupId>com.bbossgroups</groupId>
   <artifactId>bboss-http5</artifactId>
   <version>6.5.6</version>
</dependency>
```

更多升级注意事项，参考文档：[升级bboss http5注意事项](https://esdoc.bbossgroups.com/#/httpproxy5?id=_6升级bboss-http5注意事项)

# 1.负载均衡器特色

bboss http基于http/https协议实现客户端-服务端点到点的负载均衡和集群容灾功能，具有以下特色

```properties
1.服务负载均衡（目前提供RoundRobin负载算法）
2.服务健康检查
3.服务容灾故障恢复
4.服务自动发现（apollo、nacos、db，其他第三方注册中心）
5.本地地址清单与远程配置中心动态地址管理相结合，远程不可用时，采用本地地址
6.动态监听路由变化
7.分组服务管理
可以配置多组服务集群地址，每一组地址清单支持的配置格式：
http://ip:port
https://ip:port
ip:port（默认http协议）
多个地址用逗号分隔
8.服务安全认证（支持basic认证和Kerberos认证）
9.服务采用http连接池
10.主备路由/异地灾备特色

 10.1.负载均衡器主备功能，如果主节点全部挂掉，请求转发到可用的备用节点，如果备用节点也挂了，就抛出异常，如果主节点恢复正常，那么请求重新发往主节点 
 10.2. 异地灾备，服务采用异地灾备模式部署，服务优先调用本地，当本地服务全部挂掉，服务请求转发到异地服务，如果本地服务部分恢复或者全部恢复，那么请求重新发往本地服务
11.提供丰富的rpc api方法

```

![](images/httpproxy5.jpg)


# 2.导入负载均衡器

在工程中导入以下maven坐标即可

```xml
<dependency>
   <groupId>com.bbossgroups</groupId>
   <artifactId>bboss-http5</artifactId>
   <version>6.5.6</version>
</dependency>
```

如果是gradle工程，导入方法如下：

```groovy
api 'com.bbossgroups:bboss-http5: 6.5.6'
```

# 3.负载均衡器配置和初始化
![](images/httpproxy1.jpg)

![](images/httpproxy2.jpg)

![](images/httpproxy3.jpg)

```java
org.frameworkset.spi.remote.http.HttpRequestProxy
```

## 3.1 负载均衡组件API

### 3.1.1 初始化http proxy

HttpRequestProxy.startHttpPools(Map configs);  --通过在代码中设置参数，初始化httpproxy

HttpRequestProxy.startHttpPools(String configFile);--加载配置文件（classpath相对路径）中设置参数，初始化httpproxy

#### **1）加载配置文件启动示例**

```java
//加载配置文件，启动负载均衡器
HttpRequestProxy.startHttpPools("application.properties");
```

#### 2）加载Map属性配置启动负载均衡器示例

**简单的配置和启动**

```java
Map<String,Object> configs = new HashMap<String,Object>();

configs.put("http.health","/health.html");//health监控检查地址必须配置，否则将不会启动健康检查机制

//如果指定hosts那么就会采用配置的地址作为初始化地址清单,多个地址用逗号分隔
configs.put("http.hosts，","192.168.137.1:9200,192.168.137.2:9200,192.168.137.3:9200");

HttpRequestProxy.startHttpPools(configs);
```

**启动时指定服务发现机制**

```java
       Map<String,Object> configs = new HashMap<String,Object>();

      DemoHttpHostDiscover demoHttpHostDiscover = new DemoHttpHostDiscover();
      configs.put("http.discoverService",demoHttpHostDiscover);//设置服务发现组件


      configs.put("http.health","/health.html");//health监控检查地址必须配置，否则将不会启动健康检查机制
//如果指定hosts那么就会采用配置的地址作为初始化地址清单，后续通过discoverService服务发现的地址都会加入到清单中，去掉的服务也会从清单中剔除,多个地址用逗号分隔
configs.put("http.hosts，","192.168.137.1:9200,192.168.137.2:9200,192.168.137.3:9200");
 
      HttpRequestProxy.startHttpPools(configs);
```

#### **3）加载apollo配置启动httpproxy**

与apollo配置中心集成，需要额外导入以下maven坐标：

```xml
 <dependency>
            <groupId>com.bbossgroups.plugins</groupId>
            <artifactId>bboss-plugin-apollo</artifactId>
            <version>6.5.7</version>
        </dependency>
```

指定apollo命名空间和配置参数变化监听器（自定义）

```java
	/**
     * 从apollo加载配置启动http proxy：
	 * 配置了两个连接池：default,schedule
     * apollo namespace:  application
     * 服务地址变化发现监听器： org.frameworkset.apollo.HttpProxyConfigChangeListener
	 */

	HttpRequestProxy.startHttpPoolsFromApollo("application","org.frameworkset.apollo.HttpProxyConfigChangeListener");
```
指定apollo命名空间并监听服务节点及路由规则变化
```java
       /**
       * 1.服务健康检查
       * 2.服务负载均衡
       * 3.服务容灾故障恢复
       * 4.服务自动发现（apollo，zk，etcd，consul，eureka，db，其他第三方注册中心）
       * 配置了两个连接池：default,report
       * 本示例演示基于apollo提供配置管理、服务自动发现以及灰度/生产，主备切换功能
       */

  HttpRequestProxy.startHttpPoolsFromApolloAwaredChange("application");
```

#### **4）加载nacos配置启动httpproxy**

与nacos配置中心集成，需要额外导入以下maven坐标：

```xml
 <dependency>
            <groupId>com.bbossgroups.plugins</groupId>
            <artifactId>bboss-plugin-nacos</artifactId>
            <version>6.5.7</version>
        </dependency>
```

指定nacos命名空间和配置参数变化监听器（自定义）

```java 

	 Map<String,String> config = new HashMap<>();
        config.put("remote-first","false");

        config.put("auto-refresh","true");
        config.put("max-retry","10");
		HttpRequestProxy.startHttpPoolsFromNacosAwaredChange("test","localhost:8848","http-proxy","DEFAULT_GROUP" ,5000L,config);
```


### 3.1.2 调用服务API及示例

参考章节：[4.2 调用服务API及示例](https://esdoc.bbossgroups.com/#/httpproxy?id=_42-调用服务api及示例)

## 3.2 http负载均衡器配置和启动

http负载均衡器配置非常简单，可以通过配置文件方式和代码方式对http负载均衡器进行配置

### 3.2.1 配置文件方式

在配置文件中添加以下内容-resources\application.properties

```properties
http.poolNames = default,schedule
##http连接池配置
http.timeoutConnection = 5000
http.timeoutSocket = 50000
http.connectionRequestTimeout=10000
http.retryTime = 0
http.maxLineLength = -1
http.maxHeaderCount = 200
http.maxTotal = 200
http.defaultMaxPerRoute = 100
http.soReuseAddress = false
http.soKeepAlive = false
http.timeToLive = 3600000
http.keepAlive = 3600000
http.keystore =
http.keyPassword =
# ssl 主机名称校验，是否采用default配置，
# 如果指定为default，就采用DefaultHostnameVerifier,否则采用 SSLConnectionSocketFactory.ALLOW_ALL_HOSTNAME_VERIFIER
http.hostnameVerifier =

# 服务代理配置
# 服务全认证账号配置
http.authAccount=elastic
http.authPassword=changeme
# ha proxy 集群负载均衡地址配置,多个地址用逗号分隔
http.hosts=192.168.137.1:808,192.168.137.1:809,192.168.137.1:810
# https服务必须带https://协议头,多个地址用逗号分隔
#http.hosts=https://192.168.137.1:808,https://192.168.137.1:809,https://192.168.137.1:810

# 健康检查服务
http.health=/health
# 健康检查定时时间间隔，单位：毫秒，默认3秒
http.healthCheckInterval=3000
# 服务地址自动发现功能
http.discoverService=org.frameworkset.http.client.DemoHttpHostDiscover
# 定时运行服务发现方法时间间隔，单位：毫秒，默认10秒
http.discoverService.interval=10000
##告警服务使用的http连接池配置
schedule.http.timeoutConnection = 5000
schedule.http.timeoutSocket = 50000
schedule.http.connectionRequestTimeout=10000
schedule.http.retryTime = 0
schedule.http.maxLineLength = -1
schedule.http.maxHeaderCount = 200
schedule.http.maxTotal = 200
schedule.http.defaultMaxPerRoute = 100
schedule.http.soReuseAddress = false
schedule.http.soKeepAlive = false
schedule.http.timeToLive = 3600000
schedule.http.keepAlive = 3600000
schedule.http.keystore =
schedule.http.keyPassword =
# ssl 主机名称校验，是否采用default配置，
# 如果指定为default，就采用DefaultHostnameVerifier,否则采用 SSLConnectionSocketFactory.ALLOW_ALL_HOSTNAME_VERIFIER
schedule.http.hostnameVerifier =
# 告警服务使用服务代理配置
# 服务全认证账号配置
schedule.http.authAccount=elastic
schedule.http.authPassword=changeme
# ha proxy 集群负载均衡地址配置,多个地址用逗号分隔
schedule.http.hosts=192.168.137.1:808,192.168.137.1:809,192.168.137.1:810
# https服务必须带https://协议头,多个地址用逗号分隔
# schedule.http.hosts=https://192.168.137.1:808,https://192.168.137.1:809,https://192.168.137.1:810

# 健康检查服务
schedule.http.health=/health
# 健康检查定时时间间隔，单位：毫秒，默认3秒
schedule.http.healthCheckInterval=3000
# 服务地址自动发现功能
schedule.http.discoverService=org.frameworkset.http.client.DemoHttpHostDiscover
# 定时运行服务发现方法时间间隔，单位：毫秒，默认10秒
schedule.http.discoverService.interval=10000
```

上面配置了default和schedule两组服务配置，每组包含两部分内容：

- http连接池配置
- 服务负载均衡配置

http连接池配置这里不着重说明，只介绍服务负载均衡相关配置

```properties
# 服务代理配置
# 服务全认证账号和口令配置
http.authAccount=elastic
http.authPassword=changeme
# ha proxy 集群负载均衡地址配置，初始地址清单,多个地址用逗号分隔
# 还可以通过http.discoverService动态发现新的负载地址、移除关停的负载地址，也可以不配置初始地址
# 这样初始地址完全由http.discoverService对应的服务发现功能来提供
http.hosts=192.168.137.1:808,192.168.137.1:809,192.168.137.1:810
# https服务必须带https://协议头,多个地址用逗号分隔
#http.hosts=https://192.168.137.1:808,https://192.168.137.1:809,https://192.168.137.1:810
# 健康检查服务，服务端提供的一个监控服务检查地址，当服务节点不可用时，就会启动健康检查,根据healthCheckInterval参数，按一定的时间间隔探测health对应的服务是否正常，如果正常，那么服务即可用，健康检查线程停止（直到服务不可用时，再次启动检查机制），否则继续监测
http.health=/health
# 健康检查定时时间间隔，单位：毫秒，默认3秒
http.healthCheckInterval=3000
# 服务地址自动发现功能，必须继承抽象类org.frameworkset.spi.remote.http.proxy.HttpHostDiscover
# 实现抽象方法discover
http.discoverService=org.frameworkset.http.client.DemoHttpHostDiscover
```

 org.frameworkset.http.client.DemoHttpHostDiscover的实现如下：

```java
package org.frameworkset.http.client;
 

import org.frameworkset.spi.assemble.GetProperties;
import org.frameworkset.spi.remote.http.ClientConfiguration;
import org.frameworkset.spi.remote.http.HttpHost;
import org.frameworkset.spi.remote.http.proxy.HttpHostDiscover;
import org.frameworkset.spi.remote.http.proxy.HttpServiceHostsConfig;

import java.util.ArrayList;
import java.util.List;


public class DemoHttpHostDiscover extends HttpHostDiscover {
   private int count = 0;
   @Override
   protected List<HttpHost> discover(HttpServiceHostsConfig httpServiceHostsConfig,
                             ClientConfiguration configuration,
                             GetProperties context) {
	  //直接构造并返回三个服务地址的列表对象
      List<HttpHost> hosts = new ArrayList<HttpHost>();
       // https服务必须带https://协议头,例如https://192.168.137.1:808
      HttpHost host = new HttpHost("192.168.137.1:808");
      hosts.add(host);
      if(count != 2) {//模拟添加和去除节点
         host = new HttpHost("192.168.137.1:809");
         hosts.add(host);
      }
      else{
         System.out.println("aa");
      }
      host = new HttpHost("192.168.137.1:810");
      hosts.add(host);
      count ++;
      return hosts;
   }
    /**
	 * 返回null或者false，忽略对返回的null或者空的hosts进行处理；
	 * 返回true，要对null或者空的hosts进行处理，这样会导致所有的地址不可用
	 *
	 * @return 默认返回null
	 */
	protected Boolean handleNullOrEmptyHostsByDiscovery(){
		return null;
	}
}
```

### 3.2.2 加载配置文件启动负载均衡器

```java
HttpRequestProxy.startHttpPools("application.properties");
```

### 3.2.3 代码方式配置和启动负载均衡器

#### 单集群

配置和启动      

```java
 Map<String,Object> configs = new HashMap<String,Object>();
 configs.put("http.health","/health");//health监控检查地址必须配置，否则将不会启动健康检查机制 

		configs.put("http.hosts","192.168.137.1:808,192.168.137.1:809,192.168.137.1:810");//服务节点地址清单，多个地址用逗号分隔
 
 //启动负载均衡器
  HttpRequestProxy.startHttpPools(configs);
```

服务调用示例

```java
 String data = HttpRequestProxy.httpGetforString("/testBBossIndexCrud");//获取字符串报文
Map data = HttpRequestProxy.httpGetforObject("/testBBossIndexCrud",Map.class);//获取对象数据
```

#### 多集群

配置和启动：两个集群default,report

```java
/**
       * 1.服务健康检查
       * 2.服务负载均衡
       * 3.服务容灾故障恢复
       * 4.服务自动发现（zk，etcd，consul，eureka，db，其他第三方注册中心）
       * 配置了两个服务集群组：default,report
       */
    Map<String,Object> configs = new HashMap<String,Object>();
		configs.put("http.poolNames","default,report");
//		configs.put("http.poolNames","report");
//		configs.put("report.http.health","/health");//health监控检查地址必须配置，否则将不会启动健康检查机制
//		configs.put("report.http.discoverService","org.frameworkset.http.client.DemoHttpHostDiscover");
		configs.put("http.health","/health");//health监控检查地址必须配置，否则将不会启动健康检查机制
		configs.put("http.hosts","192.168.137.1:808,192.168.137.1:809,192.168.137.1:810");//服务节点地址清单，多个地址用逗号分隔
//		configs.put("http.discoverService","org.frameworkset.http.client.DemoHttpHostDiscover");


		configs.put("report.http.health","/health");//health监控检查地址必须配置，否则将不会启动健康检查机制
		configs.put("report.http.hosts","192.168.137.1:808,192.168.137.1:810");//服务节点地址清单，多个地址用逗号分隔
//		configs.put("report.http.discoverService","org.frameworkset.http.client.DemoHttpHostDiscover");
		HttpRequestProxy.startHttpPools(configs);
```

服务调用

```java
 String data = HttpRequestProxy.httpGetforString("/testBBossIndexCrud");//在default集群上执行请求，无需指定集群名称

 String data = HttpRequestProxy.httpGetforString("report","/testBBossIndexCrud");//在report集群上执行请求
```

### 3.2.4 停止负载均衡器

可以调用API停止负载均衡器：停止名称为report的服务组

```java
HttpRequestProxy.stopHttpClient("report");
```

### 3.2.5 配置参数中使用环境变量

可以在配置参数中使用环境变量，环境变量引用方式：

简单方式

http.routing=#[area]

混合方式

http.routing=#[area]dddd#[sadfasdf]

需要在os(linux,unix,windows)中配置名称为area和sadfasdf的环境变量。

以http.routing为例进行说明。

为了避免配置文件混乱，可以将http.routing对应的值做成环境变量，配置文件中只需要引用环境变量名称即可：

```properties
http.routing=#[area]
#bboss支持混合模式的变量和常量拼接，例如
#http.routing=#[county]aaac#[area]
```

这样我们在os(linux,unix,windows)中配置名称为area的环境变量即可。

### 3.2.6 spring boot配置和使用http proxy

示例工程源码获取地址：https://github.com/bbossgroups/bestpractice/tree/master/springboot-starter

首先需要在工程中导入bboss spring boot starter的maven坐标：

spring 1.x,2.x
```xml
<dependency>
  <groupId>com.bbossgroups</groupId>
  <artifactId>bboss-spring-boot-starter</artifactId>
  <version>6.5.6</version>
</dependency>
```

spring 3.x
```xml
<dependency>
  <groupId>com.bbossgroups</groupId>
  <artifactId>bboss-spring-boot3-starter</artifactId>
  <version>6.5.6</version>
</dependency>
```

#### 3.2.6.1 单http服务池

在spring boot配置文件[application.properties](https://github.com/bbossgroups/bestpractice/tree/master/springboot-starter/resources/application.properties)中添加http proxy的配置参数

```properties
##es client http服务配置
spring.bboss.http.name=default
spring.bboss.http.timeoutConnection = 5000
spring.bboss.http.timeoutSocket = 5000
spring.bboss.http.connectionRequestTimeout=5000
spring.bboss.http.retryTime = 1
spring.bboss.http.maxLineLength = -1
spring.bboss.http.maxHeaderCount = 200
spring.bboss.http.maxTotal = 400
spring.bboss.http.defaultMaxPerRoute = 200
spring.bboss.http.soReuseAddress = false
spring.bboss.http.soKeepAlive = false
spring.bboss.http.timeToLive = 3600000
spring.bboss.http.keepAlive = 3600000
spring.bboss.http.keystore =
spring.bboss.http.keyPassword =
# ssl 主机名称校验，是否采用default配置，
# 如果指定为default，就采用DefaultHostnameVerifier,否则采用 SSLConnectionSocketFactory.ALLOW_ALL_HOSTNAME_VERIFIER
spring.bboss.http.hostnameVerifier =
#每隔多少毫秒校验空闲connection，自动释放无效链接
# -1 或者0不检查
spring.bboss.http.validateAfterInactivity=2000
# 每次获取connection时校验连接，true，校验，false不校验，有性能开销，推荐采用
# validateAfterInactivity来控制连接是否有效
# 默认值false
spring.bboss.http.staleConnectionCheckEnabled=false
#* 自定义重试控制接口，必须实现接口方法
#* public interface CustomHttpRequestRetryHandler  {
#* 	public boolean retryRequest(IOException exception, int executionCount, HttpContext context,ClientConfiguration configuration);
#* }
#* 方法返回true，进行重试，false不重试
spring.bboss.http.customHttpRequestRetryHandler=org.frameworkset.spi.remote.http.ConnectionResetHttpRequestRetryHandler

# 服务代理配置
# 服务全认证账号配置

spring.bboss.http.authAccount=elastic
spring.bboss.http.authPassword=changeme
# ha proxy 集群负载均衡地址配置，服务节点地址清单，多个地址用逗号分隔
#spring.bboss.http.hosts=192.168.137.1:808,192.168.137.1:809,192.168.137.1:810
spring.bboss.http.hosts=192.168.137.1:9200
# 健康检查服务
spring.bboss.http.health=/
spring.bboss.http.healthCheckInterval=1000
# 服务地址自动发现功能
#spring.bboss.http.discoverService.serviceClass=com.test.DiscoverService
# 定时运行服务发现方法时间间隔，单位：毫秒，默认10秒
spring.bboss.http.discoverService.interval=10000

# handleNullOrEmptyHostsByDiscovery
#false，忽略对返回的null或者空的hosts进行处理
#true，要对null或者空的hosts进行处理，这样会导致所有的地址不可用
http.discoverService.handleNullOrEmptyHostsByDiscovery=false
```

服务调用示例

```java
/*
 * Copyright 1999-2018 Alibaba Group Holding Ltd.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package com.frameworkset.sqlexecutor;


import com.frameworkset.common.poolman.SQLExecutor;
import com.frameworkset.util.SimpleStringUtil;
import org.frameworkset.spi.boot.BBossStarter;
import org.frameworkset.spi.remote.http.HttpRequestProxy;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringRunner;

import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * testCase必须和spring boot application启动类在同一个包路径下面，否则会报错：
 * java.lang.IllegalStateException: Unable to find a @SpringBootConfiguration, you need to use @Context

 * @author yinbp [122054810@qq.com]
 */
@RunWith(SpringRunner.class)
@SpringBootTest

public class BBossStarterTestCase {
	@Autowired
	private BBossStarter bbossStarterDefault;
	private static Logger logger = LoggerFactory.getLogger(BBossStarterTestCase.class);
    @Test
    public void testMultiBBossESStarterDefault() throws Exception {
		Map params = new HashMap();
		params.put("testp","aaaaa");
		params.put("dff","zzzz");
		List<Map> datas = HttpRequestProxy.httpPostForList("default","/demoproject/file/getUserInfo.page",params,Map.class);
		logger.info(SimpleStringUtil.object2json(datas));
    }


	@Test
	public void testFirstQuery() throws Exception {

		List<Map> datas = SQLExecutor.queryListWithDBName(Map.class,"default","select * from user");
		logger.info(SimpleStringUtil.object2json(datas));
	}

}

```

关键代码，需要在组件中导入starter组件：

```java
	@Autowired
	private BBossStarter bbossStarterDefault;
```


#### 3.2.6.2 多http服务池配置

在spring boot配置文件[application-multi.properties](https://github.com/bbossgroups/bestpractice/tree/master/springboot-starter/resources/application-multi.properties)中添加http proxy的配置参数

```properties
##es client http服务配置
spring.bboss.default.http.name=default
spring.bboss.default.http.timeoutConnection = 5000
spring.bboss.default.http.timeoutSocket = 5000
spring.bboss.default.http.connectionRequestTimeout=5000
spring.bboss.default.http.retryTime = 1
spring.bboss.default.http.maxLineLength = -1
spring.bboss.default.http.maxHeaderCount = 200
spring.bboss.default.http.maxTotal = 400
spring.bboss.default.http.defaultMaxPerRoute = 200
spring.bboss.default.http.soReuseAddress = false
spring.bboss.default.http.soKeepAlive = false
spring.bboss.default.http.timeToLive = 3600000
spring.bboss.default.http.keepAlive = 3600000
spring.bboss.default.http.keystore =
spring.bboss.default.http.keyPassword =
# ssl 主机名称校验，是否采用default配置，
# 如果指定为default，就采用DefaultHostnameVerifier,否则采用 SSLConnectionSocketFactory.ALLOW_ALL_HOSTNAME_VERIFIER
spring.bboss.default.http.hostnameVerifier =
#每隔多少毫秒校验空闲connection，自动释放无效链接
# -1 或者0不检查
spring.bboss.default.http.validateAfterInactivity=2000
# 每次获取connection时校验连接，true，校验，false不校验，有性能开销，推荐采用
# validateAfterInactivity来控制连接是否有效
# 默认值false
spring.bboss.default.http.staleConnectionCheckEnabled=false
#* 自定义重试控制接口，必须实现接口方法
#* public interface CustomHttpRequestRetryHandler  {
#* 	public boolean retryRequest(IOException exception, int executionCount, HttpContext context,ClientConfiguration configuration);
#* }
#* 方法返回true，进行重试，false不重试
spring.bboss.default.http.customHttpRequestRetryHandler=org.frameworkset.spi.remote.http.ConnectionResetHttpRequestRetryHandler

# 服务代理配置
# 服务全认证账号配置

spring.bboss.default.http.authAccount=elastic
spring.bboss.default.http.authPassword=changeme
# ha proxy 集群负载均衡地址配置，多个地址用逗号分隔
#spring.bboss.default.http.hosts=192.168.137.1:808,192.168.137.1:809,192.168.137.1:810
spring.bboss.default.http.hosts=127.0.0.1:8082
# 健康检查服务
spring.bboss.default.http.health=/
spring.bboss.default.http.healthCheckInterval=1000
# 服务地址自动发现功能
#spring.bboss.default.http.discoverService.serviceClass=com.test.DiscoverService
# 定时运行服务发现方法时间间隔，单位：毫秒，默认10秒
spring.bboss.default.http.discoverService.interval=10000

# handleNullOrEmptyHostsByDiscovery
#false，忽略对返回的null或者空的hosts进行处理
#true，要对null或者空的hosts进行处理，这样会导致所有的地址不可用
spring.bboss.default.http.discoverService.handleNullOrEmptyHostsByDiscovery=false

# 数据库数据源配置
spring.bboss.default.db.name = firstds
spring.bboss.default.db.user = root
spring.bboss.default.db.password = 123456
spring.bboss.default.db.driver = com.mysql.jdbc.Driver
spring.bboss.default.db.url = jdbc:mysql://192.168.137.1:3306/mysql
spring.bboss.default.db.usePool = true
spring.bboss.default.db.validateSQL = select 1




##second es client http服务配置
spring.bboss.second.http.name=second
spring.bboss.second.http.timeoutConnection = 5000
spring.bboss.second.http.timeoutSocket = 5000
spring.bboss.second.http.connectionRequestTimeout=5000
spring.bboss.second.http.retryTime = 1
spring.bboss.second.http.maxLineLength = -1
spring.bboss.second.http.maxHeaderCount = 200
spring.bboss.second.http.maxTotal = 400
spring.bboss.second.http.secondMaxPerRoute = 200
spring.bboss.second.http.soReuseAddress = false
spring.bboss.second.http.soKeepAlive = false
spring.bboss.second.http.timeToLive = 3600000
spring.bboss.second.http.keepAlive = 3600000
spring.bboss.second.http.keystore =
spring.bboss.second.http.keyPassword =
# ssl 主机名称校验，是否采用second配置，
# 如果指定为second，就采用secondHostnameVerifier,否则采用 SSLConnectionSocketFactory.ALLOW_ALL_HOSTNAME_VERIFIER
spring.bboss.second.http.hostnameVerifier =
#每隔多少毫秒校验空闲connection，自动释放无效链接
# -1 或者0不检查
spring.bboss.second.http.validateAfterInactivity=2000
# 每次获取connection时校验连接，true，校验，false不校验，有性能开销，推荐采用
# validateAfterInactivity来控制连接是否有效
# 默认值false
spring.bboss.second.http.staleConnectionCheckEnabled=false
#* 自定义重试控制接口，必须实现接口方法
#* public interface CustomHttpRequestRetryHandler  {
#* 	public boolean retryRequest(IOException exception, int executionCount, HttpContext context,ClientConfiguration configuration);
#* }
#* 方法返回true，进行重试，false不重试
spring.bboss.second.http.customHttpRequestRetryHandler=org.frameworkset.spi.remote.http.ConnectionResetHttpRequestRetryHandler

# 服务代理配置
# 服务全认证账号配置

spring.bboss.second.http.authAccount=elastic
spring.bboss.second.http.authPassword=changeme
# ha proxy 集群负载均衡地址配置，多个地址用逗号分隔
#spring.bboss.second.http.hosts=192.168.137.1:808,192.168.137.1:809,192.168.137.1:810
spring.bboss.second.http.hosts=127.0.0.1:8082
# 健康检查服务
spring.bboss.second.http.health=/
spring.bboss.second.http.healthCheckInterval=1000
# 服务地址自动发现功能
#spring.bboss.second.http.discoverService.serviceClass=com.test.DiscoverService
# 定时运行服务发现方法时间间隔，单位：毫秒，默认10秒
spring.bboss.second.http.discoverService.interval=10000

# handleNullOrEmptyHostsByDiscovery
#false，忽略对返回的null或者空的hosts进行处理
#true，要对null或者空的hosts进行处理，这样会导致所有的地址不可用
spring.bboss.second.http.discoverService.handleNullOrEmptyHostsByDiscovery=false

# 数据库数据源配置
spring.bboss.second.db.name = secondds
spring.bboss.second.db.user = root
spring.bboss.second.db.password = 123456
spring.bboss.second.db.driver = com.mysql.jdbc.Driver
spring.bboss.second.db.url = jdbc:mysql://101.13.11.117:3306/mysql
spring.bboss.second.db.usePool = true
spring.bboss.second.db.validateSQL = select 1


```

服务调用实例：

```java
/*
 * Copyright 1999-2018 Alibaba Group Holding Ltd.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *      http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
package com.frameworkset.sqlexecutor;


import com.frameworkset.common.poolman.SQLExecutor;
import com.frameworkset.util.SimpleStringUtil;
import org.frameworkset.spi.boot.BBossStarter;
import org.frameworkset.spi.remote.http.HttpRequestProxy;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.junit4.SpringRunner;

import java.util.HashMap;
import java.util.List;
import java.util.Map;

/**
 * testCase必须和spring boot application启动类在同一个包路径下面，否则会报错：
 * java.lang.IllegalStateException: Unable to find a @SpringBootConfiguration, you need to use @Context
 * 多集群演示功能测试用例，spring boot配置项以spring.bboss.集群名称开头，例如：
 * spring.bboss.db.firstds
 * spring.bboss.db.secondds
 *  spring.bboss.http.default
 *  spring.bboss.http.second
 * 两个集群通过  com.frameworkset.sqlexecutor.MultiSTartConfigurer
 * 对应的配置文件为application-multi.properties文件
 * @author yinbp [122054810@qq.com]
 */
@RunWith(SpringRunner.class)
@SpringBootTest

@ActiveProfiles("multi")
public class MultiBBossStartersTestCase {
	@Autowired
	private BBossStarter bbossStarterDefault;
	private static Logger logger = LoggerFactory.getLogger(MultiBBossStartersTestCase.class);
    @Test
    public void testMultiBBossESStarterDefault() throws Exception {
		Map params = new HashMap();
		params.put("testp","aaaaa");
		params.put("dff","zzzz");
		List<Map> datas = HttpRequestProxy.httpPostForList("default","/demoproject/file/getUserInfo.page",params,Map.class);
		logger.info(SimpleStringUtil.object2json(datas));
    }

	@Test
	public void testMultiBBossESStarterSecond() throws Exception {
		Map params = new HashMap();
		params.put("testp","aaaaa");
		params.put("dff","zzzz");
		List<Map> datas = HttpRequestProxy.sendJsonBodyForList("second",params,"/demoproject/file/getUserInfo.page",Map.class);
		logger.info(SimpleStringUtil.object2json(datas));
	}

	@Test
	public void testFirstQuery() throws Exception {

		List<Map> datas = SQLExecutor.queryListWithDBName(Map.class,"firstds","select * from user");
		logger.info(SimpleStringUtil.object2json(datas));
	}

	@Test
	public void testSecondQuery() throws Exception {

		List<Map> datas = SQLExecutor.queryListWithDBName(Map.class,"secondds","select * from user");
		logger.info(SimpleStringUtil.object2json(datas));
	}
}

```

关键代码，需要在组件中导入starter组件：

```java
	@Autowired
	private BBossStarter bbossStarterDefault;
```

### 3.2.7 failAllContinue配置
failAllContinue配置
如果所有节点都被标记为不可用时，可以通过控制开关设置返回故障节点用于处理请求，如果请求能够被正常处理则将节点标记为正常节点 默认值true 非spring boot项目配置

     http.failAllContinue = true
spring boot配置项

     spring.bboss.http.failAllContinue = true



## 3.3 http协议配置

### 3.3.1 连接池数量配置

 \## 总共允许的最大连接数:节点数n x defaultMaxPerRoute

http.maxTotal = 600

\## 每个地址允许的最大连接数

http.defaultMaxPerRoute = 200

### 3.3.2 重试机制配置

http.automaticRetriesDisabled 为true时，关闭重试机制，不会进行重试，为false时，根据以下逻辑进行处理，默认值false。

1、如果未通过http.customHttpRequestRetryHandler配置自定义重试机制，则按照默认机制进行重试。

2、如果通过http.customHttpRequestRetryHandler配置了自定义重试机制，自定义重试判断逻辑 ，指定哪些场景下需要进行重试：

```properties
#* 自定义重试控制接口，必须实现接口方法
#* public interface CustomHttpRequestRetryHandler  {
#*     public boolean retryRequest(IOException exception, int executionCount, HttpContext context,ClientConfiguration configuration);
#* }
#* 方法返回true，进行重试，false不重试
# http.customHttpRequestRetryHandler=org.frameworkset.spi.remote.http.DefaultHttpRequestRetryHandler
```

配置重试控制组件示例：

```
http.customHttpRequestRetryHandler=org.frameworkset.spi.remote.http.ConnectionResetHttpRequestRetryHandler
```

重试次数配置

1）如果http.retryTime大于0则重试http.retryTime指定的次数，例如http.retryTime = 5就重试5次

2）如果http.retryTime<=0，则采用httpclient默认3次进行重试。

重试时间间隔

通过http.retryInterval指定重试时间间隔（单位：毫秒）,大于0时，每次等待对应的时间后再重试，否则直接重试。

### 3.3.3 保活机制配置

- 推荐配置

validateAfterInactivity 单位：毫秒，当获取连接时，判断连接是否已经空闲了validateAfterInactivity对应的时间，如果是则对连接进行有效性校验，无效链接直接清理掉，>0起作用，默认值 -1

http.validateAfterInactivity=2000

获取连接时校验链接存活时间，超过timeToLive对应的时间则销毁链接

http.timeToLive=3600000 单位毫秒



### 3.3.4 超时时间配置

网络超时时间配置

```properties
#建立连接超时时间，单位：毫秒
http.timeoutConnection = 10000
#socket通讯超时时间，如果在通讯过程中出现sockertimeout异常，可以适当调整timeoutSocket参数值，单位：毫秒
http.timeoutSocket = 50000

```


申请连接超时时间，设置为0不超时，单位：毫秒

```properties
http.connectionRequestTimeout=10000
```



### **3.3.5 https协议配置**

如果开启了Elasticsearch https协议，则需要在elasticsearch地址中添加https://协议头，

7.3.4及以下的版本还需设置elasticsearch.useHttps为true

```properties
#7.3.4及以下的版本需设置useHttps
#elasticsearch.useHttps=true
elasticsearch.rest.hostNames=https://10.180.211.27:9280,https://10.180.211.27:9281,https://10.180.211.27:9282
```

spring boot对应的配置：

```properties
#7.3.4及以下的版本还需设置useHttps
#spring.elasticsearch.bboss.elasticsearch.useHttps=true
spring.elasticsearch.bboss.elasticsearch.rest.hostNames=https://10.180.211.27:9280,https://10.180.211.27:9281,https://10.180.211.27:9282
```

Elasticsearch 启用https协议后，如果不想在客户端使用ssl证书则不需要进行ssl证书配置，如果需要使用ssl证书，bboss支持以下六种方式配置ssl证书参数。

如果是spring boot项目，在对应的参数名称添加前缀即可：spring.elasticsearch.bboss.

#### 1 Using PEM certificates

| 参数名称                | 说明                                               |
| ----------------------- | -------------------------------------------------- |
| http.pemCert            | pem证书路径，String                                |
| http.pemtrustedCA       | trustedHTTPCertificates证书路径，String            |
| http.supportedProtocols | ssl协议版本，String，默认值：TLSv1.2,TLSv1.1,TLSv1 |
| http.pemkeyPassword     | 私钥pem证书口令，String                            |
| http.pemKey             | 私钥pem证书路径，String                            |

配置示例（search guard）：

```properties
# Using PEM certificates
http.pemCert = D:/workspace/bbossesdemo/eshelloword-booter/src/main/resources/sgadmin.crtfull.pem
http.pemtrustedCA = D:/workspace/bbossesdemo/eshelloword-booter/src/main/resources/chain-ca.pem
http.pemKey = D:/workspace/bbossesdemo/eshelloword-booter/src/main/resources/sgadmin.key.pem
http.pemkeyPassword = 7240a0366eb6a764103e
```

#### 2 Using the keystore and truststore file（JKS）

| 参数名称                | 说明                                                     |
| ----------------------- | -------------------------------------------------------- |
| http.keystoreAlias      | 可选，String                                             |
| http.trustAlias         | 可选，String                                             |
| http.supportedProtocols | 可选，ssl协议版本，String，默认值：TLSv1.2,TLSv1.1,TLSv1 |
| http.truststore         | truststore证书文件路径，证书类型为JKS                    |
| http.trustPassword      | truststore证书口令，String                               |
| http.keystore           | keystore证书路径，证书类型为JKS                          |
| http.keyPassword        | keystore证书口令                                         |

配置示例（search guard）：

```properties
# Using the keystore- and truststore file
 http.keystore = D:/workspace/bbossesdemo/eshelloword-booter/src/main/resources/sgadmin-keystore.jks
 http.keyPassword = 7240a0366eb6a764103e
 http.truststore = D:/workspace/bbossesdemo/eshelloword-booter/src/main/resources/truststore.jks
 http.trustPassword = 6aa4bd79096852203a5b
```

#### 3 Using the keystore 

| 参数名称                | 说明                                                     |
| ----------------------- | -------------------------------------------------------- |
| http.supportedProtocols | ssl协议版本，可选，String，默认值：TLSv1.2,TLSv1.1,TLSv1 |
| http.keystore           | keystore证书路径，证书类型为JKS                          |
| http.keyPassword        | keystore证书口令                                         |

配置示例：


```properties
# Using the keystore file
 http.keystore = D:/workspace/bbossesdemo/eshelloword-booter/src/main/resources/sgadmin-keystore.jks
 http.keyPassword = 7240a0366eb6a764103e
 
```

#### 4 Using the crt文件

| 参数名称     | 说明                |
| ------------ | ------------------- |
| http.pemCert | pem证书路径，String |

配置示例：


```properties
# Using the crt file
 http.pemCert = /path/to/ca.crt
 
```

#### 5 Using the truststore文件

| 参数名称           | 说明                                            |
| ------------------ | ----------------------------------------------- |
| http.truststore    | truststore证书文件路径，证书类型为pkcs12或者JKS |
| http.trustPassword | truststore证书口令，可选项                      |

配置示例：


```properties
# Using the crt file
 http.truststore = /path/to/truststore.p12
 # 可选项
 http.trustPassword = 6aa4bd79096852203a5b
 
```

#### 6 Using the keystore and truststore file（pkcs12）

| 参数名称           | 说明                                     |
| ------------------ | ---------------------------------------- |
| http.truststore    | truststore证书文件路径，证书类型为pkcs12 |
| http.trustPassword | truststore证书口令，可选项               |
| http.keystore      | keystore证书路径，证书类型为pkcs12       |
| http.keyPassword   | keystore证书口令                         |

配置示例：


```properties
# Using the truststore file
 http.truststore = /path/to/your/truststore.p12
 # 可选项
 http.trustPassword = 6aa4bd79096852203a5b
 
 # Using the crt file
 http.keystore = /path/to/your/keystore.p12
 # 可选项
 http.keyPassword = 6aa4bd79096852203a5b
 
```

### 3.3.6 http代理配置

http proxy支持，相关配置如下：

```properties
    openai.http.proxyHost = 127.0.0.1  # 代理主机(必填)
    openai.http.proxyPort = 7897  # 代理端口(必填)
    openai.http.proxyProtocol = http  # 代理协议 (可选)   
    openai.http.proxyUser = admin  # 代理用户 (可选)   
    openai.http.proxyPassword = admin  # 代理口令 (可选)   
```

### 3.3.7 服务扩展参数配置

服务组增加扩展属性配置和解析机制，Map<String, String> extendConfigs，使用示例：

飞书Mcp服务配置

```properties
    feishumcp.http.hosts=https://mcp.feishu.cn
    feishumcp.http.authorTokenFunction = org.frameworkset.spi.ai.mcp.feishu.FeishuMCPAuthorTokenFunction
   # 剩余有效期小于 30 分钟时，调用本接口会返回一个新的 tenant_access_token，这会同时存在两个有效的 tenant_access_token。
# 剩余有效期大于等于 30 分钟时，调用本接口会返回原有的 tenant_access_token
feishumcp.http.authorTokenExpiredTime = 1500000
    feishumcp.http.extendConfigs.tools = search-user,get-user,fetch-file,search-doc,create-doc,fetch-doc,update-doc,list-docs,get-comments,add-comments
    feishumcp.http.extendConfigs.appId = cli_a9d4789cd0
    feishumcp.http.extendConfigs.appSecret = gIhy0EbVpNMKMnYCJs
```

代码中获取扩展参数：

```java
ClientConfiguration clientConfiguration 。。。

  String appId = clientConfiguration.getExtendConfig("appId");           

 String appSecret = clientConfiguration.getExtendConfig("appSecret");
```



# 4 使用负载均衡器调用服务

HttpRequestProxy组件提供了非常丰富的服务调用API，可以去查看对应的api了解。

## 4.1 一个简单的案例

使用负载均衡器调用服务，在指定服务集群组report调用rest服务/testBBossIndexCrud,返回json字符串报文，通过循环调用，测试负载均衡机制

```java
@Test
   public void testGet(){
      String data = HttpRequestProxy.httpGetforString("report","/testBBossIndexCrud");
      System.out.println(data);
      do {
         try {
            data = HttpRequestProxy.httpGetforString("report","/testBBossIndexCrud");
         } catch (Exception e) {
            e.printStackTrace();
         }
         try {
            Thread.sleep(3000l);
         } catch (Exception e) {
            break;
         }
         try {
            data = HttpRequestProxy.httpGetforString("report","/testBBossIndexCrud");
         } catch (Exception e) {
            e.printStackTrace();
         }
         try {
            data = HttpRequestProxy.httpGetforString("report","/testBBossIndexCrud");
         } catch (Exception e) {
            e.printStackTrace();
         }
//       break;
      }
      while(true);
   }

 @Test
    public void testGetPost(){
        Map params = new LinkedHashMap();
        params.put("name",java.net.URLEncoder.encode("大河"));//get请求中文字符要进行编码处理
        params.put("age",20);
        params.put("birthDay",new Date());

        String data = HttpRequestProxy.httpGetforStringWithParams("/demoproject/examples/sayHelloBeanHttp.page",params);
        logger.info(data);


        ExampleBean exampleBean = HttpRequestProxy.httpGetforObjectWithParams("/demoproject/examples/sayHelloBeanHttp.page",params,ExampleBean.class);
        logger.info(SimpleStringUtil.object2json(exampleBean));
        params.put("name","大河");//post请求中文字符无需编码处理
        data = HttpRequestProxy.httpPostforStringWithParams("/demoproject/examples/sayHelloBeanHttp.page",params);
        logger.info(data);
        exampleBean = HttpRequestProxy.httpPostForObject("/demoproject/examples/sayHelloBeanHttp.page",params,ExampleBean.class);
        logger.info(SimpleStringUtil.object2json(exampleBean));


        data = HttpRequestProxy.httpGetforStringWithParams("/demoproject/examples/sayHelloBeanHttp.page",params);
        logger.info(data);


        exampleBean.setName(java.net.URLEncoder.encode("大河"));
        exampleBean = HttpRequestProxy.httpGetforObjectWithParams("/demoproject/examples/sayHelloBeanHttp.page",exampleBean,ExampleBean.class);
        logger.info(SimpleStringUtil.object2json(exampleBean));
//        params.put("name","大河");//post请求中文字符无需编码处理
        data = HttpRequestProxy.httpPostforStringWithParams("/demoproject/examples/sayHelloBeanHttp.page",exampleBean);
        logger.info(data);
        exampleBean = HttpRequestProxy.httpPostForObject("/demoproject/examples/sayHelloBeanHttp.page",exampleBean,ExampleBean.class);
        logger.info(SimpleStringUtil.object2json(exampleBean));



    }
```

## 4.2 调用服务API及示例

HttpRequestProxy.httpGetforString

HttpRequestProxy.httpXXX

HttpRequestProxy.sendXXX

提供了两套方法：一套方法是带服务组名称的方法，一套方法是不带服务组名称的方法（默认default服务组）

服务地址都是相对地址，例如：/testBBossIndexCrud，最终地址会被解析为

http://ip:port/testBBossIndexCrud 或者 https://ip:port/testBBossIndexCrud

默认服务组示例

```java
//以get方式发送请求
String data = HttpRequestProxy.httpGetforString("/testBBossIndexCrud");
//以get方式发送请求,将返回的json数据封装为AgentRule对象
AgentRule agentRule = HttpRequestProxy.httpGetforObject("/testBBossIndexCrud?id=1",AgentRule.class);
//以RequestBody方式，将params对象转换为json报文post方式推送到服务端，将相应json报文转换为AgentRule对象返回
AgentRule agentRule = HttpRequestProxy.sendJsonBody( params, "/testBBossIndexCrud",AgentRule.class);
//以post方式发送请求,将返回的json数据封装为AgentRule对象,方法第二个参数为保存请求参数的map对象
AgentRule data = HttpRequestProxy.httpPostForObject("/testBBossIndexCrud",(Map)null,AgentRule.class);
//以post方式发送请求,将返回的json数据封装为AgentRule对象List集合,方法第二个参数为保存请求参数的map对象
				List<AgentRule> datas = HttpRequestProxy.httpPostForList("/testBBossIndexCrud",(Map)null,AgentRule.class);
//以post方式发送请求,将返回的json数据封装为AgentRule对象Set集合,方法第二个参数为保存请求参数的map对象
				Set<AgentRule> dataSet = HttpRequestProxy.httpPostForSet("/testBBossIndexCrud",(Map)null,AgentRule.class);
//以post方式发送请求,将返回的json数据封装为AgentRule对象Map集合,方法第二个参数为保存请求参数的map对象
				Map<String,AgentRule> dataMap = HttpRequestProxy.httpPostForMap("/testBBossIndexCrud",(Map)null,String.class,AgentRule.class);
```

指定服务组示例

```java
String data = HttpRequestProxy.httpGetforString("report","/testBBossIndexCrud");
AgentRule agentRule = HttpRequestProxy.httpGetforObject("report","/testBBossIndexCrud",AgentRule.class);
AgentRule agentRule = HttpRequestProxy.sendJsonBody("report", params, "/testBBossIndexCrud",AgentRule.class);

AgentRule data = HttpRequestProxy.httpPostForObject("report","/testBBossIndexCrud",(Map)null,AgentRule.class);
				List<AgentRule> datas = HttpRequestProxy.httpPostForList("report","/testBBossIndexCrud",(Map)null,AgentRule.class);
				Set<AgentRule> dataSet = HttpRequestProxy.httpPostForSet("report","/testBBossIndexCrud",(Map)null,AgentRule.class);
				Map<String,AgentRule> dataMap = HttpRequestProxy.httpPostForMap("report","/testBBossIndexCrud",(Map)null,String.class,AgentRule.class);
```



## 4.3 返回简单结果对象或者 基本数据类型

```java
@ResponseBody
public Map<String, Object> queryUrl(String isParam,String url ) {

    Map<String, Object> ajaxData = new HashMap<>();
    ajaxData.put(HNanConstant.resultCode, HNanConstant.SUCCESS);
    ajaxData.put(HNanConstant.resultInfo, "");
    Map params = new HashMap();
    params.put("isParam",isParam);
    params.put("url",url);
    try {
        //返回简单结果对象或者 基本数据类型
        String data = HttpRequestProxy.sendJsonBody(params,  "/demoproject/webpage/queryUrl.api", String.class);//返回String
        int data = HttpRequestProxy.sendJsonBody(params,  "/demoproject/webpage/queryUrl.api", int.class);//返回int
                short data = HttpRequestProxy.sendJsonBody(params,  "/demoproject/webpage/queryUrl.api", short.class);//返回short
                long data = HttpRequestProxy.sendJsonBody(params,  "/demoproject/webpage/queryUrl.api", long.class);//返回long
                float data = HttpRequestProxy.sendJsonBody(params,  "/demoproject/webpage/queryUrl.api", float.class);//返回float
                double data = HttpRequestProxy.sendJsonBody(params,  "/demoproject/webpage/queryUrl.api", double.class);//返回double
                boolean data = HttpRequestProxy.sendJsonBody(params,  "/demoproject/webpage/queryUrl.api", boolean.class);//返回boolean
        Map data = HttpRequestProxy.sendJsonBody(params,  "/demoproject/webpage/queryUrl.api", Map.class);//返回map对象
        PoBean data = HttpRequestProxy.sendJsonBody(params,  "/demoproject/webpage/queryUrl.api", PoBean.class);//返回普通java对象
        if(data != null){
            ajaxData.put("data", data);
        }
        else {
            ajaxData.put("data", url);
        }
    } catch (Exception e) {
        log.error("queryUrl error", e);
        ajaxData.put(HNanConstant.resultCode, HNanConstant.FAIL);
    }
    return ajaxData;

}
```

## 4.4 返回集合对象

可以非常方便地返回List，Set，Map集合对象

```java
public @ResponseBody
Map<String, Object> queryErrorMessage(HttpServletRequest request) {
    String param = request.getParameter("data");
    Map<String, Object> ajaxData = new HashMap<>();
    ajaxData.put(HNanConstant.resultCode, HNanConstant.SUCCESS);
    ajaxData.put(HNanConstant.resultInfo, "");
    try {
       List<ErrorInfo> result = HttpRequestProxy.sendJsonBodyForList(param, "/demoproject/webpage/queryErrorMessage.api", ErrorInfo.class);
            Set<ErrorInfo> set = HttpRequestProxy.sendJsonBodyForSet(param, "/demoproject/webpage/queryErrorMessage.api", ErrorInfo.class);
            Map<String,ErrorInfo> map = HttpRequestProxy.sendJsonBodyForMap(param, "/demoproject/webpage/queryErrorMessage.api", String.class,ErrorInfo.class);
        ajaxData.put("data", result);
    } catch (Exception e) {
        log.error("queryErrorMessage error", e);
        ajaxData.put(HNanConstant.resultCode, HNanConstant.FAIL);
    }
    return ajaxData;
}
```

## 4.5 jsonbody请求返回自定义容器泛型示例

```java
@Test
public void testSendJsonBody(){



    ExampleBean exampleBean = new ExampleBean();
    exampleBean.setName("张三");
    exampleBean.setAge(20);
    exampleBean.setBirthDay(new Date());
    CustomContainer<ExampleBean> customContainer = HttpRequestProxy.sendJsonBodyTypeObject("/demoproject/examples/sayHelloBodyHttp.page",
                                                    exampleBean,CustomContainer.class,ExampleBean.class);
    logger.info(SimpleStringUtil.object2json(customContainer));



}
```

自定义容器类CustomContainer和数据对象类ExampleBean：

```java
public class CustomContainer<T> {
    private List<T> datas;
    private String name;

    public List<T> getDatas() {
        return datas;
    }

    public void setDatas(List<T> datas) {
        this.datas = datas;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}

public class ExampleBean
{
	private String name ;

	private int age;



    private Date birthDay;
	public String getName()
	{
	
		return name;
	}

	
	public void setName(String name)
	{
	
		this.name = name;
	}

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public Date getBirthDay() {
        return birthDay;
    }

    public void setBirthDay(Date birthDay) {
        this.birthDay = birthDay;
    }

}
```

服务端实现：

```java
/**
 * http proxy request body custom container api
 * @param yourname
 * @return
 */
public @ResponseBody CustomContainer<ExampleBean> sayHelloBodyHttp( @RequestBody ExampleBean yourname)
{

    CustomContainer<ExampleBean> customContainer = new CustomContainer<>();
    List<ExampleBean> datas = new ArrayList<>();
    datas.add(yourname);
    customContainer.setDatas(datas);
    customContainer.setName("大河");
    return customContainer;
}
```



## 4.6 发送和上传文件

可以通过http proxy非常方便地实现文件上传功能，方法说明如下：

```java
//发送多个文件
//url：请求地址
//params:请求参数，可以map，或者po对象
//files：多个需上传的文件，key代码文件名称信息，File代表对应要上传的文件
public static String httpPostFileforString(String url, Object params, Map<String, File> files)
```

总之，通过HttpRequestProxy调用服务就像我们调用本地类方法一样，支持post、get、put、delete、head http请求处理方法，提供or mapping机制，可以根据实际需要使用相关api即可。

# 5.服务发现机制的两种工作模式

本文开头介绍了http负载均衡器服务发现支持从各种数据源获取和发现服务地址：

nacos，apollo，zookeeper，etcd，consul，eureka，db，其他第三方注册中心

为了支持第三方注册中心，服务发现机制的提供两种工作模式：

## 5.1 主动发现模式

bboss通过调用http.discoverService配置的服务发现方法，定时从数据库和注册中心中查询最新的服务地址数据清单，本文上面介绍的http.discoverService就是一种主动定时发现模式

## 5.2 被动发现模式

监听nacos，apollo，zookeeper，etcd，consul，eureka等配置中心中管理的服务节点地址清单数据变化，监听路由规则变化，更新本地服务器地址清单，适用于发布订阅模式,对应的api

```java
//当路由规则发生变化时，可以调用下面的api更新
HttpProxyUtil.changeRouting(String poolName,String newCurrentRounte) //切换服务组poolName对应的路由规则
//当服务节点发生变化时，可以调用下面的api更新
public static void handleDiscoverHosts(String poolName, List<HttpHost> hosts) //更新服务节点

//当路由规则和服务节点同时发生变化时，调用下面的api更新
	/**
	 *
	 * @param poolName 服务组名称
	 * @param hosts 新的主机节点信息
	 * @param newCurrentRounte 新的路由组
	 */
	public static void handleDiscoverHosts(String poolName, List<HttpHost> hosts,String newCurrentRounte)
```



被动发现模式示例代码如下：

```java
//模拟被动获取监听地址清单
List<HttpHost> hosts = new ArrayList<HttpHost>();
// https服务必须带https://协议头,例如https://192.168.137.1:808
HttpHost host = new HttpHost("192.168.137.1:808");
hosts.add(host);

   host = new HttpHost("192.168.137.1:809");
   hosts.add(host);

host = new HttpHost("192.168.137.1:810");
hosts.add(host);
//将被动获取到的地址清单加入服务地址组report中，动态节点发现
HttpProxyUtil.handleDiscoverHosts("report",hosts);

//动态路由切换

HttpProxyUtil.changeRouting(String poolName,String newCurrentRounte)
```
## 5.3 基于apollo配置中心被动发现模式示例
首先定义一个apollo 监听器
```java
package org.frameworkset.http.client;


import com.ctrip.framework.apollo.ConfigChangeListener;
import com.ctrip.framework.apollo.enums.PropertyChangeType;
import com.ctrip.framework.apollo.model.ConfigChange;
import com.ctrip.framework.apollo.model.ConfigChangeEvent;
import org.frameworkset.spi.remote.http.HttpHost;
import org.frameworkset.spi.remote.http.proxy.HttpProxyUtil;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.util.ArrayList;
import java.util.List;

/**
 * <p>Description: </p>
 * <p></p>
 * <p>Copyright (c) 2020</p>
 * @Date 2020/8/2 20:07
 * @author biaoping.yin
 * @version 1.0
 */
public class AddressConfigChangeListener implements ConfigChangeListener {
	private static Logger logger = LoggerFactory.getLogger(AddressConfigChangeListener.class);
	private void handleDiscoverHosts(String _hosts,String poolName){
		if(_hosts != null && !_hosts.equals("")){
			String[] hosts = _hosts.split(",");
			List<HttpHost> httpHosts = new ArrayList<HttpHost>();
			HttpHost host = null;
			for(int i = 0; i < hosts.length; i ++){
				host = new HttpHost(hosts[i]);
				httpHosts.add(host);
			}
			//将被动获取到的地址清单加入服务地址组report中
			HttpProxyUtil.handleDiscoverHosts(poolName,httpHosts);
		}
	}
	/**
	 * //模拟被动获取监听地址清单
	 * List<HttpHost> hosts = new ArrayList<HttpHost>();
	 * // https服务必须带https://协议头,例如https://192.168.137.1:808
	 * HttpHost host = new HttpHost("192.168.137.1:808");
	 * hosts.add(host);
	 *
	 *    host = new HttpHost("192.168.137.1:809");
	 *    hosts.add(host);
	 *
	 * host = new HttpHost("192.168.137.1:810");
	 * hosts.add(host);
	 * //将被动获取到的地址清单加入服务地址组report中
	 * HttpProxyUtil.handleDiscoverHosts("schedule",hosts);
	 */
	public void onChange(ConfigChangeEvent changeEvent) {
		logger.info("Changes for namespace {}", changeEvent.getNamespace());
		ConfigChange change = null;
		for (String key : changeEvent.changedKeys()) {
			if(key.equals("schedule.http.hosts")){//schedule集群
				change = changeEvent.getChange(key);
				logger.info("Found change - key: {}, oldValue: {}, newValue: {}, changeType: {}", change.getPropertyName(), change.getOldValue(), change.getNewValue(), change.getChangeType());
				if(change.getChangeType() == PropertyChangeType.MODIFIED) {
					String _hosts = change.getNewValue();
					handleDiscoverHosts(_hosts, "schedule");
				}

			}
			else if(key.equals("http.hosts")){//default集群
				change = changeEvent.getChange(key);
				logger.info("Found change - key: {}, oldValue: {}, newValue: {}, changeType: {}", change.getPropertyName(), change.getOldValue(), change.getNewValue(), change.getChangeType());
				if(change.getChangeType() == PropertyChangeType.MODIFIED) {
					String _hosts = change.getNewValue();
					handleDiscoverHosts(_hosts, "default");
				}


			}

		}
	}
}
```
从apollo加载配置启动http proxy：
```java
    @Before
	public void startPool(){
//		HttpRequestProxy.startHttpPools("application.properties");
		/**
         * 从apollo加载配置启动http proxy：
		 * 配置了两个连接池：default,schedule
         * apollo namespace:  application
         * 服务地址变化发现监听器： org.frameworkset.http.client.AddressConfigChangeListener
		 */

		HttpRequestProxy.startHttpPoolsFromApollo("application","org.frameworkset.http.client.AddressConfigChangeListener");
	}
	@Test
	public void testGet(){
		String data = null;
		try {
            //服务调用
			data = HttpRequestProxy.httpGetforString("schedule", "/testBBossIndexCrud");
		}
		catch (Exception e){
			e.printStackTrace();
		}
		System.out.println(data);
		do {
			try {
				data = HttpRequestProxy.httpGetforString("schedule","/testBBossIndexCrud");
			} catch (Exception e) {
				e.printStackTrace();
			}
			try {
				Thread.sleep(3000l);
			} catch (Exception e) {
				break;
			}

		}
		while(true);
	}
```
Apollo配置使用参考文档：<https://esdoc.bbossgroups.com/#/apollo-config>

直接调用http proxy api监听路由变化和节点变化

```java
       /**
       * 1.服务健康检查
       * 2.服务负载均衡
       * 3.服务容灾故障恢复
       * 4.服务自动发现（apollo，zk，etcd，consul，eureka，db，其他第三方注册中心）
       * 配置了两个连接池：default,report
       * 本示例演示基于apollo提供配置管理、服务自动发现以及灰度/生产，主备切换功能
       */


      HttpRequestProxy.startHttpPoolsFromApolloAwaredChange("application");
```
## 5.4 基于nacos配置中心被动发现模式示例
参考章节：** 3.1.1 小节4）加载nacos配置启动httpproxy**
# 6.主备和异地灾备配置和服务发现

主备和异地灾备配置和服务发现

地址格式配置，其中routing标识服务地址或者路由标记

ip:port|routing

例如：

```properties
#指定了每个地址对应的地区信息，可以按照地区信息进行路由，多个地址用逗号分隔
http.hosts=192.168.137.1:808|beijing,192.168.137.1:809|beijing,192.168.137.1:810|shanghai
```

指定beijing地区路由信息或者主节点标识信息

```properties
# 指定本地区信息，系统按地区部署时，指定地区信息，
# 不同的地区请求只路由到本地区（beijing）对应的服务器，shanghai的服务器作为backup服务器，
# 当本地(beijing)的服务器都不可用时，才将请求转发到可用的上海服务器
http.routing=beijing
```

指定shanghai地区路由信息或者主节点标识信息

```properties
# 指定本地区信息，系统按地区部署时，指定地区信息，
# 不同的地区请求只路由到本地区（shanghai）对应的服务器，beijing的服务器作为backup服务器，
# 当本地(shanghai)的服务器都不可用时，才将请求转发到可用的beijing服务器
http.routing=shanghai
```

为了避免配置文件混乱，可以将http.routing对应的值做成环境变量，配置文件中只需要引用环境变量名称即可：

```properties
http.routing=#[area]
#bboss支持混合模式的变量和常量拼接，例如
#http.routing=#[county]aaac#[area]
```

这样我们在os(linux,unix,windows)中配置名称为area的环境变量即可。

带路由信息的服务发现机制：可以动态变化服务地址的routing信息

```java
package org.frameworkset.http.client;


import org.frameworkset.spi.assemble.GetProperties;
import org.frameworkset.spi.remote.http.ClientConfiguration;
import org.frameworkset.spi.remote.http.HttpHost;
import org.frameworkset.spi.remote.http.proxy.HttpHostDiscover;
import org.frameworkset.spi.remote.http.proxy.HttpServiceHostsConfig;

import java.util.ArrayList;
import java.util.List;

public class DemoHttpHostDiscover extends HttpHostDiscover {
	private int count = 0;
	@Override
	protected List<HttpHost> discover(HttpServiceHostsConfig httpServiceHostsConfig,
									  ClientConfiguration configuration,
									  GetProperties context) {

		List<HttpHost> hosts = new ArrayList<HttpHost>();
		HttpHost host = new HttpHost("192.168.137.1:808|beijing");
		hosts.add(host);
		if(count != 2) {//模拟添加和去除节点
			host = new HttpHost("192.168.137.1:809|beijing");
			hosts.add(host);
		}
		else{
			System.out.println("aa");
		}
        //可以动态变化服务地址的routing信息，模拟改变路由信息
		if(count > 10 && count < 15) {
			host = new HttpHost("192.168.137.1:810|beijing");
		}
		else{
			host = new HttpHost("192.168.137.1:810|shanghai");
		}
		hosts.add(host);
		count ++;
		return hosts;
	}
    /**
	 * 返回null或者false，忽略对返回的null或者空的hosts进行处理；
	 * 返回true，要对null或者空的hosts进行处理，这样会导致所有的地址不可用
	 *
	 * @return 默认返回null
	 */
	protected Boolean handleNullOrEmptyHostsByDiscovery(){
		return null;
	}
}

```

# 7.健康检查服务

可以通过http.health属性指定健康检查服务，服务为相对地址，不需要指定ip和端口，例如：

- 设置默认集群组健康服务

```java
configs.put("http.health","/health.html");//health监控检查地址，不配置将不会启动健康检查机
```

- 设置特定集群组健康服务

```java
configs.put("report.http.health","/health.html");//health监控检查地址不配置将不会启动健康检查机
```
- 健康检查服务开启条件
http.healthCheckInterval必须大于0，单位毫秒，默认值-1,设置示例：
http.healthCheckInterval=1000
同时必须设置http.health健康检查服务，例如：
http.health=/health.html

**bboss以get方式发送http.health对应的健康检查服务请求，健康检查服务只需要响应状态码为200-300即认为服务节点健康可用**。

health参数配置服务故障节点健康检查服务地址，在节点不可用的情况下，不会将后续请求交给故障节点处理，同时通过健康检查服务定时探测服务故障节点是否可用，如果可用就可以继续接收请求，否则只会把请求交给其他可用节点处理，如果没有一个可用节点，则根据[failAllContinue配置](https://esdoc.bbossgroups.com/#/httpproxy?id=_326-failallcontinue%e9%85%8d%e7%bd%ae)来决定是否继续将请求发往故障节点，还是熔断服务，[failAllContinue为true继续发请求，false熔断请求，直到有可用节点。

# 8.安全认证

bboss支持http basic认证和Kerberos认证，亦可以通过添加header参数实现jwt token认证机制。

## 8.1 basic认证

http basic认证机制设置

```properties
# 服务全认证账号配置
schedule.http.authAccount=elastic
schedule.http.authPassword=changeme
```

默认采用http client的http basicauth securit 插件进行初始化加载账号口令，但是某些情况会导致http basic security机制不能正常工作：

1）http服务端对安全认证的实现不是很规范

2）某些通过http代理映射端口转发请求的情况

一旦出现上述两种情况或者其他导致http basic security机制不能正常工作的情况，可以通过以下设置解决问题：

```properties
schedule.http.backoffAuth=true ##特定的服务组schedule
default.http.backoffAuth=true ##默认服务组
http.backoffAuth=true ##默认服务组
```

http.backoffAuth为true时，将直接采用添加认证头的方式设置http认证口令和账号，从而规避解决上述问题。spring boot项目只需要在http.backoffAuth前面加上特定的spring boot配置前缀即可。

jwt token认证设置，直接申请jwt token，并经token设置到http header中，模拟token有效期管理的组件(可以根据实际场景调整)：[TokenManger](https://gitee.com/bboss/bboss-datatran-demo/blob/main/src/main/java/org/frameworkset/datatran/imp/TokenManager.java)

```java
//判断服务token是否过期，如果过期则需要重新调用token服务申请token
			TokenInfo tokenInfo = tokenManager.getTokenInfo();
			String token = "Bearer " + tokenInfo.getAccess_token();//"Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJqdGkiOiJkZWZhdWx0XzYxNTE4YjlmM2UyYmM3LjEzMDI5OTkxIiwiaWF0IjoxNjMyNzM0MTExLCJuYmYiOjE2MzI3MzQxMTEsImV4cCI6MTYzMjc0MTMxMSwiZGV2aWNlX2lkIjoiYXBwMDMwMDAwMDAwMDAwMSIsImFwcF9pZCI6ImFwcDAzIiwidXVpZCI6ImFkZmRhZmFkZmFkc2ZlMzQxMzJmZHNhZHNmYWRzZiIsInNlY3JldCI6ImFwcDAzMVEyVzNFd29ybGQxMzU3OVBhc3NBU0RGIiwiaXNzdWVfdGltZSI6MTYzMjczNDExMSwiand0X3NjZW5lIjoiZGVmYXVsdCJ9.mSl-JBUV7gTUapn9yV-VLfoU7dm-gxC7pON62DnD-9c";
			Map<String,String> headers = new LinkedHashMap<>();
			
			headers.put("Authorization",token);
			Map datas = HttpRequestProxy.sendJsonBody("jwtservice",params,"/api/queryUsers.api", headers,Map.class);
```

ssl证书配置，参考文档：[设置ssl证书](https://esdoc.bbossgroups.com/#/development?id=_265-https%e5%8d%8f%e8%ae%ae%e9%85%8d%e7%bd%ae)

## 8.2 Kerberos认证

对接开启Kerberos认证的服务时，需要额外添加Kerberos认证相关的参数，bboss支持三种Kerberos认证模式：

- 参数配置模式
- jaas配置模式
- ServerRealm模式

### 8.2.1 参数配置模式

```properties
# 服务kerberos安全认证配置
http.kerberos.principal=elastic/admin@BBOSSGROUPS.COM
http.kerberos.keytab=C:/environment/es/8.13.2/elasticsearch-8.13.2/config/elastic.keytab
http.kerberos.krb5Location=C:/environment/es/8.13.2/elasticsearch-8.13.2/config/krb5.conf
http.kerberos.loginContextName=Krb5Login
http.kerberos.useTicketCache=false
 
#Krb5 in GSS API needs to be refreshed so it does not throw the error
#Specified version of key is not available
http.kerberos.refreshKrb5Config=true

http.kerberos.storeKey=true
http.kerberos.doNotPrompt=true
http.kerberos.isInitiator=true
http.kerberos.debug=false
#可选参数
http.kerberos.useSubjectCredsOnly=false
```

其中http.kerberos.principal、http.kerberos.keytab和http.kerberos.krb5Location是必填项；http.kerberos.loginContextName（可选项）的默认值为Krb5Login

如果是不同的服务组，则在每个参数前面加上服务组名称即可

配置参考用例：[application.kerberos.properties](https://gitee.com/bboss/bboss-http/blob/kerberos/resources/application.kerberos.properties)

### 8.2.2 jaas配置模式

```properties
# 服务kerberos安全认证配置
http.kerberos.loginConfig=C:/environment/es/8.13.2/elasticsearch-8.13.2/config/jaas.conf
http.kerberos.krb5Location=C:/environment/es/8.13.2/elasticsearch-8.13.2/config/krb5.conf
http.kerberos.loginContextName=Krb5Login
http.kerberos.debug=false
#可选参数
http.kerberos.useSubjectCredsOnly=false
```

其中http.kerberos.loginConfig和http.kerberos.krb5Location为必填项；http.kerberos.loginContextName（可选项）的默认值为Krb5Login，loginContextName的值必须与jaas.conf中的登录模块配置名称保持一致：

```properties
Krb5Login { #---Krb5Login与loginContextName配置保持一致
  com.sun.security.auth.module.Krb5LoginModule required
  useKeyTab=true
  keyTab="C:/environment/es/8.13.2/elasticsearch-8.13.2/config/elastic.keytab"
  principal="elastic/admin@BBOSSGROUPS.COM"
  useTicketCache=false
  storeKey=true
  debug=false;
};
```

如果是不同的http服务组，则在每个参数前面加上服务组名称即可。

Kerberos配置加载和http服务调用案例：

https://gitee.com/bboss/bboss-http/blob/master/test/org/frameworkset/http/client/StartKerberosHttpPoolFromFile.java

### 8.2.3 ServerRealm模式

可以结合前面两种模式参数（任意一种）的基础上，增加以下参数实现ServerRealm模式Kerberos认证：

```properties
#http.kerberos.serverRealmPath = /elasticsearch/serverrealm?appName=Krb5Login
#直接指定获取ServerRealm的http/https restful服务地址，生产环境建议使用，需由服务端提供的免鉴权免认证服务
http.kerberos.serverRealmPath = /elasticsearch/serverrealm
#直接指定ServerRealm，生产环境不建议
http.kerberos.serverRealm = elasticsearch/hadoop.bbossgroups.com@BBOSSGROUPS.COM
#可选参数，支持get和post两种，默认为get
http.kerberos.serverRealmHttpMethod=get
```

如果配置了serverRealm，serverRealmPath参数就被忽略。serverRealmPath服务为http/https restful类型服务相对地址，需由服务端提供的免鉴权免认证服务，要求直接返回serverRealm，不能返回其他格式数据。

另外可以指定获取serverRealm的其他参数，由于服务端判断不同客户端身份返回相应的serverRealm，serverRealmPath服务实现案例：

```java
    @RequestMap("/elasticsearch/serverrealm")
	public @ResponseBody String serverrealm(String appName){
//        return "BBOSSGROUPS.COM";
        return "elasticsearch/hadoop.bbossgroups.com@BBOSSGROUPS.COM";
    }
```

## 8.3 apiKey和secret认证配置

如果服务端启用了apiKey和secret安全认证，那么通过下面两个属性配置apiKeyId和apiKeySecret：

```properties
   #基于apiKeyId和apiKeySecret认证配置（主要用于Elasticsearch认证）
   http.apiKeyId = aaaa
   http.apiKeySecret = bbbbbb
```

## 8.4 apiKey认证配置

如果服务端启用了apiKeyt安全认证，那么配置apiKeyId：

```properties
   #基于apiKeyId认证配置（主要用于各种大模型服务对接认证）
   http.apiKeyId = aaaa
```

## 8.5 有效期动态token认证

动态有效期令牌认证功能，可定期更新快失效令牌，已应用于飞书token认证机制

飞书Mcp服务配置
```properties
    feishumcp.http.hosts=https://mcp.feishu.cn
    feishumcp.http.authorTokenFunction = org.frameworkset.spi.ai.mcp.feishu.FeishuMCPAuthorTokenFunction
    # 105分钟自动刷新token，飞书token有效期120分钟
    feishumcp.http.authorTokenExpiredTime = 6300000
    feishumcp.http.extendConfigs.tools = search-user,get-user,fetch-file,search-doc,create-doc,fetch-doc,update-doc,list-docs,get-comments,add-comments
    feishumcp.http.extendConfigs.appId = cli_a9d43b8789cd0
    feishumcp.http.extendConfigs.appSecret = gIhy0EbVfgQGlpNMKMnYCJs
```
飞书开放平台服务配置
```properties
feishu.http.authorTokenFunction = org.frameworkset.spi.feishu.FeishuAuthorTokenFunction
# 105分钟自动刷新token，飞书token有效期120分钟
feishu.http.authorTokenExpiredTime = 6300000
feishu.http.extendConfigs.appId = cli_a9d43b8789cd0
feishu.http.extendConfigs.appSecret = gIhy0EbVfgQGlpNMKMnYCJs
```

通过authorTokenFunction指定获取最新token函数，通过authorTokenExpiredTime指定当前令牌过期时间，要比实际过期时间小，及提前更新快过期token，避免认证失败。

authorTokenFunction实现接口：

```java
public interface AuthorTokenFunction {
    /**
     * 获取最新令牌
     * @param clientConfiguration
     * @return
     */
    String genAuthorToken(ClientConfiguration clientConfiguration);

    /**
     * 认证header参数名称，一般为Authorization，可以根据不同要求设置为其他值
     * @return
     */
    default String authorHeaderKey(){
        return "Authorization";
    }

    /**
     * 认证token前缀，一般为"Bearer "，如果不需要前缀则返回null即可
     * @return
     */
    default String authorTokenPrefix(){
        return "Bearer ";
    }
}
```

实现案例：

```java
public class FeishuAuthorTokenFunction implements AuthorTokenFunction {
    private String feishuDatasource;

    public ClientConfiguration getFeishuClientConfiguration(ClientConfiguration clientConfiguration) {
        if(feishuDatasource != null){
            return ClientConfiguration.getClientConfiguration(feishuDatasource);
        }
        return clientConfiguration;
    }
    public void setFeishuDatasource(String feishuDatasource) {
        this.feishuDatasource = feishuDatasource;
    }
    @Override
    public String genAuthorToken(ClientConfiguration clientConfiguration) {
            clientConfiguration = getFeishuClientConfiguration(clientConfiguration);
            String feishuDatasource = clientConfiguration.getDatasource() ;
            String appId = clientConfiguration.getExtendConfig("appId");
            String appSecret = clientConfiguration.getExtendConfig("appSecret");
            if(SimpleStringUtil.isEmpty(appId) || SimpleStringUtil.isEmpty(appSecret)){
                throw new FeishuException("app id or app secret is empty:appId="+appId+",appSecret="+appSecret);
            }
            String url = "/open-apis/auth/v3/tenant_access_token/internal";
            Map<String,Object> params = new LinkedHashMap<>();
            params.put("app_id",appId);
            params.put("app_secret",appSecret);
            Map tenantAccessToken = null;
            int times = 10;
            do {
                try {
                    tenantAccessToken = HttpRequestProxy.sendJsonBody(feishuDatasource,params,url,Map.class);
                    break;
                } catch (Exception e) {
                    times--;
                    if(times < 0){
                        throw new FeishuException("get tenant access token failed:",e);
                    }
//                 throw new DataImportException("get tenant access token failed:", e);
                }
            }while(true);
            return (String)tenantAccessToken.get("tenant_access_token");
    }
}
```

# 9.请求和响应拦截器配置

请求拦截器：HttpRequestInterceptor，带ClientConfiguration的抽象类ClientConfigurationHttpRequestInterceptor

响应拦截器：HttpResponseInterceptor，带ClientConfiguration的抽象类ClientConfigurationHttpResponseInterceptor

在bboss配置文件application.properties中设置HttpRequestInterceptor和HttpResponseInterceptor，多个用逗号分隔，自定义httpquest请求处理。

定义两个拦截器HttpRequestInterceptorDemo和HttpRequestInterceptorDemo1。

HttpRequestInterceptorDemo

```java
public class HttpRequestInterceptorDemo implements HttpRequestInterceptor{

    @Override
    public void process(HttpRequest request, HttpContext context) throws HttpException, IOException {
        request.addHeader("name","test");
    }
}
```

HttpRequestInterceptorDemo1

```java
public class HttpRequestInterceptorDemo1 implements HttpRequestInterceptor{

    @Override
    public void process(HttpRequest request, HttpContext context) throws HttpException, IOException {
        request.addHeader("name1","test1");
    }
}
```

ClientConfigurationHttpRequestInterceptor实现样例（http5）

```java
public class ContentAuditHttpInterceptor extends ClientConfigurationHttpRequestInterceptor {
    
    @Override
    public void process(HttpRequest httpRequest, EntityDetails entityDetails, HttpContext httpContext) throws HttpException, IOException {
       String timestamp = String.valueOf(System.currentTimeMillis());
       String appkey = clientConfiguration.getExtendConfig("appkey");
       String rsakey = clientConfiguration.getExtendConfig("rsakey");
       
       try {
          String sign = RsaUtil.encrypt(rsakey, appkey + timestamp);
          httpRequest.addHeader("sign", appkey + ":" + sign);
          httpRequest.addHeader("timestamp", timestamp);
       } catch (Exception e) {
          throw new RuntimeException(e);
       }
       
    }
}
```

ReponseInterceptdemo

```java
public class ContentAuditHttpResponseInterceptor extends ClientConfigurationHttpResponseInterceptor {
 
    
    @Override
    public void process(HttpResponse httpResponse, EntityDetails entityDetails, HttpContext httpContext) throws HttpException, IOException {
       String timestamp = String.valueOf(System.currentTimeMillis());
       String appkey = clientConfiguration.getExtendConfig("appkey");
       String rsakey = clientConfiguration.getExtendConfig("rsakey");
    }
}
```

拦截器配置,多个用逗号分隔：

application.properties

spring boot配置：

```properties
spring.elasticsearch.bboss.http.httpRequestInterceptors=org.frameworkset.http.client.HttpRequestInterceptorDemo,org.frameworkset.http.client.HttpRequestInterceptorDemo1
spring.elasticsearch.bboss.http.httpResponseInterceptors=org.frameworkset.http.client.HttpResponseInterceptorDemo,org.frameworkset.http.client.HttpResponseInterceptorDemo1
```

普通项目配置：

```properties
http.httpRequestInterceptors=org.frameworkset.http.client.HttpRequestInterceptorDemo,org.frameworkset.http.client.HttpRequestInterceptorDemo1
http.httpResponseInterceptors=org.frameworkset.http.client.HttpResponseInterceptorDemo,org.frameworkset.http.client.HttpResponseInterceptorDemo1
```



# 10.配置HttpClientBuilderCallback

在bboss配置文件application.properties中设置HttpClientBuilderCallback，自定义构建httpclient。

实现案例：

```java
public class HttpClientBuilderCallbackDemo implements HttpClientBuilderCallback {
    private static Logger logger = LoggerFactory.getLogger(HttpClientBuilderCallbackDemo.class);
    public HttpClientBuilder customizeHttpClient(HttpClientBuilder builder, ClientConfiguration clientConfiguration) {
       /**
        AWSCredentials credentials = new BasicAWSCredentials("", "");
        AWS4Signer signer = new AWS4Signer();
        AWSCredentialsProvider awsCredentialsProvider = new AWSStaticCredentialsProvider(credentials);
        signer.setServiceName("es");
        signer.setRegionName("us-east-1");

        HttpRequestInterceptor interceptor = new AWSRequestSigningApacheInterceptor(
        "es", signer, awsCredentialsProvider);
        builder.addInterceptorLast(interceptor);
        */
       logger.info("HttpClientBuilderCallbackDemo--------------------------------");
       return builder;
    }
}
```

spring boot配置：

```properties
spring.elasticsearch.bboss.http.httpClientBuilderCallback=com.example.esbboss.HttpClientBuilderCallbackDemo
```

普通项目配置：

```properties
http.httpClientBuilderCallback=org.bboss.elasticsearchtest.aws.HttpClientBuilderCallbackDemo
```

配置好后即可基于bboss api操作和访问aws elasticsearch了。

# 11.SSL证书配置

http ssl配置，参考文档：**3.3 https协议配置**



# 开发交流

QQ交流群：21220580,166471282,3625720,154752521,166471103,166470856

微信交流群：

<img src="images\wxbboss.png" style="zoom:50%;" />


交流社区：

<img src="images/qrcode.jpg"  height="200" width="200"><img src="images/douyin.png"  height="200" width="200"><img src="images/wvidio.png"  height="200" width="200">



# 支持我们

如果您正在使用bboss，或是想支持我们继续开发，您可以通过如下方式支持我们：

1.Star并向您的朋友推荐或分享

[bboss http proxy](https://gitee.com/bboss/bboss-http)🚀

[bboss elasticsearch client](https://gitee.com/bboss/bboss-elastic)🚀

[数据采集&流批一体化处理](https://gitee.com/bboss/bboss-elastic-tran)🚀

2.通过[爱发电 ](https://afdian.net/a/bbossgroups)直接捐赠，或者扫描下面二维码进行一次性捐款赞助，请作者喝一杯咖啡☕️

<img src="https://esdoc.bbossgroups.com/images/alipay.png"  height="200" width="200">

<img src="https://esdoc.bbossgroups.com/images/wchat.png"   height="200" width="200" />

非常感谢您对开源精神的支持！❤您的捐赠将用于bboss社区建设、QQ群年费、网站云服务器租赁费用。





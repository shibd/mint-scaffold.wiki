# Mint-Scaffold介绍

```java
  Mint-Scaffold(薄荷脚手架)，程序员能在写项目时像吃🌿一样透心凉，心情愉快，bug少少生活美满，
好吧，我编不下去了，随便起的名字。。。。
  减少繁琐劳动，规范后端代码，统一集成技术栈，沉淀统一框架逻辑，让业务人员专注于业务代码开发。
```

gitlab传送门：[https://gitlab.dfocus.co/frameworks/mint-scaffold](https://gitlab.dfocus.co/frameworks/mint-scaffold)<br />issues传送门：[https://gitlab.dfocus.co/frameworks/mint-scaffold/issues](https://gitlab.dfocus.co/frameworks/mint-scaffold/issues)

<a name="1Jndy"></a>
# 快速入门

1. 配置Maven仓库为公司私服，参见文章：[https://dfocus.yuque.com/research-development/dr0yl5/gqphaf](https://dfocus.yuque.com/research-development/dr0yl5/gqphaf)
1. 使用下述命令快速生成一个开发脚手架，-DgroupId和-DartifactId自己根据项目自定义。（-DartifactId为工程名，建议格式小写 xxx-xxx，不建议大小写驼峰）
```shell
mvn -e archetype:generate \
 -DarchetypeGroupId=com.dfocus.archetypes \
 -DarchetypeArtifactId=mint-scaffold \
 -DarchetypeVersion=3.2-SNAPSHOT \
 -Dversion=1.0-SNAPSHOT \
 -DgroupId=com.dfocus.hello \
 -DartifactId=hello \
 -DinteractiveMode=false
```

3. 启动工程：
```shell
sh hello/tools/build-restart
```

4. 访问swagger测试: [http://127.0.0.1:8080/hello/swagger-ui.html](http://127.0.0.1:8080/hello/swagger-ui.html)
4. 访问h2-console查看数据: [http://127.0.0.1:8080/hello/h2-console/](http://127.0.0.1:8080/hello/h2-console/)

- logback默认日志在 ./log/default-app.log，请自定义修改，在application/resource/xml修改logback.xml的LOG_APP_NAME和LOG_PATH_ROOT值
<a name="Inpzj"></a>
# 设计思路

1. 微服务化;
1. 模块分治;
1. 最佳集成;
1. 统一技术栈;
1. 高可扩展;
1. CI/CD;  - 待集成
1. 规范单元测试

<a name="7jIhC"></a>
# 技术栈
| 名称 | 版本 |
| --- | --- |
| SpringBoot | 2.1.6.RELEASE |
| SpringCloud | Greenwich.SR2 |
| mybatis-starter | 1.3.1 |
| swagger | 2.6.1 |
| guava | 17.0 |
| fastjson | 1.2.4 |
| h2 | 1.4.197 |
| flyway | 5.0.7 |
| spring-kafka | 2.2.7.RELEASE |
| spring-cloud-openfeign | 2.1.2.RELEASE |
| spring-cloud-starter-netflix-ribbon | 2.1.2.RELEASE |
| spring-cloud-sleuth | 2.1.2.RELEASE |
| spring-cloud-starter-netflix-eureka-client | 2.1.2.RELEASE |
| ... |  |

<a name="z12UO"></a>
# 项目结构
```xml
.
├── application
├── service
├── manager
├── common
├── integration
├── facade.api
├── facade.impl
└── tools
```

<a name="xMpcY"></a>
## application - 启动模块
应用的顶层模块，启动模块，入口模块，包括：

- SpringBoot启动类，启动配置等
- 用户交互层（Web、RESTFul API），VO定义
- SpringMVC统一异常处理，入口拦截器定义
- 静态配置文件，数据库表结构和初始数据脚本等
- 整个应用的单元测试代码

如：
```java
.
├── main
│   ├── java.com.dfocus.baolu
│   │    ├── MintbaoluApplication.java           # 应用启动类
│   │    ├── config                              # SpringBoot应用配置
│   │    │   └── AppConfiguration.java           
│   │    ├── controller                          # Demo Controller
│   │    │   ├── HelloController.java            
│   │    │   └── MintController.java
│   │    ├── support
│   │    │   └── HandleExceptionFriendly.java    # Controller统一异常处理
│   │    ├── transfer
│   │    │   └── MintVoTransfer.java             # Vo转换类
│   │    └── vo.mint
│   │        └── MintVo.java                     # Vo定义
│   └── resources
│       ├── config
│       │   ├── application.yaml                 # 基本配置，定义引用哪些技术
│       │   ├── application-db.yaml              # 数据库相关配置
│       │   ├── application-job.yaml             # job相关配置
│       │   ├── application-kafka.yaml           # kafka相关配置
│       │   └── application-cloud.yaml           # spring-cloud相关配置
│       ├── db
│       │   ├── R__init_data.sql                 # flyway格式的数据库初始数据脚本
│       │   └── V1__BASE_VERSION.sql             # flyway格式的数据库表ddl
│       └── xml
│           └── logback-spring.xml               # logback配置
└── test
    ├── java.com.dfocus.baolu
    │       ├── MintbaoluApplicationTests.java   # springboot单元测试统一父类
    │       └── service
    │          └── MintServiceTest.java          # demo单元测试
    │          └── XXXKafkaTest.java.java        # kafka-demo单元测试   
    │          └── XXXComposeServiceMockTest1.java      # spring下mock测试demo   
    └── resources
        ├── config
        │   └── application.yaml                 # 单元测试启动配置
        └── db
            └── R__test_data.sql                 # 单元测试flyway格式的数据库初始数据脚本
```

<a name="5j0Zu"></a>
## service -服务逻辑模块

- 业务逻辑服务层，分为组合业务(compose)和原子业务(atom)，定义在不同的包中，规范原子业务之间、组合业务之间不可以互相调用，组合业务可以调用原子业务
- 定时任务(job)实现逻辑
- 非常复杂或者可以沉淀的业务建议沉淀到manager层中
- 也可以直接入common层交互，访问数据库

如：
```java
.
main
├── java.com.dfocus.baolu
│  └── service
│      ├── atom                                   # 原子服务，不可以再组合服务
│      │   ├── IMintService.java
│      │   └── impl
│      │       └── MintServiceImpl.java
│      ├── compose                                # 组合服务，组合原子服务，或者manger服务
│      │   ├── XXXComposeService.java
│      │   └── impl
│      │       └── XXXComposeServiceImpl.java
│      ├── common                                 # 统一返回码，异常定义
│      │   ├── constant
│      │   │   └── ResultCode.java
│      │   └── exception
│      │       ├── BizException.java
│      │       └── SystemRuntimeException.java
│      ├── dto                                    # dto定义      
│      │   ├── mint   
│      │   │   ├── SearchMint.java
│      │   │   └── MintDto.java
│      │   └── xxx
│      │       └── XXXDto.java
│      ├── job                                    # job业务
│      │   └── XXXJob.java
│      ├── kafka                                  # kafka发送接收demo
│      │   └── XXXSender.java
│      │   └── XXXReceiver.java
│      └── transfer                               # dto转换
│          └── MintDtoTransfer.java
```
<a name="UmiKZ"></a>
## 
<a name="dyfMa"></a>
## manager - 核心服务模块

- 在service模块下，对service层通用能力的下沉，如统一缓存，中间件通用处理等
- 与common模块交互，访问数据库等
- 第三方集成平台封装，数据处理等。
```java
.
├── java
│   └── com
│       └── dfocus
│           └── baolu
│               └── manager
│                   └── MintManger.java  # 核心处理服务类
└── resources
```
<a name="Bhlnl"></a>
## 
<a name="MLZ45"></a>
## common - 通用层模块

- 数据库交互层，mybatis反向生成的代码xml文件。
- 项目使用的通用工具类等
```java
.
├── java.com.dfocus.baolu
│   └── common
│       ├── dao
│       │   └── MintMapper.java
│       └── model
│           └── po
│               └── auto
│                   ├── Mint.java
│                   └── MintExample.java
└── resources
    ├── generatorConfig.xml                  # mybatis逆向生成配置
    └── mapper
        └── auto
            └── MintMapper.xml
```
<a name="WmqCg"></a>
## 
<a name="3Crm8"></a>
## integration - 外部集成模块

- 外部集成模块，第三方集成，比如exchange服务器，钉钉，微信集成等
- 内部服务集成，服务化后集成项目内部其他服务，需要定义一个feign接口
```xml
.
├── java.com.dfocus.baolu
│   └── integration
│      └── MintFeign.java     # 调用外部服务feign的定义
└── resources
```
<a name="nC6LV"></a>
## 
<a name="Bij5z"></a>
## facade.api - 对外接口定义模块

- 对外服务接口定义，这里定义controller接口，以及接口需要的出入参
```java
.
├── java.com.dfocus.baolu
│   └── facade
│     ├── api
│     │   └── MintFacade.java   # 对外接口定义
│     └── model
│         └── MintFaReq.java    # 对外服务暴露入参
└── resources

```
<a name="OhnkY"></a>
## 
<a name="6I1DE"></a>
## facade.impl - 对外接口实现模块
```java
.
├── java.com.dfocus.baolu
│   └── facade
│     ├── impl
│     │   └── MintFacadeImpl.java    # 对外接口实现
│     └── transfer
│         └── MintFaTransfer.java    # 对外接口fa层转换
└── resources
```

<a name="26Jul"></a>
## tools - 项目使用脚本
项目公共的使用脚本，测试，打包，发布，等其他工具脚本都可以放入进来。脚手架会默认集成一些通用的。<br />如：
```shell
.
├── deploy-maven          # 发布facade.api到maven仓库，外部模块可以引用
├── mybatis-generator     # mybatis生成脚本，生成到common的model下
└── upgrade-version       # 统一更新父model和子model的版本号
└── build-startup         # 启动脚本，自动编译，测试，启动
└── ci-cd                 # todo
```

<a name="nJAsd"></a>
# 模块依赖关系

![image.png](https://cdn.nlark.com/yuque/0/2019/png/343146/1562231621654-0a602d82-fe2c-4797-8c92-afd167dc1cdf.png#align=left&display=inline&height=592&name=image.png&originHeight=1184&originWidth=1906&size=414466&status=done&width=953)

<a name="vyO28"></a>
# 开发规范
统一规范<br />MVC规范<br />数据库规范<br />测试规范



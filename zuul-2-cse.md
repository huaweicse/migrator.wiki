# Zuul迁移CSE
Zuul迁移CSE相对比较简单，本工具未提供自动化能力。一般包括下面的步骤：

* 引入依赖管理

引入Spring Cloud Huawei的依赖管理，如果存在第三方，比如eureka，nacos等，则替换为下面的依赖：

```xml
 <dependencyManagement>
    <dependencies>
      <!-- configure user spring cloud / spring boot versions -->
      <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-dependencies</artifactId>
        <version>${spring-boot.version}</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
      <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-dependencies</artifactId>
        <version>${spring-cloud.version}</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
      <!-- configure spring cloud huawei version -->
      <dependency>
        <groupId>com.huaweicloud</groupId>
        <artifactId>spring-cloud-huawei-bom</artifactId>
        <version>${spring-cloud-huawei.version}</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
```

* 引入依赖

```xml
  <dependencies>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-zuul</artifactId>
    <version>2.2.10.RELEASE</version>
  </dependency>
  <dependency>
    <groupId>com.huaweicloud</groupId>
    <artifactId>spring-cloud-starter-huawei-service-engine</artifactId>
  </dependency>
  <dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-reactor</artifactId>
  </dependency>
</dependencies>
```

* bootstrap.yml配置文件增加CSE信息

```yaml
spring:
  application:
    # 微服务名称，默认使用ServiceStage组件名称，建议修改为固定值，因为微服务名称会被客户端使用，不能轻易变化。
    name: ${CAS_COMPONENT_NAME}
  cloud:
    servicecomb:
      discovery:
        # 应用名称，默认使用ServiceStage组件名称，建议修改。可以使用环境变量值，只有应用名称相同的微服务才能够相互发现。
        appName: ${CAS_APPLICATION_NAME:default-application}
        serviceName: ${spring.application.name}
        address: ${PAAS_CSE_SC_ENDPOINT:http://127.0.0.1:30100}
        version: 0.0.1
      config:
        serverAddr: ${PAAS_CSE_CC_ENDPOINT:http://127.0.0.1:30110}
        serverType: kie
```

* 试一试

Spring Cloud Huawei 提供了一个 [Zuul的例子](https://github.com/huaweicloud/spring-cloud-huawei-samples/tree/Hoxton/basic-zuul/zuul) 。
需要注意，Spring Cloud新版本已经停止支持Zuul，所以只能在Hoxton版本使用Zuul。 建议在技术选型上，后续都选择Spring Cloud Gateway。

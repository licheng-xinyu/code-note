# 14-后端 Web 进阶：SpringBoot 原理

## 一、主题概览

本章主线：

```text
配置优先级 -> Bean 作用域 -> 第三方 Bean -> 起步依赖 -> 自动配置 -> 条件装配 -> 自定义 starter
```

核心目标：

- 理解 SpringBoot 多种配置方式的优先级。
- 掌握 Bean 作用域和第三方 Bean 的声明方式。
- 理解起步依赖的本质是 Maven 依赖传递。
- 理解自动配置的核心链路：`@SpringBootApplication` -> `@EnableAutoConfiguration` -> `@Import` -> `AutoConfiguration.imports`。
- 能按规范制作一个简单自定义 starter。

## 二、配置优先级

SpringBoot 支持三种常见配置文件：

```text
application.properties
application.yml
application.yaml
```

三者同时配置同一项时，优先级从高到低：

```text
properties > yml > yaml
```

项目开发建议统一使用一种格式，主流是 `application.yml`。

### 1. 外部配置方式

SpringBoot 还支持：

| 配置方式 | 格式 |
| --- | --- |
| Java 系统属性 | `-Dkey=value` |
| 命令行参数 | `--key=value` |

示例：

```bash
java -Dserver.port=9000 -jar app.jar --server.port=10010
```

总优先级从高到低：

```text
命令行参数
> Java 系统属性
> application.properties
> application.yml
> application.yaml
```

也可以反过来记从低到高：

```text
yaml -> yml -> properties -> -Dxxx=xxx -> --xxx=xxx
```

注意：SpringBoot 项目打成可执行 jar，通常需要 `spring-boot-maven-plugin`。

## 三、Bean 的管理

Spring 中默认 Bean 是单例的。常见作用域：

| 作用域 | 含义 |
| --- | --- |
| `singleton` | 默认值，IOC 容器中只有一个 Bean 实例 |
| `prototype` | 每次获取都会创建新实例 |
| `request` | 每个 HTTP 请求一个实例 |
| `session` | 每个 HTTP Session 一个实例 |
| `application` | 每个 Web 应用一个实例 |

后三种主要在 Web 环境中使用。

### 1. 默认 singleton

```java
@RestController
@RequestMapping("/depts")
public class DeptController {
    public DeptController() {
        System.out.println("DeptController constructor");
    }
}
```

```java
@SpringBootTest
class ApplicationTests {
    @Autowired
    private ApplicationContext applicationContext;

    @Test
    void testScope() {
        for (int i = 0; i < 10; i++) {
            System.out.println(applicationContext.getBean(DeptController.class));
        }
    }
}
```

默认情况下，拿到的是同一个对象。

注意：

- `singleton` Bean 默认在容器启动时创建。
- 可以使用 `@Lazy` 延迟到第一次使用时创建。

### 2. prototype

```java
@Scope("prototype")
@RestController
@RequestMapping("/depts")
public class DeptController {
}
```

`prototype` 每次获取 Bean 都会创建新对象。

实际开发中绝大多数 Bean 使用默认单例，不需要配置 `@Scope`。

## 四、第三方 Bean

自己写的类可以使用 `@Component`、`@Controller`、`@Service`、`@Repository` 声明 Bean。

第三方依赖中的类无法直接加这些注解，需要使用 `@Bean`。

### 1. 在启动类中声明

```java
@SpringBootApplication
public class TliasWebManagementApplication {
    public static void main(String[] args) {
        SpringApplication.run(TliasWebManagementApplication.class, args);
    }

    @Bean
    public AliyunOSSOperator aliyunOSSOperator(AliyunOSSProperties ossProperties) {
        return new AliyunOSSOperator(ossProperties);
    }
}
```

### 2. 在配置类中声明

更推荐集中到配置类中：

```java
@Configuration
public class OSSConfig {
    @Bean
    public AliyunOSSOperator aliyunOSSOperator(AliyunOSSProperties ossProperties) {
        return new AliyunOSSOperator(ossProperties);
    }
}
```

注意：

- `@Bean` 的方法返回值会交给 IOC 容器管理。
- 默认 Bean 名称是方法名。
- 可通过 `@Bean(name = "...")` 或 `@Bean("...")` 指定名称。
- 如果第三方 Bean 依赖其他 Bean，直接在方法形参中声明，Spring 会自动注入。

## 五、SpringBoot 核心原理概览

SpringBoot 简化 Spring 开发，主要靠两件事：

| 能力 | 解决的问题 |
| --- | --- |
| 起步依赖 | 简化 Maven 依赖配置 |
| 自动配置 | 简化 Bean 声明和框架配置 |

## 六、起步依赖原理

如果不用 SpringBoot 做 Web 开发，需要自己配置 Spring MVC、JSON、Tomcat 等依赖，并处理版本兼容。

使用起步依赖：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

Maven 会通过依赖传递把 Web 开发常用依赖一起引入，如：

- Spring Web
- Spring MVC
- JSON 处理
- 内嵌 Tomcat

结论：起步依赖的本质是 Maven 的依赖传递和版本统一管理。

## 七、自动配置实现方案

自动配置：SpringBoot 启动后，一些配置类和 Bean 自动进入 IOC 容器，不需要手动声明。

问题：第三方 jar 中的 `@Component` 为什么不会自动生效？

原因：`@SpringBootApplication` 默认只扫描启动类所在包及其子包。第三方依赖包名通常不在扫描范围内。

解决思路：

| 方案 | 说明 | 缺点 |
| --- | --- | --- |
| `@ComponentScan` | 手动指定扫描包 | 使用繁琐，扫描范围大，性能低 |
| `@Import` | 精准导入类或配置类 | 需要知道要导入哪些类 |
| `@EnableXxx` | 第三方提供启用注解，内部封装 `@Import` | 更优雅，SpringBoot 常用思路 |

### 1. @ComponentScan

```java
@SpringBootApplication
@ComponentScan({"com.itheima", "com.example"})
public class Application {
}
```

不推荐作为自动配置的核心方案。

### 2. @Import 导入普通类

```java
@Import(TokenParser.class)
@SpringBootApplication
public class Application {
}
```

### 3. @Import 导入配置类

```java
@Configuration
public class HeaderConfig {
    @Bean
    public HeaderParser headerParser() {
        return new HeaderParser();
    }

    @Bean
    public HeaderGenerator headerGenerator() {
        return new HeaderGenerator();
    }
}
```

```java
@Import(HeaderConfig.class)
@SpringBootApplication
public class Application {
}
```

### 4. @Import 导入 ImportSelector

```java
public class MyImportSelector implements ImportSelector {
    @Override
    public String[] selectImports(AnnotationMetadata importingClassMetadata) {
        return new String[]{"com.example.HeaderConfig"};
    }
}
```

```java
@Import(MyImportSelector.class)
@SpringBootApplication
public class Application {
}
```

### 5. @EnableXxx 注解

第三方依赖可以提供一个启用注解，内部封装 `@Import`：

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@Import(MyImportSelector.class)
public @interface EnableHeaderConfig {
}
```

使用者只需要：

```java
@EnableHeaderConfig
@SpringBootApplication
public class Application {
}
```

## 八、自动配置源码链路

自动配置入口：`@SpringBootApplication`。

它包含三个关键注解：

| 注解 | 作用 |
| --- | --- |
| `@SpringBootConfiguration` | 标识启动类是配置类，本质包含 `@Configuration` |
| `@ComponentScan` | 扫描启动类所在包及其子包 |
| `@EnableAutoConfiguration` | 开启自动配置 |

核心链路：

```text
@SpringBootApplication
-> @EnableAutoConfiguration
-> @Import(AutoConfigurationImportSelector.class)
-> selectImports()
-> getAutoConfigurationEntry()
-> getCandidateConfigurations()
-> 读取 META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
-> 加载自动配置类
-> 自动配置类中的 @Bean 注册到 IOC 容器
```

自动配置文件位置：

```text
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

该文件中保存的是自动配置类的全限定类名。

示例：如果自动配置文件中包含 `GsonAutoConfiguration`，SpringBoot 启动时会加载该配置类。配置类中使用 `@Bean` 声明的对象，在条件满足时会注册到 IOC 容器。

## 九、@Conditional 条件装配

自动配置文件中列出的配置类很多，但不是所有 Bean 都会无条件注册。

`@Conditional` 的作用：满足指定条件时，才注册 Bean。

常见派生注解：

| 注解 | 条件 |
| --- | --- |
| `@ConditionalOnClass` | 环境中存在指定字节码文件 |
| `@ConditionalOnMissingBean` | 容器中不存在指定 Bean |
| `@ConditionalOnProperty` | 配置文件中存在指定属性和值 |

### 1. @ConditionalOnClass

```java
@Bean
@ConditionalOnClass(name = "io.jsonwebtoken.Jwts")
public HeaderParser headerParser() {
    return new HeaderParser();
}
```

只有项目中存在 `io.jsonwebtoken.Jwts` 这个类时，才创建 `HeaderParser`。

### 2. @ConditionalOnMissingBean

```java
@Bean
@ConditionalOnMissingBean
public HeaderParser headerParser() {
    return new HeaderParser();
}
```

容器中没有同类型 Bean 时才创建，常用于允许用户自定义 Bean 覆盖默认配置。

### 3. @ConditionalOnProperty

配置文件：

```yaml
name: itheima
```

Bean 声明：

```java
@Bean
@ConditionalOnProperty(name = "name", havingValue = "itheima")
public HeaderParser headerParser() {
    return new HeaderParser();
}
```

只有配置值匹配时才创建。

自动配置能做到“智能”，关键就是大量使用条件装配。

## 十、自定义 Starter

Starter 是 SpringBoot 起步依赖。自定义 starter 的目的：把常用技术封装成公共组件，让使用者引入依赖后即可注入使用。

典型结构：

| 模块 | 作用 |
| --- | --- |
| `xxx-spring-boot-starter` | 依赖管理，使用者直接引入 |
| `xxx-spring-boot-autoconfigure` | 自动配置核心代码 |

命名习惯：

| 提供方 | 命名 |
| --- | --- |
| SpringBoot 官方 | `spring-boot-starter-xxx` |
| 第三方或公司内部 | `xxx-spring-boot-starter` |

## 十一、自定义 Aliyun OSS Starter

目标：自定义 `aliyun-oss-spring-boot-starter`，让项目引入依赖后可以直接注入 `AliyunOSSOperator` 使用。

使用者只需要：

```xml
<dependency>
    <groupId>com.aliyun.oss</groupId>
    <artifactId>aliyun-oss-spring-boot-starter</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
```

配置：

```yaml
aliyun:
  oss:
    endpoint: https://oss-cn-beijing.aliyuncs.com
    bucketName: java422-web-ai
```

注入使用：

```java
@Autowired
private AliyunOSSOperator aliyunOSSOperator;
```

### 1. starter 模块

`aliyun-oss-spring-boot-starter` 只做依赖管理，引入自动配置模块：

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
    </dependency>

    <dependency>
        <groupId>com.aliyun.oss</groupId>
        <artifactId>aliyun-oss-spring-boot-autoconfigure</artifactId>
        <version>0.0.1-SNAPSHOT</version>
    </dependency>
</dependencies>
```

### 2. autoconfigure 模块

`aliyun-oss-spring-boot-autoconfigure` 中放：

- OSS 依赖。
- 配置属性类。
- 工具类。
- 自动配置类。
- 自动配置导入文件。

依赖示例：

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
    </dependency>

    <dependency>
        <groupId>com.aliyun.oss</groupId>
        <artifactId>aliyun-sdk-oss</artifactId>
        <version>3.17.4</version>
    </dependency>
</dependencies>
```

### 3. 配置属性类

第三方包不会被业务项目默认扫描，所以属性类不应依赖 `@Component`，而应交给自动配置类启用。

```java
@Data
@ConfigurationProperties(prefix = "aliyun.oss")
public class AliyunOSSProperties {
    private String endpoint;
    private String bucketName;
}
```

### 4. 工具类

工具类去掉 `@Component` 和 `@Autowired`，改为构造方法注入：

```java
public class AliyunOSSOperator {
    private final AliyunOSSProperties aliyunOSSProperties;

    public AliyunOSSOperator(AliyunOSSProperties aliyunOSSProperties) {
        this.aliyunOSSProperties = aliyunOSSProperties;
    }

    public String upload(byte[] content, String originalFilename) throws Exception {
        String endpoint = aliyunOSSProperties.getEndpoint();
        String bucketName = aliyunOSSProperties.getBucketName();
        // 调用 OSS SDK 上传文件
        return "...";
    }
}
```

### 5. 自动配置类

```java
@Configuration
@EnableConfigurationProperties(AliyunOSSProperties.class)
public class AliyunOSSAutoConfiguration {
    @Bean
    public AliyunOSSOperator aliyunOSSOperator(AliyunOSSProperties aliyunOSSProperties) {
        return new AliyunOSSOperator(aliyunOSSProperties);
    }
}
```

`@EnableConfigurationProperties` 用于启用 `@ConfigurationProperties` 配置绑定，并把属性类交给容器管理。

### 6. 自动配置导入文件

在 `resources` 下创建：

```text
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

内容：

```text
com.aliyun.oss.AliyunOSSAutoConfiguration
```

SpringBoot 启动时会读取该文件，加载自动配置类。

## 速记

- 配置优先级：命令行参数 > 系统属性 > properties > yml > yaml。
- `singleton` 是默认 Bean 作用域，实际开发大多不用改。
- 第三方 Bean 用 `@Bean` 声明，推荐放配置类。
- 起步依赖本质是 Maven 依赖传递。
- 自动配置核心是 `@EnableAutoConfiguration`。
- 自动配置类来源于 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`。
- 不是所有自动配置 Bean 都会加载，关键看 `@Conditional` 条件是否成立。
- 自定义 starter 通常分为 starter 和 autoconfigure 两个模块。
- autoconfigure 模块中类不要依赖业务项目的包扫描。
- `@EnableConfigurationProperties` 用于启用配置属性绑定。

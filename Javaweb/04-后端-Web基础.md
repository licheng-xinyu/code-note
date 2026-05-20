# 04-Web 后端基础：基础知识

## 一、主题概览

本章主线：

```text
SpringBootWeb 入门 -> HTTP 协议 -> 用户列表案例 -> 三层架构 -> IOC / DI 解耦
```

基础概念：

| 概念 | 说明 |
| --- | --- |
| 静态资源 | 服务器上固定不变的资源，如 HTML、CSS、JS、图片、音视频等 |
| 动态资源 | 根据用户请求和服务端数据动态生成的资源或响应 |
| Tomcat | Java Web 常用服务器，Spring Boot Web 默认内嵌 Tomcat |
| HTTP | 浏览器和服务器之间传输数据的协议 |
| BS 架构 | Browser / Server，客户端只需浏览器，维护方便 |
| CS 架构 | Client / Server，需要单独客户端，体验较好但维护成本高 |

SpringBootWeb 的核心目标：基于 Spring Boot 快速开发 Web 后端接口。

## 二、SpringBootWeb 入门

### 1. Spring 与 Spring Boot

Spring 已经形成完整生态，最核心的是 `Spring Framework`。它提供依赖注入、事务管理、Web 支持、数据访问等基础能力。

直接使用 Spring Framework 开发的问题：

- 配置繁琐。
- 入门难度较高。

Spring Boot 的主要特点：

| 特点 | 说明 |
| --- | --- |
| 简化配置 | 通过自动配置和约定减少手动配置 |
| 快速开发 | 通过起步依赖、内嵌服务器等机制快速搭建应用 |

一句话：Spring Boot 是当前企业开发中快速构建 Spring 应用的主流方式。

### 2. 入门案例

需求：浏览器访问：

```text
http://localhost:8080/hello?name=itheima
```

服务端返回：

```text
Hello itheima
```

Controller 示例：

```java
package com.itheima;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @RequestMapping("/hello")
    public String hello(String name) {
        return "Hello " + name;
    }
}
```

常用注解：

| 注解 | 作用 |
| --- | --- |
| `@RestController` | 标识请求处理类，方法返回值会直接作为响应数据 |
| `@RequestMapping("/hello")` | 将请求路径 `/hello` 映射到方法 |
| `@SpringBootApplication` | 标识 Spring Boot 启动类 |

运行方式：启动带 `@SpringBootApplication` 的引导类。

### 3. 工程创建与起步依赖

常用脚手架：

```text
Spring Initializr：https://start.spring.io
阿里云脚手架：https://start.aliyun.com
```

创建 Spring Boot Web 工程时通常勾选 Web 依赖，本质会引入：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

`spring-boot-starter-web` 会传递引入内嵌 Tomcat。运行启动类的 `main` 方法时，Spring Boot 会启动内嵌 Tomcat，并把当前 Web 应用部署进去，默认端口是 `8080`。

起步依赖（Starter）：一组预定义依赖集合，用来简化特定开发场景的依赖引入和配置。

| Starter | 作用 |
| --- | --- |
| `spring-boot-starter-web` | Web 开发常用依赖 |
| `spring-boot-starter-test` | 单元测试常用依赖 |

## 三、HTTP 协议

### 1. HTTP 概述

HTTP：Hyper Text Transfer Protocol，超文本传输协议。

作用：规定浏览器与服务器之间数据传输的格式和规则。

HTTP 数据分为：

| 类型 | 方向 | 说明 |
| --- | --- | --- |
| 请求协议 | 浏览器 -> 服务器 | 浏览器按固定格式发送请求 |
| 响应协议 | 服务器 -> 浏览器 | 服务器按固定格式返回响应 |

可以通过浏览器开发者工具的 `Network` 面板查看 HTTP 请求和响应。

### 2. HTTP 特点

| 特点 | 说明 |
| --- | --- |
| 基于 TCP | 面向连接，可靠，传输更安全 |
| 请求响应模型 | 一次请求对应一次响应，先请求后响应 |
| 无状态 | 每次请求响应相互独立，服务端默认不记忆上一次请求 |

无状态的影响：

- 优点：协议简单，处理快。
- 缺点：多次请求之间默认不能共享数据。

购物车、登录状态等场景需要借助 Cookie、Session 等会话技术解决状态保存问题。

## 四、HTTP 请求协议

### 1. 请求格式

HTTP 请求由三部分组成：

```text
请求行
请求头

请求体
```

请求头和请求体之间有一个空行，用于标记请求头结束。

### 2. 请求行

请求行是 HTTP 请求第一行：

```text
请求方式 资源路径 协议/版本
```

GET 示例：

```text
GET /brand/findAll?name=OPPO&status=1 HTTP/1.1
```

说明：

| 部分 | 示例 | 说明 |
| --- | --- | --- |
| 请求方式 | `GET` | 请求类型 |
| 请求路径 | `/brand/findAll` | 服务端资源路径 |
| 请求参数 | `name=OPPO&status=1` | `key=value` 格式，多个参数用 `&` 连接 |
| 协议版本 | `HTTP/1.1` | HTTP 协议版本 |

请求路径和请求参数之间用 `?` 分隔。

### 3. 请求头

请求头从第二行开始，格式：

```text
key: value
```

常见请求头：

| 请求头 | 含义 |
| --- | --- |
| `Host` | 请求主机名 |
| `User-Agent` | 浏览器或客户端标识 |
| `Accept` | 浏览器可接收的资源类型 |
| `Accept-Language` | 浏览器偏好语言 |
| `Accept-Encoding` | 浏览器支持的压缩类型 |
| `Content-Type` | 请求体数据类型 |
| `Content-Length` | 请求体大小，单位字节 |

### 4. 请求体

请求体用于存储提交数据。

GET 请求通常没有请求体，参数在请求行中：

```text
GET /user?name=Tom&age=18 HTTP/1.1
```

POST 请求通常把参数放在请求体中：

```text
POST /user HTTP/1.1
Content-Type: application/x-www-form-urlencoded

name=Tom&age=18
```

GET 与 POST 对比：

| 对比项 | GET | POST |
| --- | --- | --- |
| 参数位置 | 请求行 | 请求体 |
| 参数长度 | 有限制，具体与浏览器有关 | 理论上没有固定限制 |
| 安全性 | 参数暴露在地址栏，较低 | 参数不直接暴露在地址栏，相对较高 |

### 5. 获取请求数据

Tomcat 会将 HTTP 请求封装为 `HttpServletRequest`，Controller 方法可以直接使用。

```java
package com.itheima;

import jakarta.servlet.http.HttpServletRequest;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class RequestController {

    @RequestMapping("/request")
    public String request(HttpServletRequest request) {
        String name = request.getParameter("name");
        String age = request.getParameter("age");
        String uri = request.getRequestURI();
        String url = request.getRequestURL().toString();
        String method = request.getMethod();
        String userAgent = request.getHeader("User-Agent");

        System.out.println(name + "," + age + "," + uri + "," + url + "," + method + "," + userAgent);
        return "request success";
    }
}
```

常用方法：

| 方法 | 作用 |
| --- | --- |
| `getParameter(String name)` | 获取请求参数 |
| `getRequestURI()` | 获取请求 URI |
| `getRequestURL()` | 获取完整请求 URL |
| `getMethod()` | 获取请求方式 |
| `getHeader(String name)` | 获取指定请求头 |

## 五、HTTP 响应协议

### 1. 响应格式

HTTP 响应由三部分组成：

```text
响应行
响应头

响应体
```

### 2. 响应行

响应行是响应数据第一行：

```text
协议/版本 响应状态码 状态码描述
```

示例：

```text
HTTP/1.1 200 OK
```

### 3. 响应头

常见响应头：

| 响应头 | 含义 |
| --- | --- |
| `Content-Type` | 响应内容类型，如 `text/html`、`application/json` |
| `Content-Length` | 响应内容长度 |
| `Content-Encoding` | 响应压缩算法 |
| `Cache-Control` | 缓存控制 |
| `Set-Cookie` | 通知浏览器设置 Cookie |

### 4. 响应体

响应体保存服务端返回给浏览器的实际内容，例如 HTML、JSON、普通文本等。

常见状态码：

| 状态码 | 描述 | 说明 |
| --- | --- | --- |
| `200` | OK | 请求成功 |
| `404` | Not Found | 请求资源不存在 |
| `500` | Internal Server Error | 服务端发生错误 |

### 5. 设置响应数据

Tomcat 会将 HTTP 响应封装为 `HttpServletResponse`。

```java
package com.itheima;

import jakarta.servlet.http.HttpServletResponse;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.io.IOException;

@RestController
public class ResponseController {

    @RequestMapping("/response")
    public void response(HttpServletResponse response) throws IOException {
        response.setStatus(401);
        response.setHeader("name", "itcast");
        response.setContentType("text/html;charset=utf-8");
        response.getWriter().write("<h1>hello response</h1>");
    }
}
```

也可以使用 `ResponseEntity`：

```java
@RequestMapping("/response2")
public ResponseEntity<String> response2() {
    return ResponseEntity
            .status(401)
            .header("name", "itcast")
            .body("<h1>hello response</h1>");
}
```

实际开发中，如果没有特殊需求，通常不手动设置状态码和响应头。

## 六、SpringBootWeb 用户列表案例

### 1. 需求

访问前端静态页面：

```text
http://localhost:8080/user.html
```

页面通过 Ajax 请求服务端：

```text
http://localhost:8080/list
```

服务端读取 `user.txt` 文件，将数据封装为用户对象列表，并返回 JSON。前端拿到 JSON 后渲染表格。

### 2. 实体类

创建 Spring Boot 工程时勾选 Web、Lombok 依赖。

```java
package com.itheima.pojo;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {
    private Integer id;
    private String username;
    private String password;
    private String name;
    private Integer age;
    private LocalDateTime updateTime;
}
```

Lombok 注解：

| 注解 | 作用 |
| --- | --- |
| `@Data` | 自动生成 getter、setter、toString 等 |
| `@NoArgsConstructor` | 生成无参构造 |
| `@AllArgsConstructor` | 生成全参构造 |

### 3. 引入 Hutool

```xml
<dependency>
    <groupId>cn.hutool</groupId>
    <artifactId>hutool-all</artifactId>
    <version>5.8.27</version>
</dependency>
```

### 4. Controller 实现

```java
package com.itheima.controller;

import cn.hutool.core.io.IoUtil;
import com.itheima.pojo.User;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.io.InputStream;
import java.nio.charset.StandardCharsets;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

@RestController
public class UserController {

    @RequestMapping("/list")
    public List<User> list() {
        InputStream in = this.getClass().getClassLoader().getResourceAsStream("user.txt");
        ArrayList<String> lines = IoUtil.readLines(in, StandardCharsets.UTF_8, new ArrayList<>());

        return lines.stream().map(line -> {
            String[] parts = line.split(",");
            return new User(
                    Integer.parseInt(parts[0]),
                    parts[1],
                    parts[2],
                    parts[3],
                    Integer.parseInt(parts[4]),
                    LocalDateTime.parse(parts[5], DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"))
            );
        }).collect(Collectors.toList());
    }
}
```

要点：

- `user.txt` 放在 `resources` 下，可通过类加载器读取。
- 方法返回 `List<User>`，Spring Boot 会自动转换为 JSON。
- `@RestController` 已包含 `@ResponseBody`。

### 5. @ResponseBody

`@ResponseBody` 作用：将方法返回值直接响应给浏览器。

如果返回值是对象或集合，Spring 会自动转换为 JSON。

`@RestController` 是组合注解：

```text
@Controller + @ResponseBody
```

前后端分离项目中，请求处理类通常直接使用 `@RestController`。

### 6. 案例问题

如果把读取文件、解析数据、业务处理、响应数据都写在 Controller 中，会导致：

- Controller 代码臃肿。
- 数据访问和业务逻辑混杂。
- 复用性差。
- 修改数据访问或业务逻辑时都要改 Controller。

解决思路：使用三层架构分层开发。

## 七、三层架构

### 1. 单一职责原则

单一职责原则：一个类或方法尽量只做一件事。

好处：

- 降低复杂度。
- 提升可读性。
- 提升扩展性。
- 便于维护。

### 2. 三层结构

| 层 | 名称 | 职责 |
| --- | --- | --- |
| Controller | 控制层 | 接收请求，调用业务逻辑，响应数据 |
| Service | 业务逻辑层 | 处理具体业务逻辑 |
| Dao | 数据访问层 / 持久层 | 负责数据访问，如增删改查 |

执行流程：

```text
前端 -> Controller -> Service -> Dao -> 数据源
数据源 -> Dao -> Service -> Controller -> 前端
```

包结构示例：

```text
com.itheima
|-- controller
|-- service
|   `-- impl
|-- dao
|   `-- impl
`-- pojo
```

### 3. Controller 层

```java
@RestController
public class UserController {

    private UserService userService = new UserServiceImpl();

    @RequestMapping("/list")
    public List<User> list() {
        return userService.findAll();
    }
}
```

Controller 只负责接收请求、调用 Service、返回响应。

### 4. Service 层

接口：

```java
public interface UserService {
    List<User> findAll();
}
```

实现类核心逻辑：

```java
public class UserServiceImpl implements UserService {

    private UserDao userDao = new UserDaoImpl();

    @Override
    public List<User> findAll() {
        List<String> lines = userDao.findAll();
        return lines.stream().map(line -> {
            String[] parts = line.split(",");
            return new User(
                    Integer.parseInt(parts[0]),
                    parts[1],
                    parts[2],
                    parts[3],
                    Integer.parseInt(parts[4]),
                    LocalDateTime.parse(parts[5], DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"))
            );
        }).collect(Collectors.toList());
    }
}
```

Service 负责业务处理，例如把原始字符串解析成 `User` 对象。

### 5. Dao 层

接口：

```java
public interface UserDao {
    List<String> findAll();
}
```

实现类核心逻辑：

```java
public class UserDaoImpl implements UserDao {

    @Override
    public List<String> findAll() {
        InputStream in = this.getClass().getClassLoader().getResourceAsStream("user.txt");
        return IoUtil.readLines(in, StandardCharsets.UTF_8, new ArrayList<>());
    }
}
```

Dao 只负责访问数据，不处理业务逻辑。

## 八、分层解耦

### 1. 耦合问题

三层架构完成了职责拆分，但如果仍然直接 `new` 实现类，就会产生耦合：

```java
private UserService userService = new UserServiceImpl();
private UserDao userDao = new UserDaoImpl();
```

问题：如果实现类变化，调用方也必须修改代码。

### 2. 内聚与耦合

| 概念 | 说明 |
| --- | --- |
| 内聚 | 模块内部各元素之间的联系程度 |
| 耦合 | 模块之间依赖、关联的程度 |

软件设计原则：

```text
高内聚，低耦合
```

解耦目标：

- 每一层职责明确。
- 层与层之间尽量依赖接口。
- 对象创建交给容器，业务代码不直接 `new` 依赖对象。

### 3. IOC 与 DI

| 概念 | 全称 | 说明 |
| --- | --- | --- |
| IOC | Inversion Of Control，控制反转 | 对象创建控制权从程序转移到外部容器 |
| DI | Dependency Injection，依赖注入 | 容器为程序提供运行时依赖对象 |
| Bean | - | IOC 容器创建和管理的对象 |

IOC 容器也叫 Spring 容器。

## 九、IOC 与 DI 入门

### 1. 声明 Bean

在类上加 `@Component`，表示把当前类对象交给 Spring IOC 容器管理。

```java
@Component
public class UserDaoImpl implements UserDao {
}
```

```java
@Component
public class UserServiceImpl implements UserService {
}
```

### 2. 注入依赖

使用 `@Autowired` 让 Spring 自动注入对象。

Service 注入 Dao：

```java
@Component
public class UserServiceImpl implements UserService {

    @Autowired
    private UserDao userDao;
}
```

Controller 注入 Service：

```java
@RestController
public class UserController {

    @Autowired
    private UserService userService;

    @RequestMapping("/list")
    public List<User> list() {
        return userService.findAll();
    }
}
```

这样 Controller 不关心 `UserService` 的具体实现，Service 也不直接创建 Dao 对象。

## 十、IOC 详解

### 1. Bean 声明注解

| 注解 | 说明 | 常用位置 |
| --- | --- | --- |
| `@Component` | 声明 Bean 的基础注解 | 不属于以下三层时使用 |
| `@Controller` | 控制层 Bean | Controller 类 |
| `@Service` | 业务层 Bean | Service 实现类 |
| `@Repository` | 数据访问层 Bean | Dao 实现类 |

更推荐按层使用衍生注解：

```java
@Service
public class UserServiceImpl implements UserService {
}
```

```java
@Repository
public class UserDaoImpl implements UserDao {
}
```

注意：

- 可以通过注解的 `value` 属性指定 Bean 名称。
- 不指定时，默认 Bean 名称是类名首字母小写。
- 在 Spring Boot Web 中，控制器通常使用 `@RestController` 或 `@Controller`。

### 2. 组件扫描

声明 Bean 的注解要生效，还需要被组件扫描。

组件扫描注解：

```java
@ComponentScan
```

Spring Boot 启动类上的 `@SpringBootApplication` 已经包含组件扫描能力。

默认扫描范围：

```text
启动类所在包及其子包
```

因此项目中的 Controller、Service、Dao、Pojo 等类通常放在启动类所在包及其子包下。

## 十一、DI 详解

### 1. @Autowired

`@Autowired` 用于自动装配，默认规则：

```text
按照类型从 IOC 容器中查找对象并注入
```

### 2. 三种注入方式

属性注入：

```java
@RestController
public class UserController {

    @Autowired
    private UserService userService;
}
```

特点：代码简洁，但依赖关系不够直观。

构造器注入：

```java
@RestController
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }
}
```

特点：依赖清晰，字段可声明为 `final`，官方更推荐。若只有一个构造方法，`@Autowired` 可省略。

Setter 注入：

```java
@RestController
public class UserController {

    private UserService userService;

    @Autowired
    public void setUserService(UserService userService) {
        this.userService = userService;
    }
}
```

特点：依赖较清晰，但代码量更多。

### 3. 多个同类型 Bean

如果 IOC 容器中存在多个相同类型的 Bean，`@Autowired` 按类型注入时会无法判断注入哪一个，导致启动报错。

解决方案：

| 方案 | 说明 |
| --- | --- |
| `@Primary` | 标记默认注入的 Bean |
| `@Qualifier` | 指定注入的 Bean 名称，需配合 `@Autowired` |
| `@Resource` | 按名称注入 Bean |

`@Primary`：

```java
@Primary
@Service
public class UserServiceImpl implements UserService {
}
```

`@Qualifier`：

```java
@RestController
public class UserController {

    @Autowired
    @Qualifier("userServiceImpl")
    private UserService userService;
}
```

`@Resource`：

```java
@RestController
public class UserController {

    @Resource(name = "userServiceImpl")
    private UserService userService;
}
```

### 4. @Autowired 与 @Resource

| 注解 | 来源 | 默认注入规则 |
| --- | --- | --- |
| `@Autowired` | Spring 提供 | 按类型注入 |
| `@Resource` | JDK / Jakarta 提供 | 按名称注入 |

## 十二、常用地址

```text
Spring 官网：https://spring.io
Spring Initializr：https://start.spring.io
阿里云脚手架：https://start.aliyun.com
Spring Boot Starters：https://docs.spring.io/spring-boot/docs/3.1.3/reference/htmlsingle/#using.build-systems.starters
状态码大全：https://cloud.tencent.com/developer/chapter/13553
```

## 速记

- Spring Boot 用来简化 Spring 应用开发，特点是简化配置、快速开发。
- `spring-boot-starter-web` 包含 Web 常用依赖，并引入内嵌 Tomcat。
- Spring Boot Web 默认端口是 `8080`。
- `@RestController = @Controller + @ResponseBody`。
- `@RequestMapping` 建立请求路径和处理方法的映射。
- HTTP 特点：基于 TCP、请求响应模型、无状态。
- 请求协议：请求行、请求头、请求体。
- 响应协议：响应行、响应头、响应体。
- GET 参数在请求行中，POST 参数通常在请求体中。
- 常见状态码：`200` 成功、`404` 资源不存在、`500` 服务端错误。
- `HttpServletRequest` 获取请求数据，`HttpServletResponse` 设置响应数据。
- 三层架构：Controller 接收请求，Service 处理业务，Dao 访问数据。
- 设计原则：高内聚、低耦合。
- IOC：对象创建控制权交给 Spring 容器。
- DI：Spring 容器为程序注入依赖对象。
- IOC 容器管理的对象称为 Bean。
- 声明 Bean：`@Component`、`@Controller`、`@Service`、`@Repository`。
- `@SpringBootApplication` 默认扫描启动类所在包及其子包。
- `@Autowired` 默认按类型注入，构造器注入更规范。
- 多个同类型 Bean 可用 `@Primary`、`@Qualifier`、`@Resource` 解决。

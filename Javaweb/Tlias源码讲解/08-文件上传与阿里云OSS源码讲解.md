# 08-文件上传与阿里云OSS源码讲解

## 一、为什么单独讲文件上传

前面的业务模块主要处理 JSON 数据：

```text
新增员工 -> 前端提交 JSON -> 后端保存到数据库
分页查询 -> 后端查询数据库 -> 返回 JSON
```

文件上传不太一样。上传头像时，前端提交的是二进制文件，后端不能简单地把文件内容直接塞进员工表。

在 `tlias-web-management` 中，头像上传的处理方式是：

```text
前端选择文件
  -> POST /upload
  -> UploadController 接收 MultipartFile
  -> AliyunOSSOperator 上传到阿里云 OSS
  -> OSS 返回可访问的文件 URL
  -> Result.success(url)
  -> 前端把 URL 保存到员工 image 字段
```

也就是说，数据库里通常只保存图片地址，而真正的图片文件交给对象存储服务管理。

本篇重点讲清三件事：

- 后端如何接收上传文件；
- 项目如何把文件上传到阿里云 OSS；
- OSS 配置如何从 `application.yml` 绑定到 Java 对象。

## 二、核心文件

文件上传相关文件：

```text
tlias-web-management
├── pom.xml
└── src/main
    ├── java/com/itheima
    │   ├── controller/UploadController.java
    │   └── utils
    │       ├── AliyunOSSOperator.java
    │       └── AliyunOSSProperties.java
    └── resources
        ├── application.yml
        └── static/upload.html
```

其中：

- `UploadController`：提供 `/upload` 上传接口；
- `MultipartFile`：Spring MVC 用来接收上传文件的对象；
- `AliyunOSSOperator`：封装阿里云 OSS 上传逻辑；
- `AliyunOSSProperties`：封装 OSS 配置项；
- `application.yml`：配置上传大小限制和 OSS 基本参数；
- `pom.xml`：引入阿里云 OSS SDK；
- `upload.html`：一个简单的表单上传测试页面。

这一模块没有 Service 和 Mapper，因为它不直接写业务表。上传成功后返回 URL，后续员工新增或修改时，前端再把这个 URL 放进员工的 `image` 字段提交。

## 三、接口总览

上传接口：

| 请求方式和路径 | Controller 方法 | 请求参数 | 返回数据 |
| --- | --- | --- | --- |
| `POST /upload` | `UploadController.upload()` | `MultipartFile file` | 文件访问 URL |

请求格式不是普通 JSON，而是：

```text
multipart/form-data
```

测试页面 `static/upload.html` 中的表单也体现了这一点：

```html
<form action="/upload" method="post" enctype="multipart/form-data">
    姓名: <input type="text" name="name"><br>
    年龄: <input type="text" name="age"><br>
    头像: <input type="file" name="file"><br>
    <input type="submit" value="提交">
</form>
```

这里最关键的是：

```html
enctype="multipart/form-data"
```

文件输入框的 `name` 是：

```html
name="file"
```

所以 Controller 方法中参数名也写成 `file`。

## 四、UploadController：上传请求入口

`UploadController`：

```java
@Slf4j
@RestController
public class UploadController {

    @Autowired
    private AliyunOSSOperator aliyunOSSOperator;

    @PostMapping("/upload")
    public Result upload(MultipartFile file) throws Exception {
        log.info("文件上传: {}", file.getOriginalFilename());

        //将文件交给OSS存储管理
        String url = aliyunOSSOperator.upload(file.getBytes(), file.getOriginalFilename());
        log.info("文件上传OSS, url: {}", url);

        return Result.success(url);
    }
}
```

这段代码的职责很清晰：

- 接收前端上传的文件；
- 读取文件字节和原始文件名；
- 调用 OSS 工具类完成上传；
- 把上传后的 URL 返回给前端。

### 1. MultipartFile 接收文件

```java
public Result upload(MultipartFile file) throws Exception
```

`MultipartFile` 是 Spring MVC 对上传文件的封装。

它常用的方法包括：

| 方法 | 作用 |
| --- | --- |
| `getOriginalFilename()` | 获取上传时的原始文件名 |
| `getBytes()` | 获取文件二进制内容 |
| `getSize()` | 获取文件大小 |
| `isEmpty()` | 判断文件是否为空 |
| `transferTo(...)` | 保存文件到本地磁盘 |

当前项目使用了两个方法：

```java
file.getOriginalFilename()
file.getBytes()
```

### 2. 为什么参数上没有 @RequestBody

上传文件不是 JSON 请求体，所以不能使用 `@RequestBody`。

Spring MVC 会根据 `multipart/form-data` 请求自动解析文件，并把表单项名为 `file` 的上传文件绑定到 `MultipartFile file` 参数上。

如果前端字段名不是 `file`，例如叫 `image`，后端就需要调整参数名或使用：

```java
public Result upload(@RequestParam("image") MultipartFile file)
```

当前源码中前后端字段名一致，所以没有额外写 `@RequestParam`。

### 3. Controller 为什么直接调工具类

这个上传接口没有写 `UploadService`，而是直接注入：

```java
@Autowired
private AliyunOSSOperator aliyunOSSOperator;
```

原因是当前上传逻辑比较薄：

```text
接收文件 -> 上传 OSS -> 返回 URL
```

没有复杂业务校验，也没有数据库写入。对于教学项目来说，Controller 直接调用上传工具类，能让链路更直观。

如果后续需要做文件记录入库、权限校验、上传审计、文件分类等，再抽出 Service 会更合适。

## 五、application.yml：上传大小与 OSS 配置

`application.yml` 中和上传相关的配置有两部分。

第一部分是 Spring Boot 的 multipart 上传限制：

```yaml
spring:
  servlet:
    multipart:
      #最大单个文件大小
      max-file-size: 10MB
      #最大请求大小(包括所有文件和表单数据)
      max-request-size: 100MB
```

这两个配置分别表示：

| 配置项 | 含义 |
| --- | --- |
| `max-file-size` | 单个上传文件最大大小 |
| `max-request-size` | 一次请求的总大小，包括文件和普通表单字段 |

如果上传文件超过限制，请求会在进入业务方法前被 Spring Boot 拦截。

第二部分是阿里云 OSS 参数：

```yaml
aliyun:
  oss:
    endpoint: https://oss-cn-beijing.aliyuncs.com
    bucketName: java-ai
    region: cn-beijing
```

这几个配置的含义是：

| 配置项 | 含义 |
| --- | --- |
| `endpoint` | OSS 访问域名，和地域有关 |
| `bucketName` | 存储空间名称 |
| `region` | OSS 地域 |

这些值没有硬编码在上传方法里，而是通过 `AliyunOSSProperties` 读取。

## 六、AliyunOSSProperties：配置绑定对象

`AliyunOSSProperties`：

```java
@Data
@Component
@ConfigurationProperties(prefix = "aliyun.oss")
public class AliyunOSSProperties {
    private String endpoint;
    private String bucketName;
    private String region;
}
```

这里有两个关键注解。

`@Component` 表示把这个类交给 Spring 容器管理，后续可以通过 `@Autowired` 注入。

`@ConfigurationProperties(prefix = "aliyun.oss")` 表示把 `application.yml` 中 `aliyun.oss` 前缀下的配置绑定到这个对象。

对应关系是：

```text
aliyun.oss.endpoint    -> endpoint
aliyun.oss.bucketName  -> bucketName
aliyun.oss.region      -> region
```

绑定后，代码中就可以通过 getter 获取配置：

```java
String endpoint = aliyunOSSProperties.getEndpoint();
String bucketName = aliyunOSSProperties.getBucketName();
String region = aliyunOSSProperties.getRegion();
```

这种方式比在代码中写死配置更灵活：

- 换 bucket 时只改配置文件；
- 换地域时只改配置文件；
- Java 代码不用跟着环境变化反复修改。

## 七、AliyunOSSOperator：真正上传 OSS 的工具类

`AliyunOSSOperator` 是当前上传链路中最核心的工具类：

```java
@Component
public class AliyunOSSOperator {
    @Autowired
    private AliyunOSSProperties aliyunOSSProperties;

    public String upload(byte[] content, String originalFilename) throws Exception {
        ...
    }
}
```

`@Component` 表示它也是 Spring 容器中的 Bean，所以 `UploadController` 可以注入它。

上传方法接收两个参数：

```java
public String upload(byte[] content, String originalFilename) throws Exception
```

| 参数 | 来源 | 作用 |
| --- | --- | --- |
| `content` | `file.getBytes()` | 文件二进制内容 |
| `originalFilename` | `file.getOriginalFilename()` | 用来提取文件扩展名 |

完整上传流程如下。

### 1. 读取 OSS 配置

```java
String endpoint = aliyunOSSProperties.getEndpoint();
String bucketName = aliyunOSSProperties.getBucketName();
String region = aliyunOSSProperties.getRegion();
```

这些值来自 `application.yml`，不是写死在工具类里。

### 2. 从环境变量获取访问凭证

```java
EnvironmentVariableCredentialsProvider credentialsProvider =
        CredentialsProviderFactory.newEnvironmentVariableCredentialsProvider();
```

源码注释说明了运行前需要设置环境变量：

```text
OSS_ACCESS_KEY_ID
OSS_ACCESS_KEY_SECRET
```

也就是说，项目没有把阿里云 AccessKey 写在 `application.yml` 里。

这样更安全，因为 AccessKey 属于敏感凭证，不应该提交到项目源码中。

### 3. 生成 OSS 对象名

```java
String dir = LocalDate.now().format(DateTimeFormatter.ofPattern("yyyy/MM"));
String newFileName = UUID.randomUUID() + originalFilename.substring(originalFilename.lastIndexOf("."));
String objectName = dir + "/" + newFileName;
```

这里生成的不是本地文件路径，而是 OSS 中的对象名。

例如用户上传：

```text
avatar.png
```

后端可能生成：

```text
2026/05/8d4f7c4d-8c4d-4ff1-8a5f-3a79f8b65e67.png
```

这样做有两个好处：

- 按年月分目录，便于管理；
- 用 `UUID` 生成新文件名，避免同名文件互相覆盖。

当前源码通过原始文件名截取扩展名：

```java
originalFilename.substring(originalFilename.lastIndexOf("."))
```

所以正常上传时，文件名应带有扩展名。

### 4. 创建 OSSClient

```java
ClientBuilderConfiguration clientBuilderConfiguration = new ClientBuilderConfiguration();
clientBuilderConfiguration.setSignatureVersion(SignVersion.V4);
OSS ossClient = OSSClientBuilder.create()
        .endpoint(endpoint)
        .credentialsProvider(credentialsProvider)
        .clientConfiguration(clientBuilderConfiguration)
        .region(region)
        .build();
```

这里使用阿里云 OSS SDK 创建客户端。

关键参数来自两处：

- `endpoint`、`region` 来自配置文件；
- `credentialsProvider` 从环境变量读取访问凭证。

### 5. 上传文件内容

```java
try {
    ossClient.putObject(bucketName, objectName, new ByteArrayInputStream(content));
} finally {
    ossClient.shutdown();
}
```

`putObject` 是真正上传文件的动作。

三个参数分别是：

| 参数 | 含义 |
| --- | --- |
| `bucketName` | 上传到哪个 bucket |
| `objectName` | 文件在 OSS 中的对象名 |
| `new ByteArrayInputStream(content)` | 文件内容输入流 |

`finally` 中调用：

```java
ossClient.shutdown();
```

表示无论上传成功还是失败，都关闭 OSS 客户端，释放资源。

### 6. 拼接并返回文件 URL

```java
return endpoint.split("//")[0] + "//" + bucketName + "." + endpoint.split("//")[1] + "/" + objectName;
```

假设配置是：

```text
endpoint = https://oss-cn-beijing.aliyuncs.com
bucketName = java-ai
objectName = 2026/05/xxx.png
```

最终返回 URL 类似：

```text
https://java-ai.oss-cn-beijing.aliyuncs.com/2026/05/xxx.png
```

这个 URL 会通过 `Result.success(url)` 返回给前端。

## 八、pom.xml：OSS SDK 依赖

项目中引入了阿里云 OSS SDK：

```xml
<!--阿里云OSS依赖-->
<dependency>
    <groupId>com.aliyun.oss</groupId>
    <artifactId>aliyun-sdk-oss</artifactId>
    <version>3.17.4</version>
</dependency>
```

由于当前项目使用的 JDK 版本和 OSS SDK 依赖关系，还额外引入了 JAXB 相关依赖：

```xml
<dependency>
    <groupId>javax.xml.bind</groupId>
    <artifactId>jaxb-api</artifactId>
    <version>2.3.1</version>
</dependency>
<dependency>
    <groupId>org.glassfish.jaxb</groupId>
    <artifactId>jaxb-runtime</artifactId>
    <version>2.3.3</version>
</dependency>
```

讲源码时不用展开 SDK 内部实现，只要知道：`AliyunOSSOperator` 能创建 `OSSClient`、调用 `putObject`，依赖的就是这里的 OSS SDK。

## 九、为什么使用 OSS 而不是本地保存

课堂笔记里通常会先演示本地保存：

```text
上传文件
  -> 后端生成唯一文件名
  -> 保存到服务器某个目录
  -> 返回本地访问路径
```

本地保存便于理解，但放到真实项目中会遇到不少问题：

| 问题 | 说明 |
| --- | --- |
| 服务器磁盘容量有限 | 文件越来越多时，应用服务器压力变大 |
| 多台服务器不共享文件 | 集群部署时，文件可能只在其中一台机器上 |
| 访问路径处理麻烦 | 需要额外配置静态资源映射或文件服务 |
| 备份和扩容成本高 | 文件存储、迁移、容灾都要自己处理 |

对象存储服务更适合保存图片、视频、附件这类文件。

在当前项目中，使用 OSS 的好处是：

- 应用服务器只负责接收和转发文件；
- 文件实际存储交给 OSS；
- 后端只返回 URL；
- 员工表只保存图片地址；
- 前端可以直接通过 URL 展示头像。

这也是前后端分离项目里很常见的处理方式。

## 十、完整链路复盘

### 1. 上传接口链路

```text
POST /upload
  -> 前端使用 multipart/form-data 提交 file
  -> UploadController.upload(MultipartFile file)
  -> file.getOriginalFilename() 获取原始文件名
  -> file.getBytes() 获取文件内容
  -> AliyunOSSOperator.upload(content, originalFilename)
  -> 读取 AliyunOSSProperties 配置
  -> 从环境变量读取 OSS_ACCESS_KEY_ID / OSS_ACCESS_KEY_SECRET
  -> 按 yyyy/MM + UUID + 扩展名生成 objectName
  -> ossClient.putObject(bucketName, objectName, content)
  -> 拼接 OSS 文件 URL
  -> Result.success(url)
```

### 2. 上传和员工新增的关系

文件上传接口本身不新增员工。

更完整的头像使用流程是：

```text
前端员工表单选择头像
  -> 先调用 /upload 上传图片
  -> 后端返回图片 URL
  -> 前端把 URL 填入员工表单的 image 字段
  -> 再调用 POST /emps 或 PUT /emps 保存员工信息
  -> emp.image 保存的是图片地址
```

所以 `/upload` 是一个通用文件上传接口，员工模块只是使用了它返回的 URL。

## 十一、几个容易混淆的点

### 1. MultipartFile 不是普通 JSON 参数

上传文件时，请求类型是 `multipart/form-data`。

如果前端用 JSON 提交，`MultipartFile file` 不会按预期接收到文件。

### 2. 参数名要和表单字段名对应

当前表单中是：

```html
<input type="file" name="file">
```

Controller 中是：

```java
public Result upload(MultipartFile file)
```

两边的 `file` 对应起来，Spring MVC 才能自动绑定。

### 3. OSS 凭证不在 application.yml

`application.yml` 里只有：

```yaml
endpoint
bucketName
region
```

真正的 AccessKey 通过环境变量读取：

```text
OSS_ACCESS_KEY_ID
OSS_ACCESS_KEY_SECRET
```

这样可以避免把敏感凭证写入源码。

### 4. 数据库保存的是 URL，不是文件本身

员工表中的 `image` 字段应该保存类似这样的地址：

```text
https://java-ai.oss-cn-beijing.aliyuncs.com/2026/05/xxx.png
```

不是保存图片二进制内容。

### 5. 当前代码默认文件名有扩展名

`AliyunOSSOperator` 中有这行代码：

```java
originalFilename.substring(originalFilename.lastIndexOf("."))
```

如果原始文件名没有后缀，`lastIndexOf(".")` 会返回 `-1`，这段截取就可能出错。当前教学项目默认上传正常图片文件即可，真实项目中通常还会补充文件类型、文件大小、空文件、扩展名等校验。

## 十二、本篇小结

文件上传模块可以用一句话概括：

```text
Controller 接收 MultipartFile，工具类上传 OSS，最后把文件 URL 返回给前端。
```

当前项目的关键源码关系是：

- `UploadController` 提供 `POST /upload`；
- `MultipartFile` 接收前端上传的文件；
- `AliyunOSSOperator` 负责生成对象名、创建 OSSClient、调用 `putObject`；
- `AliyunOSSProperties` 通过 `@ConfigurationProperties(prefix = "aliyun.oss")` 绑定 OSS 配置；
- `application.yml` 配置文件大小限制、OSS endpoint、bucketName、region；
- `pom.xml` 引入阿里云 OSS SDK；
- OSS AccessKey 从环境变量读取，不写入项目源码；
- 上传接口返回的是文件 URL，员工表保存的也是这个 URL。

理解这条链路后，再回头看员工新增或修改中的 `image` 字段，就会清楚：员工模块并不负责保存图片文件，它只保存上传接口返回的图片访问地址。

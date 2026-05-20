# 03-Web 后端基础：Maven 基础

## 一、Maven 概览

Maven 是 Apache 旗下的一款 Java 项目管理和构建工具。它基于 POM（Project Object Model，项目对象模型）管理项目的依赖、构建、报告和文档。

官网：

```text
https://maven.apache.org/
```

Maven 的核心作用：

| 作用 | 说明 |
| --- | --- |
| 依赖管理 | 统一管理项目需要的 jar 包，减少手动下载和版本冲突 |
| 项目构建 | 通过标准命令完成编译、测试、打包、安装、部署等流程 |
| 统一结构 | 提供标准 Maven 项目目录，便于不同开发工具之间导入和协作 |

一句话：Maven 是一款用于管理和构建 Java 项目的工具。

## 二、Maven 项目结构

标准 Maven 项目结构：

```text
maven-project
|-- pom.xml
|-- src
|   |-- main
|   |   |-- java
|   |   `-- resources
|   `-- test
|       |-- java
|       `-- resources
`-- target
```

目录说明：

| 目录 / 文件 | 作用 |
| --- | --- |
| `pom.xml` | Maven 项目核心配置文件 |
| `src/main/java` | 主程序 Java 源代码 |
| `src/main/resources` | 主程序配置文件 |
| `src/test/java` | 测试程序 Java 源代码 |
| `src/test/resources` | 测试程序配置文件 |
| `target` | 编译、测试、打包后生成的文件 |

## 三、Maven 核心模型

Maven 主要包含三类核心模型。

### 1. POM 项目对象模型

POM：Project Object Model，项目对象模型。

Maven 使用 `pom.xml` 描述一个项目，包括项目坐标、依赖、插件、构建配置等。

基础 `pom.xml` 示例：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.itheima</groupId>
    <artifactId>maven-project01</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
</project>
```

常见标签：

| 标签 | 作用 |
| --- | --- |
| `project` | POM 根标签 |
| `modelVersion` | POM 模型版本，通常固定为 `4.0.0` |
| `groupId` | 组织名，通常使用域名反写 |
| `artifactId` | 项目或模块名 |
| `version` | 项目版本号 |
| `maven.compiler.source` | 源代码编译版本 |
| `maven.compiler.target` | 目标运行版本 |
| `project.build.sourceEncoding` | 项目字符编码 |

### 2. 依赖管理模型

依赖指当前项目运行或测试所需要的 jar 包。

Maven 使用坐标描述依赖，并在 `pom.xml` 中统一声明。声明后，Maven 会自动从仓库下载并引入对应 jar 包。

### 3. 构建生命周期

Maven 把项目构建过程抽象成一组生命周期和阶段，例如清理、编译、测试、打包、安装、部署。

生命周期本身只定义流程，真正执行编译、测试、打包等工作的通常是 Maven 插件。

## 四、Maven 仓库

仓库用于存储和管理各种 jar 包、插件等资源，本质上是一个目录。

Maven 仓库分为三类：

| 仓库 | 说明 |
| --- | --- |
| 本地仓库 | 本机目录，保存已经下载的依赖和插件 |
| 中央仓库 | Maven 官方维护的全球公共仓库 |
| 远程仓库 / 私服 | 公司或团队搭建的私有仓库，也可以是镜像仓库 |

中央仓库地址：

```text
https://repo1.maven.org/maven2/
```

依赖查找顺序：

```text
本地仓库 -> 远程仓库/私服 -> 中央仓库
```

如果没有配置远程仓库或镜像，通常是：

```text
本地仓库 -> 中央仓库
```

## 五、Maven 安装与配置

### 1. 安装目录

Maven 下载地址：

```text
https://maven.apache.org/download.cgi
```

Maven 通常解压即安装，建议放到不含中文、空格和特殊字符的路径。

常见目录：

| 目录 | 作用 |
| --- | --- |
| `bin` | Maven 可执行命令，例如 `mvn` |
| `conf` | Maven 配置文件，例如 `settings.xml` |
| `lib` | Maven 自身运行依赖的 jar 包 |

### 2. 配置本地仓库

在 `conf/settings.xml` 中配置 `localRepository`：

```xml
<localRepository>D:\develop\maven-repository</localRepository>
```

含义：指定本地 Maven 仓库目录，用来保存依赖和插件。

### 3. 配置阿里云镜像

中央仓库在国外，下载可能较慢，可以在 `settings.xml` 的 `<mirrors>` 中配置镜像：

```xml
<mirror>
    <id>alimaven</id>
    <name>aliyun maven</name>
    <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
    <mirrorOf>central</mirrorOf>
</mirror>
```

### 4. 配置环境变量

Windows 常见配置：

```text
MAVEN_HOME=Maven 解压目录
Path=%MAVEN_HOME%\bin
```

验证命令：

```text
mvn -v
```

如果能输出 Maven 版本、Java 版本和系统信息，说明配置成功。

### 5. 指定 JDK 编译版本

可在 `settings.xml` 的 `<profiles>` 中配置默认 JDK 编译版本：

```xml
<profile>
    <id>jdk-17</id>
    <activation>
        <activeByDefault>true</activeByDefault>
        <jdk>17</jdk>
    </activation>
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <maven.compiler.compilerVersion>17</maven.compiler.compilerVersion>
    </properties>
</profile>
```

也可以直接在项目的 `pom.xml` 中配置编译版本。

## 六、IDEA 集成 Maven

IDEA 中需要配置 Maven 路径、`settings.xml` 和本地仓库，常见位置：

```text
Settings -> Build, Execution, Deployment -> Build Tools -> Maven
```

建议配置：

| 配置项 | 说明 |
| --- | --- |
| Maven home path | Maven 安装目录 |
| User settings file | `conf/settings.xml` |
| Local repository | 本地 Maven 仓库目录 |

创建 Maven 项目时，选择 Java + Maven，并确认项目 JDK 版本。

导入 Maven 项目的常见方式：

| 方式 | 操作 |
| --- | --- |
| 导入模块 | `File -> Project Structure -> Modules -> Import Module`，选择 `pom.xml` |
| Maven 面板导入 | Maven 面板点击 `+`，选择项目 `pom.xml` |

## 七、Maven 坐标

Maven 坐标是资源的唯一标识，用于定位项目、插件和依赖。

坐标主要由三部分组成：

| 坐标 | 说明 | 示例 |
| --- | --- | --- |
| `groupId` | 组织名，通常是域名反写 | `com.itheima` |
| `artifactId` | 项目名或模块名 | `order-service` |
| `version` | 版本号 | `1.0-SNAPSHOT` |

版本常见含义：

| 版本后缀 | 说明 |
| --- | --- |
| `SNAPSHOT` | 快照版本，功能还在开发中，不稳定 |
| `RELEASE` | 发布版本，功能相对稳定 |

## 八、依赖管理

### 1. 添加依赖

在 `pom.xml` 中使用 `<dependencies>` 管理依赖，每个依赖使用 `<dependency>` 声明。

示例：引入 Spring Context。

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>6.1.4</version>
    </dependency>
</dependencies>
```

添加或修改依赖后，需要刷新 Maven 项目，让 IDEA 重新加载依赖。

查找依赖坐标常用地址：

```text
https://mvnrepository.com/
```

### 2. 依赖传递

依赖传递：如果项目 A 依赖 B，B 依赖 C，C 依赖 D，那么 A 中也可能间接拥有 C、D。

例如引入 `spring-context` 时，Maven 可能同时引入 Spring Core、Spring Beans 等间接依赖。

优点：减少手动声明依赖的工作。

注意：如果传递依赖中有项目不需要的 jar 包，可以使用排除依赖。

### 3. 排除依赖

排除依赖用于主动断开某个传递依赖，被排除的依赖不需要指定版本。

示例：

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>6.1.4</version>

    <exclusions>
        <exclusion>
            <groupId>io.micrometer</groupId>
            <artifactId>micrometer-observation</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

## 九、Maven 生命周期

Maven 生命周期用于统一项目构建流程。

Maven 有三套相互独立的生命周期：

| 生命周期 | 作用 |
| --- | --- |
| `clean` | 清理构建结果 |
| `default` | 核心构建流程：编译、测试、打包、安装、部署等 |
| `site` | 生成项目报告、站点文档等 |

常用阶段：

| 阶段 | 作用 |
| --- | --- |
| `clean` | 删除上一次构建生成的文件 |
| `compile` | 编译主程序源代码 |
| `test` | 运行测试代码 |
| `package` | 打包项目，例如生成 jar、war |
| `install` | 将项目安装到本地仓库 |

常用命令：

```text
mvn clean
mvn compile
mvn test
mvn package
mvn install
```

执行规则：

- 同一套生命周期中，执行后面的阶段，会自动执行前面的阶段
- 不同生命周期之间互不自动触发

例子：

- 执行 `mvn package` 时，会执行 `compile`、`test` 等前置阶段
- 执行 `mvn package` 时，不会自动执行 `clean`，因为 `clean` 属于另一套生命周期

常见顺序：

```text
clean -> validate -> compile -> test -> package -> verify -> install -> site -> deploy
```

课程中重点关注：

```text
clean -> compile -> test -> package -> install
```

## 十、单元测试基础

### 1. 软件测试阶段

测试用于验证软件的正确性、完整性、安全性和质量。

常见阶段：

| 阶段 | 说明 | 常见人员 |
| --- | --- | --- |
| 单元测试 | 测试最小功能单元，通常是方法 | 开发人员 |
| 集成测试 | 测试多个单元组合后的协作是否正确 | 开发人员 |
| 系统测试 | 对完整软件系统进行全面测试 | 测试人员 |
| 验收测试 | 根据用户需求和业务流程做正式验收 | 客户 / 需求方 |

常见测试方法：

| 方法 | 说明 |
| --- | --- |
| 白盒测试 | 清楚内部结构和代码逻辑，关注代码、逻辑正确性 |
| 黑盒测试 | 不关注内部实现，关注功能、兼容性、验收结果 |
| 灰盒测试 | 结合白盒和黑盒，既看内部结构，也看外部表现 |

### 2. JUnit 简介

JUnit 是常用的 Java 单元测试框架，用于测试方法级别的功能是否正确。

相比在 `main` 方法中测试，JUnit 的优点：

- 测试代码与业务代码分离，便于维护
- 一个测试失败，不影响其他测试独立运行
- 支持自动化测试
- 可以自动分析测试结果并生成测试报告

测试代码建议放在：

```text
src/test/java
```

测试类命名建议：

```text
XxxTest
```

测试方法建议：

```java
public void testXxx() {
    // 测试逻辑
}
```

### 3. JUnit 入门

添加 JUnit 依赖：

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.9.1</version>
    <scope>test</scope>
</dependency>
```

编写测试方法：

```java
import org.junit.jupiter.api.Test;

public class UserServiceTest {

    @Test
    public void testGetAge() {
        Integer age = new UserService().getAge("110002200505091218");
        System.out.println(age);
    }
}
```

运行结果：

- 绿色：测试通过
- 红色：测试失败

## 十一、JUnit 断言

断言用于判断实际结果是否符合预期结果。如果断言失败，测试失败。

常用断言方法：

| 方法 | 作用 |
| --- | --- |
| `Assertions.assertEquals(expected, actual)` | 判断两个值是否相等 |
| `Assertions.assertNotEquals(unexpected, actual)` | 判断两个值是否不相等 |
| `Assertions.assertTrue(condition)` | 判断条件是否为 `true` |
| `Assertions.assertFalse(condition)` | 判断条件是否为 `false` |
| `Assertions.assertNull(actual)` | 判断对象是否为 `null` |
| `Assertions.assertNotNull(actual)` | 判断对象是否不为 `null` |
| `Assertions.assertSame(expected, actual)` | 判断是否为同一个对象引用 |
| `Assertions.assertNotSame(unexpected, actual)` | 判断是否不是同一个对象引用 |

示例：

```java
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

public class UserServiceTest {

    @Test
    public void testGetGender() {
        String gender = new UserService().getGender("612429198904201611");
        Assertions.assertEquals("男", gender);
    }

    @Test
    public void testGetAge() {
        Integer age = new UserService().getAge("110002200505091218");
        Assertions.assertNotEquals(18, age, "年龄不应等于 18");
    }
}
```

## 十二、JUnit 常用注解

| 注解 | 作用 |
| --- | --- |
| `@Test` | 标记测试方法 |
| `@BeforeEach` | 每个测试方法运行前执行一次 |
| `@AfterEach` | 每个测试方法运行后执行一次 |
| `@BeforeAll` | 所有测试方法运行前执行一次，方法必须是 `static` |
| `@AfterAll` | 所有测试方法运行后执行一次，方法必须是 `static` |
| `@DisplayName` | 设置测试类或测试方法的展示名称 |
| `@ParameterizedTest` | 参数化测试，可以用多组参数重复运行 |
| `@ValueSource` | 为参数化测试提供简单参数值 |

生命周期注解示例：

```java
import org.junit.jupiter.api.AfterAll;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

public class UserServiceTest {

    @BeforeEach
    public void before() {
        System.out.println("before...");
    }

    @AfterEach
    public void after() {
        System.out.println("after...");
    }

    @BeforeAll
    public static void beforeAll() {
        System.out.println("before all...");
    }

    @AfterAll
    public static void afterAll() {
        System.out.println("after all...");
    }

    @Test
    public void testGetAge() {
        Integer age = new UserService().getAge("110002200505091218");
        System.out.println(age);
    }
}
```

参数化测试示例：

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;

public class UserServiceTest {

    @DisplayName("测试获取性别")
    @ParameterizedTest
    @ValueSource(strings = {
            "612429198904201611",
            "612429198904201631",
            "612429198904201626"
    })
    public void testGetGender(String idcard) {
        String gender = new UserService().getGender(idcard);
        System.out.println(gender);
    }
}
```

## 十三、依赖范围 scope

Maven 依赖默认可以在主程序和测试程序中使用，也可能参与打包运行。

通过 `<scope>` 可以限制依赖的作用范围。

常见 scope：

| scope | 主程序 | 测试程序 | 是否参与打包 | 说明 |
| --- | --- | --- | --- | --- |
| `compile` | 是 | 是 | 是 | 默认值，编译、测试、运行都可用 |
| `test` | 否 | 是 | 否 | 只在测试代码中可用，例如 JUnit |
| `provided` | 是 | 是 | 否 | 编译、测试可用，运行环境会提供，例如 Servlet API |
| `runtime` | 否 | 是 | 是 | 编译不需要，运行需要，例如某些数据库驱动 |

JUnit 通常使用：

```xml
<scope>test</scope>
```

表示该依赖只在 `src/test` 测试环境中可用，主程序不能使用。

## 十四、Maven 常见问题

### 1. 依赖下载失败并报红

现象：

- Maven 面板依赖报红
- Reload 后依然不重新下载
- 本地仓库中出现 `xxx.lastUpdated` 文件

原因：

网络异常或下载中断导致依赖没有下载完整。Maven 生成 `.lastUpdated` 文件后，可能不会立即重新下载该依赖。

解决方式：

1. 根据依赖坐标找到本地仓库中对应目录，删除 `xxx.lastUpdated` 文件
2. 重新加载 Maven 项目
3. 如果 IDEA 仍然报红，可以关闭 IDEA 后重新打开项目

Windows 批量删除命令：

```text
del /s *.lastUpdated
```

注意：命令应在本地 Maven 仓库目录或合适的上级目录中执行，避免误删无关文件。

## 十五、速记

- Maven = Java 项目管理 + 依赖管理 + 标准构建工具
- `pom.xml` 是 Maven 项目的核心配置文件
- 坐标 = `groupId` + `artifactId` + `version`
- 依赖写在 `<dependencies>` 中，每个依赖用 `<dependency>` 表示
- 仓库查找一般是：本地仓库 -> 远程仓库/私服 -> 中央仓库
- 标准代码目录：`src/main/java`、`src/main/resources`、`src/test/java`、`src/test/resources`
- 常用 Maven 命令：`mvn clean`、`mvn compile`、`mvn test`、`mvn package`、`mvn install`
- 同一生命周期执行后面的阶段，会自动执行前面的阶段
- `mvn package` 会执行 `compile`、`test`，但不会自动执行 `clean`
- JUnit 测试类通常命名为 `XxxTest`
- 测试方法使用 `@Test`
- 断言使用 `Assertions.assertEquals(...)` 等方法
- JUnit 依赖通常设置 `<scope>test</scope>`
- Maven 依赖报红且出现 `.lastUpdated`，可删除该文件后重新加载

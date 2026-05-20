# 14-后端 Web 进阶：Maven 高级

## 一、主题概览

本章主线：

```text
分模块设计 -> Maven 继承 -> 版本锁定 -> 聚合构建 -> 私服上传下载
```

核心目标：

- 理解为什么大型项目要拆分为多个 Maven 模块。
- 掌握父工程继承、依赖统一管理、版本锁定。
- 掌握聚合工程一键构建多个模块。
- 理解 Maven 私服的作用、依赖查找顺序和发布配置。

## 二、分模块设计与开发

分模块设计：把一个 Java 项目按功能或结构拆成多个子模块。

不分模块的问题：

- 所有业务代码堆在一个工程中，维护困难。
- 多人协作容易相互影响。
- 通用组件难复用。
- 直接依赖整个项目会带入无关业务代码，影响性能且不安全。

分模块后的优势：

- 模块职责清晰，方便维护和扩展。
- 公共代码可被多个项目复用。
- 模块之间通过 Maven 坐标依赖。
- 适合多人并行开发。

常见拆分策略：

| 策略 | 示例 |
| --- | --- |
| 按功能拆分 | 商品模块、订单模块、购物车模块 |
| 按层拆分 | controller、service、mapper、pojo、utils |
| 功能 + 层混合 | 大型项目常用 |

### 1. Tlias 拆分思路

原项目中有业务代码、实体类、工具类。如果其他项目只想复用实体类和工具类，不应直接依赖整个业务项目。

拆分方案：

| 模块 | 存放内容 |
| --- | --- |
| `tlias-pojo` | 实体类、结果封装类 |
| `tlias-utils` | JWT、OSS 等工具类 |
| `tlias-web-management` | Web 业务代码 |

`tlias-web-management` 需要实体类和工具类时，直接引入依赖：

```xml
<dependency>
    <groupId>com.itheima</groupId>
    <artifactId>tlias-pojo</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>

<dependency>
    <groupId>com.itheima</groupId>
    <artifactId>tlias-utils</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

注意：实际开发中应先做模块设计，再编码。课程中基于已有项目拆分只是为了演示。

### 2. 子模块依赖示例

`tlias-pojo` 常见依赖：

```xml
<dependencies>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.34</version>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
        <version>3.2.8</version>
    </dependency>
</dependencies>
```

`tlias-utils` 常见依赖：

```xml
<dependencies>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt</artifactId>
        <version>0.9.1</version>
    </dependency>

    <dependency>
        <groupId>com.aliyun.oss</groupId>
        <artifactId>aliyun-sdk-oss</artifactId>
        <version>3.17.4</version>
    </dependency>
</dependencies>
```

## 三、Maven 继承

多个模块中经常重复配置相同依赖，如 `lombok`、`spring-boot-starter`。Maven 继承用于抽取公共配置。

作用：

- 简化子工程依赖配置。
- 统一管理依赖版本。
- 统一 Java 版本、编码等公共属性。

继承语法：

```xml
<parent>
    <groupId>com.itheima</groupId>
    <artifactId>tlias-parent</artifactId>
    <version>1.0-SNAPSHOT</version>
    <relativePath>../tlias-parent/pom.xml</relativePath>
</parent>
```

### 1. 父工程配置

Maven 一个工程只能有一个父工程。SpringBoot 项目通常已经继承 `spring-boot-starter-parent`，所以可采用多重继承：

```text
tlias-pojo / tlias-utils / tlias-web-management
-> 继承 tlias-parent
-> tlias-parent 继承 spring-boot-starter-parent
```

父工程 `tlias-parent`：

```xml
<project>
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.8</version>
        <relativePath/>
    </parent>

    <groupId>com.itheima</groupId>
    <artifactId>tlias-parent</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
</project>
```

打包方式：

| packaging | 说明 |
| --- | --- |
| `jar` | 普通 Java 模块，SpringBoot 项目常用 |
| `war` | 传统 Web 程序，需要外部 Tomcat |
| `pom` | 父工程或聚合工程，只做管理，不写业务代码 |

### 2. 父工程配置公共依赖

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
        <version>3.2.8</version>
    </dependency>

    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.34</version>
    </dependency>
</dependencies>
```

子工程继承父工程后，会直接拥有这些依赖。

注意：

- 子工程配置父工程后，`groupId` 可以省略，会从父工程继承。
- `relativePath` 指定父工程 `pom.xml` 的相对路径。
- `../` 表示上一级目录。

## 四、版本锁定

有些依赖不是所有模块都需要，不适合直接放在父工程 `<dependencies>` 中；但同一个项目中，版本又应该统一。

解决方案：父工程使用 `<dependencyManagement>` 统一管理版本。

父工程：

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt</artifactId>
            <version>0.9.1</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

子工程：

```xml
<dependencies>
    <dependency>
        <groupId>io.jsonwebtoken</groupId>
        <artifactId>jjwt</artifactId>
    </dependency>
</dependencies>
```

关键区别：

| 配置 | 作用 |
| --- | --- |
| `<dependencies>` | 直接引入依赖，子工程会继承 |
| `<dependencyManagement>` | 只管理依赖版本，不会真正引入依赖 |

也就是说：`dependencyManagement` 中声明的依赖，子工程需要使用时仍要自己写 `<dependency>`，只是不用写 `<version>`。

### 1. 属性集中管理版本

父工程可把版本号抽到 `<properties>`：

```xml
<properties>
    <spring-boot.version>3.2.8</spring-boot.version>
    <lombok.version>1.18.34</lombok.version>
    <jwt.version>0.9.1</jwt.version>
    <aliyun.oss.version>3.17.4</aliyun.oss.version>
</properties>
```

引用属性：

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt</artifactId>
    <version>${jwt.version}</version>
</dependency>
```

好处：升级依赖时只改父工程属性值。

## 五、Maven 聚合

分模块后，模块之间有依赖关系。如果逐个模块执行 `install`、`package`，会非常繁琐。

聚合：将多个模块组织成一个整体，在聚合工程上一键构建。

特点：

- 聚合工程通常也是 `pom` 打包。
- 聚合工程不写业务代码。
- 通常父工程和聚合工程合二为一。

在 `tlias-parent` 中配置：

```xml
<modules>
    <module>../tlias-pojo</module>
    <module>../tlias-utils</module>
    <module>../tlias-web-management</module>
</modules>
```

然后在聚合工程执行：

```text
mvn clean
mvn compile
mvn test
mvn package
mvn install
```

Maven 会根据模块依赖关系自动按正确顺序构建。

### 1. 继承与聚合对比

| 对比项 | 继承 | 聚合 |
| --- | --- | --- |
| 作用 | 简化配置、统一依赖管理 | 一键构建多个模块 |
| 配置位置 | 子模块中配置父工程 | 聚合工程中配置子模块 |
| 父工程感知子模块 | 不感知 | 感知 |
| 打包方式 | 通常为 `pom` | 通常为 `pom` |

## 六、Maven 私服

私服是一种特殊的远程仓库，部署在公司局域网或内网服务器中。

作用：

- 公司内部模块共享。
- 代理中央仓库，提高下载速度和稳定性。
- 统一管理公司内部依赖。

依赖查找顺序：

```text
本地仓库 -> 私服仓库 -> 中央仓库
```

如果公司 A 团队开发了 `tlias-utils`，不能让 B 团队直接访问 A 的本地仓库，也不能随意上传到中央仓库。正确做法是上传到公司私服，其他团队从私服下载。

私服仓库常见类型：

| 仓库 | 作用 |
| --- | --- |
| RELEASE | 存储稳定发布版本 |
| SNAPSHOT | 存储开发中的快照版本 |
| Central / Public | 代理或聚合第三方依赖 |

版本含义：

| 类型 | 说明 |
| --- | --- |
| RELEASE | 功能稳定，可发布使用 |
| SNAPSHOT | 开发中，不稳定，可持续更新 |

## 七、私服配置

发布到私服通常需要三类配置：

```text
settings.xml 配用户名密码
-> settings.xml 配下载地址
-> 项目 pom.xml 配上传地址
-> 执行 mvn deploy
```

### 1. 配置用户名和密码

在 Maven 安装目录 `conf/settings.xml` 的 `<servers>` 中配置：

```xml
<server>
    <id>maven-releases</id>
    <username>admin</username>
    <password>admin</password>
</server>

<server>
    <id>maven-snapshots</id>
    <username>admin</username>
    <password>admin</password>
</server>
```

### 2. 配置下载镜像

在 `settings.xml` 的 `<mirrors>` 中配置：

```xml
<mirror>
    <id>maven-public</id>
    <mirrorOf>*</mirrorOf>
    <url>http://localhost:8081/repository/maven-public/</url>
</mirror>
```

### 3. 配置仓库 Profile

```xml
<profile>
    <id>allow-snapshots</id>
    <activation>
        <activeByDefault>true</activeByDefault>
    </activation>
    <repositories>
        <repository>
            <id>maven-public</id>
            <url>http://localhost:8081/repository/maven-public/</url>
            <releases>
                <enabled>true</enabled>
            </releases>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>
</profile>
```

### 4. 配置上传地址

在项目父工程 `pom.xml` 中配置：

```xml
<distributionManagement>
    <repository>
        <id>maven-releases</id>
        <url>http://localhost:8081/repository/maven-releases/</url>
    </repository>

    <snapshotRepository>
        <id>maven-snapshots</id>
        <url>http://localhost:8081/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

注意：`distributionManagement` 中的 `id` 必须和 `settings.xml` 中 `<server>` 的 `id` 对应。

### 5. 发布到私服

```text
mvn deploy
```

如果当前项目版本是 `1.0-SNAPSHOT`，会发布到快照仓库；如果是正式版本，会发布到 release 仓库。

## 速记

- 分模块是为了维护、复用、协作和安全。
- 公共实体类适合放 `pojo` 模块，公共工具类适合放 `utils` 模块。
- 父工程打包方式用 `pom`。
- Maven 不支持多继承，但支持多重继承。
- `<dependencies>` 会真正引入依赖。
- `<dependencyManagement>` 只锁版本，不引入依赖。
- `<properties>` 适合集中维护版本号。
- 聚合用 `<modules>`，用于一键构建多个模块。
- 继承在子工程配置，聚合在父/聚合工程配置。
- 私服用于公司内部资源共享，依赖查找顺序是本地仓库、私服、中央仓库。
- 上传私服执行 `deploy`。

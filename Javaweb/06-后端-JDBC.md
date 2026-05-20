# 06-Web 后端基础：Java 操作数据库

## 一、主题概览

本章主线：

```text
JDBC -> SQL 注入与预编译 SQL -> MyBatis 快速入门 -> MyBatis CRUD -> XML 映射 -> SpringBoot 配置文件
```

核心关系：

| 技术 | 作用 |
| --- | --- |
| JDBC | Java 操作关系型数据库的底层 API |
| MyBatis | 持久层框架，用于简化 JDBC 开发 |
| 数据库连接池 | 复用数据库连接，降低频繁创建和销毁连接的开销 |
| `application.properties` / `application.yml` | SpringBoot 项目的配置文件 |

Java 后端项目通常不会直接大量编写原生 JDBC，而是使用基于 JDBC 封装的持久层框架，例如 MyBatis、MyBatisPlus、Hibernate、Spring Data JPA。本章重点是先理解 JDBC，再学习主流的 MyBatis。

## 二、JDBC

### 1. JDBC 介绍

JDBC（Java DataBase Connectivity）是 Java 语言操作关系型数据库的一套 API。

本质：

- Sun 公司定义的一套数据库操作规范，即接口。
- 各数据库厂商实现这套接口，并提供数据库驱动 jar 包。
- Java 程序面向 JDBC 接口编程，真正执行数据库操作的是驱动包中的实现类。

### 2. 准备数据

创建数据库 `web`，并准备 `user` 表：

```sql
create table user(
    id int unsigned primary key auto_increment comment 'ID,主键',
    username varchar(20) comment '用户名',
    password varchar(32) comment '密码',
    name varchar(10) comment '姓名',
    age tinyint unsigned comment '年龄'
) comment '用户表';

insert into user(id, username, password, name, age) values
    (1, 'daqiao', '123456', '大乔', 22),
    (2, 'xiaoqiao', '123456', '小乔', 18),
    (3, 'diaochan', '123456', '貂蝉', 24),
    (4, 'lvbu', '123456', '吕布', 28),
    (5, 'zhaoyun', '12345678', '赵云', 27);
```

Maven 依赖：

```xml
<dependencies>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>8.0.30</version>
    </dependency>

    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.9.3</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### 3. JDBC 查询数据

需求：基于 JDBC 实现用户登录查询。

SQL：

```sql
select * from user where username = 'daqiao' and password = '123456';
```

JDBC 最小示例：

```java
@ParameterizedTest
@CsvSource({"daqiao,123456"})
public void testJdbc(String username, String password) throws Exception {
    Connection conn = DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/web", "root", "1234");

    PreparedStatement pstmt = conn.prepareStatement(
            "select * from user where username = ? and password = ?");
    pstmt.setString(1, username);
    pstmt.setString(2, password);

    ResultSet rs = pstmt.executeQuery();
    while (rs.next()) {
        Integer id = rs.getInt("id");
        String uName = rs.getString("username");
        String pwd = rs.getString("password");
        String name = rs.getString("name");
        Integer age = rs.getInt("age");
        System.out.println(id + "," + uName + "," + pwd + "," + name + "," + age);
    }

    rs.close();
    pstmt.close();
    conn.close();
}
```

JDBC 查询流程：

1. 通过 `DriverManager.getConnection(...)` 获取数据库连接。
2. 通过 `Connection.prepareStatement(...)` 创建预编译 SQL 对象。
3. 通过 `setXxx(参数位置, 参数值)` 设置占位符参数。
4. 调用 `executeQuery()` 执行 DQL 查询。
5. 使用 `ResultSet` 解析查询结果。
6. 关闭 `ResultSet`、`PreparedStatement`、`Connection`。

### 4. ResultSet

`ResultSet` 是结果集对象，用于封装 DQL 查询结果。

常用方法：

| 方法 | 说明 |
| --- | --- |
| `next()` | 将光标向下移动一行，并判断当前行是否有效 |
| `getXxx(列名)` | 根据列名获取当前行数据，推荐使用 |
| `getXxx(列编号)` | 根据列编号获取当前行数据，列编号从 `1` 开始 |

`next()` 返回值：

- `true`：当前行有效，有数据。
- `false`：当前行无效，没有更多数据。

### 5. 预编译 SQL

SQL 写法分两类。

静态 SQL：参数直接写死或拼接在 SQL 中。

```java
conn.prepareStatement(
        "select * from user where username = 'daqiao' and password = '123456'");
```

预编译 SQL：使用 `?` 占位，再设置参数。

```java
PreparedStatement pstmt = conn.prepareStatement(
        "select * from user where username = ? and password = ?");
pstmt.setString(1, "daqiao");
pstmt.setString(2, "123456");
ResultSet rs = pstmt.executeQuery();
```

推荐使用预编译 SQL，原因：

- 防止 SQL 注入。
- 数据库可对 SQL 进行预处理，性能更好。
- 参数和值分离，代码更清晰。

### 6. SQL 注入

SQL 注入：通过控制用户输入，改变原本 SQL 语句的语义，从而绕过校验或攻击服务器。

危险写法示例：

```java
String sql = "select * from user where username = '" + username
        + "' and password = '" + password + "'";
```

如果密码传入：

```text
' or '1' = '1
```

拼接后可能变成：

```sql
select * from user
where username = 'xxx' and password = '' or '1' = '1';
```

`or '1' = '1'` 永远成立，可能导致错误登录成功。

解决方式：使用预编译 SQL。

```java
PreparedStatement pstmt = conn.prepareStatement(
        "select * from user where username = ? and password = ?");
pstmt.setString(1, username);
pstmt.setString(2, password);
```

预编译 SQL 会把输入值当作参数处理，即使输入内容包含 SQL 片段，也只会作为普通字符串参与匹配。

### 7. JDBC 增删改

需求：根据 `id` 修改用户密码和年龄。

```java
@ParameterizedTest
@CsvSource({"1,123456,25"})
public void testUpdate(int userId, String newPassword, int newAge) throws Exception {
    Connection conn = DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/web", "root", "1234");

    String sql = "update user set password = ?, age = ? where id = ?";
    PreparedStatement pstmt = conn.prepareStatement(sql);
    pstmt.setString(1, newPassword);
    pstmt.setInt(2, newAge);
    pstmt.setInt(3, userId);

    int rows = pstmt.executeUpdate();
    System.out.println(rows + " row(s) updated.");

    pstmt.close();
    conn.close();
}
```

JDBC 执行方法对比：

| 方法 | 对应 SQL | 返回值 |
| --- | --- | --- |
| `executeQuery()` | DQL 查询语句 | `ResultSet` |
| `executeUpdate()` | DML 增删改语句 | 影响的记录数 |

## 三、MyBatis

### 1. MyBatis 介绍

MyBatis 是一款优秀的持久层框架，用于简化 JDBC 开发。

关键概念：

| 概念 | 说明 |
| --- | --- |
| 持久层 | 数据访问层，通常也叫 DAO 层，用于操作数据库 |
| 框架 | 可复用、通用的软件基础代码模型，在其基础上开发更高效、规范 |

MyBatis 相比 JDBC 的优势：

- 数据库连接信息写在配置文件中，避免硬编码。
- 查询结果的解析和对象封装由框架自动完成。
- 底层使用数据库连接池，避免频繁创建和销毁连接。
- Mapper 接口中专注编写 SQL，业务代码更简洁。

官网：https://mybatis.org/mybatis-3/zh/index.html

### 2. 快速入门

需求：使用 MyBatis 查询所有用户数据。

#### 2.1 创建 SpringBoot 工程

创建 SpringBoot 工程时引入：

- MyBatis Framework
- MySQL Driver
- Lombok

#### 2.2 实体类

表字段和实体类属性名保持对应：

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {
    private Integer id;
    private String username;
    private String password;
    private String name;
    private Integer age;
}
```

#### 2.3 配置数据库连接

`application.properties`：

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/web
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.username=root
spring.datasource.password=root@1234
```

#### 2.4 Mapper 接口

Mapper 接口一般放在引导类所在包或其子包下。

```java
@Mapper
public interface UserMapper {
    @Select("select * from user")
    List<User> findAll();
}
```

注解说明：

| 注解 | 说明 |
| --- | --- |
| `@Mapper` | 标识 MyBatis 的 Mapper 接口，运行时框架会生成代理对象并交给 Spring IOC 管理 |
| `@Select` | 声明查询 SQL |
| `@Insert` | 声明新增 SQL |
| `@Update` | 声明修改 SQL |
| `@Delete` | 声明删除 SQL |

#### 2.5 单元测试

```java
@SpringBootTest
class SpringbootMybatisQuickstartApplicationTests {

    @Autowired
    private UserMapper userMapper;

    @Test
    public void testFindAll() {
        List<User> userList = userMapper.findAll();
        userList.forEach(System.out::println);
    }
}
```

注意：测试类所在包通常需要和 SpringBoot 引导类所在包相同，或位于其子包下，确保组件扫描能扫描到 Mapper。

### 3. 辅助配置

#### 3.1 SQL 提示

在 Mapper 注解中写 SQL 时，如果 IDEA 无法识别表名、字段名，可以在 IDEA 中配置数据库连接。

该配置只影响编码时的 SQL 提示和校验，不影响程序运行。

#### 3.2 MyBatis 日志输出

开启控制台 SQL 日志：

```properties
mybatis.configuration.log-impl=org.apache.ibatis.logging.stdout.StdOutImpl
```

开启后运行测试，可在控制台看到 MyBatis 执行的 SQL 和参数信息。

### 4. JDBC 与 MyBatis 对比

| 问题 | JDBC | MyBatis |
| --- | --- | --- |
| 数据库连接信息 | 常硬编码在 Java 代码中 | 写在 SpringBoot 配置文件中 |
| 结果集封装 | 手动解析 `ResultSet` | 自动映射成 Java 对象 |
| 连接管理 | 手动获取和关闭连接 | 底层结合连接池管理 |
| 开发关注点 | 连接、SQL、参数、结果解析都要处理 | 重点关注配置和 Mapper SQL |

使用 SpringBoot + MyBatis 操作数据库，可以提升开发效率并减少资源浪费。

## 四、数据库连接池

### 1. 连接池作用

没有连接池时，每次执行 SQL 都需要：

```text
创建 Connection -> 执行 SQL -> 关闭 Connection
```

频繁创建和销毁连接会浪费资源。

数据库连接池是一个容器，负责分配和管理数据库连接：

- 程序启动时预先创建一定数量的 `Connection`。
- 执行 SQL 时从连接池获取连接。
- 使用完连接后归还连接池，而不是直接销毁。
- 空闲过久的连接可由连接池自动释放。

连接池好处：

- 资源重用。
- 提升系统响应速度。
- 避免数据库连接遗漏。

### 2. DataSource

Java 官方提供数据库连接池标准接口：`javax.sql.DataSource`。

核心方法：

```java
Connection getConnection() throws SQLException;
```

第三方连接池需要实现 `DataSource` 接口。

常见产品：

| 连接池 | 说明 |
| --- | --- |
| Hikari | SpringBoot 默认连接池，性能优秀 |
| Druid | 阿里巴巴开源连接池，功能丰富 |
| C3P0 | 较早期连接池产品 |
| DBCP | Apache 提供的连接池产品 |

### 3. 切换 Druid 连接池

引入依赖：

```xml
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>druid-spring-boot-starter</artifactId>
    <version>1.2.19</version>
</dependency>
```

配置：

```properties
spring.datasource.type=com.alibaba.druid.pool.DruidDataSource
spring.datasource.druid.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.druid.url=jdbc:mysql://localhost:3306/web
spring.datasource.druid.username=root
spring.datasource.druid.password=1234
```

参考地址：https://github.com/alibaba/druid/tree/master/druid-spring-boot-starter

## 五、MyBatis 增删改查

### 1. 参数占位符

MyBatis 常见占位符：

| 占位符 | 特点 | 是否推荐 |
| --- | --- | --- |
| `#{...}` | 生成预编译 SQL，参数以 `?` 形式传入 | 推荐 |
| `${...}` | 字符串拼接，存在 SQL 注入风险 | 不推荐常规使用 |

企业项目中，强烈建议优先使用 `#{...}`。

### 2. 删除

需求：根据 ID 删除用户。

```java
@Delete("delete from user where id = #{id}")
Integer deleteById(Integer id);
```

测试：

```java
@Test
public void testDeleteById() {
    userMapper.deleteById(5);
}
```

DML 方法可以定义返回值，返回影响的记录数。

### 3. 新增

需求：添加一个用户。

```java
@Insert("insert into user(username, password, name, age) " +
        "values(#{username}, #{password}, #{name}, #{age})")
void insert(User user);
```

测试：

```java
@Test
public void testInsert() {
    User user = new User();
    user.setUsername("admin");
    user.setPassword("123456");
    user.setName("管理员");
    user.setAge(30);
    userMapper.insert(user);
}
```

多个参数可以封装为对象，在 SQL 中通过 `#{对象属性名}` 取值。

### 4. 修改

需求：根据 ID 更新用户信息。

```java
@Update("update user set username = #{username}, password = #{password}, " +
        "name = #{name}, age = #{age} where id = #{id}")
void update(User user);
```

测试：

```java
@Test
public void testUpdate() {
    User user = new User();
    user.setId(6);
    user.setUsername("admin666");
    user.setPassword("123456");
    user.setName("管理员");
    user.setAge(30);
    userMapper.update(user);
}
```

### 5. 查询

需求：根据用户名和密码查询用户。

```java
@Select("select * from user where username = #{username} and password = #{password}")
User findByUsernameAndPassword(@Param("username") String username,
                               @Param("password") String password);
```

测试：

```java
@Test
public void testFindByUsernameAndPassword() {
    User user = userMapper.findByUsernameAndPassword("admin666", "123456");
    System.out.println(user);
}
```

`@Param` 用于给 Mapper 方法形参起名，SQL 中可通过 `#{参数名}` 获取参数。

补充：基于官方骨架创建的 SpringBoot 项目，接口编译时通常会保留方法形参名，此时 `@Param` 在部分场景可以省略；但多个简单参数时，显式使用 `@Param` 更清楚。

## 六、MyBatis XML 映射配置

### 1. 注解方式与 XML 方式

MyBatis 有两种常见开发方式：

| 方式 | 适用场景 |
| --- | --- |
| 注解 | 简单增删改查 |
| XML 映射文件 | 复杂 SQL、动态 SQL、较长 SQL |

结论：简单 SQL 可用注解；复杂 SQL 建议使用 XML 映射文件。

### 2. XML 映射文件规范

使用 XML 映射文件需要遵守：

1. XML 映射文件名与 Mapper 接口名一致。
2. XML 映射文件和 Mapper 接口放在相同包路径下。
3. `<mapper>` 的 `namespace` 属性与 Mapper 接口全限定名一致。
4. XML 中 SQL 标签的 `id` 与 Mapper 接口方法名一致。
5. SQL 标签的返回类型与 Mapper 方法返回类型保持一致。

### 3. XML 示例

Mapper 接口：

```java
@Mapper
public interface UserMapper {
    List<User> findAll();
}
```

`UserMapper.xml`：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.itheima.mapper.UserMapper">

    <select id="findAll" resultType="com.itheima.pojo.User">
        select * from user
    </select>

</mapper>
```

说明：

- `<select>`：用于编写查询语句。
- `id`：对应 Mapper 接口中的方法名。
- `resultType`：查询返回的单条记录要封装成的类型。
- `namespace`：对应 Mapper 接口全限定名。

注意：同一个 Mapper 方法对应的 SQL，要么使用注解配置，要么使用 XML 配置，不要同时配置。

### 4. MyBatisX

MyBatisX 是 IDEA 中用于提升 MyBatis 开发效率的插件，常用能力：

- Mapper 接口和 XML 映射文件之间快速跳转。
- 根据接口方法生成 XML SQL 片段。
- 辅助定位 SQL 与方法的对应关系。

## 七、SpringBoot 配置文件

### 1. 配置文件类型

SpringBoot 支持多种配置文件：

| 文件 | 格式特点 |
| --- | --- |
| `application.properties` | `key=value`，配置较多时层级不够清晰 |
| `application.yml` / `application.yaml` | 通过缩进表达层级，结构更清晰 |

项目开发中通常推荐使用 `application.yml`，简洁、层级清楚、以数据为中心。

### 2. YAML 基本语法

YAML 语法规则：

- 大小写敏感。
- 属性值前必须有空格作为分隔符。
- 使用缩进表示层级关系。
- 缩进不允许使用 Tab，只能使用空格。
- 同一层级左侧必须对齐。
- `#` 表示注释。

对象 / Map：

```yaml
user:
  name: zhangsan
  age: 18
  password: 123456
```

数组 / List / Set：

```yaml
hobby:
  - java
  - game
  - sport
```

注意：如果配置项的值以 `0` 开头，建议使用引号包裹，因为 YAML 中以 `0` 开头可能被解析为八进制。

```yaml
code: '0123'
```

### 3. 数据库与 MyBatis 配置示例

`application.properties` 写法：

```properties
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/web01
spring.datasource.username=root
spring.datasource.password=root@1234
mybatis.configuration.log-impl=org.apache.ibatis.logging.stdout.StdOutImpl
```

`application.yml` 写法：

```yaml
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/web01
    username: root
    password: root@1234

mybatis:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
```

## 八、常用地址

| 地址 | 说明 |
| --- | --- |
| https://mybatis.org/mybatis-3/zh/index.html | MyBatis 官方文档 |
| https://mybatis.net.cn/getting-started.html | MyBatis 中文文档 |
| https://github.com/alibaba/druid/tree/master/druid-spring-boot-starter | Druid SpringBoot Starter |

## 九、速记

- JDBC 是 Java 操作关系型数据库的底层 API，本质是一组接口。
- 数据库厂商提供 JDBC 驱动，Java 程序通过驱动真正访问数据库。
- JDBC 查询用 `executeQuery()`，返回 `ResultSet`。
- JDBC 增删改用 `executeUpdate()`，返回影响记录数。
- `ResultSet.next()` 用于移动光标并判断当前行是否有效。
- 项目开发中优先使用预编译 SQL：`?` + `setXxx(...)`。
- 拼接 SQL 容易产生 SQL 注入。
- MyBatis 是持久层框架，用于简化 JDBC。
- Mapper 接口加 `@Mapper` 后，MyBatis 会生成代理对象并交给 Spring 管理。
- `@Select`、`@Insert`、`@Update`、`@Delete` 分别对应查询、新增、修改、删除。
- MyBatis 中 `#{...}` 是预编译参数占位，推荐使用。
- `${...}` 是字符串拼接，存在 SQL 注入风险。
- 多个简单参数建议使用 `@Param` 明确参数名。
- 简单 SQL 可用注解，复杂 SQL 建议写 XML 映射文件。
- XML 映射文件需与 Mapper 接口同名、同包，`namespace` 对应接口全限定名，SQL 的 `id` 对应方法名。
- 数据库连接池复用 `Connection`，减少频繁创建和销毁连接的开销。
- SpringBoot 默认连接池是 Hikari，也可切换为 Druid。
- SpringBoot 推荐使用 `application.yml` 管理层级较多的配置。

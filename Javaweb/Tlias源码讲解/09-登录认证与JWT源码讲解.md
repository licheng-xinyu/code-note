# 09-登录认证与JWT源码讲解

## 一、为什么单独讲登录认证

前面几个模块主要讲业务数据：

```text
部门管理 -> 管理 dept 表
员工管理 -> 管理 emp 表和 emp_expr 表
班级学员 -> 管理 clazz 表和 student 表
报表统计 -> 查询聚合数据
文件上传 -> 上传文件并返回 URL
```

登录认证不直接对应某一个业务表的 CRUD，它解决的是另一个问题：

```text
谁正在访问系统？
这个请求有没有登录？
后端怎样知道当前操作人是谁？
```

在 `tlias-web-management` 中，登录认证的主线可以概括为：

```text
用户提交用户名和密码
  -> POST /login
  -> LoginController 接收登录请求
  -> EmpServiceImpl.login 查询员工
  -> 查询成功后 JwtUtils.generateToken 生成 JWT
  -> LoginInfo 把员工信息和 token 返回给前端
  -> 前端后续请求在请求头携带 token
  -> TokenFilter 统一拦截请求
  -> JwtUtils.parseToken 校验 token
  -> CurrentHolder 保存当前登录员工 ID
  -> 请求进入后续 Controller / Service
  -> 请求结束后清理 ThreadLocal
```

本篇重点讲清四件事：

- 登录接口如何根据用户名和密码查询员工；
- 登录成功后如何生成并返回 JWT；
- 后续请求如何通过 `TokenFilter` 做统一登录校验；
- 当前登录员工 ID 如何通过 `ThreadLocal` 传给后续 AOP 操作日志。

## 二、核心文件

登录认证相关文件：

```text
tlias-web-management/src/main/java/com/itheima
├── TliasWebManagementApplication.java
├── controller
│   └── LoginController.java
├── service
│   ├── EmpService.java
│   └── impl/EmpServiceImpl.java
├── mapper
│   └── EmpMapper.java
├── pojo
│   ├── Emp.java
│   ├── LoginInfo.java
│   └── Result.java
├── utils
│   ├── JwtUtils.java
│   └── CurrentHolder.java
├── filter
│   └── TokenFilter.java
├── interceptor
│   └── TokenInterceptor.java
└── config
    └── WebConfig.java
```

其中：

- `LoginController`：提供 `/login` 登录入口；
- `EmpServiceImpl.login`：处理登录业务，查询员工并生成 token；
- `EmpMapper.selectByUsernameAndPassword`：根据用户名和密码查询员工；
- `LoginInfo`：封装登录成功后返回给前端的数据；
- `JwtUtils`：负责 JWT 生成和解析；
- `TokenFilter`：统一拦截请求并校验 token，是当前项目的主认证链路；
- `CurrentHolder`：用 `ThreadLocal` 保存当前登录员工 ID；
- `TliasWebManagementApplication`：通过 `@ServletComponentScan` 开启 Servlet 组件扫描；
- `TokenInterceptor` 和 `WebConfig`：拦截器方案示例，当前源码中没有启用。

## 三、接口总览

登录接口只有一个：

| 请求方式和路径 | Controller 方法 | 请求参数 | 返回数据 |
| --- | --- | --- | --- |
| `POST /login` | `LoginController.login()` | `Emp` JSON | `LoginInfo` |

请求体示例：

```json
{
  "username": "jinyong",
  "password": "123456"
}
```

登录成功响应中的核心数据是：

```json
{
  "id": 1,
  "username": "jinyong",
  "name": "金庸",
  "token": "eyJhbGciOiJIUzI1NiJ9..."
}
```

登录失败时返回：

```text
用户名或密码错误
```

注意：登录接口本身不需要 token，因为用户还没有登录。真正需要校验 token 的是登录之后访问的其他接口。

## 四、整体认证链路

登录认证可以分成两条链路看。

### 1. 登录发令牌

```text
POST /login
  -> LoginController.login(@RequestBody Emp emp)
  -> EmpServiceImpl.login(emp)
  -> EmpMapper.selectByUsernameAndPassword(emp)
  -> 查询 emp 表
  -> 查到员工后组装 claims
  -> JwtUtils.generateToken(claims)
  -> new LoginInfo(id, username, name, jwt)
  -> Result.success(info)
```

这条链路解决的是：

```text
账号密码正确时，给前端一张后续访问系统的凭证。
```

### 2. 请求校验令牌

```text
前端请求其他接口
  -> 请求头携带 token
  -> TokenFilter 拦截
  -> 判断是否是 /login
  -> 不是登录请求则读取请求头 token
  -> token 为空，返回 401
  -> token 存在，JwtUtils.parseToken(token)
  -> 解析失败，返回 401
  -> 解析成功，取出员工 ID
  -> CurrentHolder.setCurrentId(empId)
  -> filterChain.doFilter(request, response)
  -> Controller / Service / Mapper 正常执行
  -> CurrentHolder.remove()
```

这条链路解决的是：

```text
访问业务接口前，先确认请求携带的登录凭证是否合法。
```

## 五、LoginController：登录请求入口

`LoginController`：

```java
@Slf4j
@RestController
public class LoginController {

    @Autowired
    private EmpService empService;

    @PostMapping("/login")
    public Result login(@RequestBody Emp emp){
        log.info("登录: {}", emp);
        LoginInfo info =  empService.login(emp);
        if (info != null){
            return Result.success(info);
        }
        return Result.error("用户名或密码错误");
    }
}
```

这个 Controller 的职责很薄：

- 接收前端提交的 JSON；
- 把用户名和密码交给 `EmpService`；
- 根据 Service 返回值判断登录是否成功；
- 成功返回 `Result.success(info)`；
- 失败返回 `Result.error("用户名或密码错误")`。

### 1. 为什么使用 @RequestBody

登录请求提交的是 JSON：

```json
{
  "username": "jinyong",
  "password": "123456"
}
```

所以方法参数写成：

```java
public Result login(@RequestBody Emp emp)
```

`@RequestBody` 的作用是把请求体中的 JSON 反序列化成 `Emp` 对象。

当前登录只需要 `username` 和 `password` 两个字段，但源码直接复用了 `Emp` 实体类接收参数。这在教学项目中比较直观：登录查询本来就要从员工表中按账号密码找员工。

### 2. Controller 不直接生成 token

`LoginController` 没有自己调用 `JwtUtils.generateToken`，而是调用：

```java
LoginInfo info = empService.login(emp);
```

这是因为“登录是否成功”属于业务判断：

```text
根据用户名和密码查员工
查到后组装登录成功信息
查不到返回 null
```

所以放在 Service 层更符合项目分层。

Controller 只关心最终结果：

```text
info != null -> 登录成功
info == null -> 登录失败
```

## 六、EmpServiceImpl.login：登录业务主线

`EmpServiceImpl.login`：

```java
@Override
public LoginInfo login(Emp emp) {
    //1. 调用mapper接口, 根据用户名和密码查询员工信息
    Emp e = empMapper.selectByUsernameAndPassword(emp);

    //2. 判断: 判断是否存在这个员工, 如果存在, 组装登录成功信息
    if(e != null){
        log.info("登录成功, 员工信息: {}", e);
        //生成JWT令牌
        Map<String, Object> claims = new HashMap<>();
        claims.put("id", e.getId());
        claims.put("username", e.getUsername());
        String jwt = JwtUtils.generateToken(claims);

        return new LoginInfo(e.getId(), e.getUsername(), e.getName(), jwt);
    }

    //3. 不存在, 返回null
    return null;
}
```

这段代码可以拆成三步。

### 1. 查询员工

```java
Emp e = empMapper.selectByUsernameAndPassword(emp);
```

登录的本质是一次查询：

```text
select ... from emp where username = ? and password = ?
```

如果能查到员工，说明用户名和密码匹配；如果查不到，说明登录失败。

### 2. 生成 JWT

查到员工后，先准备 token 中要保存的信息：

```java
Map<String, Object> claims = new HashMap<>();
claims.put("id", e.getId());
claims.put("username", e.getUsername());
```

这里放了两个字段：

| 字段 | 作用 |
| --- | --- |
| `id` | 后续识别当前登录员工 |
| `username` | 保存用户名，便于需要时读取 |

然后调用：

```java
String jwt = JwtUtils.generateToken(claims);
```

这一步生成的 `jwt` 是一个字符串，前端后续请求会把它放到请求头里。

### 3. 返回 LoginInfo

登录成功后返回：

```java
return new LoginInfo(e.getId(), e.getUsername(), e.getName(), jwt);
```

也就是：

```text
员工 ID + 用户名 + 姓名 + token
```

密码不会返回给前端。

## 七、EmpMapper：根据用户名和密码查员工

`EmpMapper` 中登录查询方法：

```java
@Select("select id, username, name from emp where username = #{username} and password = #{password}")
Emp selectByUsernameAndPassword(Emp emp);
```

这里有三个关键点。

### 1. 参数来自 Emp 对象

方法参数是：

```java
Emp emp
```

SQL 中使用：

```sql
where username = #{username} and password = #{password}
```

`#{username}` 会读取 `emp.getUsername()`，`#{password}` 会读取 `emp.getPassword()`。

### 2. 查询结果不包含 password

SQL 只查了：

```sql
select id, username, name
```

没有把 `password` 查出来，也没有返回给前端。这是一个好习惯：登录成功后，业务只需要员工身份信息，不需要再暴露密码字段。

### 3. 当前项目使用明文密码匹配

当前教学源码直接使用：

```sql
username = #{username} and password = #{password}
```

这能帮助初学者看清登录查询的本质。真实项目通常会保存密码哈希值，而不是保存明文密码；登录时也会做加盐哈希比对。本篇只讲当前源码主线，不展开密码加密方案。

## 八、LoginInfo：登录成功响应对象

`LoginInfo`：

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class LoginInfo {
    private Integer id;
    private String username;
    private String name;
    private String token;
}
```

它只用于封装登录成功后的响应数据。

字段含义：

| 字段 | 含义 |
| --- | --- |
| `id` | 员工 ID |
| `username` | 登录用户名 |
| `name` | 员工姓名 |
| `token` | JWT 令牌 |

前端拿到 `token` 后，后续访问员工、部门、班级、学员、报表等接口时，都应该在请求头中携带它。

当前项目约定的请求头名称是：

```text
token
```

所以后端读取时也是：

```java
request.getHeader("token")
```

## 九、JwtUtils：生成和解析 JWT

`JwtUtils` 是登录认证中最核心的工具类之一。

```java
public class JwtUtils {

    private static final String SECRET_KEY = "aXRoZWltYQ=="; // 秘钥
    private static final long EXPIRATION_TIME = 12 * 60 * 60 * 1000; // 12小时

    public static String generateToken(Map<String, Object> claims) {
        return Jwts.builder()
                .signWith(SignatureAlgorithm.HS256, SECRET_KEY)
                .addClaims(claims)
                .setExpiration(new Date(System.currentTimeMillis() + EXPIRATION_TIME))
                .compact();
    }

    public static Claims parseToken(String token) throws Exception {
        return Jwts.parser()
                .setSigningKey(SECRET_KEY)
                .parseClaimsJws(token)
                .getBody();
    }
}
```

这个类提供两个静态方法：

| 方法 | 作用 |
| --- | --- |
| `generateToken` | 根据 claims 生成 JWT 字符串 |
| `parseToken` | 解析并校验 JWT，返回 Claims |

### 1. SECRET_KEY：签名密钥

```java
private static final String SECRET_KEY = "aXRoZWltYQ==";
```

生成 token 和解析 token 用的是同一个密钥。

它的作用不是“加密整个 JWT 内容”，而是参与签名计算。后端解析 token 时，会用这个密钥验证 token 有没有被篡改。

如果前端或别人随便改 token 中的内容，签名校验会失败，`parseToken` 会抛异常。

### 2. EXPIRATION_TIME：过期时间

```java
private static final long EXPIRATION_TIME = 12 * 60 * 60 * 1000;
```

这里表示 token 有效期为 12 小时。

生成 token 时设置：

```java
.setExpiration(new Date(System.currentTimeMillis() + EXPIRATION_TIME))
```

过期之后再访问业务接口，`JwtUtils.parseToken(token)` 会解析失败，`TokenFilter` 就会返回 401。

### 3. generateToken：登录成功时调用

`EmpServiceImpl.login` 中调用：

```java
String jwt = JwtUtils.generateToken(claims);
```

`claims` 中放入：

```text
id
username
```

生成后的 JWT 返回给前端。

### 4. parseToken：请求校验时调用

`TokenFilter` 中调用：

```java
Claims claims = JwtUtils.parseToken(token);
```

只要解析成功，就说明：

```text
token 格式正确
token 签名正确
token 没有过期
```

如果解析失败，统一视为认证失败，返回 401。

## 十、TokenFilter：统一登录校验主链路

`TokenFilter` 是当前项目真正启用的登录校验方案。

类上有注解：

```java
@WebFilter(urlPatterns = "/*")
public class TokenFilter implements Filter {
    ...
}
```

`urlPatterns = "/*"` 表示拦截所有请求。

它的完整逻辑是：

```java
@Override
public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain)
        throws IOException, ServletException {
    HttpServletRequest request = (HttpServletRequest) servletRequest;
    HttpServletResponse response = (HttpServletResponse) servletResponse;

    //1. 获取到请求路径
    String requestURI = request.getRequestURI();

    //2. 判断是否是登录请求, 如果路径中包含 /login, 说明是登录操作, 放行
    if (requestURI.contains("/login")){
        log.info("登录请求, 放行");
        filterChain.doFilter(request, response);
        return;
    }

    //3. 获取请求头中的token
    String token = request.getHeader("token");

    //4. 判断token是否存在, 如果不存在, 说明用户没有登录, 返回错误信息(响应401状态码)
    if (token == null || token.isEmpty()){
        log.info("令牌为空, 响应401");
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
        return;
    }

    //5. 如果token存在, 校验令牌, 如果校验失败 -> 返回错误信息(响应401状态码)
    try {
        Claims claims = JwtUtils.parseToken(token);
        Integer empId = Integer.valueOf(claims.get("id").toString());
        CurrentHolder.setCurrentId(empId);
        log.info("当前登录员工ID: {}, 将其存入ThreadLocal", empId);
    } catch (Exception e) {
        log.info("令牌非法, 响应401");
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
        return;
    }

    //6. 校验通过, 放行
    log.info("令牌合法, 放行");
    filterChain.doFilter(request, response);

    //7. 删除ThreadLocal中的数据
    CurrentHolder.remove();
}
```

下面按执行顺序拆开看。

### 1. 强转请求和响应对象

```java
HttpServletRequest request = (HttpServletRequest) servletRequest;
HttpServletResponse response = (HttpServletResponse) servletResponse;
```

`Filter` 接口接收到的是更通用的 `ServletRequest` 和 `ServletResponse`。

当前代码需要：

- 获取请求路径；
- 获取请求头；
- 设置 HTTP 状态码。

所以要转成 HTTP 场景下的 `HttpServletRequest` 和 `HttpServletResponse`。

### 2. 登录请求直接放行

```java
String requestURI = request.getRequestURI();

if (requestURI.contains("/login")){
    log.info("登录请求, 放行");
    filterChain.doFilter(request, response);
    return;
}
```

登录接口必须放行。

原因很简单：用户访问 `/login` 时，还没有 token。如果登录请求也要求携带 token，就会出现死循环：

```text
想登录 -> 需要 token
想拿 token -> 需要先登录
```

所以 `/login` 是认证链路中的白名单。

### 3. 从请求头读取 token

```java
String token = request.getHeader("token");
```

当前项目约定前端把 JWT 放在请求头 `token` 中。

如果前端使用了别的名字，例如 `Authorization`，这里就读取不到。前后端必须约定一致。

### 4. token 为空返回 401

```java
if (token == null || token.isEmpty()){
    log.info("令牌为空, 响应401");
    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
    return;
}
```

`401 Unauthorized` 表示当前请求没有通过身份认证。

这里没有继续调用：

```java
filterChain.doFilter(request, response)
```

所以请求不会进入 Controller。

### 5. token 非空时解析校验

```java
try {
    Claims claims = JwtUtils.parseToken(token);
    Integer empId = Integer.valueOf(claims.get("id").toString());
    CurrentHolder.setCurrentId(empId);
    log.info("当前登录员工ID: {}, 将其存入ThreadLocal", empId);
} catch (Exception e) {
    log.info("令牌非法, 响应401");
    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
    return;
}
```

这段代码同时做了两件事：

- 调用 `JwtUtils.parseToken(token)` 校验令牌；
- 从 `claims` 中取出员工 ID，保存到 `CurrentHolder`。

解析失败的情况包括：

- token 格式错误；
- token 被篡改；
- token 已过期；
- 签名密钥不匹配。

这些情况都进入 `catch`，返回 401。

### 6. 校验通过后放行

```java
filterChain.doFilter(request, response);
```

这行非常关键。

在 Filter 中，只有调用 `filterChain.doFilter`，请求才会继续向后执行，进入后续过滤器、Spring MVC、Controller 等组件。

如果忘记调用，前端请求会被卡在 Filter 这里。

### 7. 请求结束后清理 ThreadLocal

```java
CurrentHolder.remove();
```

`ThreadLocal` 中的数据是绑定在线程上的。Web 容器中的线程通常会被复用，如果请求结束后不清理，可能会出现数据污染：

```text
上一个请求保存了员工 ID 1
线程被复用处理下一个请求
如果没有 remove，下一个请求可能读到旧 ID
```

所以只要在 Filter 中写入了 `CurrentHolder`，请求结束后就应该清理。

## 十一、CurrentHolder：保存当前登录员工 ID

`CurrentHolder`：

```java
public class CurrentHolder {

    private static final ThreadLocal<Integer> CURRENT_LOCAL = new ThreadLocal<>();

    public static void setCurrentId(Integer employeeId) {
        CURRENT_LOCAL.set(employeeId);
    }

    public static Integer getCurrentId() {
        return CURRENT_LOCAL.get();
    }

    public static void remove() {
        CURRENT_LOCAL.remove();
    }
}
```

它封装了一个 `ThreadLocal<Integer>`。

三个方法分别对应：

| 方法 | 作用 | 调用位置 |
| --- | --- | --- |
| `setCurrentId` | 保存当前登录员工 ID | `TokenFilter` |
| `getCurrentId` | 获取当前登录员工 ID | `OperationLogAspect` |
| `remove` | 清理当前线程中的员工 ID | `TokenFilter` |

### 1. 为什么不用普通静态变量

如果用普通静态变量保存当前员工 ID：

```java
private static Integer currentId;
```

多个用户同时访问时会互相覆盖。

比如：

```text
线程 A 处理员工 1 的请求
线程 B 处理员工 2 的请求
如果共用同一个静态变量，员工 ID 很容易串掉
```

`ThreadLocal` 的特点是：每个线程都有自己独立的一份数据。

在一次请求链路中，Filter、Controller、Service、AOP 通常运行在同一个请求线程里，所以可以通过 `ThreadLocal` 传递当前登录人。

### 2. 它和操作日志的关系

`OperationLogAspect` 中会读取当前登录员工 ID：

```java
private Integer getCurrentUserId() {
    return CurrentHolder.getCurrentId();
}
```

也就是说：

```text
TokenFilter 负责解析 token，得到当前登录员工 ID
CurrentHolder 负责临时保存这个 ID
OperationLogAspect 负责读取这个 ID，写入操作日志
```

这就是登录认证模块和 AOP 操作日志模块之间的协作点。

## 十二、@ServletComponentScan：让 @WebFilter 生效

启动类 `TliasWebManagementApplication`：

```java
@ServletComponentScan //开启了SpringBoot对Servlet组件的支持
@SpringBootApplication
public class TliasWebManagementApplication {

    public static void main(String[] args) {
        SpringApplication.run(TliasWebManagementApplication.class, args);
    }
}
```

`TokenFilter` 使用的是：

```java
@WebFilter(urlPatterns = "/*")
```

`@WebFilter` 是 Servlet 组件注解。Spring Boot 项目中如果要扫描这类 Servlet 组件，需要在启动类上加：

```java
@ServletComponentScan
```

否则 `TokenFilter` 可能不会被注册到 Web 容器中，登录校验也就不会执行。

这里可以简单理解为：

```text
@WebFilter 负责声明“我是一个过滤器”
@ServletComponentScan 负责让 Spring Boot 扫描并注册这些 Servlet 组件
```

## 十三、TokenInterceptor 与 WebConfig：拦截器方案示例

项目中还有一套拦截器写法：

```text
interceptor/TokenInterceptor.java
config/WebConfig.java
```

但当前主链路使用的是 `TokenFilter`，不是 `TokenInterceptor`。

### 1. TokenInterceptor 的逻辑

`TokenInterceptor` 实现了：

```java
public class TokenInterceptor implements HandlerInterceptor
```

核心方法是：

```java
public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
```

它的逻辑和 Filter 很像：

- 从请求头获取 `token`；
- token 为空，返回 401 和 `false`；
- token 非空，调用 `JwtUtils.parseToken(token)`；
- 解析失败，返回 401 和 `false`；
- 解析成功，返回 `true`。

区别是：

```text
Filter 中调用 filterChain.doFilter 表示放行
Interceptor 中 preHandle 返回 true 表示放行
```

### 2. WebConfig 中没有启用拦截器

`WebConfig` 中注册拦截器的代码是注释状态：

```java
//    @Override
//    public void addInterceptors(InterceptorRegistry registry) {
//        registry.addInterceptor(tokenInterceptor)
//                .addPathPatterns("/**")
//                .excludePathPatterns("/login");
//    }
```

所以当前运行时不会使用 `TokenInterceptor` 做登录校验。

### 3. Filter 和 Interceptor 不要重复启用

登录校验通常二选一即可：

- 使用 `TokenFilter`；
- 或使用 `TokenInterceptor`。

如果两套同时启用，请求会被校验两次，逻辑会变复杂，也容易出现重复处理。

当前源码以 `TokenFilter` 为主，`TokenInterceptor` 更像课堂中演示另一种方案时留下的代码。

## 十四、登录认证和业务接口的关系

登录认证不是替代业务接口，而是在业务接口前面加了一层统一校验。

比如访问员工分页接口时，实际链路是：

```text
GET /emps
  -> TokenFilter 拦截
  -> 校验 token
  -> 校验通过后放行
  -> EmpController.page
  -> EmpServiceImpl.page
  -> EmpMapper.list
  -> Result.success(pageResult)
```

如果 token 不存在或不合法：

```text
GET /emps
  -> TokenFilter 拦截
  -> token 为空或非法
  -> response.setStatus(401)
  -> 请求结束
  -> EmpController 不会执行
```

所以登录认证属于横向能力：

```text
它不关心具体访问的是部门、员工、班级还是报表；
它只关心这个请求是否有合法身份。
```

## 十五、完整链路复盘

### 1. 登录成功链路

```text
POST /login
  -> 请求体 JSON 中包含 username、password
  -> LoginController.login(@RequestBody Emp emp)
  -> EmpServiceImpl.login(emp)
  -> EmpMapper.selectByUsernameAndPassword(emp)
  -> select id, username, name from emp where username = ? and password = ?
  -> 查到员工
  -> claims 放入 id、username
  -> JwtUtils.generateToken(claims)
  -> LoginInfo(id, username, name, token)
  -> Result.success(info)
  -> 前端保存 token
```

### 2. 登录失败链路

```text
POST /login
  -> LoginController.login(@RequestBody Emp emp)
  -> EmpServiceImpl.login(emp)
  -> EmpMapper.selectByUsernameAndPassword(emp)
  -> 没有查到员工
  -> Service 返回 null
  -> Controller 返回 Result.error("用户名或密码错误")
```

### 3. 携带 token 访问业务接口

```text
GET /depts
  -> TokenFilter 拦截
  -> 不是 /login
  -> request.getHeader("token")
  -> JwtUtils.parseToken(token)
  -> claims.get("id")
  -> CurrentHolder.setCurrentId(empId)
  -> filterChain.doFilter(request, response)
  -> DeptController / DeptService / DeptMapper
  -> CurrentHolder.remove()
```

### 4. 未携带 token 访问业务接口

```text
GET /depts
  -> TokenFilter 拦截
  -> 不是 /login
  -> request.getHeader("token") 结果为空
  -> response.setStatus(401)
  -> return
  -> 后续 Controller 不执行
```

## 十六、几个容易混淆的点

### 1. JWT 是令牌，不是 Session

当前项目使用 JWT 后，服务端不需要保存每个用户的登录会话。

登录成功后：

```text
服务端生成 token -> 前端保存 token -> 后续请求带 token -> 服务端校验 token
```

这和 Session 方案中“服务端保存会话数据”的思路不一样。本篇只讲当前源码中的 JWT 方案。

### 2. JWT 前两段可以被解码查看

JWT 不是把所有内容都加密成别人看不懂。

所以不要把敏感信息放进 claims 中，例如密码、身份证号、手机号等。

当前项目只放：

```text
id
username
```

其中真正重要的是 `id`，因为后续操作日志需要当前员工 ID。

### 3. token 请求头名称要统一

后端读取：

```java
request.getHeader("token")
```

前端就必须按这个名字传：

```text
token: xxxxx
```

如果前端传成：

```text
Authorization: Bearer xxxxx
```

当前后端代码是读取不到的。

### 4. 登录请求必须放行

`TokenFilter` 中有：

```java
if (requestURI.contains("/login")){
    filterChain.doFilter(request, response);
    return;
}
```

没有这段白名单逻辑，用户就无法登录。

### 5. Filter 放行必须调用 doFilter

Filter 中的放行语句是：

```java
filterChain.doFilter(request, response);
```

没有调用它，请求不会继续执行。

Interceptor 中的放行方式则是：

```java
return true;
```

这两个不要混淆。

### 6. CurrentHolder 用完必须 remove

`TokenFilter` 在请求结束后调用：

```java
CurrentHolder.remove();
```

这不是可有可无的清理动作。因为 Web 服务器线程会复用，不清理可能会导致后续请求读到旧的员工 ID。

### 7. 当前源码中 remove 不在 finally 中

当前源码写法是：

```java
filterChain.doFilter(request, response);
CurrentHolder.remove();
```

这能体现“请求结束后清理”的意图。

真实项目中通常会更稳妥地写成：

```java
try {
    filterChain.doFilter(request, response);
} finally {
    CurrentHolder.remove();
}
```

这样即使后续 Controller 或 Service 抛出异常，也能保证清理执行。本篇按当前源码讲解，不额外改动业务代码。

## 十七、与课堂笔记的对应关系

本篇主要对应：

- `12-后端-登录认证.md`：登录接口、JWT、Filter、Interceptor；
- `13-后端-AOP.md`：`ThreadLocal` 保存当前登录员工 ID；
- `14-后端-SpringBoot原理.md`：Spring Boot 启动类、组件扫描、Servlet 组件注册。

其中：

- Cookie、Session 的完整机制只作为背景，不作为当前源码主线；
- JWT 的算法细节不展开，只关注项目如何生成和解析 token；
- Filter 与 Interceptor 的底层源码不展开，只说明当前项目使用哪一个；
- Servlet 自动注册的底层流程不展开，只说明 `@ServletComponentScan` 在项目中的作用。

## 十八、本篇小结

登录认证模块可以用一句话概括：

```text
登录成功生成 JWT，后续请求携带 JWT，Filter 统一校验 JWT，并把当前员工 ID 放入 ThreadLocal。
```

当前项目的关键源码关系是：

- `LoginController` 提供 `POST /login`；
- `EmpServiceImpl.login` 根据用户名和密码查询员工；
- `EmpMapper.selectByUsernameAndPassword` 查询 `emp` 表；
- `LoginInfo` 封装登录成功返回的员工信息和 token；
- `JwtUtils.generateToken` 生成 JWT；
- `JwtUtils.parseToken` 解析并校验 JWT；
- `TokenFilter` 拦截除登录外的请求，校验请求头中的 `token`；
- token 为空或非法时，`TokenFilter` 返回 401；
- token 合法时，`TokenFilter` 放行请求；
- `CurrentHolder` 使用 `ThreadLocal` 保存当前登录员工 ID；
- `OperationLogAspect` 可以通过 `CurrentHolder.getCurrentId()` 获取当前操作人；
- `TliasWebManagementApplication` 中的 `@ServletComponentScan` 让 `@WebFilter` 生效；
- `TokenInterceptor` 和 `WebConfig` 是拦截器方案示例，当前主链路没有启用。

理解这条链路后，再看项目中的其他接口就会更清楚：业务 Controller 本身不用重复写登录校验，因为认证逻辑已经被 `TokenFilter` 统一挡在前面了。

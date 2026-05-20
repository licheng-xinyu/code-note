# 11-AOP操作日志源码讲解

## 一、为什么单独讲 AOP 操作日志

前面已经讲过部门、员工、班级、学员等业务模块，也讲过登录认证、事务和异常处理。

这些模块的主线都是：

```text
Controller
  -> Service
  -> Mapper
  -> 数据库
```

AOP 操作日志解决的是另一个问题：

```text
不想在每个新增、修改、删除方法里手写日志保存代码
但又希望这些关键操作执行后能自动入库
```

在 `tlias-web-management` 中，这条链路可以概括为：

```text
Controller 方法标记 @Log
  -> Spring AOP 识别到这个注解
  -> OperationLogAspect 环绕执行目标方法
  -> 目标方法正常完成
  -> 切面收集操作人、时间、类名、方法名、参数、返回值、耗时
  -> OperateLogMapper 插入 operate_log 表
```

本篇重点讲清五件事：

- `@Log` 只是标记，真正执行逻辑的是切面；
- `OperationLogAspect` 如何通过 `@Around` 包住目标方法；
- `@annotation(com.itheima.anno.Log)` 如何精准匹配被标记的方法；
- `ProceedingJoinPoint` 如何拿到类名、方法名、参数、返回值和耗时；
- `CurrentHolder.getCurrentId()` 如何把登录认证中的当前用户传给操作日志。

## 二、核心文件

AOP 操作日志相关源码主要在这些文件中：

```text
tlias-web-management/src/main/java/com/itheima
├── anno
│   └── Log.java
├── aop
│   └── OperationLogAspect.java
├── controller
│   └── DeptController.java
├── filter
│   └── TokenFilter.java
├── mapper
│   └── OperateLogMapper.java
├── pojo
│   ├── OperateLog.java
│   └── Result.java
└── utils
    └── CurrentHolder.java
```

还有一个关键依赖在 `pom.xml` 中：

```xml
<!-- AOP起步依赖 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

其中：

- `Log`：自定义注解，用来标记哪些方法需要记录操作日志；
- `OperationLogAspect`：操作日志切面，负责拦截、收集信息、保存日志；
- `DeptController`：当前源码中实际标记了 `@Log` 的 Controller；
- `OperateLog`：操作日志实体类，对应 `operate_log` 表；
- `OperateLogMapper`：插入操作日志；
- `TokenFilter`：登录校验成功后把当前员工 ID 放入 `CurrentHolder`；
- `CurrentHolder`：使用 `ThreadLocal` 保存当前登录员工 ID。

## 三、当前实际生效范围

当前源码中，`@Log` 只出现在 `DeptController` 的三个方法上：

```text
DELETE /depts
POST /depts
PUT /depts
```

对应源码：

```java
@Log
@DeleteMapping
public Result delete(Integer id){...}

@Log
@PostMapping
public Result add(@RequestBody Dept dept){...}

@Log
@PutMapping
public Result update(@RequestBody Dept dept){...}
```

查询接口没有标记：

```java
@GetMapping
public Result list(){...}

@GetMapping("/{id}")
public Result getInfo(@PathVariable Integer id){...}
```

这体现了一个很常见的记录策略：

```text
新增、修改、删除会改变系统数据
  -> 记录操作日志

查询只是读取数据
  -> 通常不作为重点操作日志
```

注意：旧课堂笔记中会说“增删改接口记录操作日志”，这是一个设计方向；但当前这份源码里，实际已经标注 `@Log` 的是部门模块的增删改。后续如果希望员工、班级、学员等模块也记录 AOP 操作日志，只需要在对应 Controller 方法上补充 `@Log`。

## 四、整体执行链路

以新增部门为例：

```text
POST /depts
  -> TokenFilter 校验 token
  -> TokenFilter 解析员工 ID，保存到 CurrentHolder
  -> Spring AOP 发现 DeptController.add 标记了 @Log
  -> 进入 OperationLogAspect.logOperation(...)
  -> joinPoint.proceed() 执行原始方法
  -> DeptController.add(dept)
  -> DeptServiceImpl.add(dept)
  -> DeptMapper.insert(dept)
  -> 原始方法返回 Result.success()
  -> 回到 OperationLogAspect
  -> 组装 OperateLog
  -> OperateLogMapper.insert(operateLog)
  -> 返回 Result.success()
  -> TokenFilter 清理 CurrentHolder
```

从这个链路可以看出，AOP 操作日志不是替代业务代码，而是在业务代码外面包了一层增强逻辑。

业务方法仍然只关心业务：

```text
新增部门
```

切面统一关心通用能力：

```text
谁操作的
什么时候操作的
操作了哪个类哪个方法
传了什么参数
返回了什么结果
花了多长时间
```

## 五、@Log：只负责打标记

`Log.java`：

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Log {
}
```

这个注解本身没有属性，也没有业务代码。

两个元注解决定了它的作用范围和保留时机：

| 注解 | 作用 |
| --- | --- |
| `@Target(ElementType.METHOD)` | 只能标在方法上 |
| `@Retention(RetentionPolicy.RUNTIME)` | 运行时仍然保留，AOP 才能识别 |

可以把 `@Log` 理解成一个标记：

```text
这个方法是重要操作
执行时请让 OperationLogAspect 记录日志
```

为什么不用方法名规则来匹配？

比如可以写：

```java
@Around("execution(* com.itheima.controller.*.add(..))")
```

但项目中的增删改方法名称不一定统一：

```text
add
delete
update
save
deleteById
```

使用 `@Log` 的好处是更明确：

```text
需要记录日志的方法就标注 @Log
不需要记录日志的方法就不标
```

这也是当前源码选择 `@annotation` 的原因。

## 六、OperationLogAspect：操作日志切面

`OperationLogAspect` 的类声明：

```java
@Slf4j
@Aspect
@Component
public class OperationLogAspect {

    @Autowired
    private OperateLogMapper operateLogMapper;

    ...
}
```

这三个注解各有职责：

| 注解 | 作用 |
| --- | --- |
| `@Slf4j` | 提供 `log` 日志对象 |
| `@Aspect` | 声明这是一个切面类 |
| `@Component` | 交给 Spring 容器管理 |

`@Aspect` 只说明它是切面，`@Component` 才让 Spring 能扫描并创建这个对象。

切面中注入了 `OperateLogMapper`：

```java
@Autowired
private OperateLogMapper operateLogMapper;
```

说明日志最终不是只打印到控制台，而是要写入数据库的 `operate_log` 表。

## 七、@Around：为什么使用环绕通知

切面方法：

```java
@Around("@annotation(com.itheima.anno.Log)")
public Object logOperation(ProceedingJoinPoint joinPoint) throws Throwable {
    long startTime = System.currentTimeMillis();
    Object result = joinPoint.proceed();
    long endTime = System.currentTimeMillis();
    long costTime = endTime - startTime;

    ...

    return result;
}
```

`@Around` 是环绕通知，它可以在目标方法执行前后都插入逻辑。

当前操作日志必须使用环绕通知，原因很直接：

| 日志字段 | 需要的时机 |
| --- | --- |
| 开始时间 | 目标方法执行前 |
| 返回值 | 目标方法执行后 |
| 耗时 | 目标方法执行前后都要参与计算 |
| 方法参数 | 执行前后都可获取 |
| 类名、方法名 | 执行前后都可获取 |

其中最关键的一句是：

```java
Object result = joinPoint.proceed();
```

它表示执行原来的 Controller 方法。

如果没有调用 `proceed()`，被 `@Log` 标记的方法就不会真正执行。比如 `DeptController.add` 不会执行，部门也不会新增。

所以可以把当前切面理解为：

```text
记录开始时间
  -> 执行业务方法
  -> 拿到返回值
  -> 计算耗时
  -> 写操作日志
  -> 把原来的返回值继续返回给前端
```

最后必须 `return result`，否则前端就拿不到原 Controller 方法返回的 `Result`。

## 八、@annotation：按注解匹配方法

当前切点表达式是：

```java
@Around("@annotation(com.itheima.anno.Log)")
```

意思是：

```text
只要方法上标了 com.itheima.anno.Log
就让 logOperation 这个环绕通知生效
```

所以被拦截的是：

```java
@Log
@PostMapping
public Result add(@RequestBody Dept dept){...}
```

不会被拦截的是：

```java
@GetMapping
public Result list(){...}
```

这和 `execution(...)` 的思路不同：

| 表达式 | 匹配依据 | 适合场景 |
| --- | --- | --- |
| `execution(...)` | 包名、类名、方法名、参数等方法签名 | 方法命名和包结构很规整 |
| `@annotation(...)` | 方法上是否存在指定注解 | 需要手动挑选重要方法 |

当前项目更适合 `@annotation`，因为记录操作日志是一种业务选择，不一定所有同名方法都应该记录。

## 九、ProceedingJoinPoint：获取目标方法信息

`OperationLogAspect` 通过 `ProceedingJoinPoint` 获取目标方法相关信息。

### 1. 获取类名

```java
olog.setClassName(joinPoint.getTarget().getClass().getName());
```

以新增部门为例，类名大致是：

```text
com.itheima.controller.DeptController
```

这里记录的是执行方法所在类，方便以后排查是哪一个接口触发的日志。

### 2. 获取方法名

```java
olog.setMethodName(joinPoint.getSignature().getName());
```

以新增部门为例，方法名是：

```text
add
```

删除部门时是：

```text
delete
```

修改部门时是：

```text
update
```

### 3. 获取方法参数

```java
olog.setMethodParams(Arrays.toString(joinPoint.getArgs()));
```

`joinPoint.getArgs()` 获取目标方法的实参数组。

例如新增部门时，参数可能是：

```text
[Dept(id=null, name=教研部, createTime=null, updateTime=null)]
```

删除部门时，参数可能是：

```text
[1]
```

源码使用 `Arrays.toString(...)` 把参数数组转成字符串，便于保存到数据库。

### 4. 获取返回值

```java
Object result = joinPoint.proceed();
...
olog.setReturnValue(result != null ? result.toString() : "void");
```

`proceed()` 的返回值就是原始 Controller 方法的返回值。

部门新增、删除、修改成功时，Controller 返回：

```java
return Result.success();
```

所以操作日志里会记录这次接口返回的结果字符串。

如果目标方法没有返回值，源码会保存：

```text
void
```

### 5. 计算耗时

```java
long startTime = System.currentTimeMillis();
Object result = joinPoint.proceed();
long endTime = System.currentTimeMillis();
long costTime = endTime - startTime;
```

这个耗时包含：

```text
Controller 方法
  -> Service 方法
  -> Mapper 方法
  -> 数据库操作
  -> 返回结果
```

也就是说，它统计的是被 `@Log` 标记的方法整体执行耗时。

## 十、OperateLog：操作日志实体

`OperateLog.java`：

```java
@Data
public class OperateLog {
    private Integer id; //ID
    private Integer operateEmpId; //操作人ID
    private LocalDateTime operateTime; //操作时间
    private String className; //操作类名
    private String methodName; //操作方法名
    private String methodParams; //操作方法参数
    private String returnValue; //操作方法返回值
    private Long costTime; //操作耗时
}
```

这些字段和 `operate_log` 表对应：

| Java 字段 | 数据库字段 | 含义 |
| --- | --- | --- |
| `id` | `id` | 主键 |
| `operateEmpId` | `operate_emp_id` | 操作人 ID |
| `operateTime` | `operate_time` | 操作时间 |
| `className` | `class_name` | 操作类名 |
| `methodName` | `method_name` | 操作方法名 |
| `methodParams` | `method_params` | 方法参数 |
| `returnValue` | `return_value` | 方法返回值 |
| `costTime` | `cost_time` | 执行耗时 |

旧笔记中给出的表结构是：

```sql
create table operate_log (
    id int unsigned primary key auto_increment comment 'ID',
    operate_emp_id int unsigned comment '操作人ID',
    operate_time datetime comment '操作时间',
    class_name varchar(100) comment '操作的类名',
    method_name varchar(100) comment '操作的方法名',
    method_params varchar(1000) comment '方法参数',
    return_value varchar(2000) comment '返回值',
    cost_time int comment '方法执行耗时, 单位:ms'
) comment '操作日志表';
```

项目里实体字段使用驼峰命名，数据库字段使用下划线命名。MyBatis 会根据配置或映射规则把二者对应起来，前面数据访问章节已经讲过这种命名转换。

## 十一、OperateLogMapper：日志入库

`OperateLogMapper`：

```java
@Mapper
public interface OperateLogMapper {

    @Insert("insert into operate_log (operate_emp_id, operate_time, class_name, method_name, method_params, return_value, cost_time) " +
            "values (#{operateEmpId}, #{operateTime}, #{className}, #{methodName}, #{methodParams}, #{returnValue}, #{costTime});")
    public void insert(OperateLog log);

}
```

这里使用的是 MyBatis 注解 SQL。

切面组装好 `OperateLog` 后调用：

```java
operateLogMapper.insert(olog);
```

然后 MyBatis 把对象属性绑定到 SQL 参数：

```text
#{operateEmpId} -> log.operateEmpId
#{operateTime}  -> log.operateTime
#{className}    -> log.className
```

这条 SQL 只负责保存操作日志，不参与业务表的增删改。

## 十二、CurrentHolder：获取当前操作人

操作日志中最关键的字段之一是：

```text
operate_emp_id
```

也就是“谁做了这个操作”。

这个 ID 不是前端在新增部门请求体里传的，而是登录认证时从 JWT 中解析出来的。

`TokenFilter` 中的关键代码：

```java
Claims claims = JwtUtils.parseToken(token);
Integer empId = Integer.valueOf(claims.get("id").toString());
CurrentHolder.setCurrentId(empId);
log.info("当前登录员工ID: {}, 将其存入ThreadLocal", empId);
```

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

切面中读取当前用户：

```java
private Integer getCurrentUserId() {
    return CurrentHolder.getCurrentId();
}
```

然后写入日志实体：

```java
olog.setOperateEmpId(getCurrentUserId());
```

这条协作关系非常重要：

```text
TokenFilter 负责解析 token，得到当前登录员工 ID
CurrentHolder 负责在线程内临时保存这个 ID
OperationLogAspect 负责读取这个 ID，写入 operate_log 表
```

## 十三、为什么请求结束后要清理 ThreadLocal

`TokenFilter` 放行请求后，最后会执行：

```java
CurrentHolder.remove();
```

原因是 Web 服务器中的线程会被复用。

如果不清理，可能出现这种问题：

```text
请求 A 使用线程 1，当前员工 ID 是 10
请求 A 结束后没有 remove
请求 B 又复用了线程 1
请求 B 可能读到上一次残留的员工 ID 10
```

所以 `ThreadLocal` 的使用规则是：

```text
请求开始时 set
请求过程中 get
请求结束后 remove
```

这也是登录认证篇和 AOP 操作日志篇之间最重要的连接点。

## 十四、AOP 日志和 EmpLog 日志的区别

项目里有两种“操作日志”相关代码，容易混淆。

第一种是员工新增中的 `EmpLog`：

```text
EmpServiceImpl.save
  -> finally 中创建 EmpLog
  -> EmpLogServiceImpl.insertLog
  -> emp_log 表
```

它主要用于学习事务传播行为：

```text
员工新增失败时，员工数据回滚，但日志可以用 REQUIRES_NEW 独立提交
```

第二种是本篇讲的 AOP 操作日志：

```text
Controller 方法标记 @Log
  -> OperationLogAspect
  -> OperateLogMapper
  -> operate_log 表
```

它主要用于学习 AOP：

```text
业务方法不手写日志保存代码
由切面统一记录关键操作
```

对比一下：

| 日志类型 | 表 | 触发位置 | 学习重点 |
| --- | --- | --- | --- |
| `EmpLog` | `emp_log` | `EmpServiceImpl.save` 的 `finally` | 事务传播 `REQUIRES_NEW` |
| `OperateLog` | `operate_log` | 标记 `@Log` 的 Controller 方法 | AOP 环绕通知和注解切点 |

所以不要把两条链路混成一条。它们都叫日志，但服务于不同知识点。

## 十五、异常时会不会记录 AOP 操作日志

当前 `OperationLogAspect` 的写法是：

```java
Object result = joinPoint.proceed();
...
operateLogMapper.insert(olog);
```

如果目标方法正常执行，代码会继续向下走，最终插入日志。

如果目标方法抛出异常，例如：

```text
DeptServiceImpl.deleteById
  -> 部门下有员工
  -> 抛出 BusinessException
```

那么 `joinPoint.proceed()` 会直接抛出异常，后面的组装日志和 `operateLogMapper.insert(olog)` 不会执行。

也就是说，当前 AOP 操作日志主要记录“正常完成的操作”。

如果希望失败操作也记录，需要调整切面结构，例如用 `try...catch...finally` 收集异常信息，再决定是否入库。但这已经超出当前源码主线，本篇只按现有实现理解即可。

## 十六、与业务代码的解耦价值

如果不用 AOP，新增部门可能要写成这样：

```java
@PostMapping
public Result add(@RequestBody Dept dept){
    long start = System.currentTimeMillis();
    deptService.add(dept);
    Result result = Result.success();
    operateLogMapper.insert(...);
    return result;
}
```

删除、修改方法也要写类似代码。

这样会带来三个问题：

- Controller 混入大量日志细节；
- 每个增删改方法都要重复写同样逻辑；
- 后续日志字段调整时，要改很多业务方法。

使用 AOP 后，业务代码只保留：

```java
@Log
@PostMapping
public Result add(@RequestBody Dept dept){
    deptService.add(dept);
    return Result.success();
}
```

日志逻辑集中在 `OperationLogAspect`：

```text
所有被 @Log 标记的方法
  -> 统一记录操作日志
```

这就是 AOP 在当前项目中的核心价值：把横向能力从业务代码中抽出来。

## 十七、与课堂笔记的对应关系

本篇主要对应旧笔记：

```text
Javaweb/13-后端-AOP.md
Javaweb/12-后端-登录认证.md
```

保留的内容：

- `spring-boot-starter-aop`；
- `@Aspect`；
- `@Around`；
- `@annotation`；
- `ProceedingJoinPoint`；
- 操作日志表与 `OperateLog`；
- `ThreadLocal` 传递当前登录员工 ID。

压缩的内容：

- AOP 五种通知类型的完整语法；
- 切点表达式全集；
- 多切面执行顺序；
- 动态代理底层原理；
- ThreadLocal 底层结构。

在源码讲解中，只需要抓住当前项目主线：

```text
@Log 标记重要操作
OperationLogAspect 环绕执行目标方法
CurrentHolder 提供当前操作人
OperateLogMapper 把日志写入数据库
```

## 十八、本篇速记

- `@Log` 是自定义方法注解，只负责标记需要记录日志的方法。
- 当前源码中实际标记 `@Log` 的是部门新增、删除、修改接口。
- `spring-boot-starter-aop` 提供 Spring AOP 支持。
- `OperationLogAspect` 使用 `@Aspect` 声明切面，使用 `@Component` 交给 Spring 管理。
- `@Around("@annotation(com.itheima.anno.Log)")` 表示环绕所有标记了 `@Log` 的方法。
- `joinPoint.proceed()` 负责执行原始 Controller 方法，不能省略。
- `ProceedingJoinPoint` 可以获取目标类、方法名、参数和返回值。
- 执行耗时通过目标方法执行前后的时间差计算。
- `TokenFilter` 解析 JWT 后把当前员工 ID 放入 `CurrentHolder`。
- `OperationLogAspect` 从 `CurrentHolder.getCurrentId()` 读取当前操作人。
- 请求结束后必须调用 `CurrentHolder.remove()` 清理 `ThreadLocal`。
- `EmpLog` 侧重事务传播案例，`OperateLog` 侧重 AOP 操作日志案例。

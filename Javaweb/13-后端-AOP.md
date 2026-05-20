# 13-后端 Web 进阶：AOP

## 一、主题概览

本章主线：

```text
AOP 入门 -> 核心概念 -> 通知类型 -> 通知顺序 -> 切入点表达式 -> 操作日志案例 -> ThreadLocal
```

核心目标：

- 理解 AOP 用来抽取通用逻辑，并在不改业务代码的前提下增强方法。
- 掌握 `@Aspect`、`@Around`、`@Pointcut`、`execution`、`@annotation` 的用法。
- 能使用 AOP 记录增删改接口的操作日志。
- 能通过 `ThreadLocal` 在同一请求线程中传递当前登录员工 ID。

## 二、AOP 入门

需求：统计部门管理业务层方法执行耗时。

传统写法需要在每个业务方法中写开始时间、结束时间和耗时统计，重复且侵入业务代码。

AOP 写法：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

```java
@Slf4j
@Component
@Aspect
public class RecordTimeAspect {
    @Around("execution(* com.itheima.service.impl.DeptServiceImpl.*(..))")
    public Object recordTime(ProceedingJoinPoint pjp) throws Throwable {
        long begin = System.currentTimeMillis();
        Object result = pjp.proceed();
        long end = System.currentTimeMillis();

        log.info("方法执行耗时: {}ms", end - begin);
        return result;
    }
}
```

AOP 的优势：

- 不修改原业务方法，代码无侵入。
- 抽取重复逻辑，减少冗余。
- 通用功能集中维护。
- 常用于操作日志、权限控制、事务管理、性能统计。

## 三、AOP 核心概念

| 概念 | 英文 | 含义 |
| --- | --- | --- |
| 连接点 | JoinPoint | 可以被 AOP 控制的方法 |
| 通知 | Advice | 抽取出来的共性功能，最终体现为一个方法 |
| 切入点 | Pointcut | 匹配连接点的条件 |
| 切面 | Aspect | 通知与切入点的组合 |
| 目标对象 | Target | 被通知增强的对象 |

Spring AOP 底层基于动态代理。容器会为目标对象创建代理对象，在代理对象中对目标方法进行增强。

## 四、通知类型

| 注解 | 说明 |
| --- | --- |
| `@Before` | 前置通知，目标方法执行前执行 |
| `@After` | 后置通知，目标方法执行后执行，无论是否异常都会执行 |
| `@AfterReturning` | 返回后通知，目标方法正常返回后执行 |
| `@AfterThrowing` | 异常后通知，目标方法抛出异常后执行 |
| `@Around` | 环绕通知，目标方法前后都可执行逻辑 |

示例：

```java
@Slf4j
@Component
@Aspect
public class MyAspect {
    @Before("execution(* com.itheima.service.*.*(..))")
    public void before(JoinPoint joinPoint) {
        log.info("before");
    }

    @Around("execution(* com.itheima.service.*.*(..))")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        log.info("around before");
        Object result = pjp.proceed();
        log.info("around after");
        return result;
    }

    @After("execution(* com.itheima.service.*.*(..))")
    public void after(JoinPoint joinPoint) {
        log.info("after");
    }

    @AfterReturning("execution(* com.itheima.service.*.*(..))")
    public void afterReturning(JoinPoint joinPoint) {
        log.info("afterReturning");
    }

    @AfterThrowing("execution(* com.itheima.service.*.*(..))")
    public void afterThrowing(JoinPoint joinPoint) {
        log.info("afterThrowing");
    }
}
```

注意事项：

- `@Around` 必须手动调用 `ProceedingJoinPoint.proceed()`，否则原方法不会执行。
- `@Around` 通知建议返回 `Object`，用于接收并返回原方法返回值。
- 目标方法抛异常时，`@AfterReturning` 不执行，`@AfterThrowing` 执行。
- `@After` 不管是否异常都会执行。

## 五、抽取切入点

多个通知共用同一个切入点表达式时，使用 `@Pointcut` 抽取。

```java
@Slf4j
@Component
@Aspect
public class MyAspect {
    @Pointcut("execution(* com.itheima.service.*.*(..))")
    private void pt() {}

    @Before("pt()")
    public void before() {
        log.info("before");
    }

    @Around("pt()")
    public Object around(ProceedingJoinPoint pjp) throws Throwable {
        Object result = pjp.proceed();
        return result;
    }
}
```

如果其他切面类也要引用该切入点方法，需要把切入点方法改为 `public`，并使用全限定名引用：

```java
@Before("com.itheima.aspect.MyAspect.pt()")
public void before() {
    log.info("before");
}
```

## 六、通知顺序

多个切面类匹配同一个目标方法时，会涉及执行顺序。

默认规则：

- 目标方法前的通知：按切面类名字母顺序，靠前的先执行。
- 目标方法后的通知：按切面类名字母顺序，靠前的后执行。

推荐使用 `@Order` 控制顺序：

```java
@Slf4j
@Component
@Aspect
@Order(1)
public class MyAspect1 {
}
```

规则：

| 通知位置 | `@Order` 数字越小 |
| --- | --- |
| 目标方法前 | 越先执行 |
| 目标方法后 | 越后执行 |

## 七、切入点表达式

切入点表达式用于决定哪些方法需要被增强。

常用形式：

| 表达式 | 匹配方式 |
| --- | --- |
| `execution(...)` | 根据方法签名匹配 |
| `@annotation(...)` | 根据方法上的注解匹配 |

### 1. execution

语法：

```java
execution(访问修饰符? 返回值 包名.类名.?方法名(方法参数) throws 异常?)
```

带 `?` 的部分可以省略。

示例：

```java
execution(void com.itheima.service.impl.DeptServiceImpl.delete(java.lang.Integer))
execution(* com.itheima.service.impl.DeptServiceImpl.delete(java.lang.Integer))
execution(* com.itheima.*.*.DeptServiceImpl.delete(java.lang.Integer))
execution(* com..DeptServiceImpl.delete(java.lang.Integer))
execution(* com..*.delete(java.lang.Integer))
execution(* com..*.*(..))
```

通配符：

| 符号 | 含义 |
| --- | --- |
| `*` | 单个独立的任意符号，可匹配返回值、包名、类名、方法名、一个参数 |
| `..` | 多个连续的任意符号，可匹配多级包、任意个参数 |

复杂表达式可以组合：

```java
execution(* com.itheima.service.DeptService.list(..))
|| execution(* com.itheima.service.DeptService.delete(..))
```

书写建议：

- 方法命名尽量规范，如查询用 `findXxx`，更新用 `updateXxx`。
- 优先基于接口写表达式，增强扩展性。
- 在满足需求的前提下缩小匹配范围，避免误伤过多方法。

### 2. @annotation

当目标方法命名不规律，但需要精准标记时，使用自定义注解匹配。

自定义注解：

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface LogOperation {
}
```

业务方法标注：

```java
@LogOperation
public void delete(Integer id) {
    deptMapper.delete(id);
}
```

切面匹配：

```java
@Before("@annotation(com.itheima.anno.LogOperation)")
public void before() {
    log.info("before");
}
```

对比：

| 方式 | 适合场景 |
| --- | --- |
| `execution` | 方法命名、包结构有规律 |
| `@annotation` | 方法不规律，但可手动标记 |

## 八、AOP 操作日志案例

需求：将 Tlias 系统中增、删、改接口的操作日志记录到数据库。

日志字段：

| 字段 | 含义 |
| --- | --- |
| `operate_emp_id` | 操作人 ID |
| `operate_time` | 操作时间 |
| `class_name` | 执行方法所在类 |
| `method_name` | 执行方法名 |
| `method_params` | 方法参数 |
| `return_value` | 返回值 |
| `cost_time` | 执行耗时 |

为什么用 `@Around`：

- 操作时间和类名、方法名、参数可在执行前后获取。
- 返回值必须在原方法执行后获取。
- 执行耗时需要原方法执行前后分别记录时间。

为什么用 `@annotation`：

- 增删改方法名不一定统一。
- 用注解标记需要记录日志的方法更灵活。

### 1. 日志表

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

### 2. 实体类与 Mapper

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class OperateLog {
    private Integer id;
    private Integer operateEmpId;
    private LocalDateTime operateTime;
    private String className;
    private String methodName;
    private String methodParams;
    private String returnValue;
    private Long costTime;
}
```

```java
@Mapper
public interface OperateLogMapper {
    @Insert("insert into operate_log " +
            "(operate_emp_id, operate_time, class_name, method_name, method_params, return_value, cost_time) " +
            "values (#{operateEmpId}, #{operateTime}, #{className}, #{methodName}, #{methodParams}, #{returnValue}, #{costTime})")
    void insert(OperateLog log);
}
```

### 3. 标记需要记录日志的方法

```java
@LogOperation
@PostMapping
public Result save(@RequestBody Clazz clazz) {
    clazzService.save(clazz);
    return Result.success();
}
```

### 4. 日志切面

```java
@Aspect
@Component
public class OperationLogAspect {
    @Autowired
    private OperateLogMapper operateLogMapper;

    @Around("@annotation(com.itheima.anno.LogOperation)")
    public Object around(ProceedingJoinPoint joinPoint) throws Throwable {
        long begin = System.currentTimeMillis();
        Object result = joinPoint.proceed();
        long end = System.currentTimeMillis();

        OperateLog operateLog = new OperateLog();
        operateLog.setOperateEmpId(CurrentHolder.getCurrentId());
        operateLog.setOperateTime(LocalDateTime.now());
        operateLog.setClassName(joinPoint.getTarget().getClass().getName());
        operateLog.setMethodName(joinPoint.getSignature().getName());
        operateLog.setMethodParams(Arrays.toString(joinPoint.getArgs()));
        operateLog.setReturnValue(String.valueOf(result));
        operateLog.setCostTime(end - begin);

        operateLogMapper.insert(operateLog);
        return result;
    }
}
```

## 九、连接点 JoinPoint

Spring AOP 中，连接点特指方法执行。

常用信息：

```java
joinPoint.getTarget().getClass().getName(); // 目标类名
joinPoint.getSignature().getName();         // 方法名
joinPoint.getArgs();                        // 方法参数
```

使用规则：

| 通知类型 | 连接点参数 |
| --- | --- |
| `@Around` | `ProceedingJoinPoint` |
| 其他通知 | `JoinPoint` |

`ProceedingJoinPoint` 是 `JoinPoint` 的子类型，并额外提供 `proceed()` 方法。

## 十、ThreadLocal 记录当前登录员工

JWT 中包含当前登录员工 ID。登录校验 Filter 解析 JWT 后，需要把员工 ID 传给 AOP 记录日志。

在同一个请求线程内共享数据，可以使用 `ThreadLocal`。

特点：

- 为每个线程提供独立存储空间。
- 不同线程之间互不干扰。
- 使用完应调用 `remove()`，避免线程复用导致数据污染。

工具类：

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

在 Filter 中保存并清理：

```java
try {
    Claims claims = JwtUtils.parseJWT(token);
    Integer empId = Integer.valueOf(claims.get("id").toString());
    CurrentHolder.setCurrentId(empId);
} catch (Exception e) {
    response.setStatus(401);
    return;
}

filterChain.doFilter(request, response);
CurrentHolder.remove();
```

在 AOP 中读取：

```java
operateLog.setOperateEmpId(CurrentHolder.getCurrentId());
```

## 速记

- AOP 解决通用逻辑重复和侵入业务代码的问题。
- 切面 = 通知 + 切入点。
- `@Around` 功能最强，但必须调用 `proceed()`。
- `@Pointcut` 用于抽取公共切入点表达式。
- 多切面顺序用 `@Order` 控制，数字越小，前置越先，后置越后。
- `execution` 按方法签名匹配，`@annotation` 按注解匹配。
- 操作日志案例优先用 `@Around` + `@annotation`。
- `JoinPoint` 可获取类名、方法名、参数。
- 当前登录人可由 Filter 解析 JWT 后放入 `ThreadLocal`。
- `ThreadLocal` 用完必须 `remove()`。

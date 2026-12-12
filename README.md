# ThinkBoot

> 📖 **官网文档**：[https://think.hongxinge.com/](https://think.hongxinge.com/)

<p align="center">
  <b>轻量级 Spring Boot 3 快速开发框架</b>
</p>

<p align="center">
  <a href="#简介">简介</a> •
  <a href="#特性">特性</a> •
  <a href="#快速开始">快速开始</a> •
  <a href="#模块说明">模块说明</a> •
  <a href="#配置说明">配置说明</a> •
  <a href="#使用示例">使用示例</a> •
  <a href="#开源协议">开源协议</a>
</p>

---

## 简介

ThinkBoot 是一个基于 Spring Boot 3 的轻量级快速开发框架，**专为 API / 客户端服务场景设计**。

与若依（RuoYi）等重量级框架不同，ThinkBoot **不包含复杂的角色权限体系**，只提供客户端最常用的 Token 认证功能。

## 核心设计思想

- **定位**：只做**服务端 API 开发框架**，面向客户端 API，**不是管理端 / 后台管理 API 框架**。不引入页面、后台管理、角色权限树等管理端能力。
- **双目标**：达到**企业级标准**（安全、可靠、响应契约一致、可观测、可回归验证），同时让广大开发者**方便快捷、简单易用**（约定优于配置、最小配置即可启动、模块按需引入）。
- **取舍优先级**：① 不破坏「客户端 API 框架」边界；② **开箱即用 > 可配置性**——默认值必须真实可用，能力失效必须显式报错或告警，**禁止静默降级**；③ 简单性 > 功能数量；④ 企业级底线（安全、契约一致性、可观测、回归覆盖）不可让位于便利性。

**设计哲学**：让开发者更关注业务逻辑，减少繁琐的配置工作。

## 特性

- **轻量简洁**：无冗余功能，聚焦 API 服务核心需求
- **模块化设计**：各功能模块独立，按需引入
- **默认可用**：Redis 增强能力默认装配；依赖缺失时启动显式失败，不静默跳过
- **开箱即用**：零配置或最小配置即可启动，启动链路纳入测试门禁
- **企业级特性**：内置 XSS 防护、接口幂等性、分布式锁、接口限流、操作日志、Spring Cache 支持
- **代码生成**：内置代码生成器，一键生成 CRUD 代码
- **多数据源**：可选动态数据源支持（依赖为 optional，需自行引入后启用）
- **统一存储**：MinIO/阿里云 OSS/腾讯云 COS 统一接口
- **免费开源**：遵循 MIT 开源协议，可自由商用

## 技术栈

| 组件 | 技术 | 版本 |
|------|------|------|
| 基础框架 | Spring Boot | 3.2.5 |
| Java 版本 | JDK | 17+ |
| 认证鉴权 | Sa-Token | 1.45.0 |
| ORM 框架 | MyBatis-Plus | 3.5.6 |
| 多数据源 | Dynamic Datasource | 4.3.0 |
| 缓存 | Spring Data Redis / Spring Cache | - |
| 连接池 | HikariCP | - |
| 工具库 | Hutool | 5.8.27 |
| API 文档 | SpringDoc (OpenAPI 3) | 2.5.0 |
| 对象存储 | MinIO / 阿里云 OSS / 腾讯云 COS | - |

## 快速开始

### 1. 环境要求

- JDK 17 或以上
- Maven 3.6+
- MySQL 8.0+（可选）
- Redis（可选）

### 2. 引入依赖

> **分发方式（2026-11-11 核实）**：本框架以**源码工程**形式分发——开发者从 Gitee / GitHub 下载后，经简单配置即可直接开始业务逻辑开发。`1.0.0` 不通过 Maven Central 提供依赖坐标（中央仓库中 `g:"com.thinkboot"` 检索结果为 0）。因此直接复制下面的坐标、而不先执行本地安装，Maven 会报 `Could not find artifact`。

**第 1 步：安装到本地仓库**

```bash
git clone https://github.com/hongxinge/ThinkBoot.git
cd ThinkBoot
mvn -B clean install
```

国内可使用 Gitee 镜像：`https://gitee.com/hongxinge/think-boot.git`。该命令会把父 POM 与全部模块安装到 `~/.m2/repository/com/thinkboot`，并顺带跑完全量测试（202 条用例）；只想快速安装可追加 `-DskipTests`。

**第 2 步：在业务项目中引用**

在你的 `pom.xml` 中引入 ThinkBoot 父 POM：

```xml
<parent>
    <groupId>com.thinkboot</groupId>
    <artifactId>think-boot</artifactId>
    <version>1.0.0</version>
</parent>
```

引入需要的模块（版本由父 POM 的 `dependencyManagement` 统一管理，无需书写 `<version>`）：

```xml
<dependencies>
    <!-- Web 基础模块（统一响应、异常处理、限流、操作日志） -->
    <dependency>
        <groupId>com.thinkboot</groupId>
        <artifactId>think-boot-web</artifactId>
    </dependency>
    
    <!-- 认证模块（Sa-Token） -->
    <dependency>
        <groupId>com.thinkboot</groupId>
        <artifactId>think-boot-auth</artifactId>
    </dependency>
    
    <!-- 数据库模块（MyBatis-Plus） -->
    <dependency>
        <groupId>com.thinkboot</groupId>
        <artifactId>think-boot-database</artifactId>
    </dependency>
    
    <!-- Redis 缓存模块 -->
    <dependency>
        <groupId>com.thinkboot</groupId>
        <artifactId>think-boot-redis</artifactId>
    </dependency>
    
    <!-- 缓存抽象层模块（Spring Cache 注解支持） -->
    <dependency>
        <groupId>com.thinkboot</groupId>
        <artifactId>think-boot-cache</artifactId>
    </dependency>
    
    <!-- 安全模块（XSS、幂等性、分布式锁） -->
    <dependency>
        <groupId>com.thinkboot</groupId>
        <artifactId>think-boot-security</artifactId>
    </dependency>
    
    <!-- 对象存储模块 -->
    <dependency>
        <groupId>com.thinkboot</groupId>
        <artifactId>think-boot-storage</artifactId>
    </dependency>
</dependencies>
```

> **生产 / 团队使用**：本框架按源码工程分发，团队内各自 clone 并执行 `mvn -B clean install` 即可，**无需搭建私有仓库或发布到 Maven Central**。若多个项目希望以依赖方式复用构件，发布到私有仓库或中央仓库是**可选**路径，不影响常规使用。若你的项目无法继承 ThinkBoot 父 POM，也可在自己的 `dependencyManagement` 中按 `1.0.0` 显式声明所需模块版本。

### 3. 配置文件

创建 `application.yml`：

```yaml
server:
  port: 8080

# 数据源配置（不使用时可不配置）
spring:
  datasource:
    dynamic:
      primary: master
      datasource:
        master:
          url: jdbc:mysql://localhost:3306/your_db?useUnicode=true&characterEncoding=utf-8&serverTimezone=Asia/Shanghai
          username: root
          password: your_password
          driver-class-name: com.mysql.cj.jdbc.Driver
  
  # Redis 配置（不使用时可不配置）
  data:
    redis:
      host: localhost
      port: 6379
      password:
      database: 0

# MyBatis-Plus 配置
mybatis-plus:
  mapper-locations: classpath*:/mapper/**/*.xml
  configuration:
    map-underscore-to-camel-case: true

# ThinkBoot 模块开关
think-boot:
  auth:
    enabled: true        # 启用认证模块
  redis:
    enabled: true        # 启用 Redis 模块（默认 true）
  swagger:
    enabled: true        # 启用 API 文档
  # 对象存储（可选，不配置则不加载）
  # storage:
  #   type: minio        # 存储类型：minio/aliyun/tencent
  #   minio:
  #     endpoint: http://localhost:9000
  #     access-key: minioadmin
  #     secret-key: minioadmin
  #     bucket-name: default
```

### 4. 初始化数据库

执行示例项目中的 SQL 初始化脚本：

```bash
mysql -u root -p < think-boot-example/src/main/resources/sql/init.sql
mysql -u root -p thinkboot < think-boot-example/src/main/resources/sql/operation_log.sql
```

> **说明**：`init.sql` 会创建 `thinkboot` 数据库、`sys_user` 表和 `demo_article` 表，并插入测试数据（用户名：admin/user，密码：123456，使用 BCrypt 加密）；`operation_log.sql` 创建操作日志表 `sys_operation_log`，**使用 `@OperationLog` 时必须执行**。数据库连接支持 `DB_URL` / `DB_USERNAME` / `DB_PASSWORD` 环境变量覆盖。

### 5. 运行项目

```bash
# 编译
mvn clean install

# 运行示例项目
cd think-boot-example
mvn spring-boot:run
```

访问 API 文档：http://localhost:8080/swagger-ui.html

## 模块说明

### think-boot-core

核心模块，提供基础工具类和常量。

**包含内容**：
- 常量定义：`CommonConstants`、`RedisConstants`
- 枚举：`ResultCode`
- 异常：`BusinessException`
- 对象转换：`BaseConverter`（泛型转换接口，未强依赖 MapStruct）
- Web 工具类：`ServletUtils`、`ExcelUtils` 位于 **think-boot-web** 模块，不在 core

**使用示例**：
```java
// DTO 转实体
@Mapper(componentModel = "spring")
public interface UserConverter extends BaseConverter<UserDTO, User> {
}

// 使用
@Autowired
private UserConverter userConverter;

User user = userConverter.to(userDTO);
List<User> users = userConverter.toList(userDTOList);
```

### think-boot-web

Web 层模块，提供统一响应、异常处理等。

**包含内容**：
- 统一响应：`R<T>` 类
- 分页响应：`PageResult<T>` 类
- 全局异常处理：`GlobalExceptionHandler`
- Sa-Token 异常处理：`SaTokenExceptionHandler`（自动将认证异常转为 401/403 响应）
- 日志配置：TraceId 追踪
- Swagger 配置：API 文档

> **注意**：框架已移除自定义 Jackson 和 CORS 配置类。请使用原生配置：
> - Jackson 日期格式：`spring.jackson.date-format`
> - CORS 跨域：`spring.web.cors.*`

**使用示例**：
```java
@RestController
public class UserController {
    
    @GetMapping("/user/{id}")
    public R<User> getUser(@PathVariable Long id) {
        User user = userService.getById(id);
        return R.ok(user);
    }
    
    @PostMapping("/user")
    public R<Void> createUser(@RequestBody User user) {
        userService.save(user);
        return R.ok();
    }
}
```

### think-boot-auth

认证模块，基于 Sa-Token 1.45.0 实现。

**包含内容**：
- 认证配置：`SaTokenConfigure`（注解策略重写，使 `@IgnoreAuth` 与 `@SaIgnore` 等效）
- 拦截器配置：`SaTokenWebMvcConfig`（原生 SaInterceptor + SaServletFilter）
- 认证异常处理：`SaTokenExceptionHandler`（自动将 NotLoginException 转为 401 响应）
- 认证服务：`AuthService`
- 登录用户：`LoginUser`
- 忽略认证注解：`@IgnoreAuth`（与 Sa-Token 原生 `@SaIgnore` 等效）

**框架配置设计原则**：

| 配置类型 | 来源 | 说明 |
|----------|------|------|
| 基础配置 | `sa-token.*` | Sa-Token 原生配置，开发者可直接参考官方文档 |
| 增强配置 | `think-boot.auth.exclude-paths` | 框架增强功能，方便开发者快速配置白名单 |

**Sa-Token 配置**：

ThinkBoot 完整支持 Sa-Token 的所有配置项，在 `application.yml` 中配置即可：

```yaml
# ==========================================
# Sa-Token 配置（文档：https://sa-token.cc）
# ==========================================
sa-token:
    # token 名称（同时也是 cookie 名称，建议前端在 Header 中传递此字段）
    token-name: Authorization
    # token 有效期（单位：秒）默认30天，-1 代表永久有效
    timeout: 2592000
    # token 最低活跃频率（单位：秒），默认-1 代表不限制，永不冻结
    active-timeout: -1
    # 是否允许同一账号多地同时登录（为 true 时允许一起登录，为 false 时新登录挤掉旧登录）
    is-concurrent: true
    # 在多人登录同一账号时，是否共用一个 token（为 true 时所有登录共用一个 token，为 false 时每次登录新建一个 token）
    is-share: false
    # token 风格（uuid、simple-uuid、random-32、random-64、random-128、tik）
    token-style: uuid
    # 是否输出操作日志
    is-log: false
```

**Sa-Token 集成 Redis**（可选）：

Sa-Token 默认将数据保存在内存中（读写速度最快，避免了序列化/反序列化性能消耗），但存在以下限制：
- 重启后数据会丢失
- 无法在分布式环境中共享数据

集成 Redis 可解决上述问题，实现重启数据不丢失、分布式环境多节点会话一致。

**方式 1：Sa-Token 整合 RedisTemplate（官方推荐，省心省事）**

> 如果你只想“省心省事”，我们推荐直接使用此方案，而不必进行过多研究。

```xml
<!-- Sa-Token 整合 RedisTemplate -->
<dependency>
    <groupId>cn.dev33</groupId>
    <artifactId>sa-token-redis-template</artifactId>
    <version>${sa-token.version}</version>
</dependency>

<!-- 提供 Redis 连接池 -->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
</dependency>
```

**方式 2：Sa-Token 整合 Redis（使用 Jackson 序列化）**

```xml
<!-- Sa-Token 整合 Redis（使用 Jackson 序列化） -->
<dependency>
    <groupId>cn.dev33</groupId>
    <artifactId>sa-token-redis-jackson</artifactId>
    <version>${sa-token.version}</version>
</dependency>

<!-- 提供 Redis 连接池 -->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
</dependency>
```

- 优点：Session 序列化后可读性强，可灵活手动修改
- 缺点：兼容性稍差

> ThinkBoot 框架默认提供 **方式 2**（Jackson 序列化）作为可选依赖，但如果你希望使用最省心的方案，建议改为引入 **方式 1**（RedisTemplate）。

**自定义序列化方案**（可选）：

框架默认以 JSON 格式存储数据。如需更换序列化方案，可引入以下依赖：

```xml
<!-- Sa-Token 整合 Fastjson2 -->
<dependency>
    <groupId>cn.dev33</groupId>
    <artifactId>sa-token-fastjson2</artifactId>
    <version>${sa-token.version}</version>
</dependency>
```

或自定义 String 序列化方案：

```java
// 设置序列化方案: jdk序列化 (base64编码)
@PostConstruct
public void rewriteComponent() {
    SaManager.setSaSerializerTemplate(new SaSerializerTemplateForJdkUseBase64());
}
```

**集成 Redis 注意事项**：

1. **需要配置 Redis 连接信息**：只有项目初始化了正确的 Redis 实例，Sa-Token 才可以使用 Redis 进行数据持久化。

2. **框架自动保存数据**：集成 Redis 只需要引入对应的 pom 依赖即可，框架所有上层 API 保持不变，不需要手动保存。

3. **集成包版本问题**：Sa-Token-Redis 集成包的版本尽量与 Sa-Token-Starter 集成包的版本一致（ThinkBoot 已通过 `${sa-token.version}` 统一管理），否则可能出现兼容性问题。

**使用示例**：
```java
@RestController
public class AuthController {
    
    @Autowired
    private AuthService authService;
    
    @PostMapping("/login")
    public R<String> login(@RequestParam String username, @RequestParam String password) {
        // 1. 查询用户
        User user = userService.lambdaQuery()
                .eq(User::getUsername, username)
                .one();
        
        // 2. 验证密码（BCrypt）
        if (user == null || !authService.checkPassword(password, user.getPassword())) {
            return R.fail("用户名或密码错误");
        }
        
        // 3. 登录并返回 token
        String token = authService.login(user.getId(), user.getUsername());
        return R.ok(token);
    }
    
    @GetMapping("/user/info")
    public R<LoginUser> getUserInfo() {
        return R.ok(authService.getLoginUser());
    }
}
```

> **密码加密说明**：框架使用 BCrypt 算法加密密码（由 Hutool 提供），注册时使用 `authService.encryptPassword(rawPassword)` 加密，登录时使用 `authService.checkPassword(rawPassword, hashedPassword)` 验证。

**跳过认证的方式**：

方式一：使用 `@IgnoreAuth` 注解（推荐）
```java
@RestController
public class AuthController {
    
    @IgnoreAuth
    @PostMapping("/login")
    public R<String> login(@RequestParam String username, @RequestParam String password) {
        // 不需要登录即可访问
        return R.ok("token");
    }
    
    @IgnoreAuth
    @PostMapping("/register")
    public R<Void> register(@RequestBody User user) {
        // 注册接口不需要登录
        return R.ok();
    }
}
```

方式二：使用 Sa-Token 原生 `@SaIgnore` 注解（与 `@IgnoreAuth` 等效）
```java
@RestController
public class AuthController {
    
    @SaIgnore
    @PostMapping("/login")
    public R<String> login(@RequestParam String username, @RequestParam String password) {
        return R.ok("token");
    }
}
```

方式三：在 Controller 类上标注（整个类跳过认证）
```java
@IgnoreAuth
@RestController
public class PublicController {
    // 所有接口都不需要登录
}
```

方式四：在配置文件中配置白名单（框架增强功能）
```yaml
think-boot:
  auth:
    exclude-paths:
      - /login
      - /register
      - /api/public/**
```

> **说明**：Sa-Token 原生未提供 YAML 白名单配置方式。ThinkBoot 封装了 `think-boot.auth.exclude-paths` 增强配置，方便开发者快速排除接口，无需编写代码。如需更复杂的路由鉴权规则，可直接使用 Sa-Token 原生的 `SaRouter`（见下方）。

> **说明**：ThinkBoot 的 `exclude-paths` 配置与 Sa-Token 原生的路由拦截配置**完全兼容**。ThinkBoot 在内部使用 `SaRouter.notMatch()` 实现白名单排除，你也可以直接使用 Sa-Token 原生的 `SaRouter` 进行更复杂的路由鉴权（见下方）。

**使用 Sa-Token 原生路由拦截**（高级用法）：

如果你需要更复杂的路由鉴权规则（如按模块划分不同权限），可以创建自定义配置类覆盖 ThinkBoot 的默认拦截器：

```java
@Configuration
public class CustomSaTokenConfig implements WebMvcConfigurer {
    
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new SaInterceptor(handler -> {
            // 登录校验 -- 拦截所有路由，排除登录和公开接口
            SaRouter.match("/**")
                .notMatch("/login", "/register", "/api/public/**")
                .check(r -> StpUtil.checkLogin());

            // 权限校验 -- 不同模块校验不同权限
            SaRouter.match("/admin/**", r -> StpUtil.checkPermission("admin"));
            SaRouter.match("/user/**", r -> StpUtil.checkPermission("user"));
            
            // 角色校验
            SaRouter.match("/manager/**", r -> StpUtil.checkRoleOr("admin", "manager"));
        })).addPathPatterns("/**");
    }
}
```

> **提示**：自定义拦截器会覆盖 ThinkBoot 的默认配置，此时 `think-boot.auth.exclude-paths` 配置将不再生效。

**使用 Sa-Token 原生功能**：

ThinkBoot 完全兼容 Sa-Token 的所有原生功能，你可以直接使用：

```java
// 会话登录
StpUtil.login(userId);

// 判断是否登录
StpUtil.isLogin();
StpUtil.checkLogin();

// 获取登录账号 ID
StpUtil.getLoginId();
StpUtil.getLoginIdAsString();
StpUtil.getLoginIdAsLong();

// 获取 token 信息
StpUtil.getTokenValue();
StpUtil.getTokenTimeout();

// 注销登录
StpUtil.logout();
StpUtil.logout(userId);        // 强制指定账号下线
StpUtil.kickout(userId);       // 踢下线
StpUtil.replaced(userId);      // 顶下线

// 角色权限校验（需要时自行配置）
@SaCheckRole("admin")
@SaCheckPermission("user:add")
```

**Sa-Token Session 会话**：

Sa-Token 提供三种类型的 Session，用于缓存高频读写数据：

```java
// 1. Account-Session（基于账号 ID 的会话）
StpUtil.getSession().set("user", user);           // 写入数据
SysUser user = (SysUser) StpUtil.getSession().get("user");  // 读取数据

// 2. Token-Session（基于 Token 的会话）
StpUtil.getTokenSession().set("data", value);     // 写入数据
Object data = StpUtil.getTokenSession().get("data"); // 读取数据

// 3. Custom-Session（自定义会话，以特定值作为 SessionId）
SaSessionCustomUtil.getSessionById("goods-10001").set("stock", 100);
```

> **注意**：SaSession 与 HttpSession 是**完全不同**的两个对象，请勿混用。使用 Sa-Token 时，请在任何情况下均使用 SaSession。

**Sa-Token 1.45.0 新功能**：

ThinkBoot 已升级到 Sa-Token 1.45.0，新增以下功能：

1. **重复登录处理策略** - 可选择踢人还是拦截
```java
// 在 application.yml 中配置
sa-token:
    # 当发生重复登录时，是否踢人（true=踢人，false=拦截）
    # 默认 true，即新登录踢掉旧登录
    is-concurrent: true
```

2. **beforeAuth 前置函数** - 在认证之前执行自定义逻辑
```java
@Configuration
public class CustomSaTokenConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new SaInterceptor(handler -> {
            SaRouter.match("/**").check(r -> StpUtil.checkLogin());
        })
        .setBeforeAuth(handle -> {
            // 认证之前的自定义逻辑，如记录请求日志
            System.out.println("请求路径：" + SaHolder.getRequest().getRequestPath());
        })
        ).addPathPatterns("/**");
    }
}
```

3. **注销时携带设备 ID** - 精确控制指定设备的注销
```java
// 注销指定设备
StpUtil.logout(userId, "PC");
StpUtil.logout(userId, "APP");
```

更多 Sa-Token 功能请参考官方文档：[https://sa-token.cc](https://sa-token.cc)

### think-boot-database

数据库模块，基于 MyBatis-Plus 实现。

**包含内容**：
- MyBatis-Plus 配置：分页、乐观锁、防全表更新
- 实体基类：`BaseEntity`（自动填充创建/更新时间）
- 分页查询：`PageQuery`

**框架增强配置**：

ThinkBoot 暴露了分页参数配置项，方便开发者调整：

```yaml
think-boot:
  database:
    pagination:
      max-limit: 500           # 分页最大限制（默认 500）
      overflow: true           # 超出限制后是否溢出（默认 true）
```

**使用示例**：
```java
// 实体类
@Data
@EqualsAndHashCode(callSuper = true)
@TableName("sys_user")
public class User extends BaseEntity {
    @TableId(type = IdType.ASSIGN_ID)
    private Long id;
    private String username;
    private String nickname;
}

// Mapper
@Mapper
public interface UserMapper extends BaseMapper<User> {
}

// Service
@Service
public class UserService extends ServiceImpl<UserMapper, User> {
}

// Controller
@GetMapping("/users")
public R<PageResult<User>> list(PageQuery query) {
    Page<User> page = new Page<>(query.getCurrent(), query.getSize());
    Page<User> result = userService.page(page);
    return R.ok(new PageResult<>(result));
}
```

> **注意**：框架不自动配置 `@MapperScan`，使用者需要自行配置 Mapper 扫描路径：
> ```java
> @SpringBootApplication
> @MapperScan(basePackages = {
>     "com.yourpackage.mapper",
>     "com.thinkboot.web.mapper"
> })
> public class Application {
>     public static void main(String[] args) {
>         SpringApplication.run(Application.class, args);
>     }
> }
> ```

**数据源配置**：

单数据源配置（默认方式，开箱即用）：
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/your_db?useUnicode=true&characterEncoding=utf-8&serverTimezone=Asia/Shanghai
    username: root
    password: your_password
    driver-class-name: com.mysql.cj.jdbc.Driver
```

多数据源配置（需要时切换）：
```yaml
spring:
  datasource:
    dynamic:
      primary: master          # 默认数据源
      strict: false            # 严格模式：true-未匹配到数据源抛异常，false-未匹配使用默认数据源
      datasource:
        master:                # 主库（写操作）
          url: jdbc:mysql://localhost:3306/db1
          username: root
          password: root123
          driver-class-name: com.mysql.cj.jdbc.Driver
        slave:                 # 从库（读操作）
          url: jdbc:mysql://localhost:3306/db2
          username: root
          password: root123
          driver-class-name: com.mysql.cj.jdbc.Driver
```

**切换数据源示例**：
```java
@Service
public class UserService extends ServiceImpl<UserMapper, User> {
    
    // 使用从库查询
    @DS("slave")
    public List<User> queryFromSlave() {
        return list();
    }
    
    // 使用主库写入（默认）
    public void saveUser(User user) {
        save(user);
    }
}
```

**数据库支持情况（2026-11-11 实证）**：

| 层级 | 数据库 | 使用成本 | 验证状态 |
|------|--------|----------|----------|
| 一等 · 开箱即用 | MySQL 8.x（MariaDB 多数场景） | 零改动：驱动内置、`application.yml` 默认 MySQL、初始化脚本与 CI 均按 MySQL 提供 | 本机真机 + GitHub Actions 双验证 |
| 二等 · 测试内建 | H2（`MODE=MySQL`） | test scope + 专用 `schema-h2.sql`，仅用于测试 | 202 条用例跑通，非生产用途 |
| 三等 · 运行时可跑 | PostgreSQL / Oracle / SQL Server 及 MyBatis-Plus 支持的其它关系库 | 需自行添加驱动、修改 `DB_URL` 与 `driver-class-name`、按目标库改写建表脚本；代码生成器还需加入对应驱动 | 无自动化验证 |

运行时 ORM 层无方言耦合：全仓无手写 SQL 与 `Mapper.xml`，`PaginationInnerInterceptor` 未硬编码 `DbType`（由 MyBatis-Plus 按 JDBC URL 自动推断），主键为 Java 层雪花 ID，审计字段由 `LocalDateTime.now()` 填充。因此上表第三档在**运行业务逻辑**层面可行；但 `init.sql` / `operation_log.sql` 使用 MySQL 专有语法（反引号、`ENGINE=InnoDB`、`TINYINT`、`ON UPDATE CURRENT_TIMESTAMP`、内联 `COMMENT` 等），**开箱即用体验目前只对 MySQL 成立**。

> 当前版本按「MySQL 单库优先」设计。如需把 PostgreSQL 提升为开箱即用支持，需补齐可选驱动、对应建表脚本、CI 验证 Job 与切换文档，本版本未纳入。

### think-boot-codegen

代码生成模块，基于 MyBatis-Plus Generator 封装。

**包含内容**：
- 代码生成器：`ThinkBootCodeGenerator`
- 使用示例：`CodeGeneratorExample`

**使用示例**：

在你的项目中创建代码生成器类：

```java
import com.baomidou.mybatisplus.annotation.IdType;
import com.thinkboot.codegen.ThinkBootCodeGenerator;

public class CodeGenerator {

    public static void main(String[] args) {
        new ThinkBootCodeGenerator()
                // 数据库连接配置
                .url("jdbc:mysql://localhost:3306/thinkboot?useUnicode=true&characterEncoding=utf-8&serverTimezone=Asia/Shanghai")
                .username("root")
                .password("root")
                
                // 要生成的表名（可设置多个）
                .tableName("sys_user", "sys_role", "sys_menu")
                
                // 模块配置
                .moduleName("system")
                
                // 作者信息
                .author("Your Name")
                
                // 代码输出路径
                .outputPath("D:/your-project/src/main/java")
                
                // 忽略表前缀（sys_ 会被忽略，生成 User/Role/Menu）
                .ignoreTablePrefix("sys_")
                
                // 是否继承 BaseEntity
                .useBaseEntity(true)
                
                // 主键类型
                .idType(IdType.ASSIGN_ID)
                
                // 执行生成
                .generate();
    }
}
```

**生成的代码包括**：
- Entity（实体类）：可选继承 BaseEntity，可选生成 Swagger / Springdoc 注解
- Mapper（数据访问层）：继承 BaseMapper
- Service（业务逻辑接口）：继承 IService
- ServiceImpl（业务逻辑实现）：继承 ServiceImpl
- Controller（控制器）：REST 风格
- Mapper.xml（MyBatis XML 映射文件）

**支持的配置项**：

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| url | 数据库连接 URL | - |
| username | 数据库用户名 | root |
| password | 数据库密码 | root |
| tableName | 要生成的表名 | - |
| moduleName | 模块名称 | - |
| author | 作者 | thinkboot |
| outputPath | 代码输出路径 | 当前目录 |
| parentPackage | 父包名 | com.thinkboot |
| ignoreTablePrefix | 忽略的表前缀 | sys_ |
| useBaseEntity | 是否继承 BaseEntity | false |
| useLogicDelete | 是否启用逻辑删除 | false |
| idType | 主键类型 | ASSIGN_ID |
| enableLombok | 是否生成 Lombok 注解 | true |
| enableSwagger | 是否生成 Swagger2 注解（@ApiModel，需自行引入依赖） | false |
| enableSpringdoc | 是否生成 OpenAPI 3 注解（@Schema，配合框架 springdoc 技术栈） | false |
| enableRestStyle | Controller 是否生成 REST 风格注解 | true |

### think-boot-redis

Redis 缓存模块。

**包含内容**：
- Redis 配置：JSON 序列化（使用 `@ConditionalOnMissingBean` 允许开发者覆盖原生 RedisTemplate）
- 工具类：`RedisUtils`

> **设计说明**：框架创建 JSON 序列化的 RedisTemplate Bean，同时使用 `@ConditionalOnMissingBean` 允许开发者覆盖。开发者仍可通过 `spring.data.redis.*` 原生配置项自定义连接等参数。

**使用示例**：
```java
@Autowired
private RedisUtils redisUtils;

// 字符串操作
redisUtils.set("key", "value", 3600);
String value = (String) redisUtils.get("key");

// Hash 操作
redisUtils.hSet("user:1", "name", "张三");
String name = (String) redisUtils.hGet("user:1", "name");

// 删除
redisUtils.delete("key");
```

### think-boot-cache

缓存抽象层模块，基于 Spring Cache 实现。

**包含内容**：
- Spring Cache 注解支持：`@Cacheable`、`@CachePut`、`@CacheEvict`
- Redis CacheManager 配置
- Jackson2JsonRedisSerializer 序列化
- 多缓存配置：default（1小时）、short（10分钟）、long（24小时）

**框架增强配置**：

ThinkBoot 暴露了缓存 TTL 配置项，方便开发者调整：

```yaml
think-boot:
  cache:
    ttl:
      default-hours: 1         # 默认缓存时间（小时）
      short-minutes: 10        # 短期缓存时间（分钟）
      long-hours: 24           # 长期缓存时间（小时）
```

> **安全说明**：框架使用 `BasicPolymorphicTypeValidator` 替代不安全的 `LaissezFaireSubTypeValidator`，提升反序列化安全性。

**使用示例**：
```java
@Service
public class UserService extends ServiceImpl<UserMapper, User> {
    
    // 查询时缓存数据（1小时过期）
    @Cacheable(value = "user", key = "#id")
    public User getById(Long id) {
        return super.getById(id);
    }
    
    // 更新时同步缓存
    @CachePut(value = "user", key = "#user.id")
    public User updateUser(User user) {
        updateById(user);
        return user;
    }
    
    // 删除时清除缓存
    @CacheEvict(value = "user", key = "#id")
    public void deleteUser(Long id) {
        removeById(id);
    }
    
    // 使用不同过期时间的缓存（short = 10分钟）
    @Cacheable(value = "short", key = "#code")
    public String getSmsCode(String phone) {
        // 生成并发送短信验证码
        return generateCode();
    }
}
```

**支持的注解**：

| 注解 | 说明 | 使用场景 |
|------|------|----------|
| `@Cacheable` | 查询时缓存 | 详情查询、列表查询 |
| `@CachePut` | 更新缓存 | 数据修改后同步缓存 |
| `@CacheEvict` | 清除缓存 | 数据删除时清除缓存 |

### think-boot-security

安全防护模块，提供 XSS 防护、接口幂等性、分布式锁等企业级安全特性。

**包含内容**：
- XSS 防护：自动过滤请求参数中的 XSS 攻击代码
- 接口幂等性：基于 Redis Token 机制，防止重复提交
- 分布式锁：基于 Redis SETNX + Lua 脚本，支持 SpEL 表达式

#### XSS 防护

**开箱即用，无需任何配置**，框架自动拦截以下攻击：
- `<script>` 标签注入
- `javascript:` 协议注入
- `eval()` 函数调用
- 其他 HTML 标签注入

XSS 防护会自动排除 Swagger、API Docs 等开发工具路径。

**清洗范围说明**（兼顾安全与业务数据完整性）：
- 请求参数与 Header：清洗攻击代码，并仅对 HTML 结构核心字符（`& < > " '`）转义，不影响日期、算式等普通文本
- JSON 请求体：仅清洗 4MB 以内的请求体，超出部分原样透传
- 文件上传（multipart）：不做请求体缓存清洗，支持大文件上传

#### 接口幂等性

**使用示例**：

```java
@RestController
public class OrderController {
    
    @Autowired
    private OrderService orderService;
    
    // 方式一：自动模式（基于请求参数 MD5 生成幂等 key）
    @PostMapping("/order/create")
    @Idempotent(time = 5, message = "订单提交过于频繁")
    public R<Void> createOrder(@RequestBody OrderDTO dto) {
        orderService.createOrder(dto);
        return R.ok();
    }
    
    // 方式二：Token 模式（前端先获取 Token，提交时携带 Token）
    @PostMapping("/order/submit")
    @Idempotent(useToken = true, message = "Token 已失效")
    public R<Void> submitOrder(
            @RequestHeader("X-Idempotent-Token") String token,
            @RequestBody OrderDTO dto) {
        orderService.createOrder(dto);
        return R.ok();
    }
    
    // 获取幂等 Token
    @GetMapping("/order/token")
    public R<String> getIdempotentToken() {
        String token = idempotentTokenService.getToken();
        return R.ok(token);
    }
}
```

**参数说明**：

| 参数 | 说明 | 默认值 |
|------|------|--------|
| time | 幂等校验时间（秒） | 3 |
| message | 提示信息 | "请勿重复提交" |
| useToken | 是否使用 Token 模式 | false |

**两种模式说明**：
- **自动模式**：基于请求参数的 MD5 值生成幂等 key，适用于参数相同的请求不会重复提交的场景
- **Token 模式**：前端先调用 `/order/token` 获取 Token，提交时在请求头携带 `X-Idempotent-Token`，适用于严格防重复提交的场景

> **失败重试**：自动模式下，业务执行抛出异常时框架会立即释放幂等标记，客户端可马上重试，无需等待 `time` 秒过期。

#### 分布式锁

**使用示例**：

```java
@Service
public class InventoryService {
    
    @Autowired
    private ProductMapper productMapper;
    
    // 分布式锁示例：库存扣减
    @DistributedLock(key = "'inventory:' + #productId", leaseTime = 10)
    public void deductStock(Long productId, int quantity) {
        Product product = productMapper.selectById(productId);
        if (product.getStock() < quantity) {
            throw new RuntimeException("库存不足");
        }
        product.setStock(product.getStock() - quantity);
        productMapper.updateById(product);
    }
    
    // 支持等待时间
    @DistributedLock(key = "'order:lock:' + #orderId", waitTime = 3, leaseTime = 30)
    public void processOrder(Long orderId) {
        // 处理订单逻辑
    }
}
```

**参数说明**：

| 参数 | 说明 | 默认值 |
|------|------|--------|
| key | 锁的 key（支持 SpEL 表达式） | 必填 |
| waitTime | 等待时间（秒），0 表示只尝试一次、立即失败 | 3 |
| leaseTime | 锁自动释放时间（秒） | 10 |
| message | 提示信息 | "操作过于频繁，请稍后再试" |

**SpEL 表达式示例**：
- `key = "'user:lock:' + #id"` - 基于方法参数
- `key = "'order:lock:' + #order.id"` - 基于对象属性
- `key = "'inventory:' + #data.productId"` - 基于 Map 参数（配合 `MapAccessor`）

> **注意**：锁 key 在目标方法**执行前**解析，上下文只绑定方法参数名，**不支持 `#result` 等返回值引用**；`waitTime` 必须 ≥ 0、`leaseTime` 必须 > 0，否则直接抛出业务异常。Lua 脚本统一通过 `StringRedisTemplate` 执行，保证脚本参数为裸字符串。

#### 事务管理

**使用示例**：
```java
@Service
public class OrderService {
    
    @Autowired
    private OrderMapper orderMapper;
    @Autowired
    private InventoryService inventoryService;
    
    // 事务回滚示例
    @Transactional(rollbackFor = Exception.class)
    public void createOrder(Order order) {
        // 1. 创建订单
        orderMapper.insert(order);
        
        // 2. 扣减库存（如果失败，整个事务回滚）
        inventoryService.deductStock(order.getProductId(), order.getQuantity());
        
        // 3. 如果这里抛出异常，订单和库存都会回滚
        if (order.getAmount() < 0) {
            throw new RuntimeException("订单金额不能为负");
        }
    }
}
```

**推荐配置**：

在 `application.yml` 中优化 HikariCP 连接池参数：

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20        # 最大连接数
      minimum-idle: 5              # 最小空闲连接
      connection-timeout: 30000    # 连接超时（毫秒）
      idle-timeout: 600000         # 空闲连接超时（毫秒）
      max-lifetime: 1800000        # 连接最大生命周期（毫秒）
      pool-name: ThinkBootHikariPool
```

### think-boot-storage

对象存储模块，支持 MinIO、阿里云 OSS、腾讯云 COS。

**包含内容**：
- 统一接口：`StorageService`
- MinIO 实现：`MinioServiceImpl`
- 阿里云 OSS 实现：`AliyunOssServiceImpl`
- 腾讯云 COS 实现：`TencentCosServiceImpl`

**配置示例**：

**MinIO**：
```yaml
think-boot:
  storage:
    type: minio
    minio:
      endpoint: http://localhost:9000
      access-key: minioadmin
      secret-key: minioadmin
      bucket-name: default
```

**阿里云 OSS**：
```yaml
think-boot:
  storage:
    type: aliyun
    aliyun:
      endpoint: oss-cn-hangzhou.aliyuncs.com
      access-key-id: your_access_key_id
      access-key-secret: your_access_key_secret
      bucket-name: your_bucket
```

**腾讯云 COS**：
```yaml
think-boot:
  storage:
    type: tencent
    tencent:
      secret-id: your_secret_id
      secret-key: your_secret_key
      region: ap-guangzhou
      bucket-name: your_bucket
```

**使用示例**：
```java
@Autowired
private StorageService storageService;

// 上传文件
@PostMapping("/upload")
public R<StorageResult> upload(@RequestParam("file") MultipartFile file) {
    StorageResult result = storageService.upload(
        file.getOriginalFilename(), 
        file.getInputStream(), 
        file.getContentType()
    );
    return R.ok(result);
}

// 下载文件
@GetMapping("/download/{key}")
public void download(@PathVariable String key, HttpServletResponse response) {
    try (InputStream is = storageService.download(key)) {
        response.getOutputStream().write(is.readAllBytes());
    }
}

// 删除文件
@DeleteMapping("/file/{key}")
public R<Void> delete(@PathVariable String key) {
    storageService.delete(key);
    return R.ok();
}
```

## 配置说明

### 框架配置设计原则

ThinkBoot 遵循 **"使用原生配置，仅在原生不提供时才增强"** 的设计原则：

| 配置类型 | 来源 | 说明 |
|----------|------|------|
| **原生配置** | `spring.*`、`sa-token.*`、`mybatis-plus.*` 等 | 直接使用 Spring Boot 或第三方框架的原生配置前缀，开发者可参考官方文档 |
| **框架增强配置** | `think-boot.*` | 仅在原生未提供时才封装，如 `think-boot.auth.exclude-paths` 白名单配置 |

### 原生配置使用指南

ThinkBoot 鼓励开发者使用原生配置，以下是常用原生配置示例：

**Spring Boot 原生配置**：
```yaml
server:
  port: 8080
  servlet:
    context-path: /api

spring:
  jackson:
    date-format: yyyy-MM-dd HH:mm:ss
    time-zone: Asia/Shanghai
    serialization:
      write-dates-as-timestamps: false
  
  web:
    cors:
      allowed-origins: "*"
      allowed-methods: GET,POST,PUT,DELETE
      allowed-headers: "*"
  
  data:
    redis:
      host: localhost
      port: 6379
      password:
      database: 0
      lettuce:
        pool:
          max-active: 8
          max-idle: 8
          min-idle: 0
```

**Sa-Token 原生配置**：
```yaml
sa-token:
  token-name: Authorization
  timeout: 2592000
  active-timeout: -1
  is-concurrent: true
  is-share: false
  token-style: uuid
  is-log: false
```

**MyBatis-Plus 原生配置**：
```yaml
mybatis-plus:
  mapper-locations: classpath*:/mapper/**/*.xml
  configuration:
    map-underscore-to-camel-case: true
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
  global-config:
    db-config:
      id-type: assign_id
      logic-delete-field: deleted
      logic-delete-value: 1
      logic-not-delete-value: 0
```

### 完整配置参考

```yaml
think-boot:
  # 认证模块
  auth:
    exclude-paths:             # 排除路径（框架增强功能，Sa-Token 原生未提供）
      - /login
      - /register
  
  # 数据库模块
  database:
    pagination:
      max-limit: 500           # 分页最大限制（默认 500）
      overflow: true           # 超出限制后是否溢出（默认 true）
  
  # Redis 模块
  redis:
    enabled: true              # 是否启用（默认 true；关闭后需自行提供 RedisTemplate）
  
  # 缓存模块
  cache:
    ttl:
      default-hours: 1         # 默认缓存时间（小时）
      short-minutes: 10        # 短期缓存时间（分钟）
      long-hours: 24           # 长期缓存时间（小时）
  
  # 对象存储模块
  storage:
    type: minio                # 存储类型：minio/aliyun/tencent
    minio:
      endpoint: http://localhost:9000
      access-key: minioadmin
      secret-key: minioadmin
      bucket-name: default
    aliyun:
      endpoint: oss-cn-hangzhou.aliyuncs.com
      access-key-id: 
      access-key-secret: 
      bucket-name: 
    tencent:
      secret-id: 
      secret-key: 
      region: ap-guangzhou
      bucket-name: 
  
  # Swagger 文档
  swagger:
    enabled: false             # 是否启用（默认 false）
```

> **注意**：框架已移除 `think-boot.cors.enabled` 配置，请使用原生 `spring.web.cors.*` 配置跨域。

## 使用示例

### 创建 Controller

```java
@RestController
@RequestMapping("/api/user")
@Tag(name = "用户管理", description = "用户增删改查")
public class UserController {
    
    @Autowired
    private UserService userService;
    
    @GetMapping("/{id}")
    @Operation(summary = "获取用户详情")
    public R<User> getById(@PathVariable Long id) {
        return R.ok(userService.getById(id));
    }
    
    @PostMapping
    @Operation(summary = "创建用户")
    public R<Void> create(@RequestBody User user) {
        userService.save(user);
        return R.ok();
    }
    
    @PutMapping
    @Operation(summary = "更新用户")
    public R<Void> update(@RequestBody User user) {
        userService.updateById(user);
        return R.ok();
    }
    
    @DeleteMapping("/{id}")
    @Operation(summary = "删除用户")
    public R<Void> delete(@PathVariable Long id) {
        userService.removeById(id);
        return R.ok();
    }
    
    @GetMapping("/list")
    @Operation(summary = "分页查询用户")
    public R<PageResult<User>> list(PageQuery query) {
        Page<User> page = new Page<>(query.getCurrent(), query.getSize());
        Page<User> result = userService.page(page);
        return R.ok(new PageResult<>(result));
    }
}
```

### 使用 Excel 工具

```java
@RestController
public class ExcelController {
    
    @PostMapping("/import")
    public R<Void> importExcel(@RequestParam("file") MultipartFile file) {
        List<User> users = ExcelUtils.readExcel(file, User.class);
        userService.saveBatch(users);
        return R.ok();
    }
    
    @GetMapping("/export")
    public void exportExcel(HttpServletResponse response) {
        List<User> users = userService.list();
        ExcelUtils.writeExcel(response, users, "用户列表");
    }
}
```

### 使用限流注解

```java
@RestController
public class ApiController {
    
    // 默认限流：60 秒内最多 100 次请求
    @RateLimit
    @GetMapping("/api/data")
    public R<List<String>> getData() {
        return R.ok(List.of("data1", "data2"));
    }
    
    // IP 维度限流：60 秒内最多 50 次请求
    @RateLimit(key = "api:query", time = 60, count = 50, limitType = RateLimit.LimitType.IP)
    @GetMapping("/api/query")
    public R<String> query() {
        return R.ok("success");
    }
    
    // 用户维度限流：60 秒内最多 20 次请求
    @RateLimit(key = "api:submit", time = 60, count = 20, limitType = RateLimit.LimitType.USER, message = "提交过于频繁")
    @PostMapping("/api/submit")
    public R<Void> submit() {
        return R.ok();
    }
}
```

> **说明**：触发限流时返回 **HTTP 429**（Too Many Requests），响应体为统一格式 `R`（code=429），便于前端与网关按标准语义处理限流响应。

### 使用操作日志注解

> 示例工程已在 `POST /demo/submit` 接入该注解。执行 `operation_log.sql` 建表后调用该接口，日志会异步写入 `sys_operation_log`；CI 与本机冒烟均校验落库结果。避免把注解加在登录接口或返回用户实体的接口上——切面会把响应体 `toString()` 写入日志。

```java
@RestController
@RequestMapping("/api/user")
public class UserController {
    
    @OperationLog(title = "用户管理", description = "创建用户", businessType = OperationLog.BusinessType.INSERT)
    @PostMapping
    public R<Void> create(@RequestBody User user) {
        userService.save(user);
        return R.ok();
    }
    
    @OperationLog(title = "用户管理", description = "更新用户", businessType = OperationLog.BusinessType.UPDATE)
    @PutMapping
    public R<Void> update(@RequestBody User user) {
        userService.updateById(user);
        return R.ok();
    }
    
    @OperationLog(title = "用户管理", description = "删除用户", businessType = OperationLog.BusinessType.DELETE)
    @DeleteMapping("/{id}")
    public R<Void> delete(@PathVariable Long id) {
        userService.removeById(id);
        return R.ok();
    }
}
```

## 项目结构

```
ThinkBoot/
├── pom.xml                              # 父 POM，统一管理依赖版本
├── think-boot-core/                     # 核心模块
│   └── src/main/java/com/thinkboot/core/
│       ├── constant/                    # 常量
│       ├── enums/                       # 枚举
│       ├── exception/                   # 异常
│       └── utils/                       # 工具类
│           └── excel/                   # Excel 工具
│       └── converter/                   # 对象转换
├── think-boot-web/                      # Web 模块
│   └── src/main/java/com/thinkboot/web/
│       ├── annotation/                  # 注解（限流、操作日志）
│       ├── aspect/                      # AOP 切面
│       ├── config/                      # 配置类
│       │   └── log/                     # 日志配置
│       ├── handler/                     # 异常处理
│       └── result/                      # 响应封装
├── think-boot-auth/                     # 认证模块
│   └── src/main/java/com/thinkboot/auth/
│       ├── annotation/                  # 注解
│       ├── config/                      # Sa-Token 配置
│       ├── domain/                      # 登录用户
│       └── service/                     # 认证服务
│       # 注：Sa-Token 异常处理 SaTokenExceptionHandler 位于 think-boot-web/handler/
├── think-boot-database/                 # 数据库模块
│   └── src/main/java/com/thinkboot/database/
│       ├── config/                      # MyBatis-Plus 配置
│       └── domain/                      # 实体基类
├── think-boot-redis/                    # Redis 模块
│   └── src/main/java/com/thinkboot/redis/
│       ├── config/                      # Redis 配置
│       └── utils/                       # Redis 工具
├── think-boot-storage/                  # 对象存储模块
│   └── src/main/java/com/thinkboot/storage/
│       ├── config/                      # 存储配置
│       ├── domain/                      # 存储结果
│       └── service/                     # 存储服务
├── think-boot-codegen/                  # 代码生成模块
│   └── src/main/java/com/thinkboot/codegen/
│       ├── ThinkBootCodeGenerator       # 代码生成器
│       └── example/                     # 使用示例
├── think-boot-security/                 # 安全模块
│   └── src/main/java/com/thinkboot/security/
│       ├── annotation/                  # 注解（幂等性、分布式锁）
│       ├── aspect/                      # AOP 切面
│       ├── config/                      # 自动配置类
│       ├── filter/                      # XSS 过滤器
│       └── service/                     # 幂等性 Token 服务
├── think-boot-cache/                    # 缓存抽象层模块
│   └── src/main/java/com/thinkboot/cache/
│       └── config/                      # CacheManager 配置
└── think-boot-example/                  # 示例项目
    └── src/main/
        ├── java/                        # Java 代码
        └── resources/
            ├── application.yml          # 配置文件
            └── sql/                     # SQL 脚本
```

## 开源协议

ThinkBoot 基于 [MIT](LICENSE) 开源协议发布，完全免费，可自由商用。

## 质量保障

- **分层测试**：核心模块单元测试 + 示例模块真实启动 / 装配契约测试；全仓 202 条用例，发布门禁要求全绿
- **启动门禁**：默认配置的日志装配、Redis 组件注册、认证与统一响应、敏感字段脱敏均纳入自动化测试，避免「测试全绿但应用无法启动」
- **持续集成**：GitHub Actions 在每次 push / PR 自动执行「全量构建测试」与「真实 MySQL + Redis 下的默认配置启动冒烟」两个 Job，配置见 `.github/workflows/ci.yml`；Gitee 仓库不运行该工作流，以 GitHub 上的检查状态为准
- **性能**：操作日志异步写入，Redis 连接池由 Spring Boot 原生配置管理
- **简单易用**：零配置或最小配置即可启动，无需复杂学习成本
- **完善文档**：每个模块都有使用示例和配置说明

> 单元测试覆盖各模块的可测逻辑；涉及 Redis / MySQL / 对象存储的集成行为，需要对应中间件可用时才能完整验证。发布前应执行 `mvn -B clean package` 并在真实中间件上完成启动冒烟——这两步已固化到 CI。

## 常见问题（FAQ）

### 1. 不配置某个模块会影响框架启动吗？

**按需引入模块即可**：未引入的模块不会进入 classpath，其自动配置类不会被加载。

但**框架能力不做静默降级**：Redis 增强能力（限流 / 幂等 / 分布式锁 / 缓存）默认启用，若已引入 `think-boot-redis` 却缺少可用的 `RedisTemplate`，应用会在启动时显式失败并给出明确原因，而不是「看起来成功、实际无防护」。如需关闭，请显式设置 `think-boot.redis.enabled: false` 并自行提供所需 Bean。

### 2. 如何跳过认证？

有三种方式：
- 使用 `@IgnoreAuth` 注解（推荐）
- 在类上标注 `@IgnoreAuth`（整个类跳过认证）
- 在配置文件中使用 `think-boot.auth.exclude-paths`

### 3. 单数据源和多数据源如何选择？

- **单数据源**：90% 的场景使用单数据源即可
- **多数据源**：需要读写分离、分库分表时使用

多数据源配置以注释形式提供在 `application.yml` 中，需要时取消注释即可。

### 4. 代码生成器如何使用？

修改 `think-boot-codegen` 模块中的 `CodeGeneratorExample` 类，配置数据库连接和表名，然后运行 main 方法即可生成完整的 CRUD 代码。

### 5. 如何使用幂等性防止重复提交？

有两种方式：
- **自动模式**：基于请求参数的 MD5 值生成幂等 key
  ```java
  @Idempotent(time = 5, message = "请勿重复提交")
  @PostMapping("/order")
  public R<Void> createOrder(@RequestBody OrderDTO dto) { ... }
  ```
- **Token 模式**：前端先获取 Token，提交时携带 Token
  ```java
  @Idempotent(useToken = true, message = "Token 已失效")
  @PostMapping("/order")
  public R<Void> createOrder(@RequestHeader("X-Idempotent-Token") String token, @RequestBody OrderDTO dto) { ... }
  ```

### 6. 如何使用分布式锁？

在方法上添加 `@DistributedLock` 注解，支持 SpEL 表达式：

```java
@DistributedLock(key = "'inventory:' + #productId", leaseTime = 10)
public void deductStock(Long productId, int quantity) { ... }
```

### 7. 如何使用 Spring Cache？

直接使用 Spring 的 `@Cacheable`、`@CachePut`、`@CacheEvict` 注解即可：

```java
@Cacheable(value = "user", key = "#id")
public User getById(Long id) {
    return super.getById(id);
}
```

### 8. 依赖拉取报 `Could not find artifact` 怎么办？

`1.0.0` 不通过 Maven Central 提供依赖坐标。请先按「快速开始 → 2. 引入依赖」的**第 1 步**执行 `mvn -B clean install`，把父 POM 与模块装进本机 Maven 仓库，再在业务项目中引用。若仍失败，检查 `~/.m2/repository/com/thinkboot/think-boot/1.0.0/think-boot-1.0.0.pom` 是否存在（若配置了自定义 `localRepository`，请到对应目录检查）；团队协作时各自执行本地安装即可，无需发布到中央仓库。

## 最佳实践

### 1. 按需引入模块

不要一次性引入所有模块，只引入需要的模块。例如：
- 如果只是提供 REST API，引入 `think-boot-web` 和 `think-boot-auth` 即可
- 如果需要缓存，再引入 `think-boot-redis`

### 2. 使用 @IgnoreAuth 注解

在 Controller 方法上使用 `@IgnoreAuth` 注解跳过认证，比在配置文件中配置更灵活。

### 3. 使用 BaseEntity

让实体类继承 `BaseEntity`，自动包含 `createdTime`、`updatedTime` 等审计字段，MyBatis-Plus 会自动填充。

### 4. 使用代码生成器

开发新功能时，先使用代码生成器生成基础的 CRUD 代码，然后在此基础上添加业务逻辑。

### 5. 单元测试

为业务代码编写单元测试，ThinkBoot 的核心模块已经覆盖了完整的单元测试，确保功能正确性。

### 6. 敏感字段不得随响应输出

面向客户端的 API 若直接返回实体，密码哈希、密钥、令牌等字段会被一并序列化到响应体。框架示例统一在实体字段上声明**只写属性**，一处声明即可对所有返回该实体的接口生效：

```java
@JsonProperty(access = JsonProperty.Access.WRITE_ONLY)
private String password;
```

`WRITE_ONLY` 保留反序列化写入能力（注册、改密等场景仍可接收该字段），且不影响 MyBatis-Plus 对数据库列的读写；需要按接口精细裁剪字段时，再返回 VO / DTO。`FrameworkCodeContractTest` 与 `ApiSmokeTest` 已把「响应体不得包含 password」固化为回归门禁。

## 贡献

欢迎提交 Issue 和 Pull Request！

## 仓库地址

- GitHub: https://github.com/hongxinge/ThinkBoot
- Gitee: https://gitee.com/hongxinge/think-boot

---

> 本框架由虹芯格团队维护。团队产品：[虹芯格便民平台](https://www.hongxinge.com)（本地生活信息免费发布）。
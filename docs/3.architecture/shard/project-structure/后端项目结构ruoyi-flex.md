# 后端项目结构（ruoyi-flex）

### 总体结构

```
ruoyi-flex/
├── ruoyi-admin/                        # 主应用模块（启动类、控制器）
│   ├── src/main/java/com/ruoyi/
│   │   ├── RuoYiApplication.java       # Spring Boot 启动类
│   │   └── web/controller/             # 控制器
│   │       ├── system/                 # 系统管理控制器
│   │       └── inspection/             # 巡检业务控制器 ⭐️
│   └── src/main/resources/
│       ├── application.yml             # 主配置文件
│       ├── application-dev.yml         # 开发环境配置
│       └── application-prod.yml        # 生产环境配置
│
├── ruoyi-common/                       # 公共模块（工具类、常量、异常）
│   └── src/main/java/com/ruoyi/common/
│       ├── constant/                   # 常量定义
│       ├── exception/                  # 异常定义
│       ├── utils/                      # 工具类
│       ├── enums/                      # 枚举定义
│       └── core/                       # 核心类（分页、响应等）
│
├── ruoyi-framework/                    # 框架模块（配置、安全、缓存）
│   └── src/main/java/com/ruoyi/framework/
│       ├── config/                     # 框架配置
│       │   ├── SecurityConfig.java     # Sa-Token 安全配置
│       │   ├── MybatisFlexConfig.java  # MyBatis-Flex 配置（支持多数据源）
│       │   ├── DataSourceConfig.java   # 多数据源配置（主从读写分离）
│       │   └── RedisConfig.java        # Redis 配置
│       ├── interceptor/                # 拦截器
│       │   ├── AuthInterceptor.java    # 认证拦截器
│       │   └── DataScopeInterceptor.java # 数据权限拦截器
│       └── aspectj/                    # AOP 切面
│           ├── LogAspect.java          # 日志切面
│           └── DataScopeAspect.java    # 数据权限切面
│
├── ruoyi-system/                       # 系统管理模块（用户、角色、部门）
│   └── src/main/java/com/ruoyi/system/
│       ├── domain/                     # 实体类
│       │   ├── SysUser.java            # 用户实体
│       │   ├── SysDept.java            # 部门实体
│       │   ├── SysRole.java            # 角色实体
│       │   └── SysMenu.java            # 菜单实体
│       ├── mapper/                     # MyBatis-Flex Mapper
│       │   ├── SysUserMapper.java
│       │   ├── SysDeptMapper.java
│       │   ├── SysRoleMapper.java
│       │   └── SysMenuMapper.java
│       ├── service/                    # 服务接口
│       │   ├── ISysUserService.java
│       │   ├── ISysDeptService.java
│       │   ├── ISysRoleService.java
│       │   └── ISysMenuService.java
│       ├── service/impl/               # 服务实现
│       │   ├── SysUserServiceImpl.java
│       │   ├── SysDeptServiceImpl.java
│       │   ├── SysRoleServiceImpl.java
│       │   └── SysMenuServiceImpl.java
│       └── domain/vo/                  # VO 对象（请求/响应）
│           ├── UserQueryVO.java
│           ├── UserCreateVO.java
│           └── UserUpdateVO.java
│
├── ruoyi-inspection/                   # 巡检业务模块 ⭐️ 新增
│   └── src/main/java/com/ruoyi/inspection/
│       ├── domain/                     # 实体类
│       │   ├── InspectionPoint.java    # 巡检点位实体
│       │   ├── InspectionItem.java     # 巡查项目实体
│       │   ├── InspectionTimePeriod.java # 时段定义实体
│       │   ├── InspectionTimeSlot.java # 时段信息实体
│       │   ├── InspectionRoute.java    # 巡检路线实体
│       │   ├── InspectionCycle.java    # 巡检周期规则实体
│       │   ├── InspectionTask.java     # 巡检任务实体
│       │   ├── InspectionRecord.java   # 巡检记录实体
│       │   └── InspectionItemResult.java # 巡查项目结果实体
│       │
│       ├── mapper/                     # MyBatis-Flex Mapper
│       │   ├── InspectionPointMapper.java
│       │   ├── InspectionItemMapper.java
│       │   ├── InspectionTimePeriodMapper.java
│       │   ├── InspectionTimeSlotMapper.java
│       │   ├── InspectionRouteMapper.java
│       │   ├── InspectionCycleMapper.java
│       │   ├── InspectionTaskMapper.java
│       │   ├── InspectionRecordMapper.java
│       │   └── InspectionItemResultMapper.java
│       │
│       ├── service/                    # 服务接口
│       │   ├── IInspectionPointService.java
│       │   ├── IInspectionRouteService.java
│       │   ├── IInspectionCycleService.java
│       │   ├── IInspectionTimePeriodService.java
│       │   ├── IInspectionTaskService.java
│       │   └── IInspectionRecordService.java
│       │
│       ├── service/impl/               # 服务实现
│       │   ├── InspectionPointServiceImpl.java
│       │   ├── InspectionRouteServiceImpl.java
│       │   ├── InspectionCycleServiceImpl.java
│       │   ├── InspectionTimePeriodServiceImpl.java
│       │   ├── InspectionTaskServiceImpl.java
│       │   └── InspectionRecordServiceImpl.java
│       │
│       ├── task/                       # 定时任务
│       │   └── InspectionTaskGenerationEngine.java # 任务生成引擎
│       │
│       ├── domain/vo/                  # VO 对象
│       │   ├── PointQueryVO.java
│       │   ├── PointCreateVO.java
│       │   ├── RouteQueryVO.java
│       │   ├── RouteCreateVO.java
│       │   ├── CycleQueryVO.java
│       │   ├── CycleCreateVO.java
│       │   ├── TaskQueryVO.java
│       │   ├── RecordQueryVO.java
│       │   └── RecordCreateVO.java
│       │
│       └── domain/dto/                 # DTO 对象（数据传输）
│           ├── InspectionPointDTO.java
│           ├── InspectionRouteDTO.java
│           ├── RoutePreviewDTO.java
│           ├── InspectionTaskDTO.java
│           └── InspectionRecordDTO.java
│
├── sql/                                # SQL 脚本
│   ├── schema.sql                      # 数据库架构（DDL）⭐️
│   ├── data.sql                        # 初始化数据（DML）
│   └── upgrade/                        # 升级脚本
│       ├── v1.0-to-v1.1.sql
│       └── v1.1-to-v1.2.sql
│
└── pom.xml                             # Maven 父 POM
```

### 关键目录说明

#### ruoyi-admin（主应用模块）
- **职责**: Spring Boot 启动类、Web 控制器、配置文件
- **控制器命名规范**:
  - `SystemUserController.java`：用户管理控制器
  - `InspectionPointController.java`：点位管理控制器
  - `InspectionRouteController.java`：路线管理控制器
- **配置文件**:
  - `application.yml`：主配置（数据源、日志、Sa-Token 等）
  - `application-dev.yml`：开发环境配置（本地数据库）
  - `application-prod.yml`：生产环境配置（生产数据库）

#### ruoyi-common（公共模块）
- **职责**: 工具类、常量、异常、枚举、核心类
- **常用工具类**:
  - `DateUtils.java`：日期工具类
  - `StringUtils.java`：字符串工具类
  - `SecurityUtils.java`：安全工具类（获取当前用户等）
- **核心类**:
  - `PageQuery.java`：分页查询参数
  - `PageResult.java`：分页查询结果
  - `AjaxResult.java`：统一响应结果

#### ruoyi-framework（框架模块）
- **职责**: 框架配置、拦截器、切面
- **配置类**:
  - `SecurityConfig.java`：Sa-Token 安全配置（认证、鉴权）
  - `MybatisFlexConfig.java`：MyBatis-Flex 配置（分页、审计字段、多数据源支持）
  - `DataSourceConfig.java`：多数据源配置（主从数据库、读写分离）
  - `RedisConfig.java`：Redis 配置（序列化、连接池）
- **拦截器**:
  - `AuthInterceptor.java`：认证拦截器（检查 Token）
  - `DataScopeInterceptor.java`：数据权限拦截器（自动添加部门过滤条件）
- **切面**:
  - `LogAspect.java`：日志切面（记录操作日志）
  - `DataScopeAspect.java`：数据权限切面（@DataScope 注解）

**多数据源配置示例**:
```java
// DataSourceConfig.java
@Configuration
public class DataSourceConfig {

    @Bean
    @ConfigurationProperties("spring.datasource.master")
    public DataSource masterDataSource() {
        return DataSourceBuilder.create().build();
    }

    @Bean
    @ConfigurationProperties("spring.datasource.slave")
    public DataSource slaveDataSource() {
        return DataSourceBuilder.create().build();
    }

    @Bean
    @Primary
    public DataSource dynamicDataSource() {
        Map<Object, Object> targetDataSources = new HashMap<>();
        targetDataSources.put("master", masterDataSource());
        targetDataSources.put("slave", slaveDataSource());

        DynamicDataSource dataSource = new DynamicDataSource();
        dataSource.setDefaultTargetDataSource(masterDataSource());
        dataSource.setTargetDataSources(targetDataSources);
        return dataSource;
    }
}
```

**application.yml 配置**:
```yaml
spring:
  datasource:
    # 主库（写）
    master:
      url: jdbc:postgresql://localhost:5432/inspection_db
      username: postgres
      password: postgres
      driver-class-name: org.postgresql.Driver
    # 从库（读）
    slave:
      url: jdbc:postgresql://localhost:5433/inspection_db
      username: postgres
      password: postgres
      driver-class-name: org.postgresql.Driver
```

#### ruoyi-system（系统管理模块）
- **职责**: 用户、部门、角色、菜单管理
- **实体类**:
  - 使用 MyBatis-Flex 注解 `@Table`、`@Id`、`@Column`
  - 继承 `BaseEntity`（包含审计字段）
- **Mapper**:
  - 继承 `BaseMapper<T>`（MyBatis-Flex 提供）
  - 无需编写 XML 文件，自动生成 SQL
- **Service**:
  - 接口定义在 `service/` 目录
  - 实现类定义在 `service/impl/` 目录

#### ruoyi-inspection（巡检业务模块）⭐️
- **职责**: 巡检点位、路线、周期、任务、记录管理
- **设计特点**:
  - 领域驱动设计（DDD）：按照业务领域划分模块
  - 可复用配置：InspectionCycle、InspectionTimePeriod 为可复用配置
  - 配置锁定：lockCount 机制防止配置修改
  - 时段跨天：isCrossDay 字段支持跨天时段
  - 离线同步：syncStatus 字段支持离线数据同步
- **定时任务**:
  - `InspectionTaskGenerationEngine.java`：任务生成引擎（每日凌晨 00:05 执行）

#### sql（SQL 脚本）
- **schema.sql**: 完整的 DDL 脚本（建表、索引、触发器）
- **data.sql**: 初始化数据（部门、角色、用户、时段、周期）
- **upgrade/**: 数据库升级脚本（版本间升级）

---

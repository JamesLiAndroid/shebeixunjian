# 项目结构文档

**文档版本**: 1.0
**创建日期**: 2025-11-05
**所属项目**: 设备巡检管理系统

---

## 概述

本文档定义了**设备巡检管理系统**的完整项目目录结构。项目采用 **Monorepo** 结构，包含后端、前端、移动端三个子项目。

### 项目组织策略

1. **Monorepo 结构**: 所有子项目统一管理，共享文档和配置
2. **模块化设计**: 后端按照领域模块划分，前端按照页面模块划分
3. **统一代码规范**: 所有子项目遵循统一的代码规范和目录结构
4. **文档集中管理**: 所有文档统一放置在 `docs/` 目录

---

## Monorepo 总览

```
shebeixunjian/                          # 项目根目录
├── docs/                               # 文档目录（集中管理）
│   ├── 1.requirements/                 # 需求文档
│   ├── 2.design/                       # 设计文档
│   ├── 3.architecture/                 # 架构文档 ⭐️
│   │   ├── architecture.md             # 主架构文档
│   │   ├── backend-components.md       # 后端组件文档
│   │   ├── frontend-components.md      # 前端组件文档
│   │   ├── mobile-components.md        # 移动端组件文档
│   │   └── database-schema.md          # 数据库架构文档
│   ├── 4.implementation/               # 实施文档
│   └── 5.operations/                   # 运维文档
│
├── ruoyi-flex/                         # 后端项目（Spring Boot 3.2）⭐️
│   ├── ruoyi-admin/                    # 主应用模块
│   ├── ruoyi-common/                   # 公共模块
│   ├── ruoyi-framework/                # 框架模块
│   ├── ruoyi-system/                   # 系统管理模块
│   ├── ruoyi-inspection/               # 巡检业务模块 ⭐️ 新增
│   ├── sql/                            # SQL 脚本
│   └── pom.xml                         # Maven 父 POM
│
├── ruoyiflex-elementplus-ts/           # 前端项目（Vue 3 + TypeScript）⭐️
│   ├── src/
│   │   ├── api/                        # API 接口封装
│   │   ├── components/                 # 通用组件
│   │   ├── views/                      # 页面组件
│   │   ├── store/                      # Pinia 状态管理
│   │   ├── router/                     # 路由配置
│   │   ├── types/                      # TypeScript 类型定义
│   │   └── utils/                      # 工具函数
│   ├── public/                         # 静态资源
│   └── package.json                    # npm 配置
│
├── inspection-mobile/                  # 移动端项目（uni-app Vue 3）⭐️
│   ├── src/
│   │   ├── pages/                      # 页面
│   │   ├── components/                 # 组件
│   │   ├── api/                        # API 接口
│   │   ├── store/                      # 状态管理
│   │   ├── utils/                      # 工具函数
│   │   └── native/                     # 原生模块（NFC 等）
│   ├── static/                         # 静态资源
│   ├── manifest.json                   # 应用配置
│   └── pages.json                      # 页面配置
│
└── README.md                           # 项目说明文档
```

---

## 后端项目结构（ruoyi-flex）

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

## 前端项目结构（ruoyiflex-elementplus-ts）

### 总体结构

```
ruoyiflex-elementplus-ts/
├── public/                             # 静态资源（不会被 Webpack 处理）
│   ├── favicon.ico                     # 网站图标
│   └── index.html                      # HTML 模板
│
├── src/
│   ├── api/                            # API 接口封装
│   │   ├── system/                     # 系统管理 API
│   │   │   ├── user.ts                 # 用户 API
│   │   │   ├── dept.ts                 # 部门 API
│   │   │   ├── role.ts                 # 角色 API
│   │   │   └── auth.ts                 # 认证 API
│   │   └── inspection/                 # 巡检业务 API ⭐️
│   │       ├── point.ts                # 点位 API
│   │       ├── route.ts                # 路线 API
│   │       ├── cycle.ts                # 周期 API
│   │       ├── time-period.ts          # 时段 API
│   │       ├── task.ts                 # 任务 API
│   │       └── record.ts               # 记录 API
│   │
│   ├── assets/                         # 静态资源（会被 Webpack 处理）
│   │   ├── images/                     # 图片
│   │   ├── styles/                     # 样式
│   │   │   ├── index.scss              # 全局样式
│   │   │   └── variables.scss          # 样式变量
│   │   └── icons/                      # 图标
│   │
│   ├── components/                     # 通用组件
│   │   ├── DeptTreeSelect/             # 部门树选择器
│   │   │   └── index.vue
│   │   ├── UserSelect/                 # 用户选择器
│   │   │   └── index.vue
│   │   ├── RouteSelect/                # 路线选择器
│   │   │   └── index.vue
│   │   ├── CycleSelect/                # 周期选择器
│   │   │   └── index.vue
│   │   ├── TimePeriodSelect/           # 时段选择器
│   │   │   └── index.vue
│   │   ├── FileUpload/                 # 文件上传组件
│   │   │   └── index.vue
│   │   ├── ExcelImport/                # Excel 导入组件
│   │   │   └── index.vue
│   │   └── Pagination/                 # 分页组件
│   │       └── index.vue
│   │
│   ├── views/                          # 页面组件
│   │   ├── login/                      # 登录页
│   │   │   └── index.vue
│   │   ├── system/                     # 系统管理页面
│   │   │   ├── user/                   # 用户管理
│   │   │   │   └── index.vue
│   │   │   ├── dept/                   # 部门管理
│   │   │   │   └── index.vue
│   │   │   └── role/                   # 角色管理
│   │   │       └── index.vue
│   │   └── inspection/                 # 巡检业务页面 ⭐️
│   │       ├── config/                 # 巡检配置
│   │       │   ├── point/              # 点位管理
│   │       │   │   └── index.vue
│   │       │   ├── route/              # 路线管理
│   │       │   │   └── index.vue
│   │       │   ├── cycle/              # 周期管理
│   │       │   │   └── index.vue
│   │       │   └── time-period/        # 时段管理
│   │       │       └── index.vue
│   │       ├── task/                   # 任务管理
│   │       │   ├── list/               # 任务列表
│   │       │   │   └── index.vue
│   │       │   └── detail/             # 任务详情
│   │       │       └── index.vue
│   │       └── record/                 # 记录查询
│   │           ├── list/               # 记录列表
│   │           │   └── index.vue
│   │           ├── detail/             # 记录详情
│   │           │   └── index.vue
│   │           └── statistics/         # 统计分析
│   │               └── index.vue
│   │
│   ├── router/                         # 路由配置
│   │   ├── index.ts                    # 路由主文件
│   │   ├── routes.ts                   # 路由定义
│   │   └── permission.ts               # 路由权限守卫
│   │
│   ├── store/                          # Pinia 状态管理
│   │   ├── index.ts                    # Store 主文件
│   │   └── modules/                    # Store 模块
│   │       ├── user.ts                 # 用户状态
│   │       ├── permission.ts           # 权限状态
│   │       ├── app.ts                  # 应用状态
│   │       └── inspection.ts           # 巡检状态 ⭐️
│   │
│   ├── types/                          # TypeScript 类型定义
│   │   ├── models.d.ts                 # 数据模型类型
│   │   ├── api.d.ts                    # API 接口类型
│   │   └── global.d.ts                 # 全局类型
│   │
│   ├── utils/                          # 工具函数
│   │   ├── request.ts                  # HTTP 请求封装（Axios）
│   │   ├── auth.ts                     # 认证工具
│   │   ├── date.ts                     # 日期工具
│   │   └── validate.ts                 # 表单验证工具
│   │
│   ├── App.vue                         # 根组件
│   ├── main.ts                         # 入口文件
│   └── env.d.ts                        # 环境变量类型声明
│
├── .env.development                    # 开发环境变量
├── .env.production                     # 生产环境变量
├── package.json                        # npm 配置
├── tsconfig.json                       # TypeScript 配置
├── vite.config.ts                      # Vite 配置
└── README.md                           # 项目说明
```

### 关键目录说明

#### api（API 接口封装）
- **职责**: 封装所有后端 API 接口
- **命名规范**:
  - 文件名使用 kebab-case（如：`time-period.ts`）
  - 导出对象使用 camelCase + `Api` 后缀（如：`timePeriodApi`）
- **示例**:
```typescript
// api/inspection/route.ts
export const routeApi = {
  list: (query: PageQuery) => request.get('/api/v1/inspection/routes', { params: query }),
  detail: (id: number) => request.get(`/api/v1/inspection/routes/${id}`),
  create: (data: RouteCreateVO) => request.post('/api/v1/inspection/routes', data),
  update: (id: number, data: RouteUpdateVO) => request.put(`/api/v1/inspection/routes/${id}`, data),
  delete: (id: number) => request.delete(`/api/v1/inspection/routes/${id}`),
  preview: (id: number) => request.get(`/api/v1/inspection/routes/${id}/preview`)
};
```

#### components（通用组件）
- **职责**: 可复用的 UI 组件
- **组织方式**: 每个组件一个文件夹，包含 `index.vue`
- **常用组件**:
  - `DeptTreeSelect`：部门树选择器（支持 v-model）
  - `UserSelect`：用户选择器（支持远程搜索、角色过滤）
  - `RouteSelect`：路线选择器
  - `CycleSelect`：周期选择器
  - `TimePeriodSelect`：时段选择器
  - `FileUpload`：文件上传组件（支持图片/视频上传、压缩）
  - `ExcelImport`：Excel 导入组件（支持模板下载）
  - `Pagination`：分页组件

#### views（页面组件）
- **职责**: 页面级组件
- **组织方式**: 按照业务模块划分目录
- **命名规范**:
  - 文件夹名使用 kebab-case（如：`time-period/`）
  - 组件文件名统一为 `index.vue`
- **路由映射**:
  - `/system/user` → `views/system/user/index.vue`
  - `/inspection/config/point` → `views/inspection/config/point/index.vue`

#### store（Pinia 状态管理）
- **职责**: 全局状态管理
- **模块划分**:
  - `user.ts`：用户状态（token、用户信息、权限）
  - `permission.ts`：权限状态（动态路由）
  - `app.ts`：应用状态（侧边栏、设备类型）
  - `inspection.ts`：巡检状态（当前任务、离线数据等）

#### types（TypeScript 类型定义）
- **职责**: TypeScript 类型定义
- **models.d.ts**：数据模型类型（与后端实体类对应）
- **api.d.ts**：API 接口类型（请求/响应类型）
- **global.d.ts**：全局类型（如：Window 扩展）

#### utils（工具函数）
- **request.ts**：HTTP 请求封装（Axios 实例、请求/响应拦截器）
- **auth.ts**：认证工具（Token 管理）
- **date.ts**：日期工具（格式化、解析）
- **validate.ts**：表单验证工具（手机号、邮箱等）

---

## 移动端项目结构（inspection-mobile）

### 总体结构

```
inspection-mobile/
├── src/
│   ├── pages/                          # 页面
│   │   ├── index/                      # 首页
│   │   │   └── index.vue
│   │   ├── login/                      # 登录页
│   │   │   └── index.vue
│   │   ├── task/                       # 任务相关页面
│   │   │   ├── list/                   # 任务列表
│   │   │   │   └── index.vue
│   │   │   └── execute/                # 执行巡检
│   │   │       └── index.vue
│   │   ├── record/                     # 记录相关页面
│   │   │   ├── list/                   # 记录列表
│   │   │   │   └── index.vue
│   │   │   └── detail/                 # 记录详情
│   │   │       └── index.vue
│   │   └── user/                       # 个人中心
│   │       └── index.vue
│   │
│   ├── components/                     # 组件
│   │   ├── NfcScanner/                 # NFC 扫描组件
│   │   │   └── index.vue
│   │   ├── OfflineSync/                # 离线同步组件
│   │   │   └── index.vue
│   │   └── TaskCard/                   # 任务卡片组件
│   │       └── index.vue
│   │
│   ├── api/                            # API 接口
│   │   ├── auth.ts                     # 认证 API
│   │   ├── task.ts                     # 任务 API
│   │   └── record.ts                   # 记录 API
│   │
│   ├── store/                          # 状态管理
│   │   ├── index.ts                    # Store 主文件
│   │   └── modules/                    # Store 模块
│   │       ├── user.ts                 # 用户状态
│   │       ├── task.ts                 # 任务状态
│   │       └── sync.ts                 # 同步状态
│   │
│   ├── utils/                          # 工具函数
│   │   ├── request.ts                  # HTTP 请求封装
│   │   ├── storage.ts                  # 本地存储封装
│   │   ├── nfc-helper.ts               # NFC 辅助类
│   │   ├── sqlite-helper.ts            # SQLite 辅助类
│   │   ├── sync-helper.ts              # 同步辅助类
│   │   └── file-helper.ts              # 文件辅助类
│   │
│   ├── native/                         # 原生模块（NFC 等）
│   │   ├── nfc/                        # NFC 原生模块
│   │   │   ├── android/                # Android NFC 实现
│   │   │   │   └── NfcModule.java
│   │   │   └── ios/                    # iOS NFC 实现
│   │   │       └── NfcModule.m
│   │   └── sqlite/                     # SQLite 原生模块
│   │       ├── android/                # Android SQLite 实现
│   │       └── ios/                    # iOS SQLite 实现
│   │
│   ├── static/                         # 静态资源
│   │   ├── images/                     # 图片
│   │   └── icons/                      # 图标
│   │
│   ├── App.vue                         # 根组件
│   ├── main.ts                         # 入口文件
│   ├── manifest.json                   # 应用配置
│   ├── pages.json                      # 页面配置
│   └── uni.scss                        # 全局样式变量
│
├── package.json                        # npm 配置
├── tsconfig.json                       # TypeScript 配置
└── README.md                           # 项目说明
```

### 关键目录说明

#### pages（页面）
- **职责**: uni-app 页面组件
- **配置**: 所有页面需在 `pages.json` 中注册
- **命名规范**: 使用 kebab-case（如：`task/execute/index.vue`）

#### native（原生模块）
- **职责**: 原生功能封装（NFC、SQLite）
- **NFC 模块**: 封装 Android NFC API 和 iOS Core NFC API
- **SQLite 模块**: 封装 Android SQLite API 和 iOS SQLite.swift

#### utils（工具函数）
- **nfc-helper.ts**: NFC 辅助类（扫描、写入）
- **sqlite-helper.ts**: SQLite 辅助类（查询、插入、更新、删除）
- **sync-helper.ts**: 同步辅助类（上传记录、下载任务）
- **file-helper.ts**: 文件辅助类（压缩图片/视频）

---

## 文档目录结构

```
docs/
├── 1.requirements/                     # 需求文档
│   ├── prd.md                          # 产品需求文档
│   └── user-stories.md                 # 用户故事
│
├── 2.design/                           # 设计文档
│   ├── ui-design/                      # UI 设计稿
│   └── data-flow.md                    # 数据流设计
│
├── 3.architecture/                     # 架构文档 ⭐️
│   ├── architecture.md                 # 主架构文档
│   ├── backend-components.md           # 后端组件文档
│   ├── frontend-components.md          # 前端组件文档
│   ├── mobile-components.md            # 移动端组件文档
│   ├── database-schema.md              # 数据库架构文档
│   └── project-structure.md            # 项目结构文档（本文档）
│
├── 4.implementation/                   # 实施文档
│   ├── development-guide.md            # 开发指南
│   ├── coding-standards.md             # 编码规范
│   └── testing-guide.md                # 测试指南
│
└── 5.operations/                       # 运维文档
    ├── deployment-guide.md             # 部署指南
    ├── monitoring-guide.md             # 监控指南
    └── troubleshooting.md              # 故障排查
```

---

## 代码组织规范

### 后端代码规范

#### 包命名规范
- `com.ruoyi.system.domain`：实体类
- `com.ruoyi.system.mapper`：Mapper 接口
- `com.ruoyi.system.service`：服务接口
- `com.ruoyi.system.service.impl`：服务实现
- `com.ruoyi.system.domain.vo`：VO 对象
- `com.ruoyi.system.domain.dto`：DTO 对象

#### 类命名规范
- 实体类：`SysUser.java`、`InspectionPoint.java`
- Mapper：`SysUserMapper.java`、`InspectionPointMapper.java`
- Service 接口：`ISysUserService.java`、`IInspectionPointService.java`
- Service 实现：`SysUserServiceImpl.java`、`InspectionPointServiceImpl.java`
- Controller：`SystemUserController.java`、`InspectionPointController.java`
- VO：`UserQueryVO.java`、`UserCreateVO.java`、`UserUpdateVO.java`
- DTO：`UserDTO.java`、`InspectionPointDTO.java`

#### 方法命名规范
- Service 层：
  - 查询：`getUserById()`、`listUsers()`、`getUserByUsername()`
  - 创建：`createUser()`、`addUser()`
  - 更新：`updateUser()`、`modifyUser()`
  - 删除：`deleteUser()`、`removeUser()`
- Mapper 层：
  - 查询：`selectById()`、`selectList()`、`selectByUsername()`
  - 创建：`insert()`
  - 更新：`updateById()`
  - 删除：`deleteById()`

### 前端代码规范

#### 文件命名规范
- 组件文件：PascalCase（`UserManagement.vue`）或 index.vue（放在文件夹中）
- 工具文件：kebab-case（`date-utils.ts`）
- API 文件：kebab-case（`user-api.ts`）
- Store 文件：kebab-case（`user-store.ts`）

#### 变量命名规范
- 组件名：PascalCase（`<UserManagement />`）
- 变量名：camelCase（`const userName = 'admin'`）
- 常量名：UPPER_SNAKE_CASE（`const API_BASE_URL = '...'`）
- CSS 类名：kebab-case（`.user-management`）

#### 函数命名规范
- 事件处理：`handle` + 动作（`handleQuery`、`handleSubmit`）
- 获取数据：`get` + 名词（`getUserList`、`getUserInfo`）
- 业务操作：`do` + 动作（`doLogin`、`doLogout`）

### 移动端代码规范

#### 页面命名规范
- 页面文件夹：kebab-case（`task/execute/`）
- 页面文件：`index.vue`

#### 组件命名规范
- 组件文件夹：PascalCase（`NfcScanner/`）
- 组件文件：`index.vue`

---

## 模块依赖关系

### 后端模块依赖

```
ruoyi-admin
  ├── depends on ruoyi-system
  ├── depends on ruoyi-inspection
  ├── depends on ruoyi-framework
  └── depends on ruoyi-common

ruoyi-system
  ├── depends on ruoyi-framework
  └── depends on ruoyi-common

ruoyi-inspection
  ├── depends on ruoyi-framework
  ├── depends on ruoyi-common
  └── depends on ruoyi-system（获取用户、部门信息）

ruoyi-framework
  └── depends on ruoyi-common

ruoyi-common
  └── no dependencies
```

### 前端模块依赖

```
views（页面组件）
  ├── depends on components（通用组件）
  ├── depends on api（API 接口）
  ├── depends on store（状态管理）
  └── depends on utils（工具函数）

components（通用组件）
  ├── depends on api（部分组件需要）
  └── depends on utils

api（API 接口）
  └── depends on utils/request

store（状态管理）
  └── depends on api

utils（工具函数）
  └── no dependencies
```

---

## 总结

本文档完整定义了设备巡检管理系统的项目结构，包括：

1. **Monorepo 总览**: 后端（ruoyi-flex）、前端（ruoyiflex-elementplus-ts）、移动端（inspection-mobile）
2. **后端项目结构**: 6 个模块（admin、common、framework、system、inspection、sql）
3. **前端项目结构**: 标准 Vue 3 + TypeScript 项目结构（api、components、views、store、router、types、utils）
4. **移动端项目结构**: uni-app 项目结构（pages、components、api、store、utils、native）
5. **文档目录结构**: 5 大类文档（需求、设计、架构、实施、运维）
6. **代码组织规范**: 后端包命名、前端文件命名、变量命名、函数命名规范
7. **模块依赖关系**: 后端模块依赖、前端模块依赖

这些目录结构遵循**模块化设计**、**职责分离**原则，确保项目的可维护性和可扩展性。

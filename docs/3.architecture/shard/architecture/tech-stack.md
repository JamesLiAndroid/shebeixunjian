# Tech Stack

本节定义了**设备巡检管理系统**的完整技术栈。此表格是**单一事实来源（Single Source of Truth）**，所有开发必须严格遵循这里定义的技术和版本。

### Technology Stack Table

| Category | Technology | Version | Purpose | Rationale |
|----------|-----------|---------|---------|-----------|
| **后端语言** | Java | JDK 21 LTS | 后端应用开发语言 | 长期支持版本、虚拟线程（Project Loom）提升并发性能、Record 类简化数据模型 |
| **后端框架** | RuoYi-Flex | 1.x | 快速开发框架 | 基于 Spring Boot 3.2+、内置 RBAC 权限、部门隔离、操作日志，节省 3-4 周基础设施开发时间 |
| **Spring Boot** | Spring Boot | 3.2+ | 应用容器和依赖注入 | 最新稳定版、AOT 编译支持、与 JDK 21 配合良好 |
| **ORM 框架** | MyBatis-Flex | 1.x | 对象关系映射 | 高性能、SQL 灵活、支持多数据库（PostgreSQL/达梦/人大金仓），优于 JPA |
| **认证授权** | Sa-Token | 1.x | 身份认证和权限控制 | 轻量级、简单易用、支持 JWT、RBAC 支持，优于 Spring Security（配置复杂） |
| **API 风格** | RESTful API | - | HTTP API 设计风格 | 成熟稳定、工具链完善、适合前后端分离架构 |
| **定时任务** | PowerJob | 4.3.6 | 分布式任务调度与计算框架 | 任务生成引擎、推送提醒定时触发,支持可视化管理、任务监控、失败重试、MapReduce分布式计算 |
| **数据库** | PostgreSQL | 14+ LTS | 主数据库 | 传统表结构设计、性能优秀、全文检索、信创兼容（人大金仓/达梦） |
| **缓存** | Redis | 7.x | 缓存和分布式锁 | Session 缓存、数据字典缓存、分布式锁，成熟稳定 |
| **文件存储** | 本地文件系统 | - | 图片/视频存储（MVP） | 简单易用，Phase 2 迁移到 MinIO/OSS |
| **二维码生成** | ZXing | 3.5.0 | 点位二维码生成 ⭐ | 成熟稳定、支持多种格式、Java标准二维码库 |
| **PDF 生成** | PDFBox | 2.0.27 | 二维码打印模板 ⭐ | Apache 开源、功能强大、支持中文字体嵌入 |
| **工作流引擎** | Flowable | 7.0.0 | 业务流程管理 (可选) | BPMN 2.0标准、支持复杂业务流程编排 (脚手架已集成) |
| **表单构建器** | vform3-builds | 3.0.10 | 动态表单生成 | 可视化表单设计、支持复杂表单逻辑 (前端脚手架已集成) |
| **重试框架** | EasyRetry | 3.2.0 | 任务重试管理 (可选) | 分布式重试、可视化管理 (脚手架已集成) |
| **对象存储（可选）** | MinIO | Latest | 对象存储（私有化） | 兼容 S3 API、开源、私有化部署友好 |
| **前端语言** | TypeScript | 5.x | 前端类型安全语言 | 类型安全、代码可维护性高、与 Vue 3 配合良好 |
| **前端框架** | Vue 3 | 3.x | 前端 UI 框架 | Composition API、性能优秀、生态丰富 |
| **前端模板** | ruoyiflex-elementplus-ts | - | 前端脚手架模板 | 与 RuoYi-Flex 后端深度集成、TypeScript 支持 |
| **UI 组件库** | Element Plus | 2.x | Vue 3 UI 组件库 | 官方推荐、组件丰富、中后台场景成熟 |
| **状态管理** | Pinia | 2.x | 全局状态管理 | Vue 3 官方推荐、TypeScript 支持好、替代 Vuex |
| **路由** | Vue Router | 4.x | 前端路由 | Vue 官方路由、动态路由支持（基于权限） |
| **HTTP 客户端** | Axios | 1.x | HTTP 请求库 | 成熟稳定、拦截器支持（Token 自动添加）、请求取消 |
| **构建工具（前端）** | Vite | 5.x | 前端构建工具 | 快速冷启动、HMR 热更新、TypeScript 原生支持 |
| **包管理器（前端）** | Yarn | 1.x | 前端包管理 | 速度快、离线缓存、锁文件稳定 |
| **代码规范** | ESLint + Prettier | 8.x + 3.x | 代码风格检查和格式化 | 统一代码风格、避免低级错误 |
| **CSS 框架** | Element Plus 样式 | - | CSS 样式方案 | Element Plus 内置样式，主题定制（深蓝色 #1E3A8A） |
| **移动端框架** | uni-app | Vue 3 版本 | 跨平台移动端框架 | Vue 3 技术栈复用、Android/iOS/鸿蒙一套代码 |
| **移动端 UI** | uni-ui | Latest | uni-app 官方UI组件库 | DCloud官方维护、组件丰富、性能优化好、与uni-app深度集成 |
| **移动端本地存储** | uni-storage + uni-sqlite | - | 离线数据存储 | SQLite 插件支持离线巡检数据存储 |
| **NFC 插件** | uni-nfc | Latest | NFC 读卡功能 | 第三方插件，支持 Android NFC API |
| **二维码扫描** | ZXing (uni-app) | 4.3.0 | 二维码扫描功能 ⭐ | 相机扫描二维码，NFC替代方案，com.journeyapps:zxing-android-embedded |
| **后端测试** | JUnit 5 + Mockito | 5.x + 5.x | 单元测试框架 | Java 标准测试框架、Mock 框架 |
| **前端测试** | Vitest | Latest | 前端单元测试 | Vite 原生支持、与 Vue 3 配合良好 |
| **E2E 测试** | 手动测试 | - | 端到端测试（MVP） | MVP 阶段手动测试，Phase 2 自动化（Playwright） |
| **构建工具（后端）** | Maven | 3.9+ | Java 构建工具 | Java 标准构建工具、与 RuoYi-Flex 匹配 |
| **容器化** | Docker | 24.x | 应用容器化 | 环境隔离、一键部署 |
| **编排工具** | Docker Compose | 2.x | 容器编排（单机） | MVP 单机部署，Phase 2 可迁移 Kubernetes |
| **IaC 工具** | Docker Compose YAML | - | 基础设施即代码 | 简单够用，无需 Terraform/Ansible |
| **CI/CD** | Jenkins / GitLab CI | - | 持续集成/部署（可选） | 自动化构建、测试、部署 |
| **Web 服务器** | Nginx | 1.24+ | 前端静态资源服务 | 轻量级、高性能、反向代理 |
| **日志框架** | Logback | 1.x | 日志记录 | SLF4J 实现、JSON 格式（便于 ELK 采集） |
| **监控（可选）** | Prometheus + Grafana | - | 监控指标采集和可视化 | MVP 阶段可选，Phase 2 推荐 |
| **日志采集（可选）** | ELK Stack | - | 日志采集和分析 | MVP 阶段可选，Phase 2 推荐 |
| **推送服务（标准）** | 个推 / 极光推送 | SDK | APP 推送通知（SaaS） | 免费版/付费版、集成简单 |
| **推送服务（信创）** | Mosquitto MQTT | 2.x | APP 推送通知（私有化） | 开源、支持完全离线运行 |

---

### 技术栈设计决策说明

#### 1. **后端技术栈选择理由**

**核心框架选择**：
- **RuoYi-Flex**: 避免重复造轮子，节省 3-4 周基础设施开发时间
- **Spring Boot 3.2+**: 最新稳定版，支持 JDK 21 虚拟线程
- **MyBatis-Flex vs JPA**:
  - ✅ MyBatis-Flex: SQL 灵活、性能高、支持多数据库方言（PostgreSQL/达梦/人大金仓）
  - ❌ JPA: 复杂查询 SQL 性能差、国产数据库兼容性差

**认证授权选择**：
- **Sa-Token vs Spring Security**:
  - ✅ Sa-Token: 轻量级、简单易用、5 分钟上手
  - ❌ Spring Security: 配置复杂、学习曲线陡峭

**定时任务选择**：
- **PowerJob vs XXL-Job vs Quartz**:
  - ✅ PowerJob: 新一代分布式任务调度与计算框架、支持可视化管理、支持MapReduce分布式计算、支持任务依赖、支持工作流
  - ⚠️ XXL-Job: 功能相对PowerJob较简单、不支持MapReduce
  - ❌ Quartz: 功能简单、缺少可视化管理、不支持分布式

---

#### 2. **数据库选择理由**

**PostgreSQL 14+ vs MySQL 8.0**：
- ✅ **PostgreSQL 优势**:
  - 表结构清晰，字段类型丰富（支持数组、枚举等）
  - CTE（公用表表达式）和窗口函数（任务生成算法）
  - 全文检索（tsvector + tsquery + zhparser 中文分词）
  - 多数据源配置友好，易于实现读写分离
  - 逻辑外键设计灵活，程序可控
- ❌ **MySQL 劣势**:
  - 字段类型相对受限
  - 复杂查询性能不如 PostgreSQL
  - 全文检索中文支持差

**信创兼容性**：
- 人大金仓 KingbaseES V8（基于 PostgreSQL 9.6+，兼容性 ≥ 95%）
- 达梦 DM8（提供 PostgreSQL 兼容模式）

---

#### 3. **前端技术栈选择理由**

**ruoyiflex-elementplus-ts vs 其他模板**：
- ✅ **ruoyiflex-elementplus-ts 优势**:
  - 与 RuoYi-Flex 后端深度集成（API 调用、权限控制、动态路由开箱即用）
  - TypeScript 支持（类型安全）
  - Element Plus（Vue 3 生态最成熟的中后台 UI 组件库）
  - Vite 构建（快速开发体验）

**Vue 3 vs React**：
- ✅ Vue 3: 学习曲线平缓、模板语法直观、适合中后台应用
- ❌ React: 学习曲线陡峭、JSX 语法需要适应

**Pinia vs Vuex**：
- ✅ Pinia: Vue 3 官方推荐、TypeScript 支持好、轻量级
- ❌ Vuex: Vue 2 时代的产物，不推荐用于 Vue 3

---

#### 4. **移动端技术栈选择理由**

**uni-app vs Android Native vs Flutter**：

| 对比维度 | uni-app | Android Native | Flutter |
|---------|---------|----------------|---------|
| **开发语言** | Vue 3 + TypeScript | Kotlin/Java | Dart |
| **技术栈复用** | ✅ 前端技能复用 | ❌ 需独立学习 | ❌ 需独立学习 |
| **跨平台** | ✅ Android/iOS/鸿蒙 | ❌ 仅 Android | ✅ Android/iOS |
| **NFC 支持** | ✅ uni-nfc 插件 | ✅ 原生 API | ⚠️ 插件支持一般 |
| **离线存储** | ✅ uni-sqlite | ✅ SQLite | ✅ sqflite |
| **开发效率** | ✅ 高 | ⚠️ 中 | ⚠️ 中 |
| **UI组件** | ✅ uni-ui官方组件库 | ⚠️ 需自己选择 | ✅ Material/Cupertino |

**选择 uni-app 的理由**：
1. **技术栈复用**: 前端 Vue 3 技能直接用于移动端，降低学习成本
2. **跨平台能力**: MVP 支持 Android，Phase 2 一套代码扩展到 iOS/鸿蒙
3. **NFC 支持**: uni-nfc 插件已验证可行（⚠️ Week 7 需硬件兼容性测试）
4. **离线存储**: uni-sqlite 插件支持 SQLite

**备选方案**: 如 NFC 插件兼容性严重问题，回退到 **Android Native**

---

#### 5. **部署和运维技术选择**

**Docker + Docker Compose vs Kubernetes**：
- ✅ **Docker Compose（MVP）**: 单机部署、配置简单、1-2 周快速上线
- ⚠️ **Kubernetes（Phase 2）**: 集群部署、自动扩缩容、高可用（需要运维团队）

**为什么不用云服务（AWS Lambda/Vercel/Supabase）**：
1. **信创合规要求**: 很多客户要求私有化部署，不能依赖公有云
2. **成本可控**: 避免云服务按量计费
3. **数据主权**: 客户数据完全在自己掌控范围内
4. **网络隔离**: 支持完全离线环境（信创模式）

---

#### 6. **测试策略技术选择**

**测试金字塔**：
```
       E2E 测试（手动测试，10%）
      /                        \
  集成测试（30% 覆盖率）
 /                              \
单元测试（60% 覆盖率）
```

**后端测试**：
- **JUnit 5**: Java 标准单元测试框架
- **Mockito**: Mock 框架，模拟依赖
- **Spring Boot Test**: 集成测试支持（MockMvc + TestRestTemplate）
- **H2 Database**: 内存数据库（测试环境）

**前端测试**：
- **Vitest**: Vite 原生支持、与 Vue 3 配合良好
- **Vue Test Utils**: Vue 组件测试工具

**E2E 测试**：
- **MVP 阶段**: 手动测试（30 个核心业务流程）
- **Phase 2**: 自动化 E2E 测试（Playwright/Cypress）

---

### 关键技术依赖关系

```mermaid
graph LR
    subgraph "前端技术栈"
        A1[Vue 3] --> A2[Element Plus]
        A1 --> A3[Pinia]
        A1 --> A4[Vue Router]
        A5[TypeScript] --> A1
        A6[Vite] --> A1
    end

    subgraph "后端技术栈"
        B1[Spring Boot 3.2] --> B2[MyBatis-Flex]
        B1 --> B3[Sa-Token]
        B1 --> B4[XXL-Job]
        B5[JDK 21] --> B1
    end

    subgraph "移动端技术栈"
        C1[uni-app] --> C2[uView UI]
        C1 --> C3[uni-sqlite]
        C1 --> C4[uni-nfc]
        A1 --> C1
    end

    subgraph "数据存储"
        D1[(PostgreSQL 14+)]
        D2[(Redis 7.x)]
        D3[本地文件系统]
    end

    B2 --> D1
    B3 --> D2
    B4 --> D1

    A4 -.->|REST API| B1
    C1 -.->|REST API| B1

    style A1 fill:#42b983
    style B1 fill:#6db33f
    style C1 fill:#2563eb
    style D1 fill:#336791
```

---

### 版本兼容性矩阵

| 组件 | 版本 | 依赖要求 | 兼容性验证 |
|------|------|---------|-----------|
| JDK | 21 LTS | - | ✅ 已验证 |
| Spring Boot | 3.2+ | JDK 17+ | ✅ 已验证 |
| MyBatis-Flex | 1.x | Spring Boot 3.x | ✅ 已验证 |
| PostgreSQL | 14+ | - | ✅ 已验证 |
| Vue 3 | 3.x | Node.js 18+ | ✅ 已验证 |
| Element Plus | 2.x | Vue 3.3+ | ✅ 已验证 |
| uni-app | Vue 3 版本 | Node.js 18+ | ⚠️ NFC 插件需 Week 7 验证 |
| Redis | 7.x | - | ✅ 已验证 |

**⚠️ 待验证项**：
- uni-nfc 插件在 10 款主流 Android 手机上的兼容性（Week 7）
- PostgreSQL 与达梦 DM8/人大金仓 V8 的兼容性（Week 5）

---

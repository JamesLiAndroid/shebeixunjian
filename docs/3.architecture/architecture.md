# 设备巡检管理系统全栈架构文档

**文档版本**: 1.0
**创建日期**: 2025-11-04
**项目代号**: Equipment Inspection Management System
**架构师**: Winston

---

## Introduction

This document outlines the complete fullstack architecture for **设备巡检管理系统** (Equipment Inspection Management System), including backend systems, frontend implementation, mobile application, and their integration. It serves as the single source of truth for AI-driven development, ensuring consistency across the entire technology stack.

This unified approach combines what would traditionally be separate backend and frontend architecture documents, streamlining the development process for modern fullstack applications where these concerns are increasingly intertwined.

### Starter Template or Existing Project

**基于现有开源框架**: 本项目基于以下成熟开源模板和框架：

#### 1. 后端框架: RuoYi-Flex

**项目**: [RuoYi-Flex](https://gitee.com/dataprince/ruoyi-flex)
- 基于 Spring Boot 3.2+ 的快速开发框架
- 内置 RBAC 权限管理、部门数据隔离、操作日志等基础功能
- 采用 MyBatis-Flex 作为 ORM，支持多数据库
- Sa-Token 认证授权框架

**架构决策已确定**:
- ✅ 单体应用架构（Monolith）
- ✅ Spring MVC 三层架构（Controller - Service - Mapper）
- ✅ 基于部门的数据权限隔离（MyBatis 拦截器）
- ✅ 定时任务调度（Quartz）

**可修改部分**:
- 业务模块可自由添加（巡检点管理、任务生成等）
- 数据库表结构完全自定义
- API 接口设计完全自定义

#### 2. 前端框架: ruoyiflex-elementplus-ts

**项目**: ruoyiflex-elementplus-ts（RuoYi-Flex 配套前端模板）
- Vue 3 + TypeScript + Element Plus
- Pinia 状态管理
- Vue Router 动态路由
- Vite 构建工具
- 与 RuoYi-Flex 后端完美集成

**架构决策已确定**:
- ✅ SPA 单页应用
- ✅ 基于 token 的认证机制（Sa-Token）
- ✅ 动态菜单和路由生成
- ✅ 左侧菜单 + 顶部导航栏布局

**可修改部分**:
- 业务页面组件完全自定义
- UI 交互流程自定义
- 主题颜色调整（深蓝色 #1E3A8A）

#### 3. 移动端框架: uni-app

**框架**: uni-app Vue 3 版本（跨平台方案）
- UI 组件: uView UI 3.x
- 本地存储: uni-storage + uni-sqlite
- NFC 插件: uni-nfc（第三方插件）

**技术约束**:
- ⚠️ 必须支持 NFC 读卡功能
- ⚠️ 必须支持离线 SQLite 存储
- ⚠️ 图片/视频压缩和本地缓存

#### 4. 数据库选择: PostgreSQL 14+

**明确决策**: 使用 PostgreSQL 14+ 作为主数据库

**选择理由**:
- ✅ **性能优秀**: 支持高并发、复杂查询优化好
- ✅ **JSON 支持**: 原生支持 JSONB 类型，适合存储巡查项目配置等非结构化数据
- ✅ **全文检索**: 内置全文检索功能，支持中文分词
- ✅ **开源社区活跃**: 长期支持版本（LTS），生态成熟
- ✅ **国产数据库兼容**: 人大金仓 KingbaseES V8 基于 PostgreSQL，达梦 DM8 也支持 PostgreSQL 模式

**版本**: PostgreSQL 14+（LTS 版本）

**不使用 MySQL**: 本项目明确不使用 MySQL，所有数据库设计和 SQL 脚本均基于 PostgreSQL 语法。

**信创兼容性**:
- 人大金仓 KingbaseES V8（PostgreSQL 兼容）
- 达梦数据库 DM8（提供 PostgreSQL 兼容模式）

### Change Log

| Date | Version | Description | Author |
|------|---------|-------------|--------|
| 2025-11-04 | 1.0 | Initial architecture document creation | Winston (Architect) |
| 2025-11-05 | 1.1 | Added component documentation references | Winston (Architect) |

---

## 文档导航 (Documentation Navigator)

本架构文档采用模块化组织方式，核心文档拆分为多个独立文件以提高可维护性。以下是完整的架构文档清单：

### 主架构文档
- **architecture.md**（本文档）：总体架构概述、高层设计、技术栈、数据模型、API 规范

### 组件架构文档
- **[backend-components.md](./backend-components.md)**：后端服务组件详细设计
  - 用户权限服务组件
  - 巡检配置服务组件
  - 任务生成引擎
  - 记录管理服务组件
  - 通知推送服务组件

- **[frontend-components.md](./frontend-components.md)**：前端组件详细设计
  - 系统管理页面组件
  - 巡检配置页面组件
  - 任务管理页面组件
  - 记录查询页面组件
  - 通用 UI 组件
  - Pinia 状态管理
  - API 封装

- **[mobile-components.md](./mobile-components.md)**：移动端组件详细设计
  - 登录与认证页面
  - 首页与任务列表
  - 巡检执行页面（核心功能）
  - NFC 扫描组件
  - 离线同步组件
  - 工具类（SQLite、Sync、File、NFC）

### 技术实施文档
- **[database-schema.md](./database-schema.md)**：数据库架构设计
  - 完整 DDL 脚本（PostgreSQL 14+）
  - 表结构设计（17 张数据表）
  - 索引策略
  - 外键约束
  - 触发器（自动更新 update_time）
  - 初始化数据

- **[project-structure.md](./project-structure.md)**：项目结构规范
  - Monorepo 总览
  - 后端项目结构（ruoyi-flex）
  - 前端项目结构（ruoyiflex-elementplus-ts）
  - 移动端项目结构（inspection-mobile）
  - 代码组织规范
  - 模块依赖关系

### 阅读建议

**初次阅读顺序**:
1. 阅读本文档（architecture.md）了解总体架构
2. 阅读 [database-schema.md](./database-schema.md) 了解数据模型实现
3. 根据开发角色选择对应的组件文档：
   - 后端开发：阅读 [backend-components.md](./backend-components.md)
   - 前端开发：阅读 [frontend-components.md](./frontend-components.md)
   - 移动端开发：阅读 [mobile-components.md](./mobile-components.md)
4. 阅读 [project-structure.md](./project-structure.md) 了解代码组织

**快速查找**:
- 查找数据模型定义 → 本文档 Data Models 章节
- 查找 API 接口规范 → 本文档 API Specification 章节
- 查找数据库表结构 → [database-schema.md](./database-schema.md)
- 查找业务逻辑实现 → [backend-components.md](./backend-components.md)
- 查找页面组件实现 → [frontend-components.md](./frontend-components.md) 或 [mobile-components.md](./mobile-components.md)
- 查找目录结构规范 → [project-structure.md](./project-structure.md)

---

## 设计决策说明 (Rationale)

### 为什么选择这个技术栈组合

#### 1. 基于 RuoYi-Flex + ruoyiflex-elementplus-ts 的选择理由

**后端（RuoYi-Flex）**:
- ✅ **开箱即用**: 包含 RBAC、部门隔离、操作日志等基础功能，避免重复造轮子
- ✅ **信创友好**: 支持国产数据库（达梦、人大金仓），符合 NFR25 要求
- ✅ **快速交付**: MVP 目标是 16 周完成，框架可节省 3-4 周基础设施开发时间
- ✅ **单体架构**: 符合 MVP 规模（500 点位，100 路线，50 并发用户），部署简单

**前端（ruoyiflex-elementplus-ts）**:
- ✅ **完美集成**: 与 RuoYi-Flex 后端深度集成，API 调用、权限控制、动态路由开箱即用
- ✅ **TypeScript 支持**: 类型安全，代码可维护性高
- ✅ **Element Plus**: Vue 3 生态最成熟的中后台 UI 组件库
- ✅ **开发效率**: 基于 Vite 的快速开发体验

**前后端协同优势**:
- 统一的认证机制（Sa-Token）
- 统一的数据权限过滤（部门隔离）
- 统一的 API 响应格式
- 统一的错误处理机制

#### 2. PostgreSQL 的选择理由

**技术优势**:
- ✅ **JSONB 支持**: 巡查项目配置（3 种类型：状态型、数值型、文本型）使用 JSONB 存储，灵活且高效
- ✅ **数组类型**: 支持原生数组类型，适合存储巡检点的巡查项目列表
- ✅ **复杂查询**: 支持 CTE（公用表表达式）、窗口函数，适合任务生成算法的复杂查询
- ✅ **全文检索**: 内置 tsvector 和 tsquery，支持中文分词（使用 zhparser 插件）

**业务场景匹配**:
- 巡查项目配置使用 JSONB 存储（`{"type": "numeric", "min": 60.0, "max": 80.0, "unit": "℃"}`）
- 任务生成算法需要复杂日期计算和批量插入（PostgreSQL 的 COPY 性能优秀）
- 巡检记录查询需要全文检索（备注、跳检理由搜索）

**国产数据库兼容性**:
- 人大金仓 KingbaseES V8 基于 PostgreSQL 9.6+，兼容性 ≥ 95%
- 达梦 DM8 提供 PostgreSQL 兼容模式
- MyBatis-Flex 支持多数据库方言，SQL 适配简单

#### 3. uni-app 移动端的选择理由

**跨平台能力**:
- ✅ 一套代码支持 Android + iOS + 鸿蒙（Phase 2 扩展）
- ✅ 技术栈复用: 前端 Vue 3 技能可直接用于移动端开发，降低团队学习成本
- ✅ NFC 支持: uni-nfc 插件已验证可行

**技术验证**:
- ⚠️ **NFC 兼容性**: Week 7 前采购 10 款主流 Android 手机进行硬件测试
- ⚠️ **备选方案**: 如 NFC 插件兼容性严重问题，可回退到 Android Native

### 关键技术假设

| 技术领域 | 选择 | 版本 | 理由 |
|---------|------|------|------|
| 后端框架 | RuoYi-Flex | 1.x | 基础功能完善，快速开发 |
| 前端框架 | ruoyiflex-elementplus-ts | - | 与后端深度集成 |
| 数据库 | PostgreSQL | 14+ | JSON 支持、性能优秀、信创兼容 |
| ORM | MyBatis-Flex | 1.x | 灵活、高性能、多数据库支持 |
| 认证 | Sa-Token | 1.x | 轻量级、简单易用 |
| 移动端 | uni-app Vue 3 | - | 跨平台、技术栈复用 |
| 缓存 | Redis | 7.x | Session、数据字典、分布式锁 |
| 部署 | Docker + Docker Compose | - | 快速部署、环境隔离 |

---

## 需要确认的关键问题

### 1. NFC 硬件兼容性 ⚠️

**问题**: 是否已有 NFC 读卡器或测试设备清单？

**建议**:
- Week 7 前采购 10 款主流 Android 手机进行兼容性测试
- 优先测试品牌: 华为、小米、OPPO、vivo、三星
- 测试内容: NFC 读卡成功率、uni-nfc 插件稳定性

### 2. 推送服务选择 ⚠️

**标准模式**: 个推（getui.com）或极光推送（jpush.cn）
- 费用: 免费版（每日推送量 <1000 条）或付费版
- 集成简单，稳定性高

**信创模式**: Mosquitto MQTT 2.x（开源推送服务器）
- 部署: Docker 容器部署，支持完全离线运行
- 需要自行维护服务器

**问题**: 优先使用哪种模式？建议 MVP 阶段先实现标准模式。

### 3. 对象存储选择

**SaaS 模式**: 阿里云 OSS、腾讯云 COS、华为云 OBS
**私有化部署**: MinIO（开源对象存储，兼容 S3 API）

**问题**: 图片/视频存储方式？建议 MVP 阶段使用本地文件系统，Phase 2 再迁移到对象存储。

---

## High Level Architecture

### Technical Summary

设备巡检管理系统采用**传统三层单体架构**，结合**离线优先的移动端设计**，支持 Web 管理端和 Android 移动端两种客户端。系统基于成熟的开源框架（RuoYi-Flex + ruoyiflex-elementplus-ts）快速构建，采用 PostgreSQL 作为主数据库，Redis 提供缓存和分布式锁支持。

**核心架构特点**：
- **单体应用部署**：后端采用 Spring Boot 3.2 单一进程，包含完整的业务逻辑、数据访问和定时任务调度，部署简单，适合 MVP 快速迭代
- **前后端分离**：Web 前端（Vue 3 SPA）静态资源部署到 Nginx 或 CDN，通过 RESTful API 与后端通信，支持动态路由和权限控制
- **离线优先移动端**：uni-app 开发的 Android APP 支持完全离线巡检，本地 SQLite 存储数据，网络恢复后自动同步到服务器
- **NFC 硬件集成**：移动端通过 NFC 读卡验证巡检点位置，确保巡检真实性（防止作弊）
- **任务生成引擎**：基于 Quartz 定时调度，每日凌晨自动根据巡检周期规则生成当天任务，支持 5 种周期类型（每几天/每几周/每几月/临时/定期）

**技术集成点**：
- **认证授权**：前端和移动端使用 Sa-Token 生成的 JWT token，统一的 token 验证机制
- **数据权限**：基于部门的数据隔离，通过 MyBatis-Flex 拦截器自动过滤查询结果
- **推送服务**：支持双模式（个推/极光推送 或 Mosquitto MQTT），适配 SaaS 和信创环境
- **文件存储**：图片/视频存储到本地文件系统或对象存储（MinIO/OSS），数据库仅存储文件路径

**性能目标**：
- API 响应时间 P95 ≤ 500ms（50 并发用户）
- 任务生成引擎：50 条路线 × 30 天任务生成 ≤ 1 分钟
- 离线数据同步：100 条记录上传 ≤ 5 分钟（4G 网络）

---

### Platform and Infrastructure Choice

**选定平台**: **自托管私有部署 + Docker 容器化**

**部署架构**：

| 部署模式 | 平台 | 适用场景 | 核心服务 |
|---------|------|---------|---------|
| **SaaS 单租户** | 云服务器（阿里云/腾讯云/华为云） | 中小企业快速上线 | Docker Compose 单机部署 |
| **私有化部署** | 客户自有服务器（物理机/私有云） | 大型企业、信创合规 | Docker Compose 或 Kubernetes |

**核心服务组件**：

```
部署单元清单:
├── 应用服务器
│   ├── ruoyi-flex-backend (Spring Boot JAR)
│   ├── nginx (前端静态资源)
│   └── quartz-scheduler (内嵌定时任务)
├── 数据存储
│   ├── PostgreSQL 14+ (主数据库)
│   └── Redis 7.x (缓存/Session/分布式锁)
├── 文件存储
│   ├── 本地文件系统 (MVP)
│   └── MinIO (私有化) / OSS (SaaS)
└── 推送服务 (可选)
    ├── 个推/极光推送 SDK (SaaS)
    └── Mosquitto MQTT (信创)
```

**部署区域**：
- **SaaS 模式**: 单区域部署（如华北北京、华东上海）
- **私有化模式**: 客户数据中心（本地机房、私有云）

**不选择公有云 PaaS/Serverless 的理由**：
1. **信创合规要求**：很多客户要求私有化部署，不能依赖公有云服务
2. **成本可控**：避免云服务按量计费，私有化部署成本更低
3. **数据主权**：客户数据完全在自己掌控范围内
4. **网络隔离**：支持完全离线环境（信创模式）

---

### Repository Structure

**决策**: **Monorepo（单一仓库）**

**仓库组织结构**：

```
shebeixunjian/
├── ruoyi-flex/                    # 后端应用（基于RuoYi-Flex框架）
│   ├── ruoyi-admin/               # 管理端模块
│   ├── ruoyi-modules/             # 业务模块
│   │   └── ruoyi-inspection/      # 巡检管理模块（核心业务）
│   ├── ruoyi-common/              # 公共模块
│   ├── script/                    # 数据库脚本
│   │   └── sql/
│   │       ├── postgresql/        # PostgreSQL DDL/DML
│   │       ├── dm/                # 达梦数据库（信创）
│   │       └── kingbase/          # 人大金仓（信创）
│   └── pom.xml                    # Maven父POM
├── ruoyiflex-elementplus-ts/      # 前端应用（Vue 3）
│   ├── src/
│   │   ├── views/                 # 页面组件
│   │   │   ├── system/            # 系统管理页面
│   │   │   ├── inspection/        # 巡检管理页面
│   │   │   └── monitor/           # 监控页面
│   │   ├── api/                   # API接口定义
│   │   ├── store/                 # Pinia状态管理
│   │   ├── router/                # Vue Router路由
│   │   └── components/            # 公共组件
│   ├── package.json
│   └── vite.config.ts
├── RuoYi-App/                     # 移动端应用（uni-app）
│   ├── pages/                     # 页面
│   │   ├── login/                 # 登录页
│   │   ├── inspection/            # 巡检页面
│   │   └── settings/              # 设置页面
│   ├── components/                # 组件
│   ├── api/                       # API封装
│   ├── store/                     # Vuex/Pinia状态
│   ├── utils/                     # 工具类
│   │   ├── nfc.js                 # NFC读卡封装
│   │   ├── sqlite.js              # SQLite封装
│   │   └── sync.js                # 数据同步逻辑
│   ├── manifest.json              # uni-app配置
│   └── pages.json                 # 路由配置
├── docs/                          # 项目文档
│   ├── 1.项目简报/
│   ├── 2.prd/                     # PRD文档
│   ├── 3.architecture/            # 架构文档（本文档）
│   ├── 使用说明手册.md
│   └── 开发手册.md
├── deploy/                        # 部署配置
│   ├── docker-compose.yml         # Docker Compose配置
│   ├── nginx.conf                 # Nginx配置
│   └── Dockerfile                 # 后端镜像构建
├── .bmad-core/                    # BMAD方法论核心文件
├── README.md
└── .gitignore
```

**Monorepo 优势**：
- ✅ **统一版本管理**：前后端移动端版本同步，避免版本不一致
- ✅ **简化依赖共享**：API 接口定义、数据模型可跨项目共享
- ✅ **降低协作成本**：代码审查、CI/CD 统一配置
- ✅ **适合中小团队**：5-9 人团队，Monorepo 更易管理

**Monorepo 工具**: 不使用 Nx/Turborepo/Lerna，直接使用 Git 管理（项目规模不大，无需复杂工具）

---

### High Level Architecture Diagram

```mermaid
graph TB
    subgraph "客户端层"
        A1[Web管理端<br/>Vue 3 + Element Plus<br/>Nginx部署]
        A2[Android移动端<br/>uni-app + uView UI<br/>APK安装]
    end

    subgraph "网络层"
        B1[HTTPS/TLS<br/>RESTful API]
        B2[离线模式<br/>本地SQLite存储]
    end

    subgraph "应用服务层<br/>Spring Boot 3.2 单体应用"
        C1[Controller层<br/>REST API 端点<br/>参数校验]
        C2[Service层<br/>业务逻辑<br/>任务生成引擎]
        C3[Mapper层<br/>MyBatis-Flex<br/>数据访问]
        C4[横切关注点<br/>Sa-Token认证<br/>数据权限过滤<br/>操作日志]
        C5[定时任务<br/>Quartz调度器<br/>任务生成/提醒]
    end

    subgraph "数据存储层"
        D1[(PostgreSQL 14+<br/>主数据库<br/>巡检点/路线/任务/记录)]
        D2[(Redis 7.x<br/>缓存<br/>Session/字典/分布式锁)]
        D3[文件存储<br/>本地文件系统<br/>图片/视频]
    end

    subgraph "外部服务层"
        E1[推送服务<br/>个推/极光<br/>或Mosquitto MQTT]
        E2[对象存储<br/>MinIO/OSS<br/>可选]
    end

    A1 -->|HTTPS REST API| B1
    A2 -->|在线模式| B1
    A2 -.->|离线模式| B2
    B2 -.->|网络恢复后同步| B1

    B1 --> C1
    C1 --> C2
    C2 --> C3
    C3 --> D1
    C2 --> D2
    C2 --> D3

    C4 -.->|AOP拦截| C1
    C4 -.->|AOP拦截| C2
    C5 -.->|定时触发| C2

    C2 -->|推送通知| E1
    E1 -->|APP通知| A2

    C2 -.->|可选| E2

    style A1 fill:#e1f5ff
    style A2 fill:#e1f5ff
    style C2 fill:#fff4e6
    style D1 fill:#f0f9ff
    style D2 fill:#fef3f2
```

**架构图说明**：

1. **客户端层**：
   - Web 管理端：管理员使用，部署到 Nginx，静态资源 CDN 加速
   - Android 移动端：巡检员使用，支持完全离线操作

2. **网络层**：
   - 在线模式：HTTPS REST API 通信
   - 离线模式：本地 SQLite 存储，网络恢复后自动同步

3. **应用服务层**：
   - Controller 层：REST API 端点，参数校验，返回统一响应格式
   - Service 层：核心业务逻辑（任务生成引擎、数据同步、配置锁定）
   - Mapper 层：MyBatis-Flex 数据访问，支持多数据库
   - 横切关注点：Sa-Token 认证、数据权限过滤、操作日志 AOP
   - 定时任务：Quartz 调度任务生成、推送提醒

4. **数据存储层**：
   - PostgreSQL：主数据库，存储所有业务数据
   - Redis：缓存（数据字典、Session）、分布式锁
   - 文件存储：图片/视频本地存储

5. **外部服务层**：
   - 推送服务：个推/极光（SaaS）或 Mosquitto MQTT（信创）
   - 对象存储：MinIO/OSS（可选，Phase 2）

---

### Architectural Patterns

以下是本系统采用的核心架构模式：

#### 1. **Monolithic Architecture（单体应用架构）**

**描述**: 所有业务模块（系统管理、巡检配置、任务生成、记录查询、通知管理）部署在单一 Spring Boot 进程中。

**理由**:
- ✅ MVP 规模适中（500 点位、100 路线、50 并发用户），单体应用性能足够
- ✅ 开发效率高，无需处理微服务的分布式复杂度（服务发现、配置中心、分布式事务）
- ✅ 部署简单，单一 JAR 包或 Docker 镜像
- ✅ 运维成本低，私有化部署客户无需维护 Kubernetes 集群

**未来扩展**: 如并发用户 > 500，可拆分为微服务（用户服务、任务服务、记录服务、通知服务）

---

#### 2. **Layered Architecture（分层架构）**

**描述**: Spring MVC 经典三层架构 - Controller（表现层）、Service（业务层）、Mapper（数据访问层）

**理由**:
- ✅ 职责清晰，易于理解和维护
- ✅ 符合 RuoYi-Flex 框架设计
- ✅ 单元测试友好（Service 层可独立测试）

**层次划分**:
- **Controller 层**: REST API 端点，参数校验（`@Valid`），返回统一响应格式（`AjaxResult`）
- **Service 层**: 核心业务逻辑（任务生成算法、周期计算、冲突解决）
- **Mapper 层**: MyBatis-Flex 数据访问，SQL 映射

---

#### 3. **Repository Pattern（仓储模式）**

**描述**: Mapper 层封装数据访问逻辑，Service 层不直接写 SQL，通过 Mapper 接口操作数据库。

**理由**:
- ✅ 数据访问逻辑集中管理
- ✅ 支持数据库切换（PostgreSQL ↔ 达梦 ↔ 人大金仓）
- ✅ 便于编写单元测试（Mock Mapper 层）

**示例**:
```java
// Mapper层接口
public interface InspectionPointMapper extends BaseMapper<InspectionPoint> {
    List<InspectionPoint> selectByDeptId(Long deptId);
}

// Service层调用
@Service
public class InspectionPointService {
    @Autowired
    private InspectionPointMapper pointMapper;

    public List<InspectionPoint> getPointsByDept(Long deptId) {
        return pointMapper.selectByDeptId(deptId);
    }
}
```

---

#### 4. **Offline-First Pattern（离线优先模式）**

**描述**: 移动端 APP 优先使用本地 SQLite 存储数据，网络可用时才同步到服务器。

**理由**:
- ✅ 适应网络不佳的工业环境（地下车间、偏远区域）
- ✅ 用户体验流畅，无需等待网络响应
- ✅ 数据不丢失，离线期间所有操作本地保存

**实现机制**:
1. **本地存储**: SQLite 存储巡检路线、点位信息、巡检记录
2. **数据同步**: 网络恢复后，后台自动上传待同步数据（使用 WorkManager）
3. **冲突解决**: 服务器端基于时间戳自动解决冲突（最后写入优先）

---

#### 5. **RBAC Pattern（基于角色的访问控制）**

**描述**: 三层角色体系（超级管理员、部门管理员、巡检员），基于角色分配权限。

**理由**:
- ✅ 符合 PRD 需求（FR1-FR3）
- ✅ RuoYi-Flex 框架内置 RBAC 支持
- ✅ 灵活的权限分配（菜单权限 + 数据权限）

**权限层次**:
- **菜单权限**: 基于角色控制可见菜单和路由（前端动态路由生成）
- **数据权限**: 基于部门过滤查询结果（MyBatis 拦截器自动添加 WHERE dept_id = ?）
- **操作权限**: 基于角色控制增删改查权限（`@SaCheckPermission("system:user:add")`）

---

#### 6. **Configuration Locking Pattern（配置锁定模式）**

**描述**: 任务生成后，锁定巡检路线和点位配置，防止离线巡检数据与配置不匹配。

**理由**:
- ✅ 解决离线数据同步冲突问题（FR17）
- ✅ 保证巡检数据完整性（巡检员读取的点位信息与服务器一致）

**实现机制**:
- **锁定计数**: 路线表和点位表增加 `lock_count` 字段
- **任务生成时**: `lock_count + 1`
- **任务完成/过期时**: `lock_count - 1`
- **锁定判断**: `lock_count > 0` 时禁止修改配置

---

#### 7. **Event-Driven Pattern（事件驱动模式，局部应用）**

**描述**: 使用 Spring Event 实现模块间解耦（如任务生成完成后触发推送提醒）。

**理由**:
- ✅ 模块解耦，任务生成模块不直接依赖推送模块
- ✅ 异步处理，提升响应速度

**示例场景**:
- 任务生成完成 → 发布 `TaskGeneratedEvent` → 推送模块监听事件 → 发送推送通知
- 巡检记录上传成功 → 发布 `RecordSyncedEvent` → 统计模块更新数据

---

#### 8. **Cache-Aside Pattern（旁路缓存模式）**

**描述**: 数据字典等静态数据优先从 Redis 读取，缓存未命中时查询数据库并更新缓存。

**理由**:
- ✅ 减少数据库查询压力
- ✅ 提升 API 响应速度（数据字典频繁读取）

**缓存策略**:
- 数据字典缓存：1 小时 TTL
- Session 缓存：30 分钟 TTL
- 用户权限缓存：登录后缓存，退出时清除

---

## Tech Stack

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
| **定时任务** | Quartz | 2.x | 定时任务调度 | 任务生成引擎、推送提醒定时触发，单机部署够用（XXL-Job 适合分布式） |
| **数据库** | PostgreSQL | 14+ LTS | 主数据库 | JSONB 支持（巡查项目配置）、性能优秀、全文检索、信创兼容（人大金仓/达梦） |
| **缓存** | Redis | 7.x | 缓存和分布式锁 | Session 缓存、数据字典缓存、分布式锁，成熟稳定 |
| **文件存储** | 本地文件系统 | - | 图片/视频存储（MVP） | 简单易用，Phase 2 迁移到 MinIO/OSS |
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
| **移动端 UI** | uView UI | 3.x | uni-app UI 组件库 | 组件丰富、uni-app 生态成熟 |
| **移动端本地存储** | uni-storage + uni-sqlite | - | 离线数据存储 | SQLite 插件支持离线巡检数据存储 |
| **NFC 插件** | uni-nfc | Latest | NFC 读卡功能 | 第三方插件，支持 Android NFC API |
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
- **Quartz vs XXL-Job**:
  - ✅ Quartz: 单机部署够用（MVP），内嵌到 Spring Boot
  - ❌ XXL-Job: 分布式调度（Phase 2 需要）

---

#### 2. **数据库选择理由**

**PostgreSQL 14+ vs MySQL 8.0**：
- ✅ **PostgreSQL 优势**:
  - JSONB 原生支持（巡查项目配置：`{"type": "numeric", "min": 60.0, "max": 80.0, "unit": "℃"}`）
  - 数组类型支持（巡检点的巡查项目列表）
  - CTE（公用表表达式）和窗口函数（任务生成算法）
  - 全文检索（tsvector + tsquery + zhparser 中文分词）
- ❌ **MySQL 劣势**:
  - JSON 支持较弱（无 JSONB）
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
        B1 --> B4[Quartz]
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

## Data Models

本节定义了**设备巡检管理系统**的核心数据模型。这些模型是**前后端共享的数据结构**，后端使用 Java Entity 类，前端使用 TypeScript 接口。

### 数据模型设计原则

1. **类型安全**: 所有模型使用 TypeScript 接口定义，确保前后端类型一致
2. **可序列化**: 所有模型支持 JSON 序列化/反序列化（前后端数据交换）
3. **数据库映射**: 后端模型通过 MyBatis-Flex 映射到 PostgreSQL 表
4. **关系明确**: 使用外键和关联关系清晰定义实体间依赖
5. **审计字段**: 所有业务表包含审计字段（createTime, updateTime, createBy, updateBy）
6. **传统表关联优先**: 考虑到并发量不大，优先使用传统的表关联方式而非 JSONB，保持数据结构清晰

---

### 核心数据模型总览

系统包含以下核心数据模型，按业务领域分类：

#### 1. 用户权限域 (User & Permission Domain)
- **User**: 用户信息
- **Department**: 部门信息（数据隔离依据）
- **Role**: 角色信息（RBAC）

#### 2. 巡检配置域 (Inspection Configuration Domain)
- **InspectionPoint**: 巡检点位
- **InspectionItem**: 巡查项目（点位的检查项）
- **InspectionTimePeriod**: 时段定义 ⭐️ 新增
- **InspectionTimeSlot**: 时段信息 ⭐️ 新增
- **InspectionRoute**: 巡检路线
- **InspectionCycle**: 巡检周期规则

#### 3. 巡检执行域 (Inspection Execution Domain)
- **InspectionTask**: 巡检任务（由周期规则生成）
- **InspectionRecord**: 巡检记录（巡检员执行结果）
- **InspectionItemResult**: 巡查项目结果 ⭐️ 新增（原 JSONB 改为独立表）

#### 4. 通知域 (Notification Domain)
- **Notification**: 推送通知记录

---

### 1. 用户权限域数据模型

#### 1.1 User（用户）

**用途**: 存储系统用户信息，支持三种角色（超级管理员、部门管理员、巡检员）

**TypeScript 接口定义**:
```typescript
/**
 * 用户信息
 */
interface User {
  /** 用户ID（主键） */
  userId: number;

  /** 用户名（登录账号，唯一） */
  username: string;

  /** 密码（加密存储） */
  password?: string; // 前端不传输密码

  /** 姓名 */
  realName: string;

  /** 所属部门ID */
  deptId: number;

  /** 所属部门名称（关联查询） */
  deptName?: string;

  /** 角色ID列表（一个用户可有多个角色） */
  roleIds: number[];

  /** 角色名称列表（关联查询） */
  roleNames?: string[];

  /** 手机号 */
  phone: string;

  /** 邮箱 */
  email?: string;

  /** 用户状态（0=正常 1=停用） */
  status: 0 | 1;

  /** 创建时间 */
  createTime: string; // ISO 8601 格式

  /** 更新时间 */
  updateTime: string;

  /** 创建人ID */
  createBy?: number;

  /** 更新人ID */
  updateBy?: number;
}
```

**关系**:
- 属于一个 **Department**（N:1）
- 拥有多个 **Role**（N:N）
- 创建多个 **InspectionTask**（1:N）
- 执行多个 **InspectionRecord**（1:N）

---

#### 1.2 Department（部门）

**用途**: 部门组织结构，用于数据权限隔离（每个部门只能看到自己部门的数据）

**TypeScript 接口定义**:
```typescript
/**
 * 部门信息
 */
interface Department {
  /** 部门ID（主键） */
  deptId: number;

  /** 部门名称 */
  deptName: string;

  /** 父部门ID（支持多级部门树） */
  parentId?: number;

  /** 父部门名称 */
  parentName?: string;

  /** 部门层级路径（如：1/2/5，方便查询子部门） */
  ancestors?: string;

  /** 排序号 */
  orderNum: number;

  /** 部门负责人 */
  leader?: string;

  /** 联系电话 */
  phone?: string;

  /** 部门状态（0=正常 1=停用） */
  status: 0 | 1;

  /** 创建时间 */
  createTime: string;

  /** 更新时间 */
  updateTime: string;

  /** 子部门列表（前端树形展示） */
  children?: Department[];
}
```

**关系**:
- 包含多个 **User**（1:N）
- 包含多个 **InspectionPoint**（1:N）
- 包含多个 **InspectionRoute**（1:N）
- 自关联（父子部门关系，N:1）

---

#### 1.3 Role（角色）

**用途**: RBAC 角色定义，控制菜单权限和操作权限

**TypeScript 接口定义**:
```typescript
/**
 * 角色信息
 */
interface Role {
  /** 角色ID（主键） */
  roleId: number;

  /** 角色名称（如：超级管理员、部门管理员、巡检员） */
  roleName: string;

  /** 角色标识（roleKey，如：admin、dept_manager、inspector） */
  roleKey: string;

  /** 角色排序 */
  roleSort: number;

  /** 数据权限范围（1=全部 2=自定义 3=本部门 4=仅本人） */
  dataScope: 1 | 2 | 3 | 4;

  /** 菜单权限ID列表（关联 sys_menu 表） */
  menuIds?: number[];

  /** 角色状态（0=正常 1=停用） */
  status: 0 | 1;

  /** 创建时间 */
  createTime: string;

  /** 更新时间 */
  updateTime: string;

  /** 备注 */
  remark?: string;
}
```

**关系**:
- 被多个 **User** 拥有（N:N）
- 关联多个菜单权限（N:N，通过 sys_role_menu 表）

---

### 2. 巡检配置域数据模型

#### 2.1 InspectionPoint（巡检点位）

**用途**: 设备巡检点位，绑定 NFC 卡片，包含多个巡查项目

**TypeScript 接口定义**:
```typescript
/**
 * 巡检点位
 */
interface InspectionPoint {
  /** 点位ID（主键） */
  pointId: number;

  /** 点位名称 */
  pointName: string;

  /** 点位编号（唯一） */
  pointCode: string;

  /** 所属部门ID */
  deptId: number;

  /** 所属部门名称 */
  deptName?: string;

  /** NFC 卡片 UID（唯一，用于巡检签到） */
  nfcUid: string;

  /** 点位位置描述（如：一楼东侧配电室） */
  location: string;

  /** 巡查项目列表 */
  inspectionItems: InspectionItem[];

  /** 点位状态（0=正常 1=停用） */
  status: 0 | 1;

  /** 锁定计数（有未完成任务时 > 0，锁定不可修改） */
  lockCount: number;

  /** 创建时间 */
  createTime: string;

  /** 更新时间 */
  updateTime: string;

  /** 创建人 */
  createBy?: number;

  /** 更新人 */
  updateBy?: number;

  /** 备注 */
  remark?: string;
}
```

**关系**:
- 属于一个 **Department**（N:1）
- 包含多个 **InspectionItem**（1:N）
- 被多个 **InspectionRoute** 引用（N:N，通过 route_point 关联表）
- 生成多个 **InspectionRecord**（1:N）

---

#### 2.2 InspectionItem（巡查项目）

**用途**: 点位的具体检查项，支持三种类型（状态型、数值型、文本型）

**TypeScript 接口定义**:
```typescript
/**
 * 巡查项目类型枚举
 */
enum InspectionItemType {
  /** 状态型（正常/异常） */
  STATUS = 'status',
  /** 数值型（带范围） */
  NUMERIC = 'numeric',
  /** 文本型（自由填写） */
  TEXT = 'text'
}

/**
 * 巡查项目
 */
interface InspectionItem {
  /** 项目ID（主键） */
  itemId: number;

  /** 所属点位ID */
  pointId: number;

  /** 项目名称 */
  itemName: string;

  /** 项目类型（status/numeric/text） */
  itemType: InspectionItemType;

  /** 数值型配置 - 最小值（仅 itemType=numeric 时使用） */
  minValue?: number;

  /** 数值型配置 - 最大值（仅 itemType=numeric 时使用） */
  maxValue?: number;

  /** 数值型配置 - 单位（如：℃、kPa、V）（仅 itemType=numeric 时使用） */
  unit?: string;

  /** 状态型配置 - 可选项（逗号分隔，如：'正常,异常'）（仅 itemType=status 时使用） */
  options?: string;

  /** 是否必填（0=否 1=是） */
  required: 0 | 1;

  /** 排序号 */
  orderNum: number;

  /** 创建时间 */
  createTime: string;

  /** 更新时间 */
  updateTime: string;
}
```

**关系**:
- 属于一个 **InspectionPoint**（N:1）
- 对应多个 **InspectionItemResult**（1:N）

**设计说明**:
- ⚠️ **取消 JSONB 存储**：将 itemConfig 拆分为独立字段（minValue/maxValue/unit/options），便于 SQL 查询和维护
- 不同类型使用不同字段：status 类型使用 options，numeric 类型使用 minValue/maxValue/unit，text 类型不使用配置字段

---

#### 2.3 InspectionTimePeriod（时段定义）

**用途**: 定义巡检时段（如：早中晚三班、24小时值班），一个时段定义包含多个时段信息

**TypeScript 接口定义**:
```typescript
/**
 * 时段定义
 */
interface InspectionTimePeriod {
  /** 时段定义ID（主键） */
  periodId: number;

  /** 时段名称（如：早中晚三班、24小时值班） */
  periodName: string;

  /** 时段类别（数据字典 time_period_category：THREE_SHIFT、TWO_SHIFT、FULL_DAY、SINGLE_SHIFT） */
  periodCategory: string;

  /** 时段信息列表（关联查询） */
  timeSlots: InspectionTimeSlot[];

  /** 备注 */
  remark?: string;

  /** 创建时间 */
  createTime: string;

  /** 更新时间 */
  updateTime: string;

  /** 创建人 */
  createBy?: number;

  /** 更新人 */
  updateBy?: number;
}
```

**关系**:
- 包含多个 **InspectionTimeSlot**（1:N）
- 被多个 **InspectionCycle** 引用（1:N）

**设计说明**:
- 时段定义是时段信息的容器，提供分类和命名
- periodCategory 使用数据字典 `time_period_category`，支持三班倒、两班倒、24小时、单班等

---

#### 2.4 InspectionTimeSlot（时段信息）

**用途**: 具体的时段信息，支持跨天时段（如：晚班 22:00-次日 06:00）

**TypeScript 接口定义**:
```typescript
/**
 * 时段信息
 */
interface InspectionTimeSlot {
  /** 时段信息ID（主键） */
  slotId: number;

  /** 所属时段定义ID */
  periodId: number;

  /** 开始时间（格式：HH:mm，如：08:00） */
  startTime: string;

  /** 结束时间（格式：HH:mm，如：16:00） */
  endTime: string;

  /** 顺序号（同一时段定义内唯一） */
  orderNum: number;

  /** 是否跨天（0=不跨天 1=跨天） */
  isCrossDay: 0 | 1;

  /** 创建时间 */
  createTime: string;

  /** 更新时间 */
  updateTime: string;
}
```

**关系**:
- 属于一个 **InspectionTimePeriod**（N:1）

**设计说明**:
- **跨天逻辑**：
  - isCrossDay=0（不跨天）：结束时间 > 开始时间（如：08:00-16:00）
  - isCrossDay=1（跨天）：结束时间 ≤ 开始时间，表示次日时间（如：22:00-06:00 表示 22:00-次日06:00）
- **批量生成支持**：可通过指定开始日期+开始时间+执行间隔+执行次数批量生成时段信息，系统自动标记跨天

---

#### 2.5 InspectionRoute（巡检路线）

**用途**: 巡检路线，包含多个点位（有序列表）

**TypeScript 接口定义**:
```typescript
/**
 * 巡检路线
 */
interface InspectionRoute {
  /** 路线ID（主键） */
  routeId: number;

  /** 路线名称 */
  routeName: string;

  /** 路线编号（唯一） */
  routeCode: string;

  /** 所属部门ID */
  deptId: number;

  /** 所属部门名称 */
  deptName?: string;

  /** 点位列表（有序） */
  points: RoutePoint[];

  /** 关联时段定义ID（可为空，表示不限定时段） */
  periodId?: number;

  /** 关联时段定义信息 */
  period?: InspectionTimePeriod;

  /** 关联周期规则ID（可为空，表示不自动生成任务） */
  cycleId?: number;

  /** 关联周期规则信息 */
  cycle?: InspectionCycle;

  /** 路线状态（0=正常 1=停用） */
  status: 0 | 1;

  /** 锁定计数（有未完成任务时 > 0，锁定不可修改） */
  lockCount: number;

  /** 创建时间 */
  createTime: string;

  /** 更新时间 */
  updateTime: string;

  /** 创建人 */
  createBy?: number;

  /** 更新人 */
  updateBy?: number;

  /** 备注 */
  remark?: string;
}

/**
 * 路线点位关联（用于有序列表）
 */
interface RoutePoint {
  /** 关联ID */
  id?: number;

  /** 路线ID */
  routeId: number;

  /** 点位ID */
  pointId: number;

  /** 点位信息（关联查询） */
  point?: InspectionPoint;

  /** 点位顺序（从1开始） */
  orderNum: number;
}
```

**关系**:
- 属于一个 **Department**（N:1）
- 包含多个 **InspectionPoint**（N:N，通过 RoutePoint 关联）
- 可关联一个 **InspectionTimePeriod**（N:1，可选）
- 可引用一个 **InspectionCycle**（N:1，可选）
- 生成多个 **InspectionTask**（1:N）

**设计说明**:
- **时段绑定**：通过 periodId 关联时段定义，定义"在什么时段巡检"
- **周期引用**：通过 cycleId 引用可复用的周期规则，定义"多久巡检一次"
- **可复用性**：多条路线可以共享同一个周期规则（如：所有路线都使用"每3天一次"）

---

#### 2.6 InspectionCycle（巡检周期规则）

**用途**: 定义可复用的巡检周期规则（5 种周期类型），可被多个路线引用

**TypeScript 接口定义**:
```typescript
/**
 * 巡检周期类型枚举
 */
enum InspectionCycleType {
  /** 每几天巡检一次 */
  DAILY = 'daily',
  /** 每几周巡检一次（指定星期几） */
  WEEKLY = 'weekly',
  /** 每几月巡检一次（指定每月几号） */
  MONTHLY = 'monthly',
  /** 临时巡检（指定日期范围） */
  TEMPORARY = 'temporary',
  /** 定期巡检（指定具体日期列表） */
  SPECIFIC = 'specific'
}

/**
 * 巡检周期规则（可复用配置）
 */
interface InspectionCycle {
  /** 周期ID（主键） */
  cycleId: number;

  /** 周期名称 */
  cycleName: string;

  /** 周期类型 */
  cycleType: InspectionCycleType;

  /** 间隔数（type=daily/weekly/monthly 时使用，表示每几天/周/月） */
  interval?: number;

  /** 星期几（type=weekly 时使用，逗号分隔，如：'1,3,5' 表示周一、三、五） */
  weekdays?: string;

  /** 每月几号（type=monthly 时使用，逗号分隔，如：'1,15' 表示每月1号和15号） */
  monthDays?: string;

  /** 指定日期列表（type=specific 时使用，逗号分隔，如：'2025-01-15,2025-02-20'） */
  specificDates?: string;

  /** 开始日期（type=temporary 时使用） */
  startDate?: string; // YYYY-MM-DD

  /** 结束日期（type=temporary 时使用） */
  endDate?: string; // YYYY-MM-DD

  /** 生效开始日期 */
  effectiveStartDate: string; // YYYY-MM-DD

  /** 生效结束日期（可为空，表示长期有效） */
  effectiveEndDate?: string;

  /** 指定巡检员ID（可为空，表示不指定） */
  assignedInspectorId?: number;

  /** 指定巡检员姓名 */
  assignedInspectorName?: string;

  /** 状态（0=正常 1=停用） */
  status: 0 | 1;

  /** 创建时间 */
  createTime: string;

  /** 更新时间 */
  updateTime: string;

  /** 创建人 */
  createBy?: number;

  /** 更新人 */
  updateBy?: number;
}
```

**关系**:
- 可被多个 **InspectionRoute** 引用（1:N）
- 可指定一个 **User**（巡检员）（N:1，可选）
- 通过路线间接生成多个 **InspectionTask**（1:N）

**设计说明**:
- ⚠️ **周期是独立的可复用配置**：不属于某个特定路线，可以被多个路线共享
- **举例**：定义一个"每3天一次"的周期规则，多条路线（生产车间、办公区域、仓库）都可以引用它
- **优势**：集中管理周期规则，修改一次即可影响所有使用该周期的路线

---

### 3. 巡检执行域数据模型

#### 3.1 InspectionTask（巡检任务）

**用途**: 由周期规则自动生成的每日巡检任务，分配给巡检员执行

**TypeScript 接口定义**:
```typescript
/**
 * 任务状态枚举
 */
enum TaskStatus {
  /** 待执行 */
  PENDING = 0,
  /** 执行中 */
  IN_PROGRESS = 1,
  /** 已完成 */
  COMPLETED = 2,
  /** 已跳检 */
  SKIPPED = 3,
  /** 已过期 */
  EXPIRED = 4
}

/**
 * 巡检任务
 */
interface InspectionTask {
  /** 任务ID（主键） */
  taskId: number;

  /** 关联周期ID */
  cycleId: number;

  /** 关联周期信息 */
  cycle?: InspectionCycle;

  /** 关联路线ID */
  routeId: number;

  /** 关联路线信息 */
  route?: InspectionRoute;

  /** 任务日期（YYYY-MM-DD） */
  taskDate: string;

  /** 关联时段信息ID（可为空，表示不限定时段） */
  slotId?: number;

  /** 关联时段信息 */
  timeSlot?: InspectionTimeSlot;

  /** 分配巡检员ID（可为空，表示未分配） */
  assignedInspectorId?: number;

  /** 分配巡检员姓名 */
  assignedInspectorName?: string;

  /** 任务状态（0=待执行 1=执行中 2=已完成 3=已跳检 4=已过期） */
  taskStatus: TaskStatus;

  /** 开始时间（巡检员开始执行时） */
  startTime?: string; // ISO 8601

  /** 完成时间（巡检员完成执行时） */
  completeTime?: string;

  /** 跳检理由（taskStatus=3 时必填） */
  skipReason?: string;

  /** 跳检时间 */
  skipTime?: string;

  /** 创建时间（任务生成时间） */
  createTime: string;

  /** 更新时间 */
  updateTime: string;

  /** 创建人（通常是定时任务系统用户） */
  createBy?: number;
}
```

**关系**:
- 属于一个 **InspectionCycle**（N:1）
- 引用一个 **InspectionRoute**（N:1）
- 可关联一个 **InspectionTimeSlot**（N:1，可选）
- 分配给一个 **User**（巡检员）（N:1，可选）
- 包含多个 **InspectionRecord**（1:N）

**设计说明**:
- **时段关联**：通过 slotId 关联具体的时段信息，支持"跨天时段"显示（如：2025-01-15 22:00-次日06:00）

---

#### 3.2 InspectionRecord（巡检记录）

**用途**: 巡检员对每个点位的巡检结果记录

**TypeScript 接口定义**:
```typescript
/**
 * 巡检记录
 */
interface InspectionRecord {
  /** 记录ID（主键） */
  recordId: number;

  /** 关联任务ID */
  taskId: number;

  /** 关联任务信息 */
  task?: InspectionTask;

  /** 关联点位ID */
  pointId: number;

  /** 关联点位信息 */
  point?: InspectionPoint;

  /** 巡检员ID */
  inspectorId: number;

  /** 巡检员姓名 */
  inspectorName?: string;

  /** NFC 签到 UID（验证巡检真实性） */
  nfcUid: string;

  /** 巡检时间 */
  inspectionTime: string; // ISO 8601

  /** 巡查项目结果列表（关联查询） */
  itemResults: InspectionItemResult[];

  /** 图片附件列表（逗号分隔的 URL） */
  imageUrls?: string;

  /** 视频附件列表（逗号分隔的 URL） */
  videoUrls?: string;

  /** 备注 */
  remark?: string;

  /** GPS 经度 */
  longitude?: number;

  /** GPS 纬度 */
  latitude?: number;

  /** 同步状态（0=未同步 1=已同步，用于离线数据） */
  syncStatus: 0 | 1;

  /** 创建时间 */
  createTime: string;

  /** 更新时间 */
  updateTime: string;
}
```

**关系**:
- 属于一个 **InspectionTask**（N:1）
- 属于一个 **InspectionPoint**（N:1）
- 由一个 **User**（巡检员）创建（N:1）
- 包含多个 **InspectionItemResult**（1:N）

**设计说明**:
- ⚠️ **取消 JSONB 存储**：将 itemResults 改为单独的关联表 InspectionItemResult

---

#### 3.3 InspectionItemResult（巡查项目结果）

**用途**: 巡检记录中每个巡查项目的具体结果

**TypeScript 接口定义**:
```typescript
/**
 * 巡查项目结果
 */
interface InspectionItemResult {
  /** 结果ID（主键） */
  resultId: number;

  /** 关联记录ID */
  recordId: number;

  /** 巡查项目ID */
  itemId: number;

  /** 巡查项目名称 */
  itemName: string;

  /** 项目类型 */
  itemType: InspectionItemType;

  /** 实际值（状态型=正常/异常，数值型=具体数值，文本型=填写内容） */
  actualValue: string;

  /** 是否异常（0=正常 1=异常） */
  isAbnormal: 0 | 1;

  /** 异常说明 */
  abnormalRemark?: string;

  /** 创建时间 */
  createTime: string;
}
```

**关系**:
- 属于一个 **InspectionRecord**（N:1）
- 关联一个 **InspectionItem**（N:1）

**设计说明**:
- ⚠️ **新增独立表**：原 InspectionRecord.itemResults (JSONB) 改为独立表，便于 SQL 查询和统计
- 支持按项目类型、异常状态等维度查询分析

---

### 4. 通知域数据模型

#### 4.1 Notification（推送通知）

**用途**: 记录所有推送通知（任务提醒、异常告警）

**TypeScript 接口定义**:
```typescript
/**
 * 通知类型枚举
 */
enum NotificationType {
  /** 任务提醒 */
  TASK_REMINDER = 'task_reminder',
  /** 异常告警 */
  ABNORMAL_ALERT = 'abnormal_alert',
  /** 系统通知 */
  SYSTEM = 'system'
}

/**
 * 推送通知
 */
interface Notification {
  /** 通知ID（主键） */
  notificationId: number;

  /** 通知类型 */
  notificationType: NotificationType;

  /** 接收用户ID */
  userId: number;

  /** 接收用户姓名 */
  userName?: string;

  /** 通知标题 */
  title: string;

  /** 通知内容 */
  content: string;

  /** 关联任务ID（type=task_reminder 时使用） */
  relatedTaskId?: number;

  /** 关联记录ID（type=abnormal_alert 时使用） */
  relatedRecordId?: number;

  /** 推送状态（0=待推送 1=已推送 2=推送失败） */
  pushStatus: 0 | 1 | 2;

  /** 推送时间 */
  pushTime?: string;

  /** 已读状态（0=未读 1=已读） */
  readStatus: 0 | 1;

  /** 已读时间 */
  readTime?: string;

  /** 创建时间 */
  createTime: string;
}
```

**关系**:
- 发送给一个 **User**（N:1）
- 可关联一个 **InspectionTask**（N:1，可选）
- 可关联一个 **InspectionRecord**（N:1，可选）

---

### 数据模型关系图

```mermaid
erDiagram
    %% 用户权限域
    Department ||--o{ User : "包含"
    User }o--o{ Role : "拥有"
    Department ||--o{ InspectionPoint : "管理"
    Department ||--o{ InspectionRoute : "管理"

    %% 巡检配置域
    InspectionPoint ||--o{ InspectionItem : "包含"
    InspectionRoute ||--o{ RoutePoint : "包含"
    RoutePoint }o--|| InspectionPoint : "引用"
    InspectionTimePeriod ||--o{ InspectionTimeSlot : "包含"
    InspectionRoute }o--o| InspectionTimePeriod : "可绑定时段"
    InspectionRoute }o--o| InspectionCycle : "可引用周期"
    InspectionCycle }o--o| User : "可指定巡检员"

    %% 巡检执行域
    InspectionCycle ||--o{ InspectionTask : "生成"
    InspectionRoute ||--o{ InspectionTask : "引用"
    InspectionTask }o--o| InspectionTimeSlot : "可关联时段"
    InspectionTask }o--o| User : "分配巡检员"
    InspectionTask ||--o{ InspectionRecord : "包含"
    InspectionPoint ||--o{ InspectionRecord : "生成记录"
    InspectionRecord ||--o{ InspectionItemResult : "包含结果"
    InspectionItem ||--o{ InspectionItemResult : "关联项目"
    User ||--o{ InspectionRecord : "执行"

    %% 通知域
    User ||--o{ Notification : "接收"
    InspectionTask ||--o{ Notification : "可关联"
    InspectionRecord ||--o{ Notification : "可关联"

    Department {
        number deptId PK
        string deptName
        number parentId FK
        string ancestors
        number orderNum
        number status
    }

    User {
        number userId PK
        string username UK
        string password
        string realName
        number deptId FK
        string phone
        string email
        number status
    }

    Role {
        number roleId PK
        string roleName
        string roleKey UK
        number dataScope
        number status
    }

    InspectionPoint {
        number pointId PK
        string pointName
        string pointCode UK
        number deptId FK
        string nfcUid UK
        string location
        number status
        number lockCount
    }

    InspectionItem {
        number itemId PK
        number pointId FK
        string itemName
        string itemType
        number minValue
        number maxValue
        string unit
        string options
        number required
        number orderNum
    }

    InspectionTimePeriod {
        number periodId PK
        string periodName
        string periodCategory
        string remark
    }

    InspectionTimeSlot {
        number slotId PK
        number periodId FK
        string startTime
        string endTime
        number orderNum
        number isCrossDay
    }

    InspectionRoute {
        number routeId PK
        string routeName
        string routeCode UK
        number deptId FK
        number periodId FK
        number cycleId FK
        number status
        number lockCount
    }

    RoutePoint {
        number id PK
        number routeId FK
        number pointId FK
        number orderNum
    }

    InspectionCycle {
        number cycleId PK
        string cycleName
        string cycleType
        number interval
        string weekdays
        string monthDays
        string specificDates
        date startDate
        date endDate
        date effectiveStartDate
        date effectiveEndDate
        number assignedInspectorId FK
        number status
    }

    InspectionTask {
        number taskId PK
        number cycleId FK
        number routeId FK
        date taskDate
        number slotId FK
        number assignedInspectorId FK
        number taskStatus
        timestamp startTime
        timestamp completeTime
        string skipReason
    }

    InspectionRecord {
        number recordId PK
        number taskId FK
        number pointId FK
        number inspectorId FK
        string nfcUid
        timestamp inspectionTime
        string imageUrls
        string videoUrls
        string remark
        number syncStatus
    }

    InspectionItemResult {
        number resultId PK
        number recordId FK
        number itemId FK
        string itemName
        string itemType
        string actualValue
        number isAbnormal
        string abnormalRemark
    }

    Notification {
        number notificationId PK
        string notificationType
        number userId FK
        string title
        string content
        number relatedTaskId FK
        number relatedRecordId FK
        number pushStatus
        number readStatus
    }
```

---

### 数据模型设计决策

#### 1. **为什么使用传统表关联而非 JSONB？**

**决策**: InspectionItem、InspectionCycle、InspectionRecord 均使用传统字段/关联表，不使用 JSONB

**理由**:
- ✅ **并发量不大**: MVP 阶段支持 500 点位、100 路线、50 并发用户，传统表关联性能完全满足
- ✅ **SQL 查询友好**: 支持标准 SQL 查询，便于统计分析（如：查询所有数值型项目的最大值、查询所有异常项目）
- ✅ **类型约束**: 数据库级别的类型约束（如 minValue/maxValue 为 DECIMAL 类型），避免数据类型错误
- ✅ **扩展性**: 新增字段通过 ALTER TABLE 即可，无需改动应用代码
- ✅ **维护简单**: DBA 和运维人员更熟悉传统表结构，降低维护成本

**替代方案**: 使用 JSONB 存储配置数据（itemConfig、cycleConfig、itemResults）
- ❌ 查询复杂：需要使用 PostgreSQL JSONB 操作符（->、->>、@>），学习成本高
- ❌ 索引限制：JSONB 字段索引效率低于普通字段索引
- ❌ 类型不安全：JSONB 内部字段类型依赖应用层校验，数据库无法强制

---

#### 2. **为什么新增 InspectionTimePeriod 和 InspectionTimeSlot？**

**决策**: 新增两层时段定义结构（时段定义 + 时段信息），**时段绑定在巡检路线而非巡检周期**

**理由**:
- ✅ **复杂周期支持**: 实现"某条路线每3天早中晚班各一次"等复杂需求（路线绑定时段定义，周期规则定义巡检频率）
- ✅ **跨天时段**: 支持跨天时段配置（如：晚班 22:00-次日 06:00），通过 isCrossDay 字段标记
- ✅ **批量生成**: 支持批量生成时段信息（指定开始时间+间隔+次数），自动计算跨天
- ✅ **复用性**: 多条路线可共享同一时段定义（如：所有生产线路线都使用"早中晚三班"）
- ✅ **灵活性**: 一条路线可以有多个周期规则（如：每3天一次、每周一次），但时段定义统一

**实现逻辑**:
- 时段定义（InspectionTimePeriod）：容器，包含时段名称、类别（三班倒/两班倒/24小时/单班）
- 时段信息（InspectionTimeSlot）：具体时段，包含开始时间、结束时间、顺序号、是否跨天
- **巡检路线（InspectionRoute）**：通过 periodId 关联时段定义 ⭐
- 巡检周期（InspectionCycle）：定义巡检频率（每3天、每周等），不关联时段
- 巡检任务（InspectionTask）：通过 slotId 关联具体时段信息（用于显示"2025-01-15 22:00-次日06:00"）

---

#### 3. **为什么 InspectionCycle 是可复用配置？**

**决策**: InspectionCycle 不属于特定路线，是独立的可复用配置实体

**理由**:
- ✅ **集中管理**: 多条路线可以共享同一个周期规则，修改一次即可影响所有使用该周期的路线
- ✅ **灵活组合**: 路线可以灵活选择不同的周期规则，无需重复创建
- ✅ **解耦设计**: 周期规则（多久巡检一次）与路线配置（巡检哪些点位）、时段定义（什么时段巡检）完全解耦
- ✅ **便于维护**: 周期规则的增删改不影响路线配置，降低维护成本

**典型场景**:
```
周期规则库:
- "每3天一次" (cycleId=1, interval=3, cycleType=daily)
- "每周一次" (cycleId=2, interval=1, cycleType=weekly, weekdays="1")
- "每月15号" (cycleId=3, interval=1, cycleType=monthly, monthDays="15")

路线配置:
- 生产车间路线 (routeId=1) → cycleId=1 (每3天一次) + periodId=1 (早中晚三班)
- 办公区域路线 (routeId=2) → cycleId=1 (每3天一次) + periodId=1 (早中晚三班) ✅ 复用同一周期
- 仓库路线 (routeId=3) → cycleId=2 (每周一次) + periodId=2 (两班倒)
```

**对比 InspectionTimePeriod**:
- 时段定义（InspectionTimePeriod）：可复用配置，定义"什么时段巡检"（如：早中晚三班）
- 周期规则（InspectionCycle）：可复用配置，定义"多久巡检一次"（如：每3天）
- 巡检路线（InspectionRoute）：引用时段定义和周期规则，组合成完整的巡检计划

---

#### 4. **为什么 InspectionItemResult 单独建表？**

**决策**: 将 InspectionRecord.itemResults (JSONB) 改为独立表 InspectionItemResult

**理由**:
- ✅ **查询分析**: 支持按项目类型、异常状态等维度查询（如：查询所有异常项目的统计报表）
- ✅ **关联查询**: 支持 JOIN 查询（如：关联 InspectionItem 查询项目配置）
- ✅ **数据完整性**: 通过外键约束保证数据一致性（recordId、itemId 外键）
- ✅ **并发量不大**: MVP 阶段每条巡检记录约 5-10 个项目结果，性能无压力

**替代方案**: 使用 JSONB 存储在 InspectionRecord.itemResults
- ❌ 查询复杂：无法直接按项目类型、异常状态筛选
- ❌ 统计困难：无法使用 SUM、AVG 等聚合函数统计数值型项目

---

#### 5. **为什么周期配置使用多个字段而非 JSONB？**

**决策**: InspectionCycle 使用 interval/weekdays/monthDays/specificDates/startDate/endDate 独立字段

**理由**:
- ✅ **SQL 查询**: 支持按周期类型筛选（如：查询所有"每周"类型的周期）
- ✅ **校验约束**: 数据库级别的字段约束（如：interval > 0，weekdays 格式校验）
- ✅ **代码可读性**: 代码中直接访问字段（cycle.interval），无需解析 JSON

**字段使用规则**:
- DAILY 类型：使用 interval（每几天）
- WEEKLY 类型：使用 interval（每几周）+ weekdays（星期几，逗号分隔）
- MONTHLY 类型：使用 interval（每几月）+ monthDays（每月几号，逗号分隔）
- TEMPORARY 类型：使用 startDate + endDate（日期范围）
- SPECIFIC 类型：使用 specificDates（指定日期列表，逗号分隔）

---

#### 6. **为什么使用 lockCount 字段？**

**决策**: InspectionPoint 和 InspectionRoute 表增加 lockCount 字段

**理由**:
- ✅ **配置锁定**: 任务生成后，离线巡检员读取的配置可能与服务器不一致，锁定机制防止配置修改
- ✅ **计数机制**: 多个任务引用同一路线/点位，lockCount 计数器记录引用次数，所有任务完成后才解锁
- ✅ **简单高效**: 无需额外的锁表，一个整数字段即可实现

**实现逻辑**:
- 任务生成时：`UPDATE inspection_route SET lock_count = lock_count + 1 WHERE route_id = ?`
- 任务完成/过期时：`UPDATE inspection_route SET lock_count = lock_count - 1 WHERE route_id = ?`
- 锁定判断：`lock_count > 0` 时禁止修改配置

---

#### 7. **为什么使用 syncStatus 字段？**

**决策**: InspectionRecord.syncStatus 字段（0=未同步 1=已同步）

**理由**:
- ✅ **离线优先架构**: 移动端离线巡检后，记录先存储到本地 SQLite，网络恢复后同步到服务器
- ✅ **同步状态跟踪**: 前端需要显示"待上传"记录数量，syncStatus 字段标识同步状态
- ✅ **重试机制**: 同步失败的记录保留 syncStatus=0，定时任务自动重试

**实现逻辑**:
- 移动端创建记录：`syncStatus = 0`（未同步）
- 上传成功后：`syncStatus = 1`（已同步）
- 前端显示：`SELECT COUNT(*) FROM inspection_record WHERE sync_status = 0`

---

### TypeScript 共享类型定义文件

**文件路径**: `ruoyi-flex/ruoyi-common/src/main/resources/types/models.d.ts`（后端资源目录）
**文件路径**: `ruoyiflex-elementplus-ts/src/types/models.d.ts`（前端类型定义）

**用途**: 前后端共享的 TypeScript 类型定义，确保接口数据结构一致

**实现方式**:
1. 后端使用 Maven 插件（如：typescript-generator）自动从 Java Entity 生成 TypeScript 接口
2. 前端构建时从 `src/types/models.d.ts` 导入类型
3. 版本管理：前后端类型定义文件版本号同步（避免接口不一致）

**示例**:
```typescript
// ruoyiflex-elementplus-ts/src/types/models.d.ts

// 导出所有数据模型
export * from './user';
export * from './department';
export * from './role';
export * from './inspection';

// 公共类型
export interface PageQuery {
  pageNum: number;
  pageSize: number;
}

export interface PageResult<T> {
  total: number;
  rows: T[];
}

export interface AjaxResult<T = any> {
  code: number;
  msg: string;
  data?: T;
}
```

---

## API Specification

本节定义了**设备巡检管理系统**的 REST API 规范，遵循 RESTful 设计原则，使用 JSON 格式进行数据交换。

### API 设计原则

1. **RESTful 风格**: 使用标准 HTTP 方法（GET/POST/PUT/DELETE）
2. **统一响应格式**: 所有 API 返回统一的 AjaxResult 格式
3. **版本控制**: API 路径包含版本号（如：/api/v1）
4. **认证授权**: 使用 Sa-Token 进行认证，Token 放在 HTTP Header 中
5. **分页查询**: 统一使用 PageQuery/PageResult 格式
6. **错误处理**: 统一的错误码和错误信息

---

### API 基础信息

#### Base URL

```
生产环境: https://api.example.com/api/v1
开发环境: http://localhost:8080/api/v1
```

#### 认证方式

**Sa-Token 认证**：
- 登录后返回 Token
- 后续请求在 HTTP Header 中携带 Token：`Authorization: Bearer {token}`
- Token 有效期：7天（可配置）
- Token 自动续期：每次请求自动延长有效期

**示例**：
```http
GET /api/v1/inspection/points HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
```

---

### 通用数据结构

#### 统一响应格式（AjaxResult）

**成功响应**：
```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    // 业务数据
  }
}
```

**失败响应**：
```json
{
  "code": 500,
  "msg": "操作失败：具体错误信息",
  "data": null
}
```

---

#### 分页查询格式（PageQuery/PageResult）

**请求参数**：
```json
{
  "pageNum": 1,
  "pageSize": 10,
  "orderByColumn": "createTime",
  "isAsc": "desc"
}
```

**响应格式**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "total": 100,
    "rows": []
  }
}
```

---

### HTTP 状态码与业务错误码

#### HTTP 状态码

| 状态码 | 说明 | 使用场景 |
|--------|------|----------|
| 200 | OK | 请求成功 |
| 201 | Created | 创建成功 |
| 400 | Bad Request | 请求参数错误 |
| 401 | Unauthorized | 未认证（Token 无效或过期） |
| 403 | Forbidden | 无权限访问 |
| 404 | Not Found | 资源不存在 |
| 500 | Internal Server Error | 服务器内部错误 |

#### 业务错误码（AjaxResult.code）

| 错误码 | 说明 | 处理建议 |
|--------|------|----------|
| 200 | 操作成功 | - |
| 400 | 请求参数错误 | 检查请求参数格式 |
| 401 | 未登录或 Token 失效 | 跳转登录页 |
| 403 | 无权限访问 | 提示权限不足 |
| 404 | 资源不存在 | 提示资源不存在 |
| 500 | 服务器内部错误 | 提示系统异常，联系管理员 |
| 1001 | 用户名或密码错误 | 提示用户名或密码错误 |
| 1002 | 用户已被停用 | 提示账号已停用，联系管理员 |
| 2001 | 配置已被锁定 | 提示配置已被锁定，无法修改 |
| 2002 | NFC 卡片 UID 已存在 | 提示卡片已绑定其他点位 |
| 3001 | 任务已过期 | 提示任务已过期，无法执行 |
| 3002 | 任务已完成 | 提示任务已完成，无法重复提交 |

---

### API 端点总览

系统共包含 **9 大模块，40+ API 端点**：

1. **认证授权** (3个端点): 登录、登出、获取用户信息
2. **巡检点位管理** (7个端点): CRUD、批量导入导出
3. **巡查项目管理** (4个端点): CRUD
4. **时段定义管理** (4个端点): CRUD、批量生成
5. **巡检周期管理** (3个端点): CRUD、预览
6. **巡检任务管理** (4个端点): 查询、生成、分配、跳检
7. **巡检记录管理** (3个端点): 查询、新增、批量上传
8. **文件上传** (2个端点): 图片上传、视频上传
9. **通知管理** (3个端点): 查询、标记已读、批量已读

---

### 核心 API 详细定义

由于篇幅限制，以下仅展示**核心业务流程的关键 API**。完整 API 文档参见：`docs/api/openapi.yaml`（OpenAPI 3.0 格式）

#### 1. 认证授权 API

**1.1 用户登录**

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "admin123"
}
```

**响应**：
```json
{
  "code": 200,
  "msg": "登录成功",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "userId": 1,
      "username": "admin",
      "realName": "系统管理员",
      "deptId": 1,
      "roleIds": [1]
    }
  }
}
```

---

#### 2. 巡检点位管理 API

**2.1 查询巡检点位列表**

```http
GET /api/v1/inspection/points?pageNum=1&pageSize=10&deptId=2
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "total": 50,
    "rows": [
      {
        "pointId": 1,
        "pointName": "一楼东侧配电室",
        "pointCode": "DL-001",
        "nfcUid": "04:5A:6B:C2:D3:E4:80",
        "location": "一楼东侧",
        "status": 0,
        "lockCount": 0
      }
    ]
  }
}
```

**2.2 新增巡检点位**

```http
POST /api/v1/inspection/points
Authorization: Bearer {token}
Content-Type: application/json

{
  "pointName": "一楼东侧配电室",
  "pointCode": "DL-001",
  "deptId": 2,
  "nfcUid": "04:5A:6B:C2:D3:E4:80",
  "location": "一楼东侧"
}
```

---

#### 2.5 巡检路线管理 API

**说明**：巡检路线是时段定义和周期规则的载体，通过 periodId 绑定时段，通过 cycleId 引用周期规则

**2.5.1 新增巡检路线（绑定时段和周期）**

```http
POST /api/v1/inspection/routes
Authorization: Bearer {token}
Content-Type: application/json

{
  "routeName": "生产车间巡检路线",
  "routeCode": "ROUTE-001",
  "deptId": 2,
  "periodId": 1,
  "cycleId": 1,
  "points": [
    { "pointId": 1, "orderNum": 1 },
    { "pointId": 2, "orderNum": 2 },
    { "pointId": 3, "orderNum": 3 }
  ]
}
```

**响应**：
```json
{
  "code": 200,
  "msg": "新增成功",
  "data": {
    "routeId": 1
  }
}
```

**2.5.2 查询巡检路线详情**

```http
GET /api/v1/inspection/routes/1
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "routeId": 1,
    "routeName": "生产车间巡检路线",
    "routeCode": "ROUTE-001",
    "deptId": 2,
    "deptName": "生产部",
    "periodId": 1,
    "period": {
      "periodId": 1,
      "periodName": "早中晚三班",
      "periodCategory": "THREE_SHIFT",
      "timeSlots": [
        {
          "slotId": 1,
          "startTime": "08:00",
          "endTime": "16:00",
          "orderNum": 1,
          "isCrossDay": 0
        },
        {
          "slotId": 2,
          "startTime": "16:00",
          "endTime": "00:00",
          "orderNum": 2,
          "isCrossDay": 0
        },
        {
          "slotId": 3,
          "startTime": "00:00",
          "endTime": "08:00",
          "orderNum": 3,
          "isCrossDay": 0
        }
      ]
    },
    "cycleId": 1,
    "cycle": {
      "cycleId": 1,
      "cycleName": "每3天一次",
      "cycleType": "daily",
      "interval": 3,
      "effectiveStartDate": "2025-01-01",
      "status": 0
    },
    "points": [
      {
        "pointId": 1,
        "pointName": "一楼东侧配电室",
        "orderNum": 1
      },
      {
        "pointId": 2,
        "pointName": "二楼设备间",
        "orderNum": 2
      }
    ],
    "status": 0,
    "lockCount": 0
  }
}
```

---

#### 3. 时段定义管理 API

**3.1 新增时段定义**

```http
POST /api/v1/inspection/time-periods
Authorization: Bearer {token}
Content-Type: application/json

{
  "periodName": "早中晚三班",
  "periodCategory": "THREE_SHIFT"
}
```

**3.2 批量生成时段信息**

```http
POST /api/v1/inspection/time-slots/batch
Authorization: Bearer {token}
Content-Type: application/json

{
  "periodId": 1,
  "startDate": "2025-01-01",
  "startTime": "08:00",
  "intervalMinutes": 120,
  "count": 12
}
```

**响应**（包含跨天时段）：
```json
{
  "code": 200,
  "msg": "批量生成成功",
  "data": {
    "generatedCount": 12,
    "preview": [
      {
        "startTime": "08:00",
        "endTime": "10:00",
        "orderNum": 1,
        "isCrossDay": 0,
        "displayDate": "2025-01-01 08:00 - 2025-01-01 10:00"
      },
      {
        "startTime": "22:00",
        "endTime": "00:00",
        "orderNum": 8,
        "isCrossDay": 1,
        "displayDate": "2025-01-01 22:00 - 2025-01-02 00:00"
      }
    ]
  }
}
```

---

#### 4. 巡检周期管理 API

**说明**：巡检周期是独立的可复用配置，一个周期可以被多条路线引用

**4.1 新增巡检周期**

```http
POST /api/v1/inspection/cycles
Authorization: Bearer {token}
Content-Type: application/json

{
  "cycleName": "每3天一次",
  "cycleType": "daily",
  "interval": 3,
  "effectiveStartDate": "2025-01-01",
  "assignedInspectorId": 5
}
```

**说明**：
- 周期规则不绑定路线（routeId），是独立的可复用配置
- 周期规则不绑定时段（periodId），时段绑定在路线上
- 周期规则只定义巡检频率（每几天、每周等）
- 多条路线可以引用同一个周期规则（通过 InspectionRoute.cycleId）

**4.2 预览巡检周期**

```http
POST /api/v1/inspection/cycles/preview
Authorization: Bearer {token}
Content-Type: application/json

{
  "routeId": 1,
  "cycleType": "daily",
  "interval": 3,
  "effectiveStartDate": "2025-01-01"
}
```

**说明**：
- 需要传入 `routeId`，从路线获取时段定义
- 预览结果显示未来10次巡检日期及对应时段

**响应**（显示未来10次巡检日期及时段）：
```json
{
  "code": 200,
  "msg": "预览成功",
  "data": {
    "route": {
      "routeId": 1,
      "routeName": "生产车间巡检路线",
      "periodId": 1,
      "periodName": "早中晚三班"
    },
    "previewList": [
      {
        "taskDate": "2025-01-01",
        "timeSlots": [
          { "slotId": 1, "displayTime": "2025-01-01 08:00-16:00" },
          { "slotId": 2, "displayTime": "2025-01-01 16:00-00:00" },
          { "slotId": 3, "displayTime": "2025-01-02 00:00-08:00（跨天）" }
        ]
      },
      {
        "taskDate": "2025-01-04",
        "timeSlots": [
          { "slotId": 1, "displayTime": "2025-01-04 08:00-16:00" },
          { "slotId": 2, "displayTime": "2025-01-04 16:00-00:00" },
          { "slotId": 3, "displayTime": "2025-01-05 00:00-08:00（跨天）" }
        ]
      }
    ]
  }
}
```

---

#### 5. 巡检记录管理 API

**5.1 新增巡检记录**

```http
POST /api/v1/inspection/records
Authorization: Bearer {token}
Content-Type: application/json

{
  "taskId": 1,
  "pointId": 1,
  "inspectorId": 5,
  "nfcUid": "04:5A:6B:C2:D3:E4:80",
  "inspectionTime": "2025-01-15T08:30:00Z",
  "itemResults": [
    {
      "itemId": 1,
      "itemName": "设备温度",
      "itemType": "numeric",
      "actualValue": "72.5",
      "isAbnormal": 0
    },
    {
      "itemId": 2,
      "itemName": "设备状态",
      "itemType": "status",
      "actualValue": "异常",
      "isAbnormal": 1,
      "abnormalRemark": "发现异响"
    }
  ],
  "imageUrls": "https://example.com/images/1.jpg",
  "longitude": 120.123456,
  "latitude": 30.123456,
  "syncStatus": 1
}
```

**5.2 批量上传巡检记录（离线同步）**

```http
POST /api/v1/inspection/records/batch
Authorization: Bearer {token}
Content-Type: application/json

{
  "records": [
    { "taskId": 1, "pointId": 1, "itemResults": [...] },
    { "taskId": 1, "pointId": 2, "itemResults": [...] }
  ]
}
```

---

### API 性能要求

| API 类型 | 响应时间要求 | 并发要求 |
|----------|--------------|----------|
| 查询接口 | < 500ms | 50 QPS |
| 创建/修改接口 | < 1000ms | 20 QPS |
| 批量导入接口 | < 30s（1000条） | 5 QPS |
| 文件上传接口 | < 5s（5MB图片） | 10 QPS |

---

### API 安全设计

1. **HTTPS 强制**: 生产环境强制使用 HTTPS
2. **Token 验证**: 所有接口（除登录）均需 Token 验证
3. **权限控制**: 基于 RBAC 和数据权限（部门隔离）
4. **参数校验**: 服务端进行严格的参数类型和范围校验
5. **SQL 注入防护**: 使用 MyBatis 参数化查询
6. **XSS 防护**: 对用户输入进行 HTML 转义
7. **请求频率限制**: 使用 Redis 实现接口限流（防止恶意请求）
8. **日志审计**: 记录所有 API 调用日志（用户、时间、IP、参数）

---

## Components

本章节提供组件架构的总体概述。详细的组件设计文档已拆分为独立文件，请参阅以下文档：

### 组件文档索引

#### 后端组件
📄 **详细文档**: [backend-components.md](./backend-components.md)

核心内容：
- **用户权限服务组件**: 用户、部门、角色管理，数据权限隔离
- **巡检配置服务组件**: 点位、路线、周期、时段管理，配置锁定机制
- **任务生成引擎**: 定时任务生成，周期计算，时段展开
- **记录管理服务组件**: 记录上传、查询、异常分析
- **通知推送服务组件**: 任务提醒、异常告警、推送适配器

#### 前端组件
📄 **详细文档**: [frontend-components.md](./frontend-components.md)

核心内容：
- **系统管理页面组件**: 用户管理、部门管理、角色管理
- **巡检配置页面组件**: 点位管理、路线管理、周期管理、时段管理
- **任务管理页面组件**: 任务列表、任务分配、任务详情
- **记录查询页面组件**: 记录列表、记录详情、统计分析
- **通用 UI 组件**: 部门树选择器、用户选择器、文件上传等
- **Pinia 状态管理**: 用户状态、路由状态
- **API 封装**: HTTP 请求拦截器、统一错误处理

#### 移动端组件
📄 **详细文档**: [mobile-components.md](./mobile-components.md)

核心内容：
- **登录与认证页面**: Token 存储、记住密码
- **首页与任务列表**: 任务统计、快捷操作、离线状态
- **巡检执行页面**: NFC 扫描、动态表单、离线存储（核心功能）
- **NFC 扫描组件**: 硬件集成
- **离线同步组件**: 数据同步
- **工具类**: NFC Helper、SQLite Helper、Sync Helper、File Helper

### 组件架构总览

系统采用**分层组件架构**，按职责划分为以下几层：

```mermaid
graph TB
    subgraph "前端组件层（Vue 3）"
        A1[系统管理页面]
        A2[巡检配置页面]
        A3[任务管理页面]
        A4[记录查询页面]
        A5[通用UI组件]
    end

    subgraph "后端服务层（Spring Boot）"
        B1[用户权限服务]
        B2[巡检配置服务]
        B3[任务生成引擎]
        B4[记录管理服务]
        B5[通知推送服务]
    end

    subgraph "移动端组件层（uni-app）"
        C1[登录组件]
        C2[任务列表组件]
        C3[巡检执行组件]
        C4[NFC扫描组件]
        C5[离线同步组件]
    end

    subgraph "跨层共享组件"
        D1[数据模型定义]
        D2[API接口定义]
        D3[工具函数库]
        D4[常量配置]
    end

    A2 --> B2
    A3 --> B3
    A4 --> B4
    C2 --> B3
    C3 --> B4
    C5 --> B4

    B2 --> D1
    B3 --> D1
    B4 --> D1
    A2 --> D2
    C3 --> D2

    style B3 fill:#fff4e6
    style C3 fill:#e1f5ff
    style D1 fill:#f0f9ff
```

---

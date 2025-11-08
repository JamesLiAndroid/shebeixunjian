# High Level Architecture

### Technical Summary

设备巡检管理系统采用**传统三层单体架构**，结合**离线优先的移动端设计**，支持 Web 管理端和 Android 移动端两种客户端。系统基于成熟的开源框架（RuoYi-Flex + ruoyiflex-elementplus-ts）快速构建，采用 PostgreSQL 作为主数据库，Redis 提供缓存和分布式锁支持。

**核心架构特点**：
- **单体应用部署**：后端采用 Spring Boot 3.2 单一进程，包含完整的业务逻辑、数据访问和定时任务调度，部署简单，适合 MVP 快速迭代
- **前后端分离**：Web 前端（Vue 3 SPA）静态资源部署到 Nginx 或 CDN，通过 RESTful API 与后端通信，支持动态路由和权限控制
- **离线优先移动端**：uni-app 开发的 Android APP 支持完全离线巡检，本地 SQLite 存储数据，网络恢复后自动同步到服务器
- **NFC 硬件集成**：移动端通过 NFC 读卡验证巡检点位置，确保巡检真实性（防止作弊）
- **任务生成引擎**：基于 XXL-Job 定时调度，每日凌晨自动根据巡检周期规则生成当天任务，支持 5 种周期类型（每几天/每几周/每几月/临时/定期）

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
│   └── xxl-job-admin (定时任务管理)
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
│   ├── ruoyi-admin/               # 管理端模块（启动入口）
│   ├── ruoyi-common/              # 公共模块（工具类、异常、配置等）
│   ├── ruoyi-extra/               # 扩展模块（文件存储、监控等）
│   ├── ruoyi-modules/             # 业务模块
│   │   ├── ruoyi-system/          # 系统管理模块（脚手架自带）
│   │   ├── ruoyi-generator/       # 代码生成模块（脚手架自带）
│   │   ├── ruoyi-demo/            # 演示模块（脚手架自带）
│   │   ├── ruoyi-job/             # PowerJob定时任务处理器
│   │   └── ruoyi-inspection/      # 巡检管理模块（待开发，核心业务）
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
        C5[定时任务<br/>XXL-Job调度器<br/>任务生成/提醒]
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
   - 定时任务：XXL-Job 调度任务生成、推送提醒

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

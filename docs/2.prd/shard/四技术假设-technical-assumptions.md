# 四、技术假设 (Technical Assumptions)

### 4.1 仓库结构 (Repository Structure)

**决策**：**Monorepo（单一仓库）**

**仓库组织结构**：

```
shebeixunjian/
├── ruoyi-flex/                    # 后端应用（基于RuoYi-Flex框架）
│   ├── ruoyi-admin/               # 管理端模块
│   ├── ruoyi-modules/             # 业务模块
│   │   └── ruoyi-inspection/      # 巡检管理模块
│   ├── ruoyi-common/              # 公共模块
│   ├── script/                    # 数据库脚本
│   │   └── sql/
│   │       ├── postgresql/
│   │       ├── mysql/
│   │       ├── dm/                # 达梦数据库
│   │       └── kingbase/          # 人大金仓数据库
│   └── pom.xml                    # Maven父POM
├── ruoyiflex-elementplus-ts/      # 前端应用（Vue 3 + TypeScript + Element Plus）
│   ├── src/
│   │   ├── views/                 # 页面组件
│   │   ├── api/                   # API接口
│   │   ├── store/                 # Pinia状态管理
│   │   └── router/                # Vue Router路由
│   ├── package.json
│   └── vite.config.ts
├── RuoYi-App/                     # 移动端应用（Android）
│   ├── app/                       # Android应用主模块
│   ├── build.gradle
│   └── README.md
├── docs/                          # 项目文档
│   ├── prd.md                     # 产品需求规格说明书
│   ├── 1.项目简报/                # 项目简报
│   ├── 使用说明手册.md            # 用户手册
│   └── 开发手册.md                # 开发者手册
├── .bmad-core/                    # BMAD方法论核心文件
├── README.md                      # 项目README
└── .gitignore
```

**选择Monorepo的理由**：

1. **统一版本管理**：后端、前端、移动端在同一个Git仓库，版本同步，避免多仓库版本不一致问题
2. **简化依赖管理**：共享公共代码（如API接口定义、数据模型）更方便
3. **降低团队协作成本**：所有代码在同一个仓库，代码审查、CI/CD配置统一管理
4. **适合中小团队**：项目简报提到核心开发团队5人（后端2、前端1、Android1、测试1），Monorepo更易管理
5. **MVP快速迭代**：单仓库便于快速迭代和版本发布

**权衡**：
- 优势：版本一致、协作简单、CI/CD统一
- 劣势：仓库体积较大（尤其包含移动端代码和依赖）
- 缓解措施：使用Git LFS管理大文件（如APK、设计稿），定期清理无用分支

### 4.2 服务架构 (Service Architecture)

**决策**：**Monolith（单体应用架构）**

**架构概述**：

```
┌─────────────────────────────────────────────────────────────┐
│                        客户端层                               │
├──────────────────────┬──────────────────────────────────────┤
│   Web前端            │         Android APP                   │
│   (Vue 3 SPA)        │   (原生Android或uni-app)              │
│   静态资源部署        │   APK安装包                           │
└──────────────────────┴──────────────────────────────────────┘
                              ▲
                              │ HTTPS/REST API
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   单体应用服务层                              │
│              (Spring Boot 3 单一进程)                        │
├─────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Web层 (Spring MVC Controller)                       │   │
│  │  - RESTful API接口                                   │   │
│  │  - 参数校验、异常处理                                 │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  业务逻辑层 (Service)                                 │   │
│  │  - 系统管理模块（用户、角色、菜单、部门）              │   │
│  │  - 基础设置模块（巡检点、巡查项目、时段、周期、路线）   │   │
│  │  - 巡检任务模块（任务生成、巡检记录、停检管理）        │   │
│  │  - 通知管理模块（推送配置、消息管理）                  │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  数据访问层 (MyBatis-Flex Mapper)                     │   │
│  │  - 实体映射、SQL操作                                  │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  横切关注点 (AOP/Filter/Interceptor)                  │   │
│  │  - 认证授权 (Sa-Token)                               │   │
│  │  - 日志记录 (Logback)                                │   │
│  │  - 异常处理 (GlobalExceptionHandler)                 │   │
│  │  - 数据权限 (部门隔离)                               │   │
│  │  - 定时任务调度 (Quartz/XXL-Job)                     │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              ▲
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      数据存储层                               │
├─────────────────────────────────────────────────────────────┤
│  - 关系数据库 (PostgreSQL/MySQL/达梦/人大金仓)               │
│  - 缓存 (Redis)                                              │
│  - 文件存储 (本地文件系统/OSS对象存储)                        │
└─────────────────────────────────────────────────────────────┘
                              ▲
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      外部服务层                               │
├─────────────────────────────────────────────────────────────┤
│  - 推送服务 (个推/极光推送 或 自建推送服务器)                 │
│  - 邮件服务 (SMTP)                                           │
│  - 短信服务 (阿里大禹，可选)                                  │
└─────────────────────────────────────────────────────────────┘
```

**选择Monolith的理由**：

1. **MVP范围适配**：项目简报目标规模为500个巡检点、100条路线、50个并发用户，单体应用性能足够（NFR1）
2. **开发效率高**：基于成熟的RuoYi-Flex框架，开箱即用，无需处理微服务的分布式复杂度（如服务发现、配置中心、分布式事务）
3. **部署简单**：单一JAR包部署，Docker Compose一键启动，符合"1-2周配置上线"的快速实施要求
4. **运维成本低**：私有化部署客户无需维护复杂的微服务基础设施（Kubernetes集群、服务网格等）
5. **团队规模匹配**：5人开发团队，单体应用更易协作，无需划分微服务团队

**未来扩展路径**（Phase 2或Phase 3）**：

如果业务增长到以下规模，可考虑拆分为微服务：
- 并发用户数>500
- 巡检点数>5000
- 多租户隔离要求严格（每个租户独立数据库）
- 需要独立扩展某个模块（如任务生成模块高并发）

**微服务拆分建议**（未来参考）：
- 用户服务（认证、授权、用户管理）
- 巡检配置服务（巡检点、路线、周期管理）
- 任务服务（任务生成、任务调度）
- 记录服务（巡检记录、数据同步）
- 通知服务（推送、邮件、短信）

### 4.3 测试要求 (Testing Requirements)

**决策**：**Unit + Integration（单元测试 + 集成测试）**

**测试策略**：

```
测试金字塔 (Testing Pyramid)

    ┌─────────────────┐
    │   E2E测试        │  MVP阶段：手动测试为主（10%）
    │   (手动测试)     │  Phase 2：自动化E2E测试（Selenium/Playwright）
    └─────────────────┘
         ▲
         │
    ┌─────────────────┐
    │   集成测试        │  30%覆盖率
    │   (Integration)  │  - API接口测试（MockMvc + TestRestTemplate）
    │                  │  - 数据库集成测试（H2内存数据库）
    └─────────────────┘  - 定时任务测试
         ▲
         │
    ┌─────────────────┐
    │   单元测试        │  60%覆盖率
    │   (Unit)         │  - Service层业务逻辑测试（JUnit 5 + Mockito）
    │                  │  - Mapper层数据访问测试（MyBatis-Flex测试支持）
    └─────────────────┘  - 工具类测试
```

**1. 单元测试（Unit Testing）**

**覆盖范围**：
- Service层业务逻辑（如任务生成算法、周期计算算法、冲突解决策略）
- Mapper层数据访问（CRUD操作、复杂查询）
- 工具类（日期时间处理、数据压缩、加密解密）
- 校验逻辑（数值范围校验、时段跨天判断）

**技术栈**：
- JUnit 5（单元测试框架）
- Mockito（Mock框架，模拟依赖）
- AssertJ（断言库，流式断言）
- Spring Boot Test（Spring测试支持）

**示例**：
```java
@SpringBootTest
class TaskGenerationServiceTest {
    @Mock
    private InspectionRouteMapper routeMapper;

    @InjectMocks
    private TaskGenerationService taskGenerationService;

    @Test
    void shouldGenerateTasksForEveryNDaysCycle() {
        // Given: 配置每3天巡检周期
        InspectionCycle cycle = new InspectionCycle();
        cycle.setType("EVERY_N_DAYS");
        cycle.setIntervalDays(3);
        cycle.setStartDate(LocalDate.of(2025, 11, 1));

        // When: 生成未来10天的任务
        List<Task> tasks = taskGenerationService.generateTasks(
            cycle, LocalDate.of(2025, 11, 1), LocalDate.of(2025, 11, 10)
        );

        // Then: 应生成4个任务（11/1, 11/4, 11/7, 11/10）
        assertThat(tasks).hasSize(4);
        assertThat(tasks.get(0).getDate()).isEqualTo(LocalDate.of(2025, 11, 1));
        assertThat(tasks.get(3).getDate()).isEqualTo(LocalDate.of(2025, 11, 10));
    }
}
```

**2. 集成测试（Integration Testing）**

**覆盖范围**：
- API接口测试（RESTful API端到端测试）
- 数据库集成测试（数据库操作+事务回滚）
- 定时任务测试（任务生成定时器、推送提醒定时器）
- 文件上传下载测试（图片/视频上传、Excel导入导出）

**技术栈**：
- Spring Boot Test（@SpringBootTest完整上下文）
- MockMvc（模拟HTTP请求）
- TestRestTemplate（HTTP客户端测试）
- H2 Database（内存数据库，测试环境）
- Testcontainers（可选，Docker容器测试，真实数据库）

**示例**：
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
class InspectionPointControllerIntegrationTest {
    @Autowired
    private MockMvc mockMvc;

    @Test
    void shouldCreateInspectionPointSuccessfully() throws Exception {
        // Given: 巡检点JSON数据
        String jsonRequest = """
            {
                "code": "IP001",
                "name": "1号变压器",
                "cardId": "A1B2C3D4",
                "deptId": 100,
                "region": "A区",
                "location": "1号厂房东侧"
            }
            """;

        // When: POST /api/inspection-point
        mockMvc.perform(post("/api/inspection-point")
                .contentType(MediaType.APPLICATION_JSON)
                .content(jsonRequest))
            // Then: 返回200，包含ID
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.code").value(0))
            .andExpect(jsonPath("$.data.id").exists());
    }
}
```

**3. 端到端测试（E2E Testing）**

**MVP阶段策略**：**手动测试为主**

**原因**：
- E2E自动化测试成本高（开发工作量约2-3周）
- MVP优先保证核心功能交付，手动测试更灵活
- 5人团队有专职测试人员，手动测试效率可接受

**手动测试清单**（基于核心用户场景）：
- 场景1：管理员配置巡检路线并生成任务
- 场景2：巡检员离线巡检并同步数据
- 场景3：管理员查看巡检记录并导出Excel
- 场景4：配置停检并验证任务过滤
- 场景5：任务提醒推送到APP

**Phase 2自动化E2E测试**（可选）：
- Web端：Selenium WebDriver或Playwright
- Android端：Espresso或Appium
- 覆盖核心用户旅程（User Journey）

**4. 测试覆盖率目标**

**总体覆盖率**：≥70%（NFR20）

**分层覆盖率要求**：
- Service层：≥80%（业务逻辑核心，必须高覆盖）
- Mapper层：≥60%（数据访问层，重点测试复杂查询）
- Controller层：≥50%（API接口层，集成测试覆盖）
- 工具类：≥90%（公共工具，必须充分测试）

**测试报告工具**：
- JaCoCo（代码覆盖率报告）
- SonarQube（代码质量分析，可选）

**5. 性能测试**

**MVP阶段性能测试**：
- 并发测试：JMeter模拟50个并发用户，验证API P95响应时间≤500ms（NFR1）
- 压力测试：验证任务生成算法1分钟内完成一个月任务生成（NFR4）
- 数据同步测试：验证100条巡检记录上传时间≤5分钟（NFR3）

**Phase 2性能测试**：
- 容量测试：验证500个巡检点、100条路线、50个并发用户场景
- 稳定性测试：7×24小时压力测试，验证内存泄漏、连接池耗尽等问题

### 4.4 额外技术假设和要求 (Additional Technical Assumptions)

#### 4.4.1 后端技术栈

**核心框架**：
- **开发框架**：RuoYi-Flex 1.x（基于Spring Boot 3.2+）
  - GitHub仓库：https://gitee.com/dataprince/ruoyi-flex
  - 选择理由：开源、轻量级、基于Spring Boot 3、内置RBAC权限、MyBatis-Flex ORM、信创友好
- **Java版本**：JDK 21 LTS
  - 选择理由：长期支持版本、虚拟线程（Project Loom）提升并发性能、Record类简化数据模型
- **Spring Boot版本**：3.2+
  - 选择理由：最新稳定版、AOT编译支持、原生镜像支持（GraalVM，可选）

**ORM框架**：
- **MyBatis-Flex 1.x**
  - 选择理由：高性能、SQL灵活、支持多数据库（PostgreSQL/MySQL/达梦/人大金仓）
  - 避免使用JPA（复杂查询SQL性能较差、国产数据库兼容性差）

**权限框架**：
- **Sa-Token 1.x**
  - 选择理由：轻量级、简单易用、支持JWT、支持RBAC、文档完善
  - 避免使用Spring Security（配置复杂、学习曲线陡峭）

**定时任务**：
- **Quartz 2.x**（单机部署）或**XXL-Job 2.x**（分布式部署，可选）
  - 选择理由：Quartz简单够用（MVP单机），XXL-Job支持分布式调度和任务监控（Phase 2集群）

**缓存**：
- **Redis 7.x**
  - 用途：Session缓存、数据字典缓存、分布式锁
  - 选择理由：成熟稳定、支持持久化、客户端丰富（Jedis/Lettuce）

**日志框架**：
- **Logback 1.x**（SLF4J实现）
  - 日志格式：JSON格式（便于ELK采集分析）
  - 日志级别：开发环境DEBUG，生产环境INFO

**构建工具**：
- **Maven 3.9+**
  - 选择理由：Java标准构建工具、依赖管理成熟、与RuoYi-Flex框架匹配

#### 4.4.2 前端技术栈

**核心框架**：
- **Vue 3.x**（Composition API）
  - 选择理由：现代化、性能优秀、TypeScript支持好、生态丰富
- **TypeScript 5.x**
  - 选择理由：类型安全、代码可维护性高、与Vue 3配合良好

**UI组件库**：
- **Element Plus 2.x**
  - 选择理由：Vue 3官方推荐、组件丰富、文档完善、中后台场景成熟
  - 主题定制：调整主色调为深蓝色（#1E3A8A）

**状态管理**：
- **Pinia 2.x**
  - 选择理由：Vue 3官方推荐、TypeScript支持好、轻量级、替代Vuex

**路由**：
- **Vue Router 4.x**
  - 选择理由：Vue官方路由、动态路由支持（基于权限）

**HTTP客户端**：
- **Axios 1.x**
  - 选择理由：成熟稳定、拦截器支持（Token自动添加）、请求取消支持

**构建工具**：
- **Vite 5.x**
  - 选择理由：快速冷启动、HMR热更新、TypeScript原生支持

**包管理器**：
- **Yarn 1.x**
  - 选择理由：速度快、离线缓存、锁文件稳定

**代码规范**：
- **ESLint 8.x + Prettier 3.x**
  - 选择理由：代码风格统一、避免低级错误

#### 4.4.3 移动端技术栈

**技术选型**：**Android Native（原生开发）** 或 **uni-app（跨平台框架）**

**方案对比**：

| 对比维度 | Android Native | uni-app |
|---------|---------------|---------|
| **开发语言** | Kotlin/Java | Vue 3 + TypeScript |
| **性能** | 优秀（原生性能） | 良好（接近原生，WebView渲染） |
| **NFC支持** | 完美支持（Android NFC API） | 需原生插件（uni-nfc插件） |
| **离线存储** | 完美支持（SQLite） | 完美支持（uni-storage + SQLite） |
| **开发效率** | 中等（需学习Kotlin/Android SDK） | 高（前端技术栈复用） |
| **跨平台** | 仅Android | Android + iOS + 鸿蒙 |
| **团队技能** | 需Android开发经验 | 前端开发可快速上手 |
| **后续扩展** | 需单独开发iOS/鸿蒙 | 一套代码多端运行 |

**推荐方案**：**uni-app（跨平台框架）**

**选择理由**：
1. **开发效率高**：前端技术栈（Vue 3 + TypeScript）复用，前端开发者可直接参与移动端开发
2. **跨平台能力**：MVP阶段支持Android，Phase 2一套代码扩展到iOS和鸿蒙，无需重写
3. **NFC支持**：uni-nfc插件支持Android NFC读卡（已验证可行）
4. **离线存储**：uni-storage + SQLite插件支持离线数据存储
5. **团队技能匹配**：5人团队中前端1人+Android1人，uni-app降低Android开发门槛

**uni-app技术栈**：
- **框架版本**：uni-app Vue 3版本
- **开发工具**：HBuilderX 4.x
- **UI组件库**：uView UI 3.x（uni-app专用UI组件库）
- **本地存储**：uni-storage + uni-sqlite（SQLite插件）
- **NFC插件**：uni-nfc（第三方NFC插件）
- **网络请求**：uni.request封装Axios
- **打包**：云打包（Android APK）或本地打包（Android Studio）

**备选方案**：如果NFC插件兼容性问题严重，可退回Android Native开发

#### 4.4.4 数据库技术栈

**主数据库**：
- **PostgreSQL 14+**（推荐）或**MySQL 8.0+**
  - PostgreSQL选择理由：性能优秀、JSON支持好、全文检索强、开源社区活跃
  - MySQL选择理由：普及率高、客户熟悉度高、运维简单

**国产数据库兼容**：
- **达梦数据库DM8**
- **人大金仓KingbaseES V8**
- 兼容策略：
  - 避免使用PostgreSQL/MySQL特有语法（如PostgreSQL的JSONB、MySQL的GROUP_CONCAT）
  - 使用MyBatis-Flex的数据库方言适配
  - 提供不同数据库的SQL初始化脚本

**数据库设计原则**：
- 字段类型：数值型使用DECIMAL(10,2)、日期时间使用TIMESTAMP、文本使用VARCHAR/TEXT
- 索引策略：主键索引、外键索引、查询频繁字段索引（如卡ID、部门ID、日期范围）
- 字符集：UTF-8（支持中文）
- 时区：UTC（统一使用UTC时间存储，前端展示时转换为本地时区）

**缓存数据库**：
- **Redis 7.x**
  - 用途：Session缓存（30分钟）、数据字典缓存（1小时）、分布式锁、推送消息队列
  - 持久化：RDB + AOF混合持久化
  - 高可用：单机部署（MVP）、哨兵模式（Phase 2）

#### 4.4.5 部署和运维

**容器化**：
- **Docker 24.x + Docker Compose 2.x**
  - 用途：应用容器化、一键部署、环境隔离
  - 镜像：
    - 后端：openjdk:21-jdk-slim基础镜像
    - 前端：nginx:alpine基础镜像
    - 数据库：postgres:14或mysql:8.0
    - Redis：redis:7-alpine

**编排工具**：
- **Docker Compose**（单机部署）
  - 用途：MVP阶段快速部署、开发环境搭建
- **Kubernetes + Helm**（集群部署，可选）
  - 用途：Phase 2高可用部署、自动扩缩容

**CI/CD**：
- **Git**：版本控制（GitHub或Gitee）
- **Jenkins** 或 **GitLab CI**（可选）
  - 用途：自动化构建、自动化测试、自动化部署
  - 流程：代码提交 → 自动构建 → 单元测试 → 集成测试 → Docker镜像打包 → 部署到测试环境

**监控和日志**：
- **Prometheus + Grafana**（可选）：监控指标采集和可视化
- **ELK Stack**（Elasticsearch + Logstash + Kibana，可选）：日志采集和分析
- **MVP阶段**：使用Logback日志文件 + 简单监控脚本

**备份策略**：
- **数据库备份**：pg_dump/mysqldump定时全量备份（每日凌晨2:00）
- **增量备份**：WAL归档（PostgreSQL）或binlog备份（MySQL）
- **对象存储备份**：OSS跨区域冗余备份

#### 4.4.6 第三方服务集成

**推送服务**：
- **标准模式**：个推（getui.com）或极光推送（jpush.cn）
  - 费用：免费版（每日推送量<1000条）或付费版
- **信创模式**：Mosquitto MQTT 2.x（开源推送服务器）
  - 部署：Docker容器部署，支持完全离线运行

**对象存储**：
- **SaaS模式**：阿里云OSS、腾讯云COS、华为云OBS
- **私有化部署**：MinIO（开源对象存储，兼容S3 API）

**邮件服务**：
- **SMTP协议**：支持企业邮箱（如腾讯企业邮箱、阿里企业邮箱）
- 用途：管理员通知、告警邮件、密码重置

**短信服务**（可选）：
- **阿里大禹短信**：用于验证码、告警通知

#### 4.4.7 开发环境要求

**后端开发环境**：
- JDK 21
- Maven 3.9+
- IntelliJ IDEA 2024.x（推荐）或Eclipse
- PostgreSQL 14+ 或 MySQL 8.0+（本地开发数据库）
- Redis 7.x（本地开发缓存）
- Postman（API测试）

**前端开发环境**：
- Node.js 20.x LTS
- Yarn 1.x
- VS Code + Volar插件（Vue 3 TypeScript支持）
- Chrome DevTools（调试）

**移动端开发环境**：
- HBuilderX 4.x（uni-app开发工具）
- Android Studio 2024.x（Android打包和调试，可选）
- Android SDK 34（Android 14）
- Android模拟器或真机（支持NFC功能）

**版本控制**：
- Git 2.40+
- GitHub Desktop或命令行

#### 4.4.8 代码规范和文档

**Java代码规范**：
- 阿里巴巴Java开发手册（p3c规范）
- SonarQube代码质量检查（可选）

**前端代码规范**：
- ESLint规则：@vue/eslint-config-typescript
- Prettier格式化规则

**API文档**：
- Swagger/OpenAPI 3.0（自动生成API文档）
- Knife4j（Swagger UI增强版，中文友好）

**数据库文档**：
- PowerDesigner或MySQL Workbench生成ER图
- 数据库表结构说明（Markdown格式）

---

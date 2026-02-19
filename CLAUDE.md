# 设备巡检管理系统 (shebeixunjian)

> 最后更新：2026-02-16

## 变更记录 (Changelog)

### 2026-02-16
- 初始化项目架构文档
- 完成模块结构扫描与文档生成

---

## 项目愿景

设备巡检管理系统是一个面向中小型企业的设备运维数字化管理解决方案，通过移动端（UniApp）和Web管理端（Vue3）的协同，实现从巡检任务规划、现场执行、到数据分析的全流程闭环管理。

**核心价值**：
- 智能任务生成引擎：基于时段+周期规则自动生成巡检任务
- 离线优先设计：支持无网络环境下的巡检执行与数据同步
- NFC现场验证：防止代签代检，确保巡检真实性
- 结构化数据管理：巡查项目支持状态型、数值型、文本型
- 基于部门的RBAC权限：数据自然隔离，简单易用

---

## 架构总览

### 技术栈

**后端**：
- 框架：RuoYi-Flex (Spring Boot 3.2.5 + JDK 21)
- ORM：MyBatis-Flex 1.11.3
- 认证：Sa-Token 1.38.0
- 数据库：MySQL 8.0+ / PostgreSQL 14+（支持国产数据库）
- 任务调度：PowerJob 4.3.6
- 构建工具：Maven 3.9+

**前端（Web管理端）**：
- 框架：Vue 3 + TypeScript
- UI组件：Element Plus
- 状态管理：Pinia
- 路由：Vue Router 4.x
- 构建工具：Vite 5.x

**移动端**：
- 框架：UniApp (Vue 3)
- 平台：Android（支持NFC）
- 本地存储：SQLite
- 离线同步：自研数据同步引擎

### 部署架构

```
┌─────────────────────────────────────────────────────────────┐
│                        用户层                                 │
├──────────────────────┬──────────────────────────────────────┤
│   移动端(UniApp)      │         Web管理端(Vue3)               │
│   - NFC巡检          │   - 系统配置                           │
│   - 离线数据存储      │   - 任务生成                           │
│   - 数据同步          │   - 数据查询                           │
└──────────────────────┴──────────────────────────────────────┘
                              ▲
                              │ HTTPS/REST API
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              应用服务层 (Spring Boot)                         │
│  ┌──────────────┬──────────────┬──────────────────────────┐ │
│  │ 基础设置模块  │  巡检任务模块  │    系统管理模块           │ │
│  │ - 巡检点     │  - 任务生成   │    - 用户/角色/菜单       │ │
│  │ - 巡查项目   │  - 巡检明细   │    - 部门/字典           │ │
│  │ - 巡检周期   │  - 停检管理   │    - 日志/通知           │ │
│  │ - 巡检路线   │               │                          │ │
│  └──────────────┴──────────────┴──────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              ▲
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              数据持久层 (MySQL/PostgreSQL)                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 模块结构图

```mermaid
graph TD
    A["(根) shebeixunjian"] --> B["ruoyi-flex<br/>(后端)"];
    A --> C["RuoYi-App<br/>(移动端)"];
    A --> D["docs<br/>(文档)"];

    B --> B1["ruoyi-admin<br/>(启动入口)"];
    B --> B2["ruoyi-common<br/>(公共模块)"];
    B --> B3["ruoyi-modules<br/>(业务模块)"];
    B --> B4["ruoyi-extra<br/>(扩展模块)"];

    B3 --> B31["ruoyi-system<br/>(系统管理)"];
    B3 --> B32["ruoyi-inspection<br/>(巡检管理)"];
    B3 --> B33["ruoyi-generator<br/>(代码生成)"];
    B3 --> B34["ruoyi-job<br/>(任务调度)"];
    B3 --> B35["ruoyi-demo<br/>(示例模块)"];

    C --> C1["pages<br/>(页面)"];
    C --> C2["services<br/>(服务层)"];
    C --> C3["utils<br/>(工具类)"];
    C --> C4["api<br/>(接口)"];

    D --> D1["1.项目简报"];
    D --> D2["2.prd"];
    D --> D3["3.architecture"];
    D --> D4["4.userStory"];

    click B32 "./ruoyi-flex/ruoyi-modules/ruoyi-inspection/CLAUDE.md" "查看巡检管理模块文档"
    click C "./RuoYi-App/CLAUDE.md" "查看移动端文档"
    click D "./docs/CLAUDE.md" "查看文档目录"
```

---

## 模块索引

| 模块路径 | 职责 | 语言 | 入口文件 |
|---------|------|------|---------|
| [ruoyi-flex](./ruoyi-flex/CLAUDE.md) | 后端服务（Spring Boot） | Java | ruoyi-admin/src/main/java/com/ruoyi/RuoYiApplication.java |
| [ruoyi-flex/ruoyi-modules/ruoyi-inspection](./ruoyi-flex/ruoyi-modules/ruoyi-inspection/CLAUDE.md) | 巡检管理业务模块 | Java | - |
| [RuoYi-App](./RuoYi-App/CLAUDE.md) | 移动端（UniApp） | JavaScript/Vue | main.js |
| [docs](./docs/CLAUDE.md) | 项目文档（PRD、架构、用户故事） | Markdown | - |

---

## 运行与开发

### 后端启动

```bash
cd ruoyi-flex
mvn clean install
cd ruoyi-admin
mvn spring-boot:run
```

**环境要求**：
- JDK 21
- Maven 3.9+
- MySQL 8.0+ 或 PostgreSQL 14+
- Redis

**配置文件**：`ruoyi-admin/src/main/resources/application.yml`

### 前端启动（Web管理端）

```bash
cd ruoyiflex-elementplus-ts
yarn install
yarn dev
```

**环境要求**：
- Node.js 16+
- Yarn

### 移动端启动

```bash
cd RuoYi-App
npm install
# HBuilderX 运行到 Android 设备
```

**环境要求**：
- HBuilderX
- Android SDK（支持NFC）

---

## 测试策略

### 后端测试
- 单元测试：JUnit 5
- 集成测试：Spring Boot Test
- 覆盖率目标：核心业务逻辑 ≥ 70%

### 移动端测试
- 单元测试：Jest（部分工具类已有测试）
- 集成测试：手动测试（NFC、离线同步）
- 测试文件：`utils/*.test.js`

### 测试数据
- 测试数据库脚本：`ruoyi-flex/sql/`
- 测试用户：admin/admin123

---

## 编码规范

### Java
- 遵循阿里巴巴Java开发手册
- 使用Lombok简化代码
- Controller层使用@RestController + @RequestMapping
- Service层使用@Service + 接口实现
- Mapper层使用MyBatis-Flex注解

### JavaScript/Vue
- 遵循Vue 3 Composition API风格
- 使用ES6+语法
- 组件命名：PascalCase
- 文件命名：kebab-case
- 服务层使用Service后缀

### 数据库
- 表名：小写+下划线（如：inspection_point）
- 字段名：小写+下划线
- 主键：id（Long类型）
- 时间字段：create_time、update_time

---

## AI 使用指引

### 开发新功能
1. 阅读对应模块的 CLAUDE.md 文档
2. 查看 docs/4.userStory/ 中的用户故事
3. 参考现有代码结构（Controller-Service-Mapper三层）
4. 遵循编码规范

### 修复Bug
1. 查看 docs/10.others/ 中的bugfix文档
2. 定位问题模块（后端/移动端）
3. 参考相关Service层代码

### 数据库变更
1. 查看 docs/3.architecture/shard/database-schema/
2. 编写DDL脚本
3. 更新数据库设计文档

### 关键路径
- **巡检点管理**：`ruoyi-inspection/controller/InspectionPointController.java`
- **任务生成**：`ruoyi-inspection/service/impl/InspectionTaskServiceImpl.java`
- **NFC扫描**：`RuoYi-App/services/NfcService.js`
- **离线同步**：`RuoYi-App/services/DataSyncService.js`

---

## 常见问题

### Q1: 如何添加新的巡检周期类型？
A: 参考 `ruoyi-inspection/domain/config/` 下的周期配置类，继承 `CycleConfigJson` 并实现周期匹配逻辑。

### Q2: 移动端如何调试NFC功能？
A: 参考 `docs/10.others/nfc-debug-guide.md`，需要真机测试（模拟器不支持NFC）。

### Q3: 如何配置离线同步策略？
A: 修改 `RuoYi-App/services/DataSyncService.js` 中的同步间隔和重试策略。

### Q4: 数据库支持哪些国产数据库？
A: 支持达梦数据库、人大金仓，需要修改 `application.yml` 中的数据源配置。

---

## 相关资源

- **项目简报**：[docs/1.项目简报/设备巡检管理系统-项目简报.md](./docs/1.项目简报/设备巡检管理系统-项目简报.md)
- **架构文档**：[docs/3.architecture/architecture.md](./docs/3.architecture/architecture.md)
- **用户故事**：[docs/4.userStory/](./docs/4.userStory/)
- **RuoYi-Flex官方文档**：https://gitee.com/dataprince/ruoyi-flex

---

## 联系方式

- 项目负责人：[待补充]
- 技术支持：[待补充]
- 问题反馈：[待补充]

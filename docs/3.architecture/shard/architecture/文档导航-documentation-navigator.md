# 文档导航 (Documentation Navigator)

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

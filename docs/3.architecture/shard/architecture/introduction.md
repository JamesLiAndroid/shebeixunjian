# Introduction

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
- 集成 PowerJob 分布式任务调度
- 集成 Flowable 工作流引擎（可选）
- 集成 Spring Boot Admin 监控（可选）
- 集成 EasyRetry 重试框架（可选）

**架构决策已确定**:
- ✅ 单体应用架构（Monolith）
- ✅ Spring MVC 三层架构（Controller - Service - Mapper）
- ✅ 基于部门的数据权限隔离（MyBatis 拦截器）
- ✅ 定时任务调度（PowerJob）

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
- 集成 vform3 可视化表单构建器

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
- UI 组件: uni-ui（DCloud官方组件库）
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
- ✅ **类型丰富**: 支持数组、枚举等多种数据类型
- ✅ **全文检索**: 内置全文检索功能，支持中文分词
- ✅ **开源社区活跃**: 长期支持版本（LTS），生态成熟
- ✅ **国产数据库兼容**: 人大金仓 KingbaseES V8 基于 PostgreSQL，达梦 DM8 也支持 PostgreSQL 模式
- ✅ **多数据源友好**: 易于配置主从数据库、读写分离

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

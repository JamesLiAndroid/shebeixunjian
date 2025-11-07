# 数据库架构文档

**文档版本**: 1.0
**创建日期**: 2025-11-05
**所属项目**: 设备巡检管理系统
**数据库**: PostgreSQL 14+

---

## 概述

本文档定义了**设备巡检管理系统**的完整数据库架构，包括所有表结构、索引、触发器和初始化数据。

### 数据库设计原则

1. **数据库选型**: PostgreSQL 14+（不使用 MySQL）
2. **字符集**: UTF-8
3. **命名规范**: 下划线命名法（snake_case）
4. **主键**: 统一使用 BIGSERIAL 类型（自增长整数）
5. **时间字段**: 统一使用 TIMESTAMP 类型
6. **审计字段**: 所有业务表包含 create_time、update_time、create_by、update_by
7. **逻辑删除**: 所有业务表包含 deleted 字段（0=未删除 1=已删除），使用逻辑删除而非物理删除
8. **逻辑外键**: 不使用物理外键约束，使用逻辑外键由程序控制数据完整性
9. **索引策略**: 为常用查询字段创建索引（包括外键字段、deleted 字段）
10. **多数据源支持**: 支持主从数据库配置，实现读写分离

---

## 数据库结构总览

系统包含以下数据表，按业务域分类：

### 1. 用户权限域 (User & Permission Domain)
- `sys_tenant` - 租户表 ⭐️ 新增（MVP阶段最小化实现）
- `sys_user` - 用户表
- `sys_dept` - 部门表
- `sys_role` - 角色表
- `sys_user_role` - 用户角色关联表
- `sys_menu` - 菜单权限表
- `sys_role_menu` - 角色菜单关联表

### 2. 巡检配置域 (Inspection Configuration Domain)
- `inspection_point` - 巡检点位表
- `inspection_item` - 巡查项目表
- `inspection_time_period` - 时段定义表 ⭐️
- `inspection_time_slot` - 时段信息表 ⭐️
- `inspection_route` - 巡检路线表
- `route_point` - 路线点位关联表
- `inspection_cycle` - 巡检周期规则表 ⭐️（可复用配置）

### 3. 巡检执行域 (Inspection Execution Domain)
- `inspection_suspension` - 暂停管理表 ⭐️ 新增
- `inspection_task` - 巡检任务表
- `inspection_task_snapshot` - 任务配置快照表 ⭐️ 新增
- `inspection_record` - 巡检记录表
- `inspection_item_result` - 巡查项目结果表 ⭐️

### 4. 通知域 (Notification Domain)
- `sys_notification` - 推送通知表

---

## DDL 脚本

### 1. 用户权限域表结构

#### 1.1 sys_tenant（租户表）⭐️ MVP阶段最小化实现

```sql
-- 租户表（方案B：最小化实现）
-- 注意：MVP阶段仅创建表结构，应用配置 tenant_id=1，完整多租户功能延迟到 Phase 2 实现
CREATE TABLE sys_tenant (
    tenant_id       BIGSERIAL PRIMARY KEY,
    tenant_name     VARCHAR(100) NOT NULL COMMENT '租户名称',
    tenant_code     VARCHAR(50) UNIQUE NOT NULL COMMENT '租户编码',
    contact_name    VARCHAR(50) COMMENT '联系人姓名',
    contact_phone   VARCHAR(20) COMMENT '联系电话',
    contact_email   VARCHAR(100) COMMENT '联系邮箱',
    storage_quota   BIGINT DEFAULT 10737418240 NOT NULL COMMENT '存储配额（字节，默认10GB）',
    storage_used    BIGINT DEFAULT 0 NOT NULL COMMENT '已用存储（字节）',
    expire_date     DATE COMMENT '过期日期（可为空表示永久）',
    status          SMALLINT DEFAULT 0 NOT NULL COMMENT '状态（0=正常 1=停用 2=过期）',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by       BIGINT,
    update_by       BIGINT
);

COMMENT ON TABLE sys_tenant IS '租户表（MVP阶段最小化实现，Phase 2 完整多租户功能）';
COMMENT ON COLUMN sys_tenant.tenant_id IS '租户ID（主键）';
COMMENT ON COLUMN sys_tenant.tenant_name IS '租户名称';
COMMENT ON COLUMN sys_tenant.tenant_code IS '租户编码（唯一）';
COMMENT ON COLUMN sys_tenant.contact_name IS '联系人姓名';
COMMENT ON COLUMN sys_tenant.contact_phone IS '联系电话';
COMMENT ON COLUMN sys_tenant.contact_email IS '联系邮箱';
COMMENT ON COLUMN sys_tenant.storage_quota IS '存储配额（字节，默认10GB=10737418240字节）';
COMMENT ON COLUMN sys_tenant.storage_used IS '已用存储（字节）';
COMMENT ON COLUMN sys_tenant.expire_date IS '过期日期（可为空表示永久有效）';
COMMENT ON COLUMN sys_tenant.status IS '租户状态（0=正常 1=停用 2=过期）';
COMMENT ON COLUMN sys_tenant.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE UNIQUE INDEX uk_tenant_code ON sys_tenant(tenant_code);
CREATE INDEX idx_tenant_status ON sys_tenant(status);
CREATE INDEX idx_tenant_expire_date ON sys_tenant(expire_date);
CREATE INDEX idx_tenant_deleted ON sys_tenant(deleted);
```

**MVP阶段实现说明**:
- 表结构已创建，但应用层暂不实现完整的多租户隔离
- 在 `application.yml` 中硬编码配置 `tenant.id=1`（默认租户）
- 所有业务数据默认属于 tenant_id=1
- Phase 2 将实现完整的多租户功能（租户切换、数据隔离、租户管理后台）

#### 1.2 sys_dept（部门表）

```sql
-- 部门表
CREATE TABLE sys_dept (
    dept_id         BIGSERIAL PRIMARY KEY,
    parent_id       BIGINT DEFAULT 0 NOT NULL,
    ancestors       VARCHAR(500) DEFAULT '' NOT NULL COMMENT '祖级列表',
    dept_name       VARCHAR(50) NOT NULL COMMENT '部门名称',
    order_num       INT DEFAULT 0 NOT NULL COMMENT '显示顺序',
    leader          VARCHAR(50) COMMENT '负责人',
    phone           VARCHAR(20) COMMENT '联系电话',
    email           VARCHAR(100) COMMENT '邮箱',
    status          SMALLINT DEFAULT 0 NOT NULL COMMENT '状态（0=正常 1=停用）',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by       BIGINT,
    update_by       BIGINT
);

COMMENT ON TABLE sys_dept IS '部门表';
COMMENT ON COLUMN sys_dept.dept_id IS '部门ID（主键）';
COMMENT ON COLUMN sys_dept.parent_id IS '父部门ID（0表示顶级部门）';
COMMENT ON COLUMN sys_dept.ancestors IS '祖级列表（如：0,1,5，方便查询所有子部门）';
COMMENT ON COLUMN sys_dept.dept_name IS '部门名称';
COMMENT ON COLUMN sys_dept.order_num IS '显示顺序';
COMMENT ON COLUMN sys_dept.leader IS '负责人';
COMMENT ON COLUMN sys_dept.phone IS '联系电话';
COMMENT ON COLUMN sys_dept.email IS '邮箱';
COMMENT ON COLUMN sys_dept.status IS '状态（0=正常 1=停用）';
COMMENT ON COLUMN sys_dept.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_dept_parent_id ON sys_dept(parent_id);
CREATE INDEX idx_dept_ancestors ON sys_dept(ancestors);
CREATE INDEX idx_dept_status ON sys_dept(status);
CREATE INDEX idx_dept_deleted ON sys_dept(deleted);
```

#### 1.3 sys_user（用户表）

```sql
-- 用户表
CREATE TABLE sys_user (
    user_id         BIGSERIAL PRIMARY KEY,
    username        VARCHAR(50) UNIQUE NOT NULL COMMENT '用户名（登录账号）',
    password        VARCHAR(100) NOT NULL COMMENT '密码（BCrypt加密）',
    real_name       VARCHAR(50) NOT NULL COMMENT '姓名',
    dept_id         BIGINT NOT NULL COMMENT '所属部门ID（逻辑外键）',
    phone           VARCHAR(20) NOT NULL COMMENT '手机号',
    email           VARCHAR(100) COMMENT '邮箱',
    status          SMALLINT DEFAULT 0 NOT NULL COMMENT '状态（0=正常 1=停用）',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by       BIGINT,
    update_by       BIGINT
);

COMMENT ON TABLE sys_user IS '用户表';
COMMENT ON COLUMN sys_user.user_id IS '用户ID（主键）';
COMMENT ON COLUMN sys_user.username IS '用户名（登录账号，唯一）';
COMMENT ON COLUMN sys_user.password IS '密码（BCrypt加密存储）';
COMMENT ON COLUMN sys_user.real_name IS '真实姓名';
COMMENT ON COLUMN sys_user.dept_id IS '所属部门ID（逻辑外键）';
COMMENT ON COLUMN sys_user.phone IS '手机号';
COMMENT ON COLUMN sys_user.email IS '邮箱';
COMMENT ON COLUMN sys_user.status IS '用户状态（0=正常 1=停用）';
COMMENT ON COLUMN sys_user.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE UNIQUE INDEX uk_user_username ON sys_user(username);
CREATE INDEX idx_user_dept_id ON sys_user(dept_id);
CREATE INDEX idx_user_phone ON sys_user(phone);
CREATE INDEX idx_user_status ON sys_user(status);
CREATE INDEX idx_user_deleted ON sys_user(deleted);
```

#### 1.4 sys_role（角色表）

```sql
-- 角色表
CREATE TABLE sys_role (
    role_id         BIGSERIAL PRIMARY KEY,
    role_name       VARCHAR(50) NOT NULL COMMENT '角色名称',
    role_key        VARCHAR(50) UNIQUE NOT NULL COMMENT '角色标识（如：admin、dept_manager、inspector）',
    role_sort       INT DEFAULT 0 NOT NULL COMMENT '显示顺序',
    data_scope      SMALLINT DEFAULT 3 NOT NULL COMMENT '数据权限范围（1=全部 2=自定义 3=本部门 4=仅本人）',
    status          SMALLINT DEFAULT 0 NOT NULL COMMENT '状态（0=正常 1=停用）',
    remark          VARCHAR(500) COMMENT '备注',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by       BIGINT,
    update_by       BIGINT
);

COMMENT ON TABLE sys_role IS '角色表';
COMMENT ON COLUMN sys_role.role_id IS '角色ID（主键）';
COMMENT ON COLUMN sys_role.role_name IS '角色名称';
COMMENT ON COLUMN sys_role.role_key IS '角色标识（唯一，如：admin、dept_manager、inspector）';
COMMENT ON COLUMN sys_role.data_scope IS '数据权限范围（1=全部 2=自定义 3=本部门 4=仅本人）';
COMMENT ON COLUMN sys_role.status IS '角色状态（0=正常 1=停用）';
COMMENT ON COLUMN sys_role.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE UNIQUE INDEX uk_role_key ON sys_role(role_key);
CREATE INDEX idx_role_status ON sys_role(status);
CREATE INDEX idx_role_deleted ON sys_role(deleted);
```

#### 1.5 sys_user_role（用户角色关联表）

```sql
-- 用户角色关联表
CREATE TABLE sys_user_role (
    id              BIGSERIAL PRIMARY KEY,
    user_id         BIGINT NOT NULL COMMENT '用户ID（逻辑外键）',
    role_id         BIGINT NOT NULL COMMENT '角色ID（逻辑外键）',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',

    CONSTRAINT uk_user_role UNIQUE (user_id, role_id)
);

COMMENT ON TABLE sys_user_role IS '用户角色关联表';
COMMENT ON COLUMN sys_user_role.user_id IS '用户ID（逻辑外键）';
COMMENT ON COLUMN sys_user_role.role_id IS '角色ID（逻辑外键）';
COMMENT ON COLUMN sys_user_role.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_user_role_user_id ON sys_user_role(user_id);
CREATE INDEX idx_user_role_role_id ON sys_user_role(role_id);
CREATE INDEX idx_user_role_deleted ON sys_user_role(deleted);
```

#### 1.6 sys_menu（菜单权限表）

```sql
-- 菜单权限表
CREATE TABLE sys_menu (
    menu_id         BIGSERIAL PRIMARY KEY,
    menu_name       VARCHAR(50) NOT NULL COMMENT '菜单名称',
    parent_id       BIGINT DEFAULT 0 NOT NULL COMMENT '父菜单ID',
    order_num       INT DEFAULT 0 NOT NULL COMMENT '显示顺序',
    path            VARCHAR(200) COMMENT '路由地址',
    component       VARCHAR(200) COMMENT '组件路径',
    menu_type       CHAR(1) NOT NULL COMMENT '菜单类型（M=目录 C=菜单 F=按钮）',
    visible         SMALLINT DEFAULT 0 NOT NULL COMMENT '是否显示（0=显示 1=隐藏）',
    status          SMALLINT DEFAULT 0 NOT NULL COMMENT '状态（0=正常 1=停用）',
    perms           VARCHAR(100) COMMENT '权限标识',
    icon            VARCHAR(100) COMMENT '菜单图标',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by       BIGINT,
    update_by       BIGINT
);

COMMENT ON TABLE sys_menu IS '菜单权限表';
COMMENT ON COLUMN sys_menu.menu_id IS '菜单ID（主键）';
COMMENT ON COLUMN sys_menu.menu_name IS '菜单名称';
COMMENT ON COLUMN sys_menu.parent_id IS '父菜单ID';
COMMENT ON COLUMN sys_menu.path IS '路由地址';
COMMENT ON COLUMN sys_menu.component IS '组件路径';
COMMENT ON COLUMN sys_menu.menu_type IS '菜单类型（M=目录 C=菜单 F=按钮）';
COMMENT ON COLUMN sys_menu.perms IS '权限标识（如：system:user:list）';
COMMENT ON COLUMN sys_menu.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_menu_parent_id ON sys_menu(parent_id);
CREATE INDEX idx_menu_status ON sys_menu(status);
CREATE INDEX idx_menu_deleted ON sys_menu(deleted);
```

#### 1.7 sys_role_menu（角色菜单关联表）

```sql
-- 角色菜单关联表
CREATE TABLE sys_role_menu (
    id              BIGSERIAL PRIMARY KEY,
    role_id         BIGINT NOT NULL COMMENT '角色ID（逻辑外键）',
    menu_id         BIGINT NOT NULL COMMENT '菜单ID（逻辑外键）',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',

    CONSTRAINT uk_role_menu UNIQUE (role_id, menu_id)
);

COMMENT ON TABLE sys_role_menu IS '角色菜单关联表';
COMMENT ON COLUMN sys_role_menu.role_id IS '角色ID（逻辑外键）';
COMMENT ON COLUMN sys_role_menu.menu_id IS '菜单ID（逻辑外键）';
COMMENT ON COLUMN sys_role_menu.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_role_menu_role_id ON sys_role_menu(role_id);
CREATE INDEX idx_role_menu_menu_id ON sys_role_menu(menu_id);
CREATE INDEX idx_role_menu_deleted ON sys_role_menu(deleted);
```

---

### 2. 巡检配置域表结构

#### 2.1 inspection_point（巡检点位表）

```sql
-- 巡检点位表
CREATE TABLE inspection_point (
    point_id        BIGSERIAL PRIMARY KEY,
    point_name      VARCHAR(100) NOT NULL COMMENT '点位名称',
    point_code      VARCHAR(50) UNIQUE NOT NULL COMMENT '点位编号（唯一）',
    dept_id         BIGINT NOT NULL COMMENT '所属部门ID（逻辑外键）',
    nfc_uid         VARCHAR(50) UNIQUE NOT NULL COMMENT 'NFC卡片UID（唯一）',
    location        VARCHAR(200) NOT NULL COMMENT '位置描述',
    status          SMALLINT DEFAULT 0 NOT NULL COMMENT '状态（0=正常 1=停用）',
    lock_count      INT DEFAULT 0 NOT NULL COMMENT '锁定计数（有未完成任务时>0）',
    version         BIGINT DEFAULT 1 NOT NULL COMMENT '版本号（乐观锁）',
    remark          VARCHAR(500) COMMENT '备注',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by       BIGINT,
    update_by       BIGINT
);

COMMENT ON TABLE inspection_point IS '巡检点位表';
COMMENT ON COLUMN inspection_point.point_id IS '点位ID（主键）';
COMMENT ON COLUMN inspection_point.point_name IS '点位名称';
COMMENT ON COLUMN inspection_point.point_code IS '点位编号（唯一）';
COMMENT ON COLUMN inspection_point.dept_id IS '所属部门ID（逻辑外键）';
COMMENT ON COLUMN inspection_point.nfc_uid IS 'NFC卡片UID（唯一，用于巡检签到）';
COMMENT ON COLUMN inspection_point.location IS '点位位置描述';
COMMENT ON COLUMN inspection_point.status IS '点位状态（0=正常 1=停用）';
COMMENT ON COLUMN inspection_point.lock_count IS '锁定计数（有未完成任务时>0，禁止修改）';
COMMENT ON COLUMN inspection_point.version IS '版本号（乐观锁，MyBatis-Flex @Version）';
COMMENT ON COLUMN inspection_point.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE UNIQUE INDEX uk_point_code ON inspection_point(point_code);
CREATE UNIQUE INDEX uk_point_nfc_uid ON inspection_point(nfc_uid);
CREATE INDEX idx_point_dept_id ON inspection_point(dept_id);
CREATE INDEX idx_point_status ON inspection_point(status);
CREATE INDEX idx_point_lock_count ON inspection_point(lock_count);
CREATE INDEX idx_point_deleted ON inspection_point(deleted);
```

#### 2.2 inspection_item（巡查项目表）

```sql
-- 巡查项目表
CREATE TABLE inspection_item (
    item_id         BIGSERIAL PRIMARY KEY,
    point_id        BIGINT NOT NULL COMMENT '所属点位ID（逻辑外键）',
    item_name       VARCHAR(100) NOT NULL COMMENT '项目名称',
    item_type       VARCHAR(20) NOT NULL COMMENT '项目类型（status=状态型 numeric=数值型 text=文本型）',
    min_value       DECIMAL(10, 2) COMMENT '最小值（仅数值型使用）',
    max_value       DECIMAL(10, 2) COMMENT '最大值（仅数值型使用）',
    unit            VARCHAR(20) COMMENT '单位（仅数值型使用，如：℃、kPa、V）',
    options         VARCHAR(200) COMMENT '可选项（仅状态型使用，逗号分隔，如：正常,异常）',
    required        SMALLINT DEFAULT 1 NOT NULL COMMENT '是否必填（0=否 1=是）',
    order_num       INT DEFAULT 0 NOT NULL COMMENT '排序号',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,

    CONSTRAINT chk_item_type CHECK (item_type IN ('status', 'numeric', 'text'))
);

COMMENT ON TABLE inspection_item IS '巡查项目表';
COMMENT ON COLUMN inspection_item.item_id IS '项目ID（主键）';
COMMENT ON COLUMN inspection_item.point_id IS '所属点位ID（逻辑外键）';
COMMENT ON COLUMN inspection_item.item_name IS '项目名称';
COMMENT ON COLUMN inspection_item.item_type IS '项目类型（status/numeric/text）';
COMMENT ON COLUMN inspection_item.min_value IS '最小值（仅数值型使用）';
COMMENT ON COLUMN inspection_item.max_value IS '最大值（仅数值型使用）';
COMMENT ON COLUMN inspection_item.unit IS '单位（仅数值型使用）';
COMMENT ON COLUMN inspection_item.options IS '可选项（仅状态型使用，逗号分隔）';
COMMENT ON COLUMN inspection_item.required IS '是否必填（0=否 1=是）';
COMMENT ON COLUMN inspection_item.order_num IS '排序号';
COMMENT ON COLUMN inspection_item.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_item_point_id ON inspection_item(point_id);
CREATE INDEX idx_item_type ON inspection_item(item_type);
CREATE INDEX idx_item_order_num ON inspection_item(order_num);
CREATE INDEX idx_item_deleted ON inspection_item(deleted);
```

#### 2.3 inspection_time_period（时段定义表）

```sql
-- 时段定义表
CREATE TABLE inspection_time_period (
    period_id       BIGSERIAL PRIMARY KEY,
    period_name     VARCHAR(100) NOT NULL COMMENT '时段名称（如：早中晚三班）',
    period_category VARCHAR(50) NOT NULL COMMENT '时段类别（THREE_SHIFT、TWO_SHIFT、FULL_DAY、SINGLE_SHIFT）',
    version         BIGINT DEFAULT 1 NOT NULL COMMENT '版本号（乐观锁）',
    remark          VARCHAR(500) COMMENT '备注',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by       BIGINT,
    update_by       BIGINT
);

COMMENT ON TABLE inspection_time_period IS '时段定义表';
COMMENT ON COLUMN inspection_time_period.period_id IS '时段定义ID（主键）';
COMMENT ON COLUMN inspection_time_period.period_name IS '时段名称';
COMMENT ON COLUMN inspection_time_period.period_category IS '时段类别（数据字典）';
COMMENT ON COLUMN inspection_time_period.version IS '版本号（乐观锁，MyBatis-Flex @Version）';
COMMENT ON COLUMN inspection_time_period.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_period_category ON inspection_time_period(period_category);
CREATE INDEX idx_period_deleted ON inspection_time_period(deleted);
```

#### 2.4 inspection_time_slot（时段信息表）

```sql
-- 时段信息表
CREATE TABLE inspection_time_slot (
    slot_id         BIGSERIAL PRIMARY KEY,
    period_id       BIGINT NOT NULL COMMENT '所属时段定义ID（逻辑外键）',
    start_time      VARCHAR(5) NOT NULL COMMENT '开始时间（HH:mm，如：08:00）',
    end_time        VARCHAR(5) NOT NULL COMMENT '结束时间（HH:mm，如：16:00）',
    order_num       INT DEFAULT 0 NOT NULL COMMENT '顺序号',
    is_cross_day    SMALLINT DEFAULT 0 NOT NULL COMMENT '是否跨天（0=不跨天 1=跨天）',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,

    CONSTRAINT chk_slot_cross_day CHECK (is_cross_day IN (0, 1))
);

COMMENT ON TABLE inspection_time_slot IS '时段信息表';
COMMENT ON COLUMN inspection_time_slot.slot_id IS '时段信息ID（主键）';
COMMENT ON COLUMN inspection_time_slot.period_id IS '所属时段定义ID（逻辑外键）';
COMMENT ON COLUMN inspection_time_slot.start_time IS '开始时间（HH:mm格式）';
COMMENT ON COLUMN inspection_time_slot.end_time IS '结束时间（HH:mm格式）';
COMMENT ON COLUMN inspection_time_slot.order_num IS '顺序号（同一时段定义内唯一）';
COMMENT ON COLUMN inspection_time_slot.is_cross_day IS '是否跨天（0=不跨天 1=跨天，如：22:00-06:00）';
COMMENT ON COLUMN inspection_time_slot.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_slot_period_id ON inspection_time_slot(period_id);
CREATE INDEX idx_slot_order_num ON inspection_time_slot(order_num);
CREATE INDEX idx_slot_deleted ON inspection_time_slot(deleted);
```

#### 2.5 inspection_route（巡检路线表）

```sql
-- 巡检路线表
CREATE TABLE inspection_route (
    route_id        BIGSERIAL PRIMARY KEY,
    route_name      VARCHAR(100) NOT NULL COMMENT '路线名称',
    route_code      VARCHAR(50) UNIQUE NOT NULL COMMENT '路线编号（唯一）',
    dept_id         BIGINT NOT NULL COMMENT '所属部门ID（逻辑外键）',
    period_id       BIGINT COMMENT '关联时段定义ID（逻辑外键，可为空）',
    cycle_id        BIGINT COMMENT '关联周期规则ID（逻辑外键，可为空）',
    status          SMALLINT DEFAULT 0 NOT NULL COMMENT '状态（0=正常 1=停用）',
    lock_count      INT DEFAULT 0 NOT NULL COMMENT '锁定计数（有未完成任务时>0）',
    version         BIGINT DEFAULT 1 NOT NULL COMMENT '版本号（乐观锁）',
    remark          VARCHAR(500) COMMENT '备注',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by       BIGINT,
    update_by       BIGINT
);

COMMENT ON TABLE inspection_route IS '巡检路线表';
COMMENT ON COLUMN inspection_route.route_id IS '路线ID（主键）';
COMMENT ON COLUMN inspection_route.route_name IS '路线名称';
COMMENT ON COLUMN inspection_route.route_code IS '路线编号（唯一）';
COMMENT ON COLUMN inspection_route.dept_id IS '所属部门ID（逻辑外键）';
COMMENT ON COLUMN inspection_route.period_id IS '关联时段定义ID（逻辑外键，可为空，表示不限定时段）';
COMMENT ON COLUMN inspection_route.cycle_id IS '关联周期规则ID（逻辑外键，可为空，表示不自动生成任务）';
COMMENT ON COLUMN inspection_route.status IS '路线状态（0=正常 1=停用）';
COMMENT ON COLUMN inspection_route.lock_count IS '锁定计数（有未完成任务时>0，禁止修改）';
COMMENT ON COLUMN inspection_route.version IS '版本号（乐观锁，MyBatis-Flex @Version）';
COMMENT ON COLUMN inspection_route.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE UNIQUE INDEX uk_route_code ON inspection_route(route_code);
CREATE INDEX idx_route_dept_id ON inspection_route(dept_id);
CREATE INDEX idx_route_period_id ON inspection_route(period_id);
CREATE INDEX idx_route_cycle_id ON inspection_route(cycle_id);
CREATE INDEX idx_route_status ON inspection_route(status);
CREATE INDEX idx_route_lock_count ON inspection_route(lock_count);
CREATE INDEX idx_route_deleted ON inspection_route(deleted);
```

#### 2.6 route_point（路线点位关联表）

```sql
-- 路线点位关联表
CREATE TABLE route_point (
    id              BIGSERIAL PRIMARY KEY,
    route_id        BIGINT NOT NULL COMMENT '路线ID（逻辑外键）',
    point_id        BIGINT NOT NULL COMMENT '点位ID（逻辑外键）',
    order_num       INT NOT NULL COMMENT '点位顺序（从1开始）',
    deleted         SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',

    CONSTRAINT uk_route_point UNIQUE (route_id, point_id)
);

COMMENT ON TABLE route_point IS '路线点位关联表';
COMMENT ON COLUMN route_point.route_id IS '路线ID（逻辑外键）';
COMMENT ON COLUMN route_point.point_id IS '点位ID（逻辑外键）';
COMMENT ON COLUMN route_point.order_num IS '点位顺序（从1开始）';
COMMENT ON COLUMN route_point.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_route_point_route_id ON route_point(route_id);
CREATE INDEX idx_route_point_point_id ON route_point(point_id);
CREATE INDEX idx_route_point_order_num ON route_point(order_num);
CREATE INDEX idx_route_point_deleted ON route_point(deleted);
```

#### 2.7 inspection_cycle（巡检周期规则表）⭐️ 可复用配置

```sql
-- 巡检周期规则表（可复用配置）
CREATE TABLE inspection_cycle (
    cycle_id                BIGSERIAL PRIMARY KEY,
    cycle_name              VARCHAR(100) NOT NULL COMMENT '周期名称',
    cycle_type              VARCHAR(20) NOT NULL COMMENT '周期类型（daily/weekly/monthly/temporary/specific）',
    interval                INT COMMENT '间隔数（daily/weekly/monthly使用）',
    weekdays                VARCHAR(20) COMMENT '星期几（weekly使用，逗号分隔，如：1,3,5）',
    month_days              VARCHAR(100) COMMENT '每月几号（monthly使用，逗号分隔，如：1,15）',
    specific_dates          VARCHAR(500) COMMENT '指定日期列表（specific使用，逗号分隔）',
    start_date              DATE COMMENT '开始日期（temporary使用）',
    end_date                DATE COMMENT '结束日期（temporary使用）',
    effective_start_date    DATE NOT NULL COMMENT '生效开始日期',
    effective_end_date      DATE COMMENT '生效结束日期（可为空，表示长期有效）',
    assigned_inspector_id   BIGINT COMMENT '指定巡检员ID（逻辑外键，可为空）',
    status                  SMALLINT DEFAULT 0 NOT NULL COMMENT '状态（0=正常 1=停用）',
    version                 BIGINT DEFAULT 1 NOT NULL COMMENT '版本号（乐观锁）',
    deleted                 SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time             TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time             TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by               BIGINT,
    update_by               BIGINT,

    CONSTRAINT chk_cycle_type CHECK (cycle_type IN ('daily', 'weekly', 'monthly', 'temporary', 'specific'))
);

COMMENT ON TABLE inspection_cycle IS '巡检周期规则表（可复用配置，多条路线可引用同一周期）';
COMMENT ON COLUMN inspection_cycle.cycle_id IS '周期ID（主键）';
COMMENT ON COLUMN inspection_cycle.cycle_name IS '周期名称';
COMMENT ON COLUMN inspection_cycle.cycle_type IS '周期类型（daily/weekly/monthly/temporary/specific）';
COMMENT ON COLUMN inspection_cycle.interval IS '间隔数（表示每几天/周/月）';
COMMENT ON COLUMN inspection_cycle.weekdays IS '星期几（weekly使用，逗号分隔）';
COMMENT ON COLUMN inspection_cycle.month_days IS '每月几号（monthly使用，逗号分隔）';
COMMENT ON COLUMN inspection_cycle.specific_dates IS '指定日期列表（specific使用，逗号分隔）';
COMMENT ON COLUMN inspection_cycle.start_date IS '开始日期（temporary使用）';
COMMENT ON COLUMN inspection_cycle.end_date IS '结束日期（temporary使用）';
COMMENT ON COLUMN inspection_cycle.effective_start_date IS '生效开始日期';
COMMENT ON COLUMN inspection_cycle.effective_end_date IS '生效结束日期（可为空，表示长期有效）';
COMMENT ON COLUMN inspection_cycle.assigned_inspector_id IS '指定巡检员ID（逻辑外键，可为空）';
COMMENT ON COLUMN inspection_cycle.status IS '周期状态（0=正常 1=停用）';
COMMENT ON COLUMN inspection_cycle.version IS '版本号（乐观锁，MyBatis-Flex @Version）';
COMMENT ON COLUMN inspection_cycle.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_cycle_type ON inspection_cycle(cycle_type);
CREATE INDEX idx_cycle_status ON inspection_cycle(status);
CREATE INDEX idx_cycle_inspector_id ON inspection_cycle(assigned_inspector_id);
CREATE INDEX idx_cycle_effective_dates ON inspection_cycle(effective_start_date, effective_end_date);
CREATE INDEX idx_cycle_deleted ON inspection_cycle(deleted);
```

---

### 3. 巡检执行域表结构

#### 3.1 inspection_suspension（暂停管理表）⭐️ 新增

```sql
-- 暂停管理表
CREATE TABLE inspection_suspension (
    suspension_id       BIGSERIAL PRIMARY KEY,
    suspension_type     VARCHAR(20) NOT NULL COMMENT '暂停类型（point=点位暂停 route=路线暂停）',
    point_id            BIGINT COMMENT '关联点位ID（逻辑外键，暂停类型为point时使用）',
    route_id            BIGINT COMMENT '关联路线ID（逻辑外键，暂停类型为route时使用）',
    dept_id             BIGINT NOT NULL COMMENT '所属部门ID（逻辑外键）',
    suspension_reason   VARCHAR(500) NOT NULL COMMENT '暂停理由',
    start_time          TIMESTAMP NOT NULL COMMENT '暂停开始时间',
    estimated_end_time  TIMESTAMP COMMENT '预计结束时间（可为空）',
    actual_end_time     TIMESTAMP COMMENT '实际结束时间',
    status              SMALLINT DEFAULT 0 NOT NULL COMMENT '暂停状态（0=暂停中 1=已恢复 2=已取消）',
    recovery_note       VARCHAR(500) COMMENT '恢复备注',
    deleted             SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time         TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time         TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by           BIGINT,
    update_by           BIGINT,

    CONSTRAINT chk_suspension_type CHECK (suspension_type IN ('point', 'route')),
    CONSTRAINT chk_suspension_status CHECK (status IN (0, 1, 2))
);

COMMENT ON TABLE inspection_suspension IS '暂停管理表（点位或路线暂停）';
COMMENT ON COLUMN inspection_suspension.suspension_id IS '暂停单ID（主键）';
COMMENT ON COLUMN inspection_suspension.suspension_type IS '暂停类型（point=点位暂停 route=路线暂停）';
COMMENT ON COLUMN inspection_suspension.point_id IS '关联点位ID（逻辑外键，暂停类型为point时使用）';
COMMENT ON COLUMN inspection_suspension.route_id IS '关联路线ID（逻辑外键，暂停类型为route时使用）';
COMMENT ON COLUMN inspection_suspension.dept_id IS '所属部门ID（逻辑外键）';
COMMENT ON COLUMN inspection_suspension.suspension_reason IS '暂停理由';
COMMENT ON COLUMN inspection_suspension.start_time IS '暂停开始时间';
COMMENT ON COLUMN inspection_suspension.estimated_end_time IS '预计结束时间（可为空表示长期暂停）';
COMMENT ON COLUMN inspection_suspension.actual_end_time IS '实际结束时间（恢复时填写）';
COMMENT ON COLUMN inspection_suspension.status IS '暂停状态（0=暂停中 1=已恢复 2=已取消）';
COMMENT ON COLUMN inspection_suspension.recovery_note IS '恢复备注';
COMMENT ON COLUMN inspection_suspension.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_suspension_type ON inspection_suspension(suspension_type);
CREATE INDEX idx_suspension_point_id ON inspection_suspension(point_id);
CREATE INDEX idx_suspension_route_id ON inspection_suspension(route_id);
CREATE INDEX idx_suspension_dept_id ON inspection_suspension(dept_id);
CREATE INDEX idx_suspension_status ON inspection_suspension(status);
CREATE INDEX idx_suspension_time ON inspection_suspension(start_time, estimated_end_time);
CREATE INDEX idx_suspension_deleted ON inspection_suspension(deleted);
```

**业务逻辑说明**:
- **点位暂停**: suspension_type='point'，填写 point_id，表示该点位在暂停期间不生成任务
- **路线暂停**: suspension_type='route'，填写 route_id，表示该路线在暂停期间不生成任务
- **暂停期间判断**: 任务生成引擎在生成任务时，检查该点位/路线是否有状态为"暂停中"(status=0)的暂停单，如果有则跳过任务生成
- **自动恢复**: 可通过定时任务检查 estimated_end_time，自动将已到期的暂停单状态更新为"已恢复"(status=1)
- **手动恢复**: 管理员可手动设置 actual_end_time 和 recovery_note，将状态更新为"已恢复"

#### 3.2 inspection_task（巡检任务表）

```sql
-- 巡检任务表
CREATE TABLE inspection_task (
    task_id                 BIGSERIAL PRIMARY KEY,
    cycle_id                BIGINT NOT NULL COMMENT '关联周期ID（逻辑外键）',
    route_id                BIGINT NOT NULL COMMENT '关联路线ID（逻辑外键）',
    task_date               DATE NOT NULL COMMENT '任务日期',
    slot_id                 BIGINT COMMENT '关联时段信息ID（逻辑外键，可为空，表示不限定时段）',
    assigned_inspector_id   BIGINT COMMENT '分配巡检员ID（逻辑外键，可为空，表示未分配）',
    task_status             SMALLINT DEFAULT 0 NOT NULL COMMENT '任务状态（0=待执行 1=执行中 2=已完成 3=已跳检 4=已过期）',
    start_time              TIMESTAMP COMMENT '开始时间',
    complete_time           TIMESTAMP COMMENT '完成时间',
    skip_reason             VARCHAR(500) COMMENT '跳检理由',
    skip_time               TIMESTAMP COMMENT '跳检时间',
    deleted                 SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time             TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time             TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by               BIGINT,

    CONSTRAINT chk_task_status CHECK (task_status IN (0, 1, 2, 3, 4))
);

COMMENT ON TABLE inspection_task IS '巡检任务表';
COMMENT ON COLUMN inspection_task.task_id IS '任务ID（主键）';
COMMENT ON COLUMN inspection_task.cycle_id IS '关联周期ID（逻辑外键）';
COMMENT ON COLUMN inspection_task.route_id IS '关联路线ID（逻辑外键）';
COMMENT ON COLUMN inspection_task.task_date IS '任务日期';
COMMENT ON COLUMN inspection_task.slot_id IS '关联时段信息ID（逻辑外键，可为空，表示不限定时段）';
COMMENT ON COLUMN inspection_task.assigned_inspector_id IS '分配巡检员ID（逻辑外键，可为空）';
COMMENT ON COLUMN inspection_task.task_status IS '任务状态（0=待执行 1=执行中 2=已完成 3=已跳检 4=已过期）';
COMMENT ON COLUMN inspection_task.start_time IS '开始时间（巡检员开始执行时）';
COMMENT ON COLUMN inspection_task.complete_time IS '完成时间（巡检员完成执行时）';
COMMENT ON COLUMN inspection_task.skip_reason IS '跳检理由';
COMMENT ON COLUMN inspection_task.skip_time IS '跳检时间';
COMMENT ON COLUMN inspection_task.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_task_cycle_id ON inspection_task(cycle_id);
CREATE INDEX idx_task_route_id ON inspection_task(route_id);
CREATE INDEX idx_task_date ON inspection_task(task_date);
CREATE INDEX idx_task_slot_id ON inspection_task(slot_id);
CREATE INDEX idx_task_inspector_id ON inspection_task(assigned_inspector_id);
CREATE INDEX idx_task_status ON inspection_task(task_status);
CREATE INDEX idx_task_date_status ON inspection_task(task_date, task_status);
CREATE INDEX idx_task_deleted ON inspection_task(deleted);
```

#### 3.3 inspection_task_snapshot（任务配置快照表）⭐️ 新增

```sql
-- 任务配置快照表
CREATE TABLE inspection_task_snapshot (
    snapshot_id         BIGSERIAL PRIMARY KEY,
    task_id             BIGINT UNIQUE NOT NULL COMMENT '关联任务ID（逻辑外键，一对一）',
    route_snapshot      JSONB NOT NULL COMMENT '路线配置快照',
    points_snapshot     JSONB NOT NULL COMMENT '点位列表快照（按顺序）',
    time_period_snapshot JSONB COMMENT '时段配置快照（可为空）',
    cycle_snapshot      JSONB NOT NULL COMMENT '周期规则快照',
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    deleted             SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）'
);

COMMENT ON TABLE inspection_task_snapshot IS '任务配置快照表（任务生成时保存配置快照）';
COMMENT ON COLUMN inspection_task_snapshot.snapshot_id IS '快照ID（主键）';
COMMENT ON COLUMN inspection_task_snapshot.task_id IS '关联任务ID（逻辑外键，一对一关系）';
COMMENT ON COLUMN inspection_task_snapshot.route_snapshot IS '路线配置快照（JSONB格式）';
COMMENT ON COLUMN inspection_task_snapshot.points_snapshot IS '点位列表快照（JSONB数组，按顺序，包含巡查项目）';
COMMENT ON COLUMN inspection_task_snapshot.time_period_snapshot IS '时段配置快照（JSONB格式，可为空）';
COMMENT ON COLUMN inspection_task_snapshot.cycle_snapshot IS '周期规则快照（JSONB格式）';
COMMENT ON COLUMN inspection_task_snapshot.created_at IS '创建时间（快照创建时间）';
COMMENT ON COLUMN inspection_task_snapshot.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE UNIQUE INDEX uk_snapshot_task_id ON inspection_task_snapshot(task_id);
CREATE INDEX idx_snapshot_created_at ON inspection_task_snapshot(created_at);
CREATE INDEX idx_snapshot_deleted ON inspection_task_snapshot(deleted);
```

**快照数据结构示例**:

```json
// route_snapshot
{
  "routeId": 1,
  "routeName": "生产车间巡检路线",
  "routeCode": "ROUTE001",
  "deptId": 2
}

// points_snapshot (数组)
[
  {
    "pointId": 1,
    "pointName": "点位1",
    "pointCode": "P001",
    "nfcUid": "04:AB:CD:EF",
    "location": "一楼车间",
    "orderNum": 1,
    "inspectionItems": [
      {
        "itemId": 1,
        "itemName": "设备运行状态",
        "itemType": "status",
        "options": "正常,异常",
        "required": 1,
        "orderNum": 1
      }
    ]
  }
]

// time_period_snapshot
{
  "periodId": 1,
  "periodName": "早中晚三班",
  "timeSlots": [
    {"slotId": 1, "startTime": "08:00", "endTime": "16:00", "isCrossDay": 0}
  ]
}

// cycle_snapshot
{
  "cycleId": 1,
  "cycleName": "每3天一次",
  "cycleType": "daily",
  "interval": 3,
  "effectiveStartDate": "2025-01-01"
}
```

**业务逻辑说明**:
- **快照创建时机**: 任务生成引擎在创建任务时，同时创建配置快照
- **快照用途**: 移动端下载任务时获取快照数据，确保巡检时使用的配置与任务生成时一致
- **配置修改隔离**: 后续对路线、点位、巡查项目的配置修改不会影响已生成的任务
- **快照删除**: 任务删除时级联删除对应的快照记录

#### 3.4 inspection_record（巡检记录表）

```sql
-- 巡检记录表
CREATE TABLE inspection_record (
    record_id           BIGSERIAL PRIMARY KEY,
    task_id             BIGINT NOT NULL COMMENT '关联任务ID（逻辑外键）',
    point_id            BIGINT NOT NULL COMMENT '关联点位ID（逻辑外键）',
    inspector_id        BIGINT NOT NULL COMMENT '巡检员ID（逻辑外键）',
    verification_method VARCHAR(20) DEFAULT 'NFC' NOT NULL COMMENT '验证方式（NFC=NFC验证 QRCODE=二维码验证）', -- ⭐ 新增
    nfc_uid             VARCHAR(50) COMMENT 'NFC签到UID（NFC模式时使用）', -- ⭐ 改为可选
    qrcode_content      TEXT COMMENT '二维码原始内容（二维码模式时使用，JSON字符串，用于追溯）', -- ⭐ 新增
    inspection_time     TIMESTAMP NOT NULL COMMENT '巡检时间',
    image_urls          TEXT COMMENT '图片附件列表（逗号分隔URL）',
    video_urls          TEXT COMMENT '视频附件列表（逗号分隔URL）',
    remark              VARCHAR(500) COMMENT '备注',
    longitude           DECIMAL(10, 6) COMMENT 'GPS经度',
    latitude            DECIMAL(10, 6) COMMENT 'GPS纬度',
    sync_status         SMALLINT DEFAULT 1 NOT NULL COMMENT '同步状态（0=未同步 1=已同步）',
    deleted             SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time         TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time         TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,

    CONSTRAINT chk_record_sync_status CHECK (sync_status IN (0, 1)),
    CONSTRAINT chk_record_verification_method CHECK (verification_method IN ('NFC', 'QRCODE')) -- ⭐ 新增约束
);

COMMENT ON TABLE inspection_record IS '巡检记录表';
COMMENT ON COLUMN inspection_record.record_id IS '记录ID（主键）';
COMMENT ON COLUMN inspection_record.task_id IS '关联任务ID（逻辑外键）';
COMMENT ON COLUMN inspection_record.point_id IS '关联点位ID（逻辑外键）';
COMMENT ON COLUMN inspection_record.inspector_id IS '巡检员ID（逻辑外键）';
COMMENT ON COLUMN inspection_record.verification_method IS '验证方式（NFC=NFC验证 QRCODE=二维码验证）'; -- ⭐ 新增
COMMENT ON COLUMN inspection_record.nfc_uid IS 'NFC签到UID（NFC模式时使用，验证巡检真实性）'; -- ⭐ 更新
COMMENT ON COLUMN inspection_record.qrcode_content IS '二维码原始内容（二维码模式时使用，JSON字符串，用于追溯）'; -- ⭐ 新增
COMMENT ON COLUMN inspection_record.inspection_time IS '巡检时间';
COMMENT ON COLUMN inspection_record.image_urls IS '图片附件列表（逗号分隔URL）';
COMMENT ON COLUMN inspection_record.video_urls IS '视频附件列表（逗号分隔URL）';
COMMENT ON COLUMN inspection_record.remark IS '备注';
COMMENT ON COLUMN inspection_record.longitude IS 'GPS经度';
COMMENT ON COLUMN inspection_record.latitude IS 'GPS纬度';
COMMENT ON COLUMN inspection_record.sync_status IS '同步状态（0=未同步 1=已同步，用于离线数据）';
COMMENT ON COLUMN inspection_record.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_record_task_id ON inspection_record(task_id);
CREATE INDEX idx_record_point_id ON inspection_record(point_id);
CREATE INDEX idx_record_inspector_id ON inspection_record(inspector_id);
CREATE INDEX idx_record_inspection_time ON inspection_record(inspection_time);
CREATE INDEX idx_record_sync_status ON inspection_record(sync_status);
CREATE INDEX idx_record_verification_method ON inspection_record(verification_method); -- ⭐ 新增索引
CREATE INDEX idx_record_deleted ON inspection_record(deleted);
```

#### 3.5 inspection_item_result（巡查项目结果表）⭐️

```sql
-- 巡查项目结果表
CREATE TABLE inspection_item_result (
    result_id           BIGSERIAL PRIMARY KEY,
    record_id           BIGINT NOT NULL COMMENT '关联记录ID（逻辑外键）',
    item_id             BIGINT NOT NULL COMMENT '巡查项目ID（逻辑外键）',
    item_name           VARCHAR(100) NOT NULL COMMENT '巡查项目名称',
    item_type           VARCHAR(20) NOT NULL COMMENT '项目类型（status/numeric/text）',
    actual_value        VARCHAR(200) NOT NULL COMMENT '实际值',
    is_abnormal         SMALLINT DEFAULT 0 NOT NULL COMMENT '是否异常（0=正常 1=异常）',
    abnormal_remark     VARCHAR(500) COMMENT '异常说明',
    deleted             SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time         TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time         TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,

    CONSTRAINT chk_result_type CHECK (item_type IN ('status', 'numeric', 'text')),
    CONSTRAINT chk_result_abnormal CHECK (is_abnormal IN (0, 1))
);

COMMENT ON TABLE inspection_item_result IS '巡查项目结果表';
COMMENT ON COLUMN inspection_item_result.result_id IS '结果ID（主键）';
COMMENT ON COLUMN inspection_item_result.record_id IS '关联记录ID（逻辑外键）';
COMMENT ON COLUMN inspection_item_result.item_id IS '巡查项目ID（逻辑外键）';
COMMENT ON COLUMN inspection_item_result.item_name IS '巡查项目名称（冗余字段，便于查询）';
COMMENT ON COLUMN inspection_item_result.item_type IS '项目类型（status/numeric/text）';
COMMENT ON COLUMN inspection_item_result.actual_value IS '实际值';
COMMENT ON COLUMN inspection_item_result.is_abnormal IS '是否异常（0=正常 1=异常）';
COMMENT ON COLUMN inspection_item_result.abnormal_remark IS '异常说明';
COMMENT ON COLUMN inspection_item_result.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_result_record_id ON inspection_item_result(record_id);
CREATE INDEX idx_result_item_id ON inspection_item_result(item_id);
CREATE INDEX idx_result_item_type ON inspection_item_result(item_type);
CREATE INDEX idx_result_abnormal ON inspection_item_result(is_abnormal);
CREATE INDEX idx_result_create_time ON inspection_item_result(create_time);
CREATE INDEX idx_result_deleted ON inspection_item_result(deleted);
```

---

### 4. 通知域表结构

#### 4.1 sys_notification（推送通知表）

```sql
-- 推送通知表
CREATE TABLE sys_notification (
    notification_id     BIGSERIAL PRIMARY KEY,
    notification_type   VARCHAR(50) NOT NULL COMMENT '通知类型（task_reminder/abnormal_alert/system）',
    user_id             BIGINT NOT NULL COMMENT '接收用户ID（逻辑外键）',
    title               VARCHAR(200) NOT NULL COMMENT '通知标题',
    content             TEXT NOT NULL COMMENT '通知内容',
    related_task_id     BIGINT COMMENT '关联任务ID（逻辑外键，type=task_reminder时使用）',
    related_record_id   BIGINT COMMENT '关联记录ID（逻辑外键，type=abnormal_alert时使用）',
    push_status         SMALLINT DEFAULT 0 NOT NULL COMMENT '推送状态（0=待推送 1=已推送 2=推送失败）',
    push_time           TIMESTAMP COMMENT '推送时间',
    read_status         SMALLINT DEFAULT 0 NOT NULL COMMENT '已读状态（0=未读 1=已读）',
    read_time           TIMESTAMP COMMENT '已读时间',
    deleted             SMALLINT DEFAULT 0 NOT NULL COMMENT '删除标记（0=未删除 1=已删除）',
    create_time         TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time         TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,

    CONSTRAINT chk_notification_type CHECK (notification_type IN ('task_reminder', 'abnormal_alert', 'system')),
    CONSTRAINT chk_notification_push_status CHECK (push_status IN (0, 1, 2)),
    CONSTRAINT chk_notification_read_status CHECK (read_status IN (0, 1))
);

COMMENT ON TABLE sys_notification IS '推送通知表';
COMMENT ON COLUMN sys_notification.notification_id IS '通知ID（主键）';
COMMENT ON COLUMN sys_notification.notification_type IS '通知类型（task_reminder/abnormal_alert/system）';
COMMENT ON COLUMN sys_notification.user_id IS '接收用户ID（逻辑外键）';
COMMENT ON COLUMN sys_notification.title IS '通知标题';
COMMENT ON COLUMN sys_notification.content IS '通知内容';
COMMENT ON COLUMN sys_notification.related_task_id IS '关联任务ID（逻辑外键，type=task_reminder时使用）';
COMMENT ON COLUMN sys_notification.related_record_id IS '关联记录ID（逻辑外键，type=abnormal_alert时使用）';
COMMENT ON COLUMN sys_notification.push_status IS '推送状态（0=待推送 1=已推送 2=推送失败）';
COMMENT ON COLUMN sys_notification.push_time IS '推送时间';
COMMENT ON COLUMN sys_notification.read_status IS '已读状态（0=未读 1=已读）';
COMMENT ON COLUMN sys_notification.read_time IS '已读时间';
COMMENT ON COLUMN sys_notification.deleted IS '删除标记（0=未删除 1=已删除）';

-- 索引
CREATE INDEX idx_notification_user_id ON sys_notification(user_id);
CREATE INDEX idx_notification_type ON sys_notification(notification_type);
CREATE INDEX idx_notification_push_status ON sys_notification(push_status);
CREATE INDEX idx_notification_read_status ON sys_notification(read_status);
CREATE INDEX idx_notification_create_time ON sys_notification(create_time);
CREATE INDEX idx_notification_user_read ON sys_notification(user_id, read_status);
CREATE INDEX idx_notification_deleted ON sys_notification(deleted);
```

---

## 触发器（自动更新 update_time）

```sql
-- 创建更新时间触发器函数
CREATE OR REPLACE FUNCTION update_timestamp()
RETURNS TRIGGER AS $$
BEGIN
    NEW.update_time = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- 为所有业务表创建触发器
CREATE TRIGGER trigger_update_sys_tenant_timestamp
    BEFORE UPDATE ON sys_tenant
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_sys_dept_timestamp
    BEFORE UPDATE ON sys_dept
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_sys_user_timestamp
    BEFORE UPDATE ON sys_user
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_sys_role_timestamp
    BEFORE UPDATE ON sys_role
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_sys_menu_timestamp
    BEFORE UPDATE ON sys_menu
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_point_timestamp
    BEFORE UPDATE ON inspection_point
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_item_timestamp
    BEFORE UPDATE ON inspection_item
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_time_period_timestamp
    BEFORE UPDATE ON inspection_time_period
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_time_slot_timestamp
    BEFORE UPDATE ON inspection_time_slot
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_route_timestamp
    BEFORE UPDATE ON inspection_route
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_cycle_timestamp
    BEFORE UPDATE ON inspection_cycle
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_suspension_timestamp
    BEFORE UPDATE ON inspection_suspension
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_task_timestamp
    BEFORE UPDATE ON inspection_task
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_record_timestamp
    BEFORE UPDATE ON inspection_record
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_item_result_timestamp
    BEFORE UPDATE ON inspection_item_result
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_sys_notification_timestamp
    BEFORE UPDATE ON sys_notification
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();
```

---

## 初始化数据

### 0. 初始化租户数据

```sql
-- 插入默认租户（MVP阶段唯一租户）
INSERT INTO sys_tenant (tenant_id, tenant_name, tenant_code, contact_name, contact_phone, storage_quota, status) VALUES
(1, '默认租户', 'DEFAULT', '系统管理员', '13800138000', 10737418240, 0);
```

### 1. 初始化部门数据

```sql
-- 插入顶级部门
INSERT INTO sys_dept (dept_id, parent_id, ancestors, dept_name, order_num, leader, phone, status) VALUES
(1, 0, '0', '设备巡检公司', 0, '张三', '13800138000', 0);

-- 插入二级部门
INSERT INTO sys_dept (dept_id, parent_id, ancestors, dept_name, order_num, status) VALUES
(2, 1, '0,1', '生产部', 1, 0),
(3, 1, '0,1', '维护部', 2, 0),
(4, 1, '0,1', '办公区', 3, 0);
```

### 2. 初始化角色数据

```sql
-- 插入三种角色
INSERT INTO sys_role (role_id, role_name, role_key, role_sort, data_scope, status, remark) VALUES
(1, '超级管理员', 'admin', 1, 1, 0, '超级管理员，拥有所有权限'),
(2, '部门管理员', 'dept_manager', 2, 3, 0, '部门管理员，负责任务分配和数据查看'),
(3, '巡检员', 'inspector', 3, 4, 0, '巡检员，执行巡检任务');
```

### 3. 初始化超级管理员用户

```sql
-- 插入超级管理员用户（密码：admin123，BCrypt加密）
INSERT INTO sys_user (user_id, username, password, real_name, dept_id, phone, status) VALUES
(1, 'admin', '$2a$10$7JB720yubVSZvUI0rEqK/.VqGOZTH.ulu33dHOiBE/T.U10BW/IiO', '系统管理员', 1, '13800138000', 0);

-- 分配超级管理员角色
INSERT INTO sys_user_role (user_id, role_id) VALUES (1, 1);
```

### 4. 初始化时段定义数据

```sql
-- 插入时段定义：早中晚三班
INSERT INTO inspection_time_period (period_id, period_name, period_category) VALUES
(1, '早中晚三班', 'THREE_SHIFT');

-- 插入时段信息
INSERT INTO inspection_time_slot (period_id, start_time, end_time, order_num, is_cross_day) VALUES
(1, '08:00', '16:00', 1, 0),  -- 早班
(1, '16:00', '00:00', 2, 1),  -- 中班（跨天）
(1, '00:00', '08:00', 3, 1);  -- 晚班（跨天）

-- 插入时段定义：两班倒
INSERT INTO inspection_time_period (period_id, period_name, period_category) VALUES
(2, '两班倒', 'TWO_SHIFT');

-- 插入时段信息
INSERT INTO inspection_time_slot (period_id, start_time, end_time, order_num, is_cross_day) VALUES
(2, '08:00', '20:00', 1, 0),  -- 白班
(2, '20:00', '08:00', 2, 1);  -- 夜班（跨天）
```

### 5. 初始化周期规则数据

```sql
-- 插入可复用周期规则：每3天一次
INSERT INTO inspection_cycle (cycle_id, cycle_name, cycle_type, interval, effective_start_date) VALUES
(1, '每3天一次', 'daily', 3, '2025-01-01');

-- 插入可复用周期规则：每周一次（周一）
INSERT INTO inspection_cycle (cycle_id, cycle_name, cycle_type, interval, weekdays, effective_start_date) VALUES
(2, '每周一次（周一）', 'weekly', 1, '1', '2025-01-01');

-- 插入可复用周期规则：每月1号和15号
INSERT INTO inspection_cycle (cycle_id, cycle_name, cycle_type, interval, month_days, effective_start_date) VALUES
(3, '每月1号和15号', 'monthly', 1, '1,15', '2025-01-01');
```

---

## 数据库设计说明

### 1. 外键约束策略

本系统采用**逻辑外键**而非物理外键约束，由程序控制数据完整性。

**逻辑外键设计原则**:
- ❌ **不使用物理外键约束**（`FOREIGN KEY ... REFERENCES ...`）
- ✅ **由程序控制关联性**：在 Service 层进行数据完整性校验
- ✅ **保留外键字段索引**：为外键字段创建普通索引，提升查询性能
- ✅ **标记逻辑外键**：在字段注释中明确标注"（逻辑外键）"

**逻辑外键优势**:
1. **避免级联删除风险**：防止误操作导致的大量数据丢失
2. **提升性能**：减少数据库约束检查开销
3. **灵活的数据处理**：支持批量操作、异步处理
4. **跨库关联**：支持多数据源、分库分表场景

**程序控制策略**:
```java
// 删除点位前检查是否被路线引用
public void deletePoint(Long pointId) {
    // 检查逻辑外键约束
    long count = routePointMapper.selectCountByPointId(pointId);
    if (count > 0) {
        throw new BusinessException("该点位已被 " + count + " 条路线引用，无法删除");
    }

    // 执行逻辑删除
    inspectionPointMapper.logicDelete(pointId);
}

// 删除用户前检查是否有关联任务
public void deleteUser(Long userId) {
    // 检查是否有未完成任务
    long taskCount = inspectionTaskMapper.selectCountByInspectorId(userId);
    if (taskCount > 0) {
        throw new BusinessException("该用户有 " + taskCount + " 条未完成任务，无法删除");
    }

    // 执行逻辑删除
    userMapper.logicDelete(userId);
}
```

**级联处理场景**（由程序实现）:
- `route_point` → `inspection_route`：删除路线时，程序级联删除路线点位关联
- `inspection_item` → `inspection_point`：删除点位时，程序级联删除巡查项目
- `inspection_time_slot` → `inspection_time_period`：删除时段定义时，程序级联删除时段信息
- `inspection_item_result` → `inspection_record`：删除巡检记录时，程序级联删除项目结果
- `sys_user_role` → `sys_user/sys_role`：删除用户/角色时，程序级联删除关联
- `sys_role_menu` → `sys_role/sys_menu`：删除角色/菜单时，程序级联删除关联

**引用保护场景**（由程序校验）:
- `inspection_route.period_id` → `inspection_time_period.period_id`：时段定义被引用时禁止删除
- `inspection_route.cycle_id` → `inspection_cycle.cycle_id`：周期规则被引用时禁止删除
- `inspection_task.route_id` → `inspection_route.route_id`：路线有任务时禁止删除

### 2. 索引设计原则

**单列索引**:
- **所有外键字段**：即使是逻辑外键，也需要创建索引提升关联查询性能
- **deleted 字段**：所有业务表的 deleted 字段都需要创建索引（逻辑删除查询必需）
- **高频查询字段**：status、task_date、inspection_time 等
- **唯一性字段**：username、point_code、nfc_uid 等

**复合索引**:
- `idx_task_date_status` (task_date, task_status)：任务列表查询
- `idx_notification_user_read` (user_id, read_status)：未读通知查询

**全文索引**（可选）:
- 如果需要支持全文搜索，可为 `point_name`、`route_name` 等字段创建 GIN 索引

### 3. 配置锁定机制

**lock_count 字段设计**:
- `inspection_point.lock_count`：点位锁定计数
- `inspection_route.lock_count`：路线锁定计数

**锁定逻辑**:
```sql
-- 任务生成时锁定
UPDATE inspection_route SET lock_count = lock_count + 1 WHERE route_id = ?;
UPDATE inspection_point SET lock_count = lock_count + 1 WHERE point_id = ?;

-- 任务完成/过期时解锁
UPDATE inspection_route SET lock_count = lock_count - 1 WHERE route_id = ?;
UPDATE inspection_point SET lock_count = lock_count - 1 WHERE point_id = ?;

-- 检查是否锁定
SELECT * FROM inspection_route WHERE route_id = ? AND lock_count = 0;  -- 未锁定，可修改
```

### 4. 可复用配置设计

**InspectionCycle（周期规则）**:
- ❌ 不包含 `route_id` 字段（周期不属于特定路线）
- ✅ 通过 `inspection_route.cycle_id` 引用（多条路线可引用同一周期）
- ✅ 删除前需检查是否有路线在使用（`SELECT COUNT(*) FROM inspection_route WHERE cycle_id = ?`）

**InspectionTimePeriod（时段定义）**:
- ❌ 不包含 `route_id` 字段（时段不属于特定路线）
- ✅ 通过 `inspection_route.period_id` 引用（多条路线可引用同一时段）
- ✅ 删除前需检查是否有路线在使用（`SELECT COUNT(*) FROM inspection_route WHERE period_id = ?`）

**典型场景**:
```sql
-- 周期规则库
SELECT * FROM inspection_cycle;
-- cycleId=1: 每3天一次
-- cycleId=2: 每周一次

-- 路线配置
SELECT * FROM inspection_route;
-- routeId=1: 生产车间路线 → cycleId=1（每3天一次）+ periodId=1（早中晚三班）
-- routeId=2: 办公区域路线 → cycleId=1（每3天一次）✅ 复用同一周期
-- routeId=3: 仓库路线 → cycleId=2（每周一次）+ periodId=2（两班倒）
```

### 5. 时段跨天逻辑

**is_cross_day 字段说明**:
- `is_cross_day = 0`（不跨天）：结束时间 > 开始时间（如：08:00-16:00）
- `is_cross_day = 1`（跨天）：结束时间 ≤ 开始时间，表示次日时间（如：22:00-06:00 表示 22:00-次日06:00）

**查询示例**:
```sql
-- 查询时段定义的所有时段信息
SELECT
    s.slot_id,
    s.start_time,
    s.end_time,
    s.is_cross_day,
    CASE
        WHEN s.is_cross_day = 1 THEN CONCAT(s.start_time, '-次日', s.end_time)
        ELSE CONCAT(s.start_time, '-', s.end_time)
    END AS display_time
FROM inspection_time_slot s
WHERE s.period_id = 1
ORDER BY s.order_num;
```

### 6. 周期计算字段使用规则

**字段使用对照表**:

| 周期类型 | interval | weekdays | month_days | specific_dates | start_date | end_date |
|---------|----------|----------|------------|----------------|------------|----------|
| daily   | ✅ 使用   | ❌        | ❌          | ❌              | ❌          | ❌        |
| weekly  | ✅ 使用   | ✅ 使用    | ❌          | ❌              | ❌          | ❌        |
| monthly | ✅ 使用   | ❌        | ✅ 使用      | ❌              | ❌          | ❌        |
| temporary | ❌      | ❌        | ❌          | ❌              | ✅ 使用      | ✅ 使用    |
| specific | ❌      | ❌        | ❌          | ✅ 使用          | ❌          | ❌        |

**查询示例**:
```sql
-- 每3天一次（daily）
SELECT * FROM inspection_cycle WHERE cycle_type = 'daily' AND interval = 3;

-- 每周一、三、五（weekly）
SELECT * FROM inspection_cycle WHERE cycle_type = 'weekly' AND weekdays = '1,3,5';

-- 每月1号和15号（monthly）
SELECT * FROM inspection_cycle WHERE cycle_type = 'monthly' AND month_days = '1,15';

-- 临时巡检（temporary）
SELECT * FROM inspection_cycle
WHERE cycle_type = 'temporary'
AND start_date = '2025-01-01'
AND end_date = '2025-01-31';

-- 指定日期巡检（specific）
SELECT * FROM inspection_cycle
WHERE cycle_type = 'specific'
AND specific_dates LIKE '%2025-01-15%';
```

---

## 数据库初始化脚本执行顺序

1. 创建用户权限域表（sys_dept → sys_role → sys_user → sys_user_role → sys_menu → sys_role_menu）
2. 创建巡检配置域表（inspection_time_period → inspection_time_slot → inspection_cycle → inspection_point → inspection_item → inspection_route → route_point）
   - ⚠️ **注意**: 虽然使用逻辑外键，但建议按照上述顺序创建，便于理解业务关系
3. 创建巡检执行域表（inspection_task → inspection_record → inspection_item_result）
4. 创建通知域表（sys_notification）
5. 创建触发器（update_timestamp 函数 + 所有表的触发器）
6. 插入初始化数据（部门 → 角色 → 用户 → 时段 → 周期）

---

## 数据库迁移脚本 ⭐ 新增

### 迁移版本：v1.1 - 支持二维码验证功能

**迁移日期**: 2025-11-08
**相关需求**: Story 4.3.1（二维码扫描替代方案）

#### 变更说明

为支持 NFC 和二维码双模式验证，对 `inspection_record` 表进行以下变更：

1. **新增 `verification_method` 字段**：记录验证方式（NFC 或 QRCODE）
2. **修改 `nfc_uid` 字段**：从 NOT NULL 改为可选（二维码模式时为空）
3. **新增 `qrcode_content` 字段**：记录二维码原始内容（用于追溯）
4. **新增索引**：为 `verification_method` 字段创建索引

#### 迁移 SQL 脚本

```sql
-- ============================================================
-- 数据库迁移脚本 v1.1：支持二维码验证功能
-- 执行时间：约 1-5 秒（取决于现有数据量）
-- 影响表：inspection_record
-- ============================================================

BEGIN;

-- Step 1: 新增 verification_method 字段（默认值 'NFC'，保持向后兼容）
ALTER TABLE inspection_record
ADD COLUMN verification_method VARCHAR(20) DEFAULT 'NFC' NOT NULL;

-- Step 2: 添加字段注释
COMMENT ON COLUMN inspection_record.verification_method IS '验证方式（NFC=NFC验证 QRCODE=二维码验证）';

-- Step 3: 添加 CHECK 约束
ALTER TABLE inspection_record
ADD CONSTRAINT chk_record_verification_method CHECK (verification_method IN ('NFC', 'QRCODE'));

-- Step 4: 修改 nfc_uid 字段为可选（移除 NOT NULL 约束）
ALTER TABLE inspection_record
ALTER COLUMN nfc_uid DROP NOT NULL;

-- Step 5: 更新 nfc_uid 字段注释
COMMENT ON COLUMN inspection_record.nfc_uid IS 'NFC签到UID（NFC模式时使用，验证巡检真实性）';

-- Step 6: 新增 qrcode_content 字段
ALTER TABLE inspection_record
ADD COLUMN qrcode_content TEXT;

-- Step 7: 添加字段注释
COMMENT ON COLUMN inspection_record.qrcode_content IS '二维码原始内容（二维码模式时使用，JSON字符串，用于追溯）';

-- Step 8: 创建 verification_method 索引（提升查询性能）
CREATE INDEX idx_record_verification_method ON inspection_record(verification_method);

-- Step 9: 验证迁移结果
DO $$
DECLARE
    v_column_exists BOOLEAN;
    v_index_exists BOOLEAN;
BEGIN
    -- 检查 verification_method 字段是否存在
    SELECT EXISTS (
        SELECT 1 FROM information_schema.columns
        WHERE table_name = 'inspection_record'
        AND column_name = 'verification_method'
    ) INTO v_column_exists;

    IF NOT v_column_exists THEN
        RAISE EXCEPTION '迁移失败：verification_method 字段不存在';
    END IF;

    -- 检查 qrcode_content 字段是否存在
    SELECT EXISTS (
        SELECT 1 FROM information_schema.columns
        WHERE table_name = 'inspection_record'
        AND column_name = 'qrcode_content'
    ) INTO v_column_exists;

    IF NOT v_column_exists THEN
        RAISE EXCEPTION '迁移失败：qrcode_content 字段不存在';
    END IF;

    -- 检查索引是否存在
    SELECT EXISTS (
        SELECT 1 FROM pg_indexes
        WHERE tablename = 'inspection_record'
        AND indexname = 'idx_record_verification_method'
    ) INTO v_index_exists;

    IF NOT v_index_exists THEN
        RAISE EXCEPTION '迁移失败：idx_record_verification_method 索引不存在';
    END IF;

    RAISE NOTICE '✅ 数据库迁移 v1.1 执行成功！';
END $$;

COMMIT;
```

#### 回滚脚本

如果迁移出现问题，可使用以下脚本回滚：

```sql
-- ============================================================
-- 数据库回滚脚本 v1.1
-- 警告：回滚将删除所有二维码验证相关数据
-- ============================================================

BEGIN;

-- Step 1: 删除索引
DROP INDEX IF EXISTS idx_record_verification_method;

-- Step 2: 删除新增字段
ALTER TABLE inspection_record DROP COLUMN IF EXISTS verification_method;
ALTER TABLE inspection_record DROP COLUMN IF EXISTS qrcode_content;

-- Step 3: 恢复 nfc_uid 的 NOT NULL 约束（注意：如果表中存在 NULL 值将失败）
-- 警告：执行前请确保所有 nfc_uid 字段都有值
-- ALTER TABLE inspection_record ALTER COLUMN nfc_uid SET NOT NULL;

-- Step 4: 恢复 nfc_uid 字段注释
COMMENT ON COLUMN inspection_record.nfc_uid IS 'NFC签到UID（验证巡检真实性）';

RAISE NOTICE '✅ 数据库回滚 v1.1 执行成功！';

COMMIT;
```

#### 数据兼容性说明

**向后兼容**：
- ✅ `verification_method` 默认值为 'NFC'，现有数据自动设置为 NFC 模式
- ✅ `nfc_uid` 改为可选，不影响现有数据（现有数据都有 nfc_uid 值）
- ✅ `qrcode_content` 为可选字段，现有数据自动为 NULL
- ✅ 应用代码可以无缝升级（NFC 模式逻辑不变）

**新功能**：
- ✅ 新记录可以选择 QRCODE 验证方式
- ✅ 二维码模式时 `nfc_uid` 为 NULL，`qrcode_content` 有值
- ✅ NFC 模式时 `nfc_uid` 有值，`qrcode_content` 为 NULL

#### 执行建议

1. **执行前备份**：
   ```bash
   pg_dump -U postgres -d inspection_db -t inspection_record -F c -f inspection_record_backup_v1.0.dump
   ```

2. **执行时间窗口**：
   - 建议在业务低峰期执行（如凌晨 2:00-4:00）
   - 预计执行时间：1-5 秒（取决于现有数据量）
   - 锁表时间：约 1-2 秒（添加列和索引期间）

3. **执行后验证**：
   ```sql
   -- 验证字段存在
   SELECT column_name, data_type, is_nullable, column_default
   FROM information_schema.columns
   WHERE table_name = 'inspection_record'
   AND column_name IN ('verification_method', 'qrcode_content');

   -- 验证索引存在
   SELECT indexname, indexdef
   FROM pg_indexes
   WHERE tablename = 'inspection_record'
   AND indexname = 'idx_record_verification_method';

   -- 验证现有数据
   SELECT
       verification_method,
       COUNT(*) as record_count,
       COUNT(nfc_uid) as nfc_count,
       COUNT(qrcode_content) as qrcode_count
   FROM inspection_record
   GROUP BY verification_method;
   ```

4. **应用代码部署顺序**：
   - ✅ **推荐**：先部署数据库迁移，再部署应用代码（向后兼容）
   - ❌ **不推荐**：先部署应用代码（可能导致字段不存在错误）

---

## 数据库备份与恢复

### 备份命令

```bash
# 备份整个数据库
pg_dump -U postgres -d inspection_db -F c -b -v -f inspection_db_backup.dump

# 备份指定表
pg_dump -U postgres -d inspection_db -t inspection_point -t inspection_route -F c -f config_backup.dump
```

### 恢复命令

```bash
# 恢复整个数据库
pg_restore -U postgres -d inspection_db -v inspection_db_backup.dump

# 恢复指定表
pg_restore -U postgres -d inspection_db -t inspection_point -v config_backup.dump
```

---

## 总结

本文档完整定义了设备巡检管理系统的数据库架构，包括：

1. **20 张数据表**：用户权限域（7张，新增sys_tenant）、巡检配置域（7张）、巡检执行域（5张，新增inspection_suspension和inspection_task_snapshot）、通知域（1张）
2. **完整的 DDL 脚本**：建表语句、索引、逻辑外键标注、字段注释
3. **触发器机制**：自动更新 update_time 字段
4. **初始化数据**：租户、部门、角色、用户、时段、周期
5. **设计说明**：逻辑外键策略、索引设计、配置锁定、可复用配置、时段跨天、周期计算、逻辑删除
6. **多数据源支持**：支持主从数据库配置，实现读写分离
7. **乐观锁支持**：核心配置表添加 version 字段，支持 MyBatis-Flex @Version 注解
8. **配置快照机制**：任务生成时保存配置快照（JSONB），确保配置修改不影响已生成任务
9. **暂停管理功能**：支持点位/路线暂停，任务生成时自动跳过暂停的配置
10. **SaaS存储配额**：租户表包含存储配额和已用存储字段（MVP阶段最小化实现）
11. **双模式验证** ⭐ 新增：inspection_record 表支持 NFC 和二维码两种验证方式，包含 verification_method、qrcode_content 字段，确保设备兼容性

### 数据库迁移历史

| 版本 | 日期 | 变更内容 | 影响表 |
|------|------|---------|--------|
| v1.0 | 2025-11-05 | 初始数据库架构 | 全部 20 张表 |
| v1.1 | 2025-11-08 | 支持二维码验证功能 | inspection_record（+2字段，修改1字段，+1索引） |

这些表结构基于**传统表关联**（而非 JSONB）和**逻辑外键**（而非物理外键），确保了 SQL 查询友好、类型安全、维护简单、性能优秀，完全满足 MVP 阶段的功能和性能需求。


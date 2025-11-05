# 数据库架构文档

**文档版本**: 1.0
**创建日期**: 2025-11-05
**所属项目**: 设备巡检管理系统
**数据库**: PostgreSQL 14+

---

## 概述

本文档定义了**设备巡检管理系统**的完整数据库架构，包括所有表结构、索引、外键约束、触发器和初始化数据。

### 数据库设计原则

1. **数据库选型**: PostgreSQL 14+（不使用 MySQL）
2. **字符集**: UTF-8
3. **命名规范**: 下划线命名法（snake_case）
4. **主键**: 统一使用 BIGSERIAL 类型（自增长整数）
5. **时间字段**: 统一使用 TIMESTAMP 类型
6. **审计字段**: 所有业务表包含 create_time、update_time、create_by、update_by
7. **软删除**: 不使用软删除，直接物理删除（数据量小，便于维护）
8. **外键约束**: 使用外键约束保证数据完整性
9. **索引策略**: 为常用查询字段创建索引

---

## 数据库结构总览

系统包含以下数据表，按业务域分类：

### 1. 用户权限域 (User & Permission Domain)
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
- `inspection_task` - 巡检任务表
- `inspection_record` - 巡检记录表
- `inspection_item_result` - 巡查项目结果表 ⭐️

### 4. 通知域 (Notification Domain)
- `sys_notification` - 推送通知表

---

## DDL 脚本

### 1. 用户权限域表结构

#### 1.1 sys_dept（部门表）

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

-- 索引
CREATE INDEX idx_dept_parent_id ON sys_dept(parent_id);
CREATE INDEX idx_dept_ancestors ON sys_dept(ancestors);
CREATE INDEX idx_dept_status ON sys_dept(status);
```

#### 1.2 sys_user（用户表）

```sql
-- 用户表
CREATE TABLE sys_user (
    user_id         BIGSERIAL PRIMARY KEY,
    username        VARCHAR(50) UNIQUE NOT NULL COMMENT '用户名（登录账号）',
    password        VARCHAR(100) NOT NULL COMMENT '密码（BCrypt加密）',
    real_name       VARCHAR(50) NOT NULL COMMENT '姓名',
    dept_id         BIGINT NOT NULL COMMENT '所属部门ID',
    phone           VARCHAR(20) NOT NULL COMMENT '手机号',
    email           VARCHAR(100) COMMENT '邮箱',
    status          SMALLINT DEFAULT 0 NOT NULL COMMENT '状态（0=正常 1=停用）',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by       BIGINT,
    update_by       BIGINT,

    CONSTRAINT fk_user_dept FOREIGN KEY (dept_id) REFERENCES sys_dept(dept_id)
);

COMMENT ON TABLE sys_user IS '用户表';
COMMENT ON COLUMN sys_user.user_id IS '用户ID（主键）';
COMMENT ON COLUMN sys_user.username IS '用户名（登录账号，唯一）';
COMMENT ON COLUMN sys_user.password IS '密码（BCrypt加密存储）';
COMMENT ON COLUMN sys_user.real_name IS '真实姓名';
COMMENT ON COLUMN sys_user.dept_id IS '所属部门ID';
COMMENT ON COLUMN sys_user.phone IS '手机号';
COMMENT ON COLUMN sys_user.email IS '邮箱';
COMMENT ON COLUMN sys_user.status IS '用户状态（0=正常 1=停用）';

-- 索引
CREATE UNIQUE INDEX uk_user_username ON sys_user(username);
CREATE INDEX idx_user_dept_id ON sys_user(dept_id);
CREATE INDEX idx_user_phone ON sys_user(phone);
CREATE INDEX idx_user_status ON sys_user(status);
```

#### 1.3 sys_role（角色表）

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

-- 索引
CREATE UNIQUE INDEX uk_role_key ON sys_role(role_key);
CREATE INDEX idx_role_status ON sys_role(status);
```

#### 1.4 sys_user_role（用户角色关联表）

```sql
-- 用户角色关联表
CREATE TABLE sys_user_role (
    id              BIGSERIAL PRIMARY KEY,
    user_id         BIGINT NOT NULL COMMENT '用户ID',
    role_id         BIGINT NOT NULL COMMENT '角色ID',

    CONSTRAINT fk_user_role_user FOREIGN KEY (user_id) REFERENCES sys_user(user_id) ON DELETE CASCADE,
    CONSTRAINT fk_user_role_role FOREIGN KEY (role_id) REFERENCES sys_role(role_id) ON DELETE CASCADE,
    CONSTRAINT uk_user_role UNIQUE (user_id, role_id)
);

COMMENT ON TABLE sys_user_role IS '用户角色关联表';
COMMENT ON COLUMN sys_user_role.user_id IS '用户ID';
COMMENT ON COLUMN sys_user_role.role_id IS '角色ID';

-- 索引
CREATE INDEX idx_user_role_user_id ON sys_user_role(user_id);
CREATE INDEX idx_user_role_role_id ON sys_user_role(role_id);
```

#### 1.5 sys_menu（菜单权限表）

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

-- 索引
CREATE INDEX idx_menu_parent_id ON sys_menu(parent_id);
CREATE INDEX idx_menu_status ON sys_menu(status);
```

#### 1.6 sys_role_menu（角色菜单关联表）

```sql
-- 角色菜单关联表
CREATE TABLE sys_role_menu (
    id              BIGSERIAL PRIMARY KEY,
    role_id         BIGINT NOT NULL COMMENT '角色ID',
    menu_id         BIGINT NOT NULL COMMENT '菜单ID',

    CONSTRAINT fk_role_menu_role FOREIGN KEY (role_id) REFERENCES sys_role(role_id) ON DELETE CASCADE,
    CONSTRAINT fk_role_menu_menu FOREIGN KEY (menu_id) REFERENCES sys_menu(menu_id) ON DELETE CASCADE,
    CONSTRAINT uk_role_menu UNIQUE (role_id, menu_id)
);

COMMENT ON TABLE sys_role_menu IS '角色菜单关联表';

-- 索引
CREATE INDEX idx_role_menu_role_id ON sys_role_menu(role_id);
CREATE INDEX idx_role_menu_menu_id ON sys_role_menu(menu_id);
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
    dept_id         BIGINT NOT NULL COMMENT '所属部门ID',
    nfc_uid         VARCHAR(50) UNIQUE NOT NULL COMMENT 'NFC卡片UID（唯一）',
    location        VARCHAR(200) NOT NULL COMMENT '位置描述',
    status          SMALLINT DEFAULT 0 NOT NULL COMMENT '状态（0=正常 1=停用）',
    lock_count      INT DEFAULT 0 NOT NULL COMMENT '锁定计数（有未完成任务时>0）',
    remark          VARCHAR(500) COMMENT '备注',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by       BIGINT,
    update_by       BIGINT,

    CONSTRAINT fk_point_dept FOREIGN KEY (dept_id) REFERENCES sys_dept(dept_id)
);

COMMENT ON TABLE inspection_point IS '巡检点位表';
COMMENT ON COLUMN inspection_point.point_id IS '点位ID（主键）';
COMMENT ON COLUMN inspection_point.point_name IS '点位名称';
COMMENT ON COLUMN inspection_point.point_code IS '点位编号（唯一）';
COMMENT ON COLUMN inspection_point.dept_id IS '所属部门ID';
COMMENT ON COLUMN inspection_point.nfc_uid IS 'NFC卡片UID（唯一，用于巡检签到）';
COMMENT ON COLUMN inspection_point.location IS '点位位置描述';
COMMENT ON COLUMN inspection_point.status IS '点位状态（0=正常 1=停用）';
COMMENT ON COLUMN inspection_point.lock_count IS '锁定计数（有未完成任务时>0，禁止修改）';

-- 索引
CREATE UNIQUE INDEX uk_point_code ON inspection_point(point_code);
CREATE UNIQUE INDEX uk_point_nfc_uid ON inspection_point(nfc_uid);
CREATE INDEX idx_point_dept_id ON inspection_point(dept_id);
CREATE INDEX idx_point_status ON inspection_point(status);
CREATE INDEX idx_point_lock_count ON inspection_point(lock_count);
```

#### 2.2 inspection_item（巡查项目表）

```sql
-- 巡查项目表
CREATE TABLE inspection_item (
    item_id         BIGSERIAL PRIMARY KEY,
    point_id        BIGINT NOT NULL COMMENT '所属点位ID',
    item_name       VARCHAR(100) NOT NULL COMMENT '项目名称',
    item_type       VARCHAR(20) NOT NULL COMMENT '项目类型（status=状态型 numeric=数值型 text=文本型）',
    min_value       DECIMAL(10, 2) COMMENT '最小值（仅数值型使用）',
    max_value       DECIMAL(10, 2) COMMENT '最大值（仅数值型使用）',
    unit            VARCHAR(20) COMMENT '单位（仅数值型使用，如：℃、kPa、V）',
    options         VARCHAR(200) COMMENT '可选项（仅状态型使用，逗号分隔，如：正常,异常）',
    required        SMALLINT DEFAULT 1 NOT NULL COMMENT '是否必填（0=否 1=是）',
    order_num       INT DEFAULT 0 NOT NULL COMMENT '排序号',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,

    CONSTRAINT fk_item_point FOREIGN KEY (point_id) REFERENCES inspection_point(point_id) ON DELETE CASCADE,
    CONSTRAINT chk_item_type CHECK (item_type IN ('status', 'numeric', 'text'))
);

COMMENT ON TABLE inspection_item IS '巡查项目表';
COMMENT ON COLUMN inspection_item.item_id IS '项目ID（主键）';
COMMENT ON COLUMN inspection_item.point_id IS '所属点位ID';
COMMENT ON COLUMN inspection_item.item_name IS '项目名称';
COMMENT ON COLUMN inspection_item.item_type IS '项目类型（status/numeric/text）';
COMMENT ON COLUMN inspection_item.min_value IS '最小值（仅数值型使用）';
COMMENT ON COLUMN inspection_item.max_value IS '最大值（仅数值型使用）';
COMMENT ON COLUMN inspection_item.unit IS '单位（仅数值型使用）';
COMMENT ON COLUMN inspection_item.options IS '可选项（仅状态型使用，逗号分隔）';
COMMENT ON COLUMN inspection_item.required IS '是否必填（0=否 1=是）';
COMMENT ON COLUMN inspection_item.order_num IS '排序号';

-- 索引
CREATE INDEX idx_item_point_id ON inspection_item(point_id);
CREATE INDEX idx_item_type ON inspection_item(item_type);
CREATE INDEX idx_item_order_num ON inspection_item(order_num);
```

#### 2.3 inspection_time_period（时段定义表）

```sql
-- 时段定义表
CREATE TABLE inspection_time_period (
    period_id       BIGSERIAL PRIMARY KEY,
    period_name     VARCHAR(100) NOT NULL COMMENT '时段名称（如：早中晚三班）',
    period_category VARCHAR(50) NOT NULL COMMENT '时段类别（THREE_SHIFT、TWO_SHIFT、FULL_DAY、SINGLE_SHIFT）',
    remark          VARCHAR(500) COMMENT '备注',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by       BIGINT,
    update_by       BIGINT
);

COMMENT ON TABLE inspection_time_period IS '时段定义表';
COMMENT ON COLUMN inspection_time_period.period_id IS '时段定义ID（主键）';
COMMENT ON COLUMN inspection_time_period.period_name IS '时段名称';
COMMENT ON COLUMN inspection_time_period.period_category IS '时段类别（数据字典）';

-- 索引
CREATE INDEX idx_period_category ON inspection_time_period(period_category);
```

#### 2.4 inspection_time_slot（时段信息表）

```sql
-- 时段信息表
CREATE TABLE inspection_time_slot (
    slot_id         BIGSERIAL PRIMARY KEY,
    period_id       BIGINT NOT NULL COMMENT '所属时段定义ID',
    start_time      VARCHAR(5) NOT NULL COMMENT '开始时间（HH:mm，如：08:00）',
    end_time        VARCHAR(5) NOT NULL COMMENT '结束时间（HH:mm，如：16:00）',
    order_num       INT DEFAULT 0 NOT NULL COMMENT '顺序号',
    is_cross_day    SMALLINT DEFAULT 0 NOT NULL COMMENT '是否跨天（0=不跨天 1=跨天）',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,

    CONSTRAINT fk_slot_period FOREIGN KEY (period_id) REFERENCES inspection_time_period(period_id) ON DELETE CASCADE,
    CONSTRAINT chk_slot_cross_day CHECK (is_cross_day IN (0, 1))
);

COMMENT ON TABLE inspection_time_slot IS '时段信息表';
COMMENT ON COLUMN inspection_time_slot.slot_id IS '时段信息ID（主键）';
COMMENT ON COLUMN inspection_time_slot.period_id IS '所属时段定义ID';
COMMENT ON COLUMN inspection_time_slot.start_time IS '开始时间（HH:mm格式）';
COMMENT ON COLUMN inspection_time_slot.end_time IS '结束时间（HH:mm格式）';
COMMENT ON COLUMN inspection_time_slot.order_num IS '顺序号（同一时段定义内唯一）';
COMMENT ON COLUMN inspection_time_slot.is_cross_day IS '是否跨天（0=不跨天 1=跨天，如：22:00-06:00）';

-- 索引
CREATE INDEX idx_slot_period_id ON inspection_time_slot(period_id);
CREATE INDEX idx_slot_order_num ON inspection_time_slot(order_num);
```

#### 2.5 inspection_route（巡检路线表）

```sql
-- 巡检路线表
CREATE TABLE inspection_route (
    route_id        BIGSERIAL PRIMARY KEY,
    route_name      VARCHAR(100) NOT NULL COMMENT '路线名称',
    route_code      VARCHAR(50) UNIQUE NOT NULL COMMENT '路线编号（唯一）',
    dept_id         BIGINT NOT NULL COMMENT '所属部门ID',
    period_id       BIGINT COMMENT '关联时段定义ID（可为空，表示不限定时段）',
    cycle_id        BIGINT COMMENT '关联周期规则ID（可为空，表示不自动生成任务）',
    status          SMALLINT DEFAULT 0 NOT NULL COMMENT '状态（0=正常 1=停用）',
    lock_count      INT DEFAULT 0 NOT NULL COMMENT '锁定计数（有未完成任务时>0）',
    remark          VARCHAR(500) COMMENT '备注',
    create_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time     TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by       BIGINT,
    update_by       BIGINT,

    CONSTRAINT fk_route_dept FOREIGN KEY (dept_id) REFERENCES sys_dept(dept_id),
    CONSTRAINT fk_route_period FOREIGN KEY (period_id) REFERENCES inspection_time_period(period_id),
    CONSTRAINT fk_route_cycle FOREIGN KEY (cycle_id) REFERENCES inspection_cycle(cycle_id)
);

COMMENT ON TABLE inspection_route IS '巡检路线表';
COMMENT ON COLUMN inspection_route.route_id IS '路线ID（主键）';
COMMENT ON COLUMN inspection_route.route_name IS '路线名称';
COMMENT ON COLUMN inspection_route.route_code IS '路线编号（唯一）';
COMMENT ON COLUMN inspection_route.dept_id IS '所属部门ID';
COMMENT ON COLUMN inspection_route.period_id IS '关联时段定义ID（可为空，表示不限定时段）';
COMMENT ON COLUMN inspection_route.cycle_id IS '关联周期规则ID（可为空，表示不自动生成任务）';
COMMENT ON COLUMN inspection_route.status IS '路线状态（0=正常 1=停用）';
COMMENT ON COLUMN inspection_route.lock_count IS '锁定计数（有未完成任务时>0，禁止修改）';

-- 索引
CREATE UNIQUE INDEX uk_route_code ON inspection_route(route_code);
CREATE INDEX idx_route_dept_id ON inspection_route(dept_id);
CREATE INDEX idx_route_period_id ON inspection_route(period_id);
CREATE INDEX idx_route_cycle_id ON inspection_route(cycle_id);
CREATE INDEX idx_route_status ON inspection_route(status);
CREATE INDEX idx_route_lock_count ON inspection_route(lock_count);
```

#### 2.6 route_point（路线点位关联表）

```sql
-- 路线点位关联表
CREATE TABLE route_point (
    id              BIGSERIAL PRIMARY KEY,
    route_id        BIGINT NOT NULL COMMENT '路线ID',
    point_id        BIGINT NOT NULL COMMENT '点位ID',
    order_num       INT NOT NULL COMMENT '点位顺序（从1开始）',

    CONSTRAINT fk_route_point_route FOREIGN KEY (route_id) REFERENCES inspection_route(route_id) ON DELETE CASCADE,
    CONSTRAINT fk_route_point_point FOREIGN KEY (point_id) REFERENCES inspection_point(point_id),
    CONSTRAINT uk_route_point UNIQUE (route_id, point_id)
);

COMMENT ON TABLE route_point IS '路线点位关联表';
COMMENT ON COLUMN route_point.route_id IS '路线ID';
COMMENT ON COLUMN route_point.point_id IS '点位ID';
COMMENT ON COLUMN route_point.order_num IS '点位顺序（从1开始）';

-- 索引
CREATE INDEX idx_route_point_route_id ON route_point(route_id);
CREATE INDEX idx_route_point_point_id ON route_point(point_id);
CREATE INDEX idx_route_point_order_num ON route_point(order_num);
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
    assigned_inspector_id   BIGINT COMMENT '指定巡检员ID（可为空）',
    status                  SMALLINT DEFAULT 0 NOT NULL COMMENT '状态（0=正常 1=停用）',
    create_time             TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time             TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by               BIGINT,
    update_by               BIGINT,

    CONSTRAINT fk_cycle_inspector FOREIGN KEY (assigned_inspector_id) REFERENCES sys_user(user_id),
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
COMMENT ON COLUMN inspection_cycle.assigned_inspector_id IS '指定巡检员ID（可为空）';
COMMENT ON COLUMN inspection_cycle.status IS '周期状态（0=正常 1=停用）';

-- 索引
CREATE INDEX idx_cycle_type ON inspection_cycle(cycle_type);
CREATE INDEX idx_cycle_status ON inspection_cycle(status);
CREATE INDEX idx_cycle_inspector_id ON inspection_cycle(assigned_inspector_id);
CREATE INDEX idx_cycle_effective_dates ON inspection_cycle(effective_start_date, effective_end_date);
```

---

### 3. 巡检执行域表结构

#### 3.1 inspection_task（巡检任务表）

```sql
-- 巡检任务表
CREATE TABLE inspection_task (
    task_id                 BIGSERIAL PRIMARY KEY,
    cycle_id                BIGINT NOT NULL COMMENT '关联周期ID',
    route_id                BIGINT NOT NULL COMMENT '关联路线ID',
    task_date               DATE NOT NULL COMMENT '任务日期',
    slot_id                 BIGINT COMMENT '关联时段信息ID（可为空，表示不限定时段）',
    assigned_inspector_id   BIGINT COMMENT '分配巡检员ID（可为空，表示未分配）',
    task_status             SMALLINT DEFAULT 0 NOT NULL COMMENT '任务状态（0=待执行 1=执行中 2=已完成 3=已跳检 4=已过期）',
    start_time              TIMESTAMP COMMENT '开始时间',
    complete_time           TIMESTAMP COMMENT '完成时间',
    skip_reason             VARCHAR(500) COMMENT '跳检理由',
    skip_time               TIMESTAMP COMMENT '跳检时间',
    create_time             TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time             TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    create_by               BIGINT,

    CONSTRAINT fk_task_cycle FOREIGN KEY (cycle_id) REFERENCES inspection_cycle(cycle_id),
    CONSTRAINT fk_task_route FOREIGN KEY (route_id) REFERENCES inspection_route(route_id),
    CONSTRAINT fk_task_slot FOREIGN KEY (slot_id) REFERENCES inspection_time_slot(slot_id),
    CONSTRAINT fk_task_inspector FOREIGN KEY (assigned_inspector_id) REFERENCES sys_user(user_id),
    CONSTRAINT chk_task_status CHECK (task_status IN (0, 1, 2, 3, 4))
);

COMMENT ON TABLE inspection_task IS '巡检任务表';
COMMENT ON COLUMN inspection_task.task_id IS '任务ID（主键）';
COMMENT ON COLUMN inspection_task.cycle_id IS '关联周期ID';
COMMENT ON COLUMN inspection_task.route_id IS '关联路线ID';
COMMENT ON COLUMN inspection_task.task_date IS '任务日期';
COMMENT ON COLUMN inspection_task.slot_id IS '关联时段信息ID（可为空，表示不限定时段）';
COMMENT ON COLUMN inspection_task.assigned_inspector_id IS '分配巡检员ID（可为空）';
COMMENT ON COLUMN inspection_task.task_status IS '任务状态（0=待执行 1=执行中 2=已完成 3=已跳检 4=已过期）';
COMMENT ON COLUMN inspection_task.start_time IS '开始时间（巡检员开始执行时）';
COMMENT ON COLUMN inspection_task.complete_time IS '完成时间（巡检员完成执行时）';
COMMENT ON COLUMN inspection_task.skip_reason IS '跳检理由';
COMMENT ON COLUMN inspection_task.skip_time IS '跳检时间';

-- 索引
CREATE INDEX idx_task_cycle_id ON inspection_task(cycle_id);
CREATE INDEX idx_task_route_id ON inspection_task(route_id);
CREATE INDEX idx_task_date ON inspection_task(task_date);
CREATE INDEX idx_task_slot_id ON inspection_task(slot_id);
CREATE INDEX idx_task_inspector_id ON inspection_task(assigned_inspector_id);
CREATE INDEX idx_task_status ON inspection_task(task_status);
CREATE INDEX idx_task_date_status ON inspection_task(task_date, task_status);
```

#### 3.2 inspection_record（巡检记录表）

```sql
-- 巡检记录表
CREATE TABLE inspection_record (
    record_id           BIGSERIAL PRIMARY KEY,
    task_id             BIGINT NOT NULL COMMENT '关联任务ID',
    point_id            BIGINT NOT NULL COMMENT '关联点位ID',
    inspector_id        BIGINT NOT NULL COMMENT '巡检员ID',
    nfc_uid             VARCHAR(50) NOT NULL COMMENT 'NFC签到UID（验证巡检真实性）',
    inspection_time     TIMESTAMP NOT NULL COMMENT '巡检时间',
    image_urls          TEXT COMMENT '图片附件列表（逗号分隔URL）',
    video_urls          TEXT COMMENT '视频附件列表（逗号分隔URL）',
    remark              VARCHAR(500) COMMENT '备注',
    longitude           DECIMAL(10, 6) COMMENT 'GPS经度',
    latitude            DECIMAL(10, 6) COMMENT 'GPS纬度',
    sync_status         SMALLINT DEFAULT 1 NOT NULL COMMENT '同步状态（0=未同步 1=已同步）',
    create_time         TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,
    update_time         TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,

    CONSTRAINT fk_record_task FOREIGN KEY (task_id) REFERENCES inspection_task(task_id),
    CONSTRAINT fk_record_point FOREIGN KEY (point_id) REFERENCES inspection_point(point_id),
    CONSTRAINT fk_record_inspector FOREIGN KEY (inspector_id) REFERENCES sys_user(user_id),
    CONSTRAINT chk_record_sync_status CHECK (sync_status IN (0, 1))
);

COMMENT ON TABLE inspection_record IS '巡检记录表';
COMMENT ON COLUMN inspection_record.record_id IS '记录ID（主键）';
COMMENT ON COLUMN inspection_record.task_id IS '关联任务ID';
COMMENT ON COLUMN inspection_record.point_id IS '关联点位ID';
COMMENT ON COLUMN inspection_record.inspector_id IS '巡检员ID';
COMMENT ON COLUMN inspection_record.nfc_uid IS 'NFC签到UID（验证巡检真实性）';
COMMENT ON COLUMN inspection_record.inspection_time IS '巡检时间';
COMMENT ON COLUMN inspection_record.image_urls IS '图片附件列表（逗号分隔URL）';
COMMENT ON COLUMN inspection_record.video_urls IS '视频附件列表（逗号分隔URL）';
COMMENT ON COLUMN inspection_record.remark IS '备注';
COMMENT ON COLUMN inspection_record.longitude IS 'GPS经度';
COMMENT ON COLUMN inspection_record.latitude IS 'GPS纬度';
COMMENT ON COLUMN inspection_record.sync_status IS '同步状态（0=未同步 1=已同步，用于离线数据）';

-- 索引
CREATE INDEX idx_record_task_id ON inspection_record(task_id);
CREATE INDEX idx_record_point_id ON inspection_record(point_id);
CREATE INDEX idx_record_inspector_id ON inspection_record(inspector_id);
CREATE INDEX idx_record_inspection_time ON inspection_record(inspection_time);
CREATE INDEX idx_record_sync_status ON inspection_record(sync_status);
```

#### 3.3 inspection_item_result（巡查项目结果表）⭐️

```sql
-- 巡查项目结果表
CREATE TABLE inspection_item_result (
    result_id           BIGSERIAL PRIMARY KEY,
    record_id           BIGINT NOT NULL COMMENT '关联记录ID',
    item_id             BIGINT NOT NULL COMMENT '巡查项目ID',
    item_name           VARCHAR(100) NOT NULL COMMENT '巡查项目名称',
    item_type           VARCHAR(20) NOT NULL COMMENT '项目类型（status/numeric/text）',
    actual_value        VARCHAR(200) NOT NULL COMMENT '实际值',
    is_abnormal         SMALLINT DEFAULT 0 NOT NULL COMMENT '是否异常（0=正常 1=异常）',
    abnormal_remark     VARCHAR(500) COMMENT '异常说明',
    create_time         TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,

    CONSTRAINT fk_result_record FOREIGN KEY (record_id) REFERENCES inspection_record(record_id) ON DELETE CASCADE,
    CONSTRAINT fk_result_item FOREIGN KEY (item_id) REFERENCES inspection_item(item_id),
    CONSTRAINT chk_result_type CHECK (item_type IN ('status', 'numeric', 'text')),
    CONSTRAINT chk_result_abnormal CHECK (is_abnormal IN (0, 1))
);

COMMENT ON TABLE inspection_item_result IS '巡查项目结果表';
COMMENT ON COLUMN inspection_item_result.result_id IS '结果ID（主键）';
COMMENT ON COLUMN inspection_item_result.record_id IS '关联记录ID';
COMMENT ON COLUMN inspection_item_result.item_id IS '巡查项目ID';
COMMENT ON COLUMN inspection_item_result.item_name IS '巡查项目名称（冗余字段，便于查询）';
COMMENT ON COLUMN inspection_item_result.item_type IS '项目类型（status/numeric/text）';
COMMENT ON COLUMN inspection_item_result.actual_value IS '实际值';
COMMENT ON COLUMN inspection_item_result.is_abnormal IS '是否异常（0=正常 1=异常）';
COMMENT ON COLUMN inspection_item_result.abnormal_remark IS '异常说明';

-- 索引
CREATE INDEX idx_result_record_id ON inspection_item_result(record_id);
CREATE INDEX idx_result_item_id ON inspection_item_result(item_id);
CREATE INDEX idx_result_item_type ON inspection_item_result(item_type);
CREATE INDEX idx_result_abnormal ON inspection_item_result(is_abnormal);
CREATE INDEX idx_result_create_time ON inspection_item_result(create_time);
```

---

### 4. 通知域表结构

#### 4.1 sys_notification（推送通知表）

```sql
-- 推送通知表
CREATE TABLE sys_notification (
    notification_id     BIGSERIAL PRIMARY KEY,
    notification_type   VARCHAR(50) NOT NULL COMMENT '通知类型（task_reminder/abnormal_alert/system）',
    user_id             BIGINT NOT NULL COMMENT '接收用户ID',
    title               VARCHAR(200) NOT NULL COMMENT '通知标题',
    content             TEXT NOT NULL COMMENT '通知内容',
    related_task_id     BIGINT COMMENT '关联任务ID（type=task_reminder时使用）',
    related_record_id   BIGINT COMMENT '关联记录ID（type=abnormal_alert时使用）',
    push_status         SMALLINT DEFAULT 0 NOT NULL COMMENT '推送状态（0=待推送 1=已推送 2=推送失败）',
    push_time           TIMESTAMP COMMENT '推送时间',
    read_status         SMALLINT DEFAULT 0 NOT NULL COMMENT '已读状态（0=未读 1=已读）',
    read_time           TIMESTAMP COMMENT '已读时间',
    create_time         TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL,

    CONSTRAINT fk_notification_user FOREIGN KEY (user_id) REFERENCES sys_user(user_id),
    CONSTRAINT fk_notification_task FOREIGN KEY (related_task_id) REFERENCES inspection_task(task_id),
    CONSTRAINT fk_notification_record FOREIGN KEY (related_record_id) REFERENCES inspection_record(record_id),
    CONSTRAINT chk_notification_type CHECK (notification_type IN ('task_reminder', 'abnormal_alert', 'system')),
    CONSTRAINT chk_notification_push_status CHECK (push_status IN (0, 1, 2)),
    CONSTRAINT chk_notification_read_status CHECK (read_status IN (0, 1))
);

COMMENT ON TABLE sys_notification IS '推送通知表';
COMMENT ON COLUMN sys_notification.notification_id IS '通知ID（主键）';
COMMENT ON COLUMN sys_notification.notification_type IS '通知类型（task_reminder/abnormal_alert/system）';
COMMENT ON COLUMN sys_notification.user_id IS '接收用户ID';
COMMENT ON COLUMN sys_notification.title IS '通知标题';
COMMENT ON COLUMN sys_notification.content IS '通知内容';
COMMENT ON COLUMN sys_notification.related_task_id IS '关联任务ID（type=task_reminder时使用）';
COMMENT ON COLUMN sys_notification.related_record_id IS '关联记录ID（type=abnormal_alert时使用）';
COMMENT ON COLUMN sys_notification.push_status IS '推送状态（0=待推送 1=已推送 2=推送失败）';
COMMENT ON COLUMN sys_notification.push_time IS '推送时间';
COMMENT ON COLUMN sys_notification.read_status IS '已读状态（0=未读 1=已读）';
COMMENT ON COLUMN sys_notification.read_time IS '已读时间';

-- 索引
CREATE INDEX idx_notification_user_id ON sys_notification(user_id);
CREATE INDEX idx_notification_type ON sys_notification(notification_type);
CREATE INDEX idx_notification_push_status ON sys_notification(push_status);
CREATE INDEX idx_notification_read_status ON sys_notification(read_status);
CREATE INDEX idx_notification_create_time ON sys_notification(create_time);
CREATE INDEX idx_notification_user_read ON sys_notification(user_id, read_status);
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

CREATE TRIGGER trigger_update_inspection_task_timestamp
    BEFORE UPDATE ON inspection_task
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trigger_update_inspection_record_timestamp
    BEFORE UPDATE ON inspection_record
    FOR EACH ROW
    EXECUTE FUNCTION update_timestamp();
```

---

## 初始化数据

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

**ON DELETE CASCADE**:
- `route_point.route_id` → `inspection_route.route_id`（删除路线时自动删除路线点位关联）
- `inspection_item.point_id` → `inspection_point.point_id`（删除点位时自动删除巡查项目）
- `inspection_time_slot.period_id` → `inspection_time_period.period_id`（删除时段定义时自动删除时段信息）
- `inspection_item_result.record_id` → `inspection_record.record_id`（删除巡检记录时自动删除项目结果）
- `sys_user_role.user_id` / `role_id`（删除用户/角色时自动删除关联）
- `sys_role_menu.role_id` / `menu_id`（删除角色/菜单时自动删除关联）

**无级联删除**（默认 RESTRICT）:
- `inspection_route.period_id` → `inspection_time_period.period_id`（时段定义被引用时禁止删除）
- `inspection_route.cycle_id` → `inspection_cycle.cycle_id`（周期规则被引用时禁止删除）
- `inspection_task.route_id` → `inspection_route.route_id`（路线有任务时禁止删除）

### 2. 索引设计原则

**单列索引**:
- 所有外键字段
- 高频查询字段（status、task_date、inspection_time 等）
- 唯一性字段（username、point_code、nfc_uid 等）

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
   - ⚠️ **注意**: `inspection_cycle` 必须在 `inspection_route` 之前创建（外键依赖）
3. 创建巡检执行域表（inspection_task → inspection_record → inspection_item_result）
4. 创建通知域表（sys_notification）
5. 创建触发器（update_timestamp 函数 + 所有表的触发器）
6. 插入初始化数据（部门 → 角色 → 用户 → 时段 → 周期）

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

1. **17 张数据表**：用户权限域（6张）、巡检配置域（7张）、巡检执行域（3张）、通知域（1张）
2. **完整的 DDL 脚本**：建表语句、索引、外键约束、字段注释
3. **触发器机制**：自动更新 update_time 字段
4. **初始化数据**：部门、角色、用户、时段、周期
5. **设计说明**：外键策略、索引设计、配置锁定、可复用配置、时段跨天、周期计算

这些表结构基于**传统表关联**（而非 JSONB），确保了 SQL 查询友好、类型安全、维护简单，完全满足 MVP 阶段的性能需求。

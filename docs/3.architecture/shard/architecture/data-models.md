# Data Models

本节定义了**设备巡检管理系统**的核心数据模型。这些模型是**前后端共享的数据结构**，后端使用 Java Entity 类，前端使用 TypeScript 接口。

### 数据模型设计原则

1. **类型安全**: 所有模型使用 TypeScript 接口定义，确保前后端类型一致
2. **可序列化**: 所有模型支持 JSON 序列化/反序列化（前后端数据交换）
3. **数据库映射**: 后端模型通过 MyBatis-Flex 映射到 PostgreSQL 表
4. **逻辑外键**: 使用逻辑外键而非物理外键，由程序控制数据完整性
5. **逻辑删除**: 所有业务表包含 deleted 字段（0=未删除 1=已删除），不进行物理删除
6. **审计字段**: 所有业务表包含审计字段（createTime, updateTime, createBy, updateBy）
7. **传统表关联优先**: 考虑到并发量不大，优先使用传统的表关联方式，保持数据结构清晰
8. **多数据源支持**: 支持主从数据库配置，读写分离

---

### 核心数据模型总览

系统包含以下核心数据模型，按业务领域分类：

#### 1. 用户权限域 (User & Permission Domain)
- **Tenant**: 租户信息 ⭐️ 新增（MVP阶段最小化实现）
- **User**: 用户信息
- **Department**: 部门信息（数据隔离依据）
- **Role**: 角色信息（RBAC）

#### 2. 巡检配置域 (Inspection Configuration Domain)
- **InspectionPoint**: 巡检点位
- **InspectionItem**: 巡查项目（点位的检查项）
- **InspectionTimePeriod**: 时段定义 ⭐️
- **InspectionTimeSlot**: 时段信息 ⭐️
- **InspectionRoute**: 巡检路线
- **InspectionCycle**: 巡检周期规则

#### 3. 巡检执行域 (Inspection Execution Domain)
- **InspectionSuspension**: 暂停管理 ⭐️ 新增
- **InspectionTask**: 巡检任务（由周期规则生成）
- **InspectionTaskSnapshot**: 任务配置快照 ⭐️ 新增
- **InspectionRecord**: 巡检记录（巡检员执行结果）
- **InspectionItemResult**: 巡查项目结果 ⭐️ 独立表设计

#### 4. 通知域 (Notification Domain)
- **Notification**: 推送通知记录

---

### 1. 用户权限域数据模型

#### 1.1 Tenant（租户）⭐️ 新增（MVP阶段最小化实现）

**用途**: 存储租户信息，支持 SaaS 多租户模式（MVP 阶段仅创建单个默认租户）

**TypeScript 接口定义**:
```typescript
/**
 * 租户信息
 */
interface Tenant {
  /** 租户ID（主键） */
  tenantId: number;

  /** 租户名称 */
  tenantName: string;

  /** 租户编码（唯一） */
  tenantCode: string;

  /** 联系人姓名 */
  contactName?: string;

  /** 联系电话 */
  contactPhone?: string;

  /** 联系邮箱 */
  contactEmail?: string;

  /** 存储配额（字节，默认10GB） */
  storageQuota: number;

  /** 已用存储（字节） */
  storageUsed: number;

  /** 过期日期（可为空表示永久） */
  expireDate?: string; // ISO 8601 日期格式

  /** 租户状态（0=正常 1=停用 2=过期） */
  status: 0 | 1 | 2;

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

**MVP 阶段实现说明**:
- **最小化实现**: 仅创建表结构和默认租户（tenantId=1），不实现完整的多租户隔离
- **应用配置**: 在 `application.yml` 中硬编码 `tenant.id=1`
- **存储配额**: 支持存储配额管理和检查（文件上传时验证）
- **Phase 2 扩展**: 后续版本将实现完整的多租户功能（租户切换、数据隔离、租户管理后台）

**关系**:
- 拥有多个 **Department**（1:N）
- 拥有多个 **User**（1:N）

---

#### 1.2 User（用户）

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
- ⚠️ **独立字段存储**：将 itemConfig 拆分为独立字段（minValue/maxValue/unit/options），便于 SQL 查询和维护
- 不同类型使用不同字段：status 类型使用 options，numeric 类型使用 minValue/maxValue/unit，text 类型不使用配置字段
- 支持逻辑删除：deleted 字段标记删除状态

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

#### 3.1 InspectionSuspension（暂停管理）⭐️ 新增

**用途**: 管理点位或路线的暂停状态，暂停期间不生成巡检任务

**TypeScript 接口定义**:
```typescript
/**
 * 暂停类型枚举
 */
enum SuspensionType {
  /** 点位暂停 */
  POINT = 'point',
  /** 路线暂停 */
  ROUTE = 'route'
}

/**
 * 暂停状态枚举
 */
enum SuspensionStatus {
  /** 暂停中 */
  ACTIVE = 0,
  /** 已恢复 */
  RECOVERED = 1,
  /** 已取消 */
  CANCELLED = 2
}

/**
 * 暂停管理
 */
interface InspectionSuspension {
  /** 暂停单ID（主键） */
  suspensionId: number;

  /** 暂停类型（point=点位暂停 route=路线暂停） */
  suspensionType: SuspensionType;

  /** 关联点位ID（suspensionType=point时使用） */
  pointId?: number;

  /** 关联点位信息 */
  point?: InspectionPoint;

  /** 关联路线ID（suspensionType=route时使用） */
  routeId?: number;

  /** 关联路线信息 */
  route?: InspectionRoute;

  /** 所属部门ID */
  deptId: number;

  /** 所属部门名称 */
  deptName?: string;

  /** 暂停理由 */
  suspensionReason: string;

  /** 暂停开始时间 */
  startTime: string; // ISO 8601

  /** 预计结束时间（可为空表示长期暂停） */
  estimatedEndTime?: string;

  /** 实际结束时间（恢复时填写） */
  actualEndTime?: string;

  /** 暂停状态（0=暂停中 1=已恢复 2=已取消） */
  status: SuspensionStatus;

  /** 恢复备注 */
  recoveryNote?: string;

  /** 创建时间 */
  createTime: string;

  /** 更新时间 */
  updateTime: string;

  /** 创建人ID */
  createBy?: number;

  /** 更新人ID */
  updateBy?: number;
}
```

**关系**:
- 可关联一个 **InspectionPoint**（N:1，可选）
- 可关联一个 **InspectionRoute**（N:1，可选）
- 属于一个 **Department**（N:1）

**业务逻辑**:
- **点位暂停**: suspensionType='point'，填写 pointId，该点位在暂停期间不生成任务
- **路线暂停**: suspensionType='route'，填写 routeId，该路线在暂停期间不生成任务
- **暂停期间判断**: 任务生成引擎在生成任务时，检查该点位/路线是否有状态为"暂停中"(status=0)的暂停单
- **自动恢复**: 定时任务检查 estimatedEndTime，自动将已到期的暂停单更新为"已恢复"状态
- **手动恢复**: 管理员可手动设置 actualEndTime 和 recoveryNote，将状态更新为"已恢复"

---

#### 3.2 InspectionTask（巡检任务）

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

#### 3.3 InspectionTaskSnapshot（任务配置快照）⭐️ 新增

**用途**: 任务生成时保存配置快照（JSONB格式），确保配置修改不影响已生成的任务

**TypeScript 接口定义**:
```typescript
/**
 * 任务配置快照
 */
interface InspectionTaskSnapshot {
  /** 快照ID（主键） */
  snapshotId: number;

  /** 关联任务ID（一对一关系） */
  taskId: number;

  /** 路线配置快照 */
  routeSnapshot: {
    routeId: number;
    routeName: string;
    routeCode: string;
    deptId: number;
  };

  /** 点位列表快照（按顺序，包含巡查项目） */
  pointsSnapshot: Array<{
    pointId: number;
    pointName: string;
    pointCode: string;
    nfcUid: string;
    location: string;
    orderNum: number;
    inspectionItems: Array<{
      itemId: number;
      itemName: string;
      itemType: 'status' | 'numeric' | 'text';
      options?: string; // 状态型使用
      minValue?: number; // 数值型使用
      maxValue?: number; // 数值型使用
      unit?: string; // 数值型使用
      required: 0 | 1;
      orderNum: number;
    }>;
  }>;

  /** 时段配置快照（可为空） */
  timePeriodSnapshot?: {
    periodId: number;
    periodName: string;
    timeSlots: Array<{
      slotId: number;
      startTime: string;
      endTime: string;
      isCrossDay: 0 | 1;
    }>;
  };

  /** 周期规则快照 */
  cycleSnapshot: {
    cycleId: number;
    cycleName: string;
    cycleType: 'daily' | 'weekly' | 'monthly' | 'temporary' | 'specific';
    interval?: number;
    weekdays?: string;
    monthDays?: string;
    specificDates?: string;
    effectiveStartDate: string;
    effectiveEndDate?: string;
  };

  /** 创建时间（快照创建时间） */
  createdAt: string; // ISO 8601
}
```

**关系**:
- 属于一个 **InspectionTask**（1:1）

**业务逻辑**:
- **快照创建时机**: 任务生成引擎在创建任务时，同时创建配置快照
- **快照用途**: 移动端下载任务时获取快照数据，确保巡检时使用的配置与任务生成时一致
- **配置修改隔离**: 后续对路线、点位、巡查项目的配置修改不会影响已生成的任务
- **快照删除**: 任务删除时级联删除对应的快照记录
- **JSONB优势**: 利用 PostgreSQL JSONB 类型存储结构化数据，支持 JSON 查询和索引

---

#### 3.4 InspectionRecord（巡检记录）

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

  /** 验证方式（NFC=NFC验证，QRCODE=二维码验证） ⭐ 新增 */
  verificationMethod: 'NFC' | 'QRCODE';

  /** NFC 签到 UID（NFC模式时使用） */
  nfcUid?: string;

  /** 二维码原始内容（二维码模式时使用，JSON字符串，用于追溯） ⭐ 新增 */
  qrcodeContent?: string;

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
- ⚠️ **独立关联表**：itemResults 使用独立关联表 InspectionItemResult 存储，便于查询和统计
- 支持逻辑删除：deleted 字段标记删除状态
- 使用逻辑外键：taskId、pointId、inspectorId 为逻辑外键，程序层面保证数据一致性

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
- ⚠️ **独立表设计**：便于 SQL 查询和统计分析
- 支持按项目类型、异常状态等维度查询分析
- 使用逻辑外键：recordId、itemId 为逻辑外键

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

#### 1. **为什么使用传统表关联？**

**决策**: InspectionItem、InspectionCycle、InspectionRecord 均使用传统字段/关联表，不使用 JSONB

**理由**:
- ✅ **并发量不大**: MVP 阶段支持 500 点位、100 路线、50 并发用户，传统表关联性能完全满足
- ✅ **SQL 查询友好**: 支持标准 SQL 查询，便于统计分析（如：查询所有数值型项目的最大值、查询所有异常项目）
- ✅ **类型约束**: 数据库级别的类型约束（如 minValue/maxValue 为 DECIMAL 类型），避免数据类型错误
- ✅ **扩展性**: 新增字段通过 ALTER TABLE 即可，无需改动应用代码
- ✅ **维护简单**: DBA 和运维人员更熟悉传统表结构，降低维护成本

---

#### 2. **为什么使用逻辑外键而非物理外键？**

**决策**: 所有表关联使用逻辑外键，程序层面保证数据完整性

**理由**:
- ✅ **灵活性高**: 删除和更新操作不受物理外键约束限制
- ✅ **性能优化**: 避免外键检查带来的性能开销
- ✅ **多数据源友好**: 跨数据源时物理外键无法生效，逻辑外键更灵活
- ✅ **程序可控**: 业务逻辑层控制数据一致性，可根据需求灵活处理
- ✅ **支持逻辑删除**: 逻辑删除情况下物理外键会失效

**实现方式**:
- 在业务代码中校验关联数据存在性
- 使用索引优化关联查询性能（保留关联字段的索引）
- 定期数据一致性检查任务

---

#### 3. **为什么使用逻辑删除？**

**决策**: 所有业务表包含 deleted 字段，使用逻辑删除而非物理删除

**理由**:
- ✅ **数据可恢复**: 误删除数据可以恢复
- ✅ **审计追溯**: 保留完整的数据历史记录
- ✅ **关联数据安全**: 避免级联删除导致的数据丢失
- ✅ **统计分析**: 可以统计删除数据的趋势和规律

**实现方式**:
```sql
-- 所有业务表添加 deleted 字段
deleted SMALLINT DEFAULT 0 NOT NULL  -- 0=未删除 1=已删除

-- 查询时过滤已删除数据
SELECT * FROM inspection_point WHERE deleted = 0;

-- 删除操作改为更新
UPDATE inspection_point SET deleted = 1, update_time = NOW() WHERE point_id = ?;
```

---

#### 4. **为什么支持多数据源配置？**

**决策**: 系统支持主从数据库配置，实现读写分离

**理由**:
- ✅ **读写分离**: 查询操作使用从库，减轻主库压力
- ✅ **高可用**: 主库故障时可切换到从库
- ✅ **性能优化**: 大量查询场景下提升系统性能
- ✅ **扩展性**: 为后续分库分表做准备

**实现方式**:
- 使用 MyBatis-Flex 的多数据源支持
- 配置主库（master）和从库（slave）
- 读操作自动路由到从库，写操作路由到主库
- 使用 `@DS("slave")` 注解指定数据源

---

#### 5. **为什么新增 InspectionTimePeriod 和 InspectionTimeSlot？**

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

#### 6. **为什么 InspectionCycle 是可复用配置？**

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

#### 7. **为什么 InspectionItemResult 单独建表？**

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

#### 8. **为什么周期配置使用多个字段而非 JSONB？**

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

#### 9. **为什么使用 lockCount 字段？**

**决策**: InspectionPoint 和 InspectionRoute 表增加 lockCount 字段

**理由**:
- ✅ **配置锁定**: 任务生成后,离线巡检员读取的配置可能与服务器不一致，锁定机制防止配置修改
- ✅ **计数机制**: 多个任务引用同一路线/点位，lockCount 计数器记录引用次数，所有任务完成后才解锁
- ✅ **简单高效**: 无需额外的锁表，一个整数字段即可实现

**实现逻辑**:
- 任务生成时：`UPDATE inspection_route SET lock_count = lock_count + 1 WHERE route_id = ?`
- 任务完成/过期时：`UPDATE inspection_route SET lock_count = lock_count - 1 WHERE route_id = ?`
- 锁定判断：`lock_count > 0` 时禁止修改配置

---

#### 10. **为什么使用 syncStatus 字段？**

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

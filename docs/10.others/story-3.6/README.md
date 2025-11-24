# Story 3.6: 任务列表查看与导出功能 - SQL变更说明

## 概述

Story 3.6 实现了巡检任务列表查看、详情查看、展开行查看巡检点、删除任务等功能。

## SQL 变更

### 菜单和权限

Story 3.6 **无需创建新的菜单和权限**，复用 Story 3.4 已创建的菜单和权限：

#### 使用的菜单

- **菜单ID**: 2040
- **菜单名称**: 巡检任务管理
- **路径**: `inspection/task/index`
- **组件**: `inspection/task/index.vue`

#### 使用的权限

Story 3.6 功能使用以下权限（已在 Story 3.4 中创建）：

| 权限ID | 权限名称 | 权限标识 | Story 3.6 使用场景 |
|--------|---------|----------|-------------------|
| 2040   | 任务管理菜单 | `inspection:task:list` | 菜单显示、列表接口 |
| 2041   | 任务查询 | `inspection:task:query` | 详情接口、巡检点查询 |
| 2044   | 任务删除 | `inspection:task:remove` | 删除任务接口 |

#### 未使用的权限

以下权限在 Story 3.6 中暂未使用：

| 权限ID | 权限名称 | 权限标识 | 说明 |
|--------|---------|----------|------|
| 2042   | 任务生成 | `inspection:task:generate` | Story 3.4 任务生成功能 |
| 2043   | 任务修改 | `inspection:task:edit` | 预留给未来功能 |
| 2045   | 任务导出 | `inspection:task:export` | 用户决定暂不实现 |

## 数据库表变更

Story 3.6 **无需创建新表或修改现有表结构**，使用 Story 3.4 已创建的表：

- `inspection_task` - 巡检任务主表
- `inspection_route` - 巡检路线表（关联查询）
- `inspection_cycle` - 巡检周期表（关联查询）
- `inspection_time_period` - 巡检时段表（关联查询）
- `inspection_route_point` - 路线点位关联表（展开行查询）
- `inspection_point` - 巡检点表（展开行查询）

## 实现的功能

### 1. 任务列表查看（权限：inspection:task:list）

**接口**: `GET /inspection/task/list`

**查询条件**：
- 任务日期范围（startDate, endDate）
- 所属部门（deptId）
- 巡检路线名称（routeName，模糊查询）
- 任务状态（statuses，支持多选）
- 周期类型（cycleType）

**返回字段**：
- 任务基本信息（任务ID、任务日期、状态）
- 路线信息（路线名称、路线编号）
- 周期信息（周期名称、周期类型）
- 时段信息（时段名称）
- 统计信息（巡检点数量）
- 创建信息（创建人、创建时间）

### 2. 任务详情查看（权限：inspection:task:query）

**接口**: `GET /inspection/task/{taskId}`

**功能**：
- 查询任务完整信息
- 包含周期配置快照（JSON格式）
- 包含时段配置快照（JSON格式）
- 包含巡检点列表
- 显示创建人、更新人信息

**展示方式**：使用 Drawer 侧边栏显示详情

### 3. 展开行查看巡检点（权限：inspection:task:query）

**接口**: `GET /inspection/task/{taskId}/points`

**功能**：
- 查询任务关联的所有巡检点
- 按序号排序显示
- 显示点位详细信息（编号、名称、卡ID、设备类型、位置等）
- 显示是否强制拍照

**实现方式**：
- 通过任务的 route_id 关联 inspection_route_point
- 再关联 inspection_point 获取点位详细信息
- 按 sequence_num 排序

### 4. 删除任务（权限：inspection:task:remove）

**接口**: `DELETE /inspection/task/{taskIds}`

**业务规则**：
- 仅允许删除状态为"未开始"的任务
- 支持批量删除
- 使用软删除（设置 is_deleted=1）
- 已开始或已完成的任务不允许删除

## 前端实现

### 页面位置
`/mnt/e/Dev/Java/workspace/shebeixunjian/ruoyiflex-elementplus-ts/src/views/inspection/task/index.vue`

### API 接口位置
`/mnt/e/Dev/Java/workspace/shebeixunjian/ruoyiflex-elementplus-ts/src/api/inspection/task/`

### 主要功能模块

1. **搜索表单**
   - 日期范围选择器
   - 部门树选择器
   - 路线名称模糊搜索
   - 状态多选（未开始、进行中、已完成）
   - 周期类型选择

2. **数据表格**
   - 分页显示
   - 支持多选
   - 展开行显示巡检点
   - 状态标签显示
   - 操作按钮（详情、删除）

3. **展开行功能**
   - 点击展开图标加载巡检点数据
   - 显示点位序号、编号、名称、位置等信息
   - 懒加载机制（点击时才加载）

4. **详情 Drawer**
   - 右侧侧滑显示
   - 分组显示：基本信息、周期快照、时段快照、巡检点列表
   - 使用 el-descriptions 组件展示信息
   - 使用 el-table 展示巡检点列表

5. **删除功能**
   - 支持单个删除和批量删除
   - 状态校验（仅允许删除未开始的任务）
   - 二次确认提示
   - 删除后刷新列表

## 后端实现

### Controller 层
`InspectionTaskController.java` - `/inspection/task/*`

新增接口：
- `GET /list` - 任务列表（分页）
- `GET /{taskId}` - 任务详情
- `GET /{taskId}/points` - 任务巡检点列表
- `DELETE /{taskIds}` - 批量删除任务

### Service 层
`InspectionTaskServiceImpl.java`

新增方法：
- `selectTaskPage(InspectionTaskBo bo)` - 分页查询任务
- `selectTaskDetailById(Long taskId)` - 查询详情（含快照解析）
- `selectTaskPoints(Long taskId)` - 查询巡检点
- `deleteTaskByIds(Long[] taskIds)` - 批量删除（状态校验）

### Mapper 层
`InspectionTaskMapper.java` 和 `InspectionTaskMapper.xml`

新增 SQL 查询：
- `selectTaskPage` - 关联查询 route、cycle、period、dept、user
- `selectTaskDetailById` - 查询详情并关联名称
- `selectTaskPoints` - 通过 route_id 关联查询点位列表

## 技术要点

### 1. 关联查询
使用 LEFT JOIN 关联多张表，一次查询获取所有必要信息，避免 N+1 查询问题。

### 2. JSON 快照解析
周期和时段配置以 JSON 字符串存储在任务表中，Service 层使用 hutool 的 JSONUtil 解析为 Map 对象返回给前端。

### 3. 懒加载
展开行的巡检点数据采用懒加载机制，点击展开时才发起请求，减少初始加载时间。

### 4. 软删除
删除任务时设置 `is_deleted=1` 而非物理删除，保留数据以便审计和追溯。

### 5. 状态校验
删除前检查任务状态，确保只删除"未开始"的任务，防止误删进行中或已完成的任务。

## 注意事项

1. **权限控制**: 前端页面使用 `v-hasPermi` 指令控制按钮显示，后端使用 `@SaCheckPermission` 注解控制接口访问
2. **数据隔离**: 所有查询自动应用租户隔离（BaseMapper 自动处理）
3. **逻辑外键**: 使用逻辑外键而非物理外键，在应用层保证数据完整性
4. **乐观锁**: 任务表使用 version 字段实现乐观锁，防止并发修改

## 参考文档

- Story 3.4: 手动任务生成
- Story 2.1: 巡检点基本信息管理
- Story 2.3: 巡查项目管理
- Story 3.1: 巡检路线基本信息管理

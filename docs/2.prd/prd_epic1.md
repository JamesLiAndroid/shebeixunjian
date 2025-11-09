# 设备巡检管理系统 PRD - Epic 1详细用户故事

**文档版本**: 1.0
**创建日期**: 2025-11-04
**说明**: 本文档包含Epic 1: 基础设施与权限管理的详细用户故事

## ✅ 开发状态：已完成 (Development Completed)

**完成日期**：2025-11-09
**开发模型**：claude-sonnet-4-5-20250929
**整体完成度**：100%
**脚手架覆盖率**：98%

**详细完成报告**：请查看 [EPIC1-开发完成记录.md](./shard/prd_epic1/EPIC1-开发完成记录.md)

---

## Epic 1: 基础设施与权限管理 (Foundation and Access Control)

**Epic目标**：建立项目基础设施、RBAC权限体系和基于部门的数据隔离能力，同时提供完整的用户和角色管理功能。

**涵盖功能需求**：FR1-FR5

**可交付成果**：
- 完整的用户认证和授权系统（登录、JWT、刷新令牌）
- 三层角色体系（超级管理员、部门管理员、巡检员）
- 基于部门的RBAC权限模型和数据隔离
- 2-3层部门树形结构管理
- 动态菜单系统（基于角色权限）
- 数据字典管理（支持可配置枚举值）
- 操作日志记录和查询

**验收标准**：
- 用户可以登录系统并根据角色查看不同的菜单
- 部门管理员只能查看和管理本部门及下属部门的数据
- 所有关键操作都有审计日志记录

---

### Story 1.1: 用户登录与身份认证

**作为** 系统用户（超级管理员/部门管理员/巡检员）
**我想要** 使用用户名和密码登录系统
**以便** 访问系统功能并保证数据安全

**验收标准**：
- [ ] 登录页面显示用户名输入框、密码输入框、登录按钮
- [ ] 用户输入正确的用户名和密码，点击登录后成功进入系统首页
- [ ] 用户输入错误的用户名或密码，显示错误提示"用户名或密码错误"
- [ ] 登录成功后，系统生成JWT访问令牌（有效期≤2小时）和刷新令牌（有效期≤7天）
- [ ] 访问令牌存储在HTTP-only Cookie中，防止XSS攻击
- [ ] 登录失败3次后，账号锁定15分钟，显示提示"账号已锁定，请15分钟后重试"
- [ ] 支持"记住密码"功能（可选），勾选后下次自动填充用户名
- [ ] 登录操作记录到操作日志（用户名、登录时间、IP地址、登录结果）

**技术说明**：
- 使用Sa-Token框架实现JWT认证
- 密码使用BCrypt加盐哈希存储（不可逆）
- 所有通信使用HTTPS/TLS 1.3加密

**数据库表结构**：

```sql
-- 用户表
CREATE TABLE sys_user (
    user_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_code VARCHAR(50) NOT NULL UNIQUE COMMENT '用户工号',
    username VARCHAR(50) NOT NULL UNIQUE COMMENT '用户名',
    nickname VARCHAR(50) NOT NULL COMMENT '姓名',
    password VARCHAR(128) NOT NULL COMMENT '密码（BCrypt加密）',
    phone VARCHAR(20) NOT NULL COMMENT '手机号',
    email VARCHAR(100) COMMENT '邮箱',
    gender CHAR(1) COMMENT '性别（M/F）',
    dept_id BIGINT NOT NULL COMMENT '部门ID',
    role_id BIGINT NOT NULL COMMENT '角色ID',
    status CHAR(1) DEFAULT '1' COMMENT '状态（0停用/1启用）',
    login_failure_count INT DEFAULT 0 COMMENT '登录失败次数',
    lock_until TIMESTAMP COMMENT '锁定截止时间',
    last_login_time TIMESTAMP COMMENT '最后登录时间',
    last_login_ip VARCHAR(50) COMMENT '最后登录IP',
    remark VARCHAR(500) COMMENT '备注',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    version INT DEFAULT 1 COMMENT '乐观锁版本号',
    create_by VARCHAR(64) COMMENT '创建人',
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_by VARCHAR(64) COMMENT '更新人',
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    deleted TINYINT DEFAULT 0 COMMENT '逻辑删除(0未删除/1已删除)',
    INDEX idx_dept_id (dept_id),
    INDEX idx_role_id (role_id),
    INDEX idx_tenant_id (tenant_id)
) COMMENT='系统用户表';
```

**REST API接口**：

```
POST /api/auth/login
功能: 用户登录
请求体: {username, password, remember}
响应: {token, refreshToken, userInfo}

POST /api/auth/logout
功能: 用户登出
响应: {success}

POST /api/auth/refresh
功能: 刷新访问令牌
请求体: {refreshToken}
响应: {token}
```

**UI交互说明**（Element Plus）：

**登录页面**：
- 页面布局：左右分栏，左侧展示产品介绍图片，右侧登录表单
- 表单组件：
  - `el-form` 表单容器
  - `el-input` 用户名输入框（带图标`User`）
  - `el-input` 密码输入框（type="password"，带图标`Lock`）
  - `el-checkbox` 记住密码勾选框
  - `el-button` 登录按钮（type="primary"，全宽）
- 表单校验：
  - 用户名：必填，长度2-50字符
  - 密码：必填，长度6-20字符
- 登录失败提示：使用`el-message`显示错误信息（type="error"）
- 登录成功跳转：跳转到系统首页或用户上次访问的页面

---

### Story 1.2: 基于角色的权限控制（RBAC）

**作为** 超级管理员
**我想要** 为用户分配不同的角色（超级管理员/部门管理员/巡检员）
**以便** 控制不同用户的操作权限

**验收标准**：
- [ ] 系统预定义三种角色：
  - **超级管理员**：拥有所有权限，可管理所有部门的数据
  - **部门管理员**：管理本部门及下属部门的数据，无法管理其他部门
  - **巡检员**：只能使用移动端APP进行巡检，查看本人的巡检记录
- [ ] 超级管理员可以在"角色管理"页面创建、编辑、删除角色
- [ ] 为角色分配权限时，显示完整的菜单权限树（包含一级菜单、二级菜单、按钮权限）
- [ ] 角色权限支持勾选"全选"、"展开/折叠"操作
- [ ] 用户登录后，系统根据用户的角色动态加载菜单（只显示有权限的菜单）
- [ ] 用户尝试访问无权限的功能时，返回HTTP 403错误，页面显示"无权限访问"
- [ ] 角色权限修改后，已登录的用户需重新登录才能生效（或访问令牌刷新时生效）

**技术说明**：
- 使用Sa-Token的RBAC权限模型
- 菜单权限存储在`sys_menu`表，角色权限关联存储在`sys_role_menu`表
- 前端动态路由根据权限菜单生成（Vue Router动态路由）

**数据库表结构**：

```sql
-- 角色表
CREATE TABLE sys_role (
    role_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    role_name VARCHAR(50) NOT NULL COMMENT '角色名称',
    role_key VARCHAR(50) NOT NULL COMMENT '角色标识（如admin、dept_manager、inspector）',
    role_sort INT DEFAULT 0 COMMENT '显示顺序',
    status CHAR(1) DEFAULT '1' COMMENT '状态（0停用/1启用）',
    remark VARCHAR(500) COMMENT '备注',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    create_by VARCHAR(64) COMMENT '创建人',
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_by VARCHAR(64) COMMENT '更新人',
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    deleted TINYINT DEFAULT 0 COMMENT '逻辑删除',
    UNIQUE KEY uk_role_key_tenant (role_key, tenant_id),
    INDEX idx_tenant_id (tenant_id)
) COMMENT='角色表';

-- 角色菜单关联表
CREATE TABLE sys_role_menu (
    role_id BIGINT NOT NULL COMMENT '角色ID',
    menu_id BIGINT NOT NULL COMMENT '菜单ID',
    PRIMARY KEY (role_id, menu_id)
) COMMENT='角色菜单关联表';
```

**REST API接口**：

```
GET /api/system/role/list
功能: 查询角色列表
参数: roleName, roleKey, status, pageNum, pageSize
响应: {rows: [...], total: N}

GET /api/system/role/:roleId
功能: 查询角色详情
响应: {roleId, roleName, roleKey, menuIds: [...]}

POST /api/system/role
功能: 新增角色
请求体: {roleName, roleKey, remark, menuIds}
响应: {roleId}

PUT /api/system/role/:roleId
功能: 编辑角色
请求体: {roleName, roleKey, remark, menuIds}
响应: {success}

DELETE /api/system/role/:roleId
功能: 删除角色
响应: {success}

GET /api/system/role/:roleId/menuTree
功能: 查询角色分配的菜单树
响应: {menuTree: [...], checkedKeys: [...]}
```

**UI交互说明**（Element Plus）：

**角色管理页面**：
- 页面布局：顶部搜索栏 + 数据表格 + 分页组件
- 搜索栏组件：
  - `el-input` 角色名称搜索框
  - `el-select` 状态筛选（启用/停用）
  - `el-button` 搜索按钮、重置按钮
  - `el-button` 新增角色按钮（type="primary"，权限`system:role:add`）
- 数据表格：
  - `el-table` 表格容器
  - 列：角色名称、角色标识、显示顺序、状态、创建时间、操作
  - 操作按钮：编辑、删除（权限控制）
- 分页组件：`el-pagination`

**角色编辑弹窗**：
- `el-dialog` 弹窗容器
- 表单字段：
  - `el-input` 角色名称（必填）
  - `el-input` 角色标识（必填，仅字母和下划线）
  - `el-input-number` 显示顺序
  - `el-radio-group` 状态（启用/停用）
  - `el-tree` 菜单权限树（show-checkbox、node-key="menuId"、default-expand-all）
  - `el-input` 备注（type="textarea"）
- 操作按钮：确定、取消

---

### Story 1.3: 基于部门的数据隔离

**作为** 部门管理员
**我想要** 只能查看和管理本部门及下属部门的数据
**以便** 确保部门之间的数据安全隔离

**验收标准**：
- [ ] 系统支持2-3层部门树形结构（如：公司 → 生产部 → 车间A）
- [ ] 用户创建时必须指定所属部门
- [ ] 部门管理员登录后，只能看到以下数据：
  - 本部门及下属部门的用户
  - 本部门及下属部门的巡检点
  - 本部门及下属部门的巡检路线
  - 本部门及下属部门的巡检任务
  - 本部门及下属部门的巡检记录
- [ ] 部门管理员无法查看或修改其他部门的数据（兄弟部门、父部门）
- [ ] 超级管理员可以查看和管理所有部门的数据（不受部门限制）
- [ ] 数据列表页面默认显示当前用户所属部门的数据，支持切换到下属部门
- [ ] 数据权限在SQL查询层面实现（通过MyBatis拦截器或WHERE条件自动添加部门过滤）

**技术说明**：
- 使用MyBatis-Flex的数据权限插件或自定义拦截器
- SQL查询自动添加部门ID过滤条件（如：`WHERE dept_id IN (当前部门ID, 下属部门ID列表)`）
- 前端部门选择树组件只显示有权限的部门

**数据权限实现**：

```java
/**
 * 数据权限拦截器
 * 自动为查询添加部门过滤条件
 */
@Component
public class DataScopeInterceptor implements InnerInterceptor {

    @Override
    public void beforeQuery(Executor executor, MappedStatement ms, Object parameter,
                           RowBounds rowBounds, ResultHandler resultHandler,
                           BoundSql boundSql) {
        // 获取当前登录用户
        LoginUser loginUser = SecurityUtils.getLoginUser();

        // 超级管理员不过滤
        if (loginUser.isSuperAdmin()) {
            return;
        }

        // 部门管理员：添加部门过滤
        List<Long> deptIds = loginUser.getDeptIds(); // 当前部门 + 下属部门
        String sql = boundSql.getSql();
        String newSql = sql + " AND dept_id IN (" + String.join(",", deptIds) + ")";

        // 替换SQL
        ...
    }
}
```

**REST API接口**：

```
GET /api/system/user/deptTree
功能: 查询当前用户有权限的部门树
响应: {deptTree: [...]}
```

---

### Story 1.4: 部门管理

**作为** 超级管理员
**我想要** 创建和管理部门树形结构
**以便** 组织企业的组织架构

**验收标准**：
- [ ] 部门管理页面显示树形结构（左侧树+右侧部门详情）
- [ ] 支持创建根部门（顶级部门，如"公司"）
- [ ] 支持在任意部门下创建子部门（最多支持3层）
- [ ] 部门信息包含：部门名称、部门编号、父部门、顺序号、负责人、联系电话、状态（启用/停用）
- [ ] 部门树支持展开/折叠操作
- [ ] 支持拖拽调整部门顺序（可选）
- [ ] 删除部门前需检查：
  - 该部门下是否有子部门（有则禁止删除，提示"请先删除子部门"）
  - 该部门下是否有用户（有则禁止删除，提示"请先将用户转移到其他部门"）
  - 该部门下是否有巡检点、路线（有则禁止删除，提示相应信息）
- [ ] 停用部门后，该部门的用户无法登录（可选）

**技术说明**：
- 部门表结构：`sys_dept` (id, parent_id, dept_name, dept_code, order_num, leader, phone, status)
- 树形结构查询使用递归CTE（PostgreSQL）或自连接查询（MySQL）
- 前端使用Element Plus的Tree组件

**数据库表结构**：

```sql
-- 部门表
CREATE TABLE sys_dept (
    dept_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    parent_id BIGINT DEFAULT 0 COMMENT '父部门ID（0表示顶级部门）',
    dept_name VARCHAR(50) NOT NULL COMMENT '部门名称',
    dept_code VARCHAR(50) COMMENT '部门编号',
    order_num INT DEFAULT 0 COMMENT '显示顺序',
    leader VARCHAR(50) COMMENT '负责人',
    phone VARCHAR(20) COMMENT '联系电话',
    status CHAR(1) DEFAULT '1' COMMENT '状态（0停用/1启用）',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    create_by VARCHAR(64) COMMENT '创建人',
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_by VARCHAR(64) COMMENT '更新人',
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    deleted TINYINT DEFAULT 0 COMMENT '逻辑删除',
    INDEX idx_parent_id (parent_id),
    INDEX idx_tenant_id (tenant_id)
) COMMENT='部门表';
```

**REST API接口**：

```
GET /api/system/dept/tree
功能: 查询部门树
参数: deptName, status
响应: {deptTree: [...]}

GET /api/system/dept/:deptId
功能: 查询部门详情
响应: {deptId, deptName, parentId, ...}

POST /api/system/dept
功能: 新增部门
请求体: {deptName, deptCode, parentId, leader, phone}
响应: {deptId}

PUT /api/system/dept/:deptId
功能: 编辑部门
请求体: {deptName, deptCode, leader, phone, orderNum}
响应: {success}

DELETE /api/system/dept/:deptId
功能: 删除部门
响应: {success}
```

**UI交互说明**（Element Plus）：

**部门管理页面**：
- 页面布局：左右分栏（3:7）
- 左侧部门树：
  - `el-tree` 树形组件（default-expand-all、node-key="deptId"）
  - 右键菜单：新增子部门、编辑、删除
- 右侧部门详情：
  - 顶部操作栏：新增根部门按钮
  - 表单区域：显示选中部门的详细信息
  - 表单字段：部门名称、部门编号、负责人、联系电话、显示顺序、状态
  - 操作按钮：保存、取消

---

### Story 1.5: 用户管理

**作为** 超级管理员或部门管理员
**我想要** 创建、编辑、删除用户
**以便** 管理系统使用人员

**验收标准**：
- [ ] 用户管理页面显示用户列表（工号、姓名、部门、角色、手机号、状态、创建时间）
- [ ] 支持按用户名、手机号、部门、角色筛选用户
- [ ] 创建用户时，输入以下信息：
  - 必填：工号、用户名、姓名、手机号、所属部门、角色
  - 选填：邮箱、性别、备注
  - 初始密码：系统生成默认密码（如"123456"），用户首次登录需修改
- [ ] 编辑用户时，可以修改用户信息、调整部门、变更角色
- [ ] 删除用户前需确认，删除后该用户无法登录
- [ ] 支持批量导入用户（Excel模板，包含工号、姓名、手机号、部门、角色）
- [ ] 支持导出用户列表为Excel
- [ ] 部门管理员只能管理本部门及下属部门的用户，无法管理其他部门的用户
- [ ] 超级管理员可以重置用户密码（重置为默认密码）
- [ ] 用户状态支持"启用/停用"，停用后用户无法登录

**技术说明**：
- 用户表结构：`sys_user` (user_id, user_code, username, nickname, phone, email, dept_id, role_id, status, password)
- 导入导出使用EasyExcel或POI库
- 部门管理员查询用户时自动添加部门过滤条件

**REST API接口**：

```
GET /api/system/user/list
功能: 查询用户列表
参数: username, phone, deptId, roleId, status, pageNum, pageSize
响应: {rows: [...], total: N}

GET /api/system/user/:userId
功能: 查询用户详情
响应: {userId, userCode, username, nickname, deptId, roleId, ...}

POST /api/system/user
功能: 新增用户
请求体: {userCode, username, nickname, phone, email, deptId, roleId}
响应: {userId, defaultPassword}

PUT /api/system/user/:userId
功能: 编辑用户
请求体: {nickname, phone, email, deptId, roleId, status}
响应: {success}

DELETE /api/system/user/:userId
功能: 删除用户
响应: {success}

PUT /api/system/user/:userId/resetPassword
功能: 重置用户密码
响应: {defaultPassword}

POST /api/system/user/import
功能: 批量导入用户
请求体: FormData(file)
响应: {successCount, failCount, errorList}

GET /api/system/user/export
功能: 导出用户列表
响应: Excel文件流
```

**UI交互说明**（Element Plus）：

**用户管理页面**：
- 页面布局：顶部搜索栏 + 数据表格 + 分页组件
- 搜索栏组件：
  - `el-input` 用户名/手机号搜索框
  - `el-tree-select` 部门选择器
  - `el-select` 角色筛选
  - `el-select` 状态筛选
  - `el-button` 搜索、重置、新增用户、导入、导出
- 数据表格：
  - 列：工号、用户名、姓名、部门、角色、手机号、状态、创建时间、操作
  - 操作：编辑、删除、重置密码
- 用户编辑弹窗：
  - 表单字段：工号、用户名、姓名、手机号、邮箱、性别、部门、角色、状态、备注
  - 部门选择使用`el-tree-select`组件
  - 角色选择使用`el-select`组件

---

### Story 1.6: 菜单管理

**作为** 超级管理员
**我想要** 管理系统菜单和按钮权限
**以便** 控制不同角色的功能访问权限

**验收标准**：
- [ ] 菜单管理页面显示树形菜单结构（一级菜单 → 二级菜单 → 按钮权限）
- [ ] 支持创建三种类型的菜单：
  - **目录**（一级菜单，如"系统管理"）
  - **菜单**（二级菜单，如"用户管理"）
  - **按钮**（功能权限，如"新增"、"删除"、"导出"）
- [ ] 菜单信息包含：菜单名称、菜单类型、路由路径、组件路径、图标、顺序号、是否可见、状态
- [ ] 按钮权限信息包含：按钮名称、权限标识（如`system:user:add`）
- [ ] 支持拖拽调整菜单顺序
- [ ] 删除菜单前需检查：
  - 该菜单下是否有子菜单（有则禁止删除）
  - 该菜单是否已分配给角色（有则提示"该菜单已分配给角色，删除后角色将失去该权限"）
- [ ] 菜单修改后，前端动态路由立即生效（无需刷新页面）

**技术说明**：
- 菜单表结构：`sys_menu` (menu_id, parent_id, menu_name, menu_type, route_path, component_path, icon, order_num, visible, status, perms)
- 前端动态路由通过Pinia Store管理，登录后从后端获取菜单权限并生成路由

**数据库表结构**：

```sql
-- 菜单表
CREATE TABLE sys_menu (
    menu_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    parent_id BIGINT DEFAULT 0 COMMENT '父菜单ID（0表示一级菜单）',
    menu_name VARCHAR(50) NOT NULL COMMENT '菜单名称',
    menu_type CHAR(1) NOT NULL COMMENT '菜单类型（M目录/C菜单/F按钮）',
    route_path VARCHAR(200) COMMENT '路由路径',
    component_path VARCHAR(200) COMMENT '组件路径',
    icon VARCHAR(100) COMMENT '菜单图标',
    order_num INT DEFAULT 0 COMMENT '显示顺序',
    visible CHAR(1) DEFAULT '1' COMMENT '是否可见（0隐藏/1显示）',
    status CHAR(1) DEFAULT '1' COMMENT '状态（0停用/1启用）',
    perms VARCHAR(100) COMMENT '权限标识（如system:user:add）',
    remark VARCHAR(500) COMMENT '备注',
    create_by VARCHAR(64) COMMENT '创建人',
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_by VARCHAR(64) COMMENT '更新人',
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    deleted TINYINT DEFAULT 0 COMMENT '逻辑删除',
    INDEX idx_parent_id (parent_id)
) COMMENT='菜单表';
```

**REST API接口**：

```
GET /api/system/menu/tree
功能: 查询菜单树
响应: {menuTree: [...]}

GET /api/system/menu/:menuId
功能: 查询菜单详情
响应: {menuId, menuName, menuType, routePath, ...}

POST /api/system/menu
功能: 新增菜单
请求体: {menuName, menuType, parentId, routePath, componentPath, icon, perms}
响应: {menuId}

PUT /api/system/menu/:menuId
功能: 编辑菜单
请求体: {menuName, routePath, componentPath, icon, orderNum, visible}
响应: {success}

DELETE /api/system/menu/:menuId
功能: 删除菜单
响应: {success}

GET /api/system/menu/routerTree
功能: 查询当前用户的路由菜单树（用于前端动态路由）
响应: {routerTree: [...]}
```

**UI交互说明**（Element Plus）：

**菜单管理页面**：
- 页面布局：顶部操作栏 + 树形表格
- 操作栏：
  - `el-button` 新增一级菜单
  - `el-button` 展开/折叠全部
- 树形表格：
  - `el-table` 表格容器（row-key="menuId"、default-expand-all）
  - 列：菜单名称、图标、类型、路由路径、权限标识、显示顺序、状态、操作
  - 操作：新增子菜单、编辑、删除
- 菜单编辑弹窗：
  - `el-radio-group` 菜单类型（目录/菜单/按钮）
  - `el-tree-select` 父菜单选择
  - `el-input` 菜单名称、路由路径、组件路径、权限标识
  - `el-icon-select` 图标选择器（自定义组件）
  - `el-input-number` 显示顺序
  - `el-radio-group` 是否可见、状态

---

### Story 1.7: 数据字典管理

**作为** 超级管理员
**我想要** 管理系统的可配置枚举值（如巡检点类型、时段类别、周期类别、跳检理由）
**以便** 灵活配置系统的下拉选项和分类

**验收标准**：
- [ ] 数据字典管理页面显示字典类型列表（字典名称、字典类型、状态、创建时间）
- [ ] 支持创建字典类型（如"巡检点类型"、"时段类别"、"周期类别"、"跳检理由"）
- [ ] 点击字典类型，显示该类型下的字典数据列表（字典标签、字典值、顺序号、状态）
- [ ] 支持添加、编辑、删除字典数据
- [ ] 字典数据支持排序（顺序号），影响前端下拉框的显示顺序
- [ ] 字典数据支持"启用/停用"，停用后前端下拉框不显示该选项
- [ ] 系统预置以下字典类型：
  - `inspection_point_type`：巡检点类型
  - `time_period_category`：时段类别
  - `cycle_category`：周期类别（每几天、每几周、每几月、临时、定期）
  - `route_category`：路线类别（巡检、点检）
  - `skip_reason`：跳检理由（下雨、检修、停机、卡坏、其他原因）
  - `inspection_item_type`：巡查项目类型（状态型、数值型、文本型）
- [ ] 前端使用字典时，通过API接口获取字典数据并缓存（Redis缓存1小时）

**技术说明**：
- 字典表结构：
  - `sys_dict_type` (dict_id, dict_name, dict_type, status, remark)
  - `sys_dict_data` (dict_code, dict_type, dict_label, dict_value, dict_sort, status)
- 字典数据缓存在Redis中，键名：`sys:dict:{dict_type}`
- 前端通过Pinia Store管理字典数据

**数据库表结构**：

```sql
-- 字典类型表
CREATE TABLE sys_dict_type (
    dict_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    dict_name VARCHAR(100) NOT NULL COMMENT '字典名称',
    dict_type VARCHAR(100) NOT NULL COMMENT '字典类型',
    status CHAR(1) DEFAULT '1' COMMENT '状态（0停用/1启用）',
    remark VARCHAR(500) COMMENT '备注',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    create_by VARCHAR(64) COMMENT '创建人',
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_by VARCHAR(64) COMMENT '更新人',
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    deleted TINYINT DEFAULT 0 COMMENT '逻辑删除',
    UNIQUE KEY uk_dict_type_tenant (dict_type, tenant_id),
    INDEX idx_tenant_id (tenant_id)
) COMMENT='字典类型表';

-- 字典数据表
CREATE TABLE sys_dict_data (
    dict_code BIGINT PRIMARY KEY AUTO_INCREMENT,
    dict_type VARCHAR(100) NOT NULL COMMENT '字典类型',
    dict_label VARCHAR(100) NOT NULL COMMENT '字典标签',
    dict_value VARCHAR(100) NOT NULL COMMENT '字典值',
    dict_sort INT DEFAULT 0 COMMENT '显示顺序',
    status CHAR(1) DEFAULT '1' COMMENT '状态（0停用/1启用）',
    remark VARCHAR(500) COMMENT '备注',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    create_by VARCHAR(64) COMMENT '创建人',
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_by VARCHAR(64) COMMENT '更新人',
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    deleted TINYINT DEFAULT 0 COMMENT '逻辑删除',
    INDEX idx_dict_type (dict_type),
    INDEX idx_tenant_id (tenant_id)
) COMMENT='字典数据表';
```

**REST API接口**：

```
-- 字典类型接口
GET /api/system/dict/type/list
功能: 查询字典类型列表
参数: dictName, dictType, status, pageNum, pageSize
响应: {rows: [...], total: N}

GET /api/system/dict/type/:dictId
功能: 查询字典类型详情
响应: {dictId, dictName, dictType, status}

POST /api/system/dict/type
功能: 新增字典类型
请求体: {dictName, dictType, remark}
响应: {dictId}

PUT /api/system/dict/type/:dictId
功能: 编辑字典类型
请求体: {dictName, remark, status}
响应: {success}

DELETE /api/system/dict/type/:dictId
功能: 删除字典类型
响应: {success}

-- 字典数据接口
GET /api/system/dict/data/list
功能: 查询字典数据列表
参数: dictType, dictLabel, status, pageNum, pageSize
响应: {rows: [...], total: N}

GET /api/system/dict/data/:dictCode
功能: 查询字典数据详情
响应: {dictCode, dictLabel, dictValue, dictSort}

POST /api/system/dict/data
功能: 新增字典数据
请求体: {dictType, dictLabel, dictValue, dictSort}
响应: {dictCode}

PUT /api/system/dict/data/:dictCode
功能: 编辑字典数据
请求体: {dictLabel, dictValue, dictSort, status}
响应: {success}

DELETE /api/system/dict/data/:dictCode
功能: 删除字典数据
响应: {success}

-- 前端使用接口
GET /api/system/dict/data/type/:dictType
功能: 根据字典类型查询字典数据（前端下拉框使用）
响应: {dictData: [{label, value}]}
```

**UI交互说明**（Element Plus）：

**字典类型管理页面**：
- 页面布局：左右分栏（4:6）
- 左侧字典类型列表：
  - `el-table` 表格容器
  - 列：字典名称、字典类型、状态、操作
  - 操作：编辑、删除
  - 顶部操作栏：新增字典类型按钮
  - 点击行选中，右侧显示字典数据
- 右侧字典数据列表：
  - 顶部标题：当前字典类型名称
  - 操作栏：新增字典数据按钮
  - `el-table` 表格容器
  - 列：字典标签、字典值、显示顺序、状态、操作
  - 操作：编辑、删除
  - 支持拖拽调整顺序（可选）

---

### Story 1.8: 操作日志记录

**作为** 超级管理员
**我想要** 查看系统的所有操作日志
**以便** 审计用户操作、追溯问题

**验收标准**：
- [ ] 操作日志记录以下关键操作：
  - 用户登录/登出
  - 用户创建、编辑、删除
  - 角色创建、编辑、删除、权限变更
  - 部门创建、编辑、删除
  - 巡检点创建、编辑、删除
  - 巡检路线创建、编辑、删除
  - 巡检任务生成、删除
  - 停检配置创建、编辑、删除
  - 配置修改（如系统参数、推送配置）
- [ ] 日志信息包含：操作人（用户名）、操作时间、IP地址、操作类型（新增/修改/删除）、操作模块、操作内容（JSON格式）、操作结果（成功/失败）、异常信息（如有）
- [ ] 操作日志页面支持按以下条件查询：
  - 操作人（支持模糊搜索）
  - 操作时间范围（起始日期、结束日期）
  - 操作类型（新增/修改/删除）
  - 操作模块（用户管理/角色管理/部门管理等）
- [ ] 操作日志支持导出为Excel
- [ ] 操作日志保留期限≥1年（SaaS模式）或由客户自定义（私有化部署）
- [ ] 操作日志不支持删除（仅超级管理员可手动清理过期日志）

**技术说明**：
- 操作日志表结构：`sys_oper_log` (oper_id, user_name, oper_time, oper_ip, oper_type, oper_module, oper_content, oper_result, error_msg)
- 使用Spring AOP切面自动记录操作日志（在Controller层方法上添加`@Log`注解）
- 日志异步写入数据库（使用线程池），避免影响业务性能

**数据库表结构**：

```sql
-- 操作日志表
CREATE TABLE sys_oper_log (
    oper_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_name VARCHAR(50) COMMENT '操作人用户名',
    user_code VARCHAR(50) COMMENT '操作人工号',
    oper_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '操作时间',
    oper_ip VARCHAR(50) COMMENT '操作IP地址',
    oper_location VARCHAR(255) COMMENT '操作地点（根据IP解析）',
    oper_type VARCHAR(20) COMMENT '操作类型（INSERT/UPDATE/DELETE/SELECT/OTHER）',
    oper_module VARCHAR(50) COMMENT '操作模块（用户管理/角色管理等）',
    oper_content TEXT COMMENT '操作内容（JSON格式）',
    oper_result CHAR(1) DEFAULT '1' COMMENT '操作结果（0失败/1成功）',
    error_msg TEXT COMMENT '异常信息',
    request_method VARCHAR(10) COMMENT '请求方法（GET/POST/PUT/DELETE）',
    request_url VARCHAR(255) COMMENT '请求URL',
    request_params TEXT COMMENT '请求参数',
    response_time INT COMMENT '响应时间（毫秒）',
    tenant_id BIGINT NOT NULL COMMENT '租户ID',
    INDEX idx_user_name (user_name),
    INDEX idx_oper_time (oper_time),
    INDEX idx_tenant_id (tenant_id)
) COMMENT='操作日志表';
```

**REST API接口**：

```
GET /api/system/operlog/list
功能: 查询操作日志列表
参数: userName, operType, operModule, beginTime, endTime, pageNum, pageSize
响应: {rows: [...], total: N}

GET /api/system/operlog/:operId
功能: 查询操作日志详情
响应: {operId, userName, operTime, operContent, ...}

GET /api/system/operlog/export
功能: 导出操作日志
参数: userName, operType, operModule, beginTime, endTime
响应: Excel文件流

DELETE /api/system/operlog/clean
功能: 清空操作日志（仅超级管理员）
参数: beforeDate（清理指定日期之前的日志）
响应: {deletedCount}
```

**日志切面实现**：

```java
/**
 * 操作日志切面
 * 自动记录Controller层的操作日志
 */
@Aspect
@Component
public class LogAspect {

    @Around("@annotation(log)")
    public Object around(ProceedingJoinPoint joinPoint, Log log) throws Throwable {
        long startTime = System.currentTimeMillis();

        // 执行方法
        Object result = null;
        Exception exception = null;
        try {
            result = joinPoint.proceed();
        } catch (Exception e) {
            exception = e;
            throw e;
        } finally {
            // 异步记录日志
            asyncLog(joinPoint, log, result, exception, startTime);
        }

        return result;
    }

    @Async
    private void asyncLog(ProceedingJoinPoint joinPoint, Log log,
                         Object result, Exception exception, long startTime) {
        SysOperLog operLog = new SysOperLog();
        operLog.setUserName(SecurityUtils.getUsername());
        operLog.setOperTime(new Date());
        operLog.setOperIp(IpUtils.getIpAddr());
        operLog.setOperType(log.operType());
        operLog.setOperModule(log.module());
        operLog.setOperResult(exception == null ? "1" : "0");
        operLog.setErrorMsg(exception != null ? exception.getMessage() : null);
        operLog.setResponseTime((int)(System.currentTimeMillis() - startTime));

        // 记录请求参数
        operLog.setRequestParams(JSON.toJSONString(joinPoint.getArgs()));

        // 保存日志
        operLogService.insertOperLog(operLog);
    }
}

/**
 * 日志注解
 */
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Log {
    String module() default "";
    OperType operType() default OperType.OTHER;
}
```

**UI交互说明**（Element Plus）：

**操作日志查询页面**：
- 页面布局：顶部搜索栏 + 数据表格 + 分页组件
- 搜索栏：
  - `el-input` 操作人搜索框
  - `el-select` 操作类型筛选
  - `el-select` 操作模块筛选
  - `el-date-picker` 操作时间范围（type="datetimerange"）
  - `el-button` 搜索、重置、导出
- 数据表格：
  - 列：操作人、操作时间、IP地址、操作类型、操作模块、操作结果、操作
  - 操作结果使用`el-tag`显示（成功/失败）
  - 操作：查看详情
- 日志详情弹窗：
  - 显示完整的操作信息：操作人、操作时间、IP地址、操作类型、操作模块、请求URL、请求参数、操作内容、异常信息（如有）
  - 使用`el-descriptions`组件展示

---

## Epic 1 用户故事总结

**完成情况**：
- ✅ 8个用户故事全部定义完成
- ✅ 涵盖FR1-FR5的所有功能需求
- ✅ 建立完整的用户认证、权限控制、部门管理、数据字典、操作日志能力
- ✅ 为后续Epic提供基础的权限体系和数据隔离能力

**数据库表**：
- `sys_user` - 系统用户表
- `sys_role` - 角色表
- `sys_role_menu` - 角色菜单关联表
- `sys_dept` - 部门表
- `sys_menu` - 菜单表
- `sys_dict_type` - 字典类型表
- `sys_dict_data` - 字典数据表
- `sys_oper_log` - 操作日志表

**REST API统计**：共计 40+ 个接口
- 认证接口：3个（登录、登出、刷新令牌）
- 角色管理接口：6个（列表、详情、新增、编辑、删除、菜单树）
- 部门管理接口：5个（树查询、详情、新增、编辑、删除）
- 用户管理接口：8个（列表、详情、新增、编辑、删除、重置密码、导入、导出）
- 菜单管理接口：6个（树查询、详情、新增、编辑、删除、路由树）
- 字典类型接口：5个（列表、详情、新增、编辑、删除）
- 字典数据接口：6个（列表、详情、新增、编辑、删除、按类型查询）
- 操作日志接口：4个（列表、详情、导出、清空）

**技术栈**：
- 后端：Spring Boot + Sa-Token + MyBatis-Flex
- 前端：Vue 3 + Element Plus + Pinia
- 数据库：MySQL 8.0+ / PostgreSQL 14+
- 缓存：Redis（字典数据缓存）
- 工具库：EasyExcel（导入导出）、Hutool（工具类）

---

**下一步**: Epic 2 - 巡检配置管理（Story 2.1-2.5）

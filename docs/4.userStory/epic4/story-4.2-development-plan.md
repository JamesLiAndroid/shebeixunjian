# Story 4.2 开发计划分析

## 1. 需求分析

### 1.1 功能范围
**Story 4.2: 巡检任务与路线列表功能**

**主要功能模块**:
1. 主页面布局（底部导航栏：任务、记录、我的）
2. 任务列表页面（显示、筛选、排序）
3. 任务卡片组件（进度显示、操作按钮）
4. 巡检执行页面（基础布局框架）
5. 路线点位查看功能
6. 离线支持（本地SQLite数据）
7. 网络状态监听
8. 数据上传入口

### 1.2 依赖关系分析

**依赖的功能**:
- ✅ Story 4.1: 通信配置、登录、数据同步（已完成）
- ✅ SQLite数据库: inspection_task、inspection_route、inspection_point、inspection_item等表
- ✅ 后端API: Story 4.1中已实现的5个移动端API

**被依赖的功能**:
- Story 4.3: 巡检执行（NFC读卡）
- Story 4.4: 巡查项目填写
- Story 4.5: 备注与完成
- Story 4.6: 数据上传与历史记录

## 2. 代码风格分析

### 2.1 后端代码风格（基于ruoyi-demo）
**Controller层**:
```java
@RestController
@RequestMapping("/模块名/资源名")
public class XXXController extends BaseController {
    @Resource
    private IXXXService service;
    
    @SaCheckPermission("模块:资源:操作")
    @GetMapping("/list")
    public TableDataInfo<XXXVo> list(XXXBo bo) {
        return service.selectPage(bo);
    }
}
```

**关键特点**:
- 继承BaseController
- 使用@SaCheckPermission进行权限控制
- 返回TableDataInfo（分页数据）
- 使用@Log记录操作日志
- 使用VO/BO分层（VO展示层，BO业务层）
- 路由路径：`/api/模块/资源`

### 2.2 前端代码风格（基于ruoyiflex-elementplus-ts）
**Vue页面结构**:
```vue
<template>
  <div class="p-2">
    <el-card shadow="never">
      <template #header>
        <el-row :gutter="10" class="mb8">
          <el-col :span="1.5">
            <el-button v-hasPermi="['模块:资源:add']">新增</el-button>
          </el-col>
        </el-row>
      </template>
      <el-table v-loading="loading">
        <!-- 表格列 -->
      </el-table>
    </el-card>
  </div>
</template>
```

**关键特点**:
- 使用Element Plus UI组件
- v-hasPermi进行权限控制
- v-loading显示加载状态
- 使用proxy?.animate进行动画
- 表单验证：ref + rules
- 分页：v-model:page和v-model:limit

### 2.3 Story 2.x开发风格参考
**已完成的Story 2.1特点**:
- 使用多租户隔离（tenant_id）
- 使用乐观锁（version字段）
- 使用数据权限过滤（dept_id）
- 校验逻辑：唯一性、格式、范围
- 业务检查：锁定状态、关联检查
- 详细的错误提示信息

## 3. 技术方案

### 3.1 后端技术方案
**基于Story 4.1的API扩展**:

**现有API（Story 4.1）**:
- GET /api/mobile/data-version
- GET /api/mobile/routes
- GET /api/mobile/points
- GET /api/mobile/inspection-items
- GET /api/mobile/tasks

**需要扩展的API（Story 4.2）**:
- GET /api/mobile/tasks (增强：支持日期、状态筛选)
- GET /api/mobile/tasks/{taskId} (新增：任务详情)
- POST /api/mobile/tasks/{taskId}/start (新增：开始巡检)
- POST /api/mobile/inspection-records/upload (新增：上传记录)

**目录结构**:
```
ruoyi-admin/src/main/java/com/ruoyi/web/controller/
└── mobile/
    ├── MobileTaskController.java (任务相关API)
    └── MobileRecordController.java (记录上传API)
```

### 3.2 移动端技术方案
**基于Story 4.1的移动端扩展**:

**现有文件**:
- utils/StorageService.js
- utils/ApiService.js
- utils/DatabaseService.js
- pages/communication-config.vue
- pages/data-sync.vue
- pages/login.vue

**需要新增的文件**:
```
RuoYi-App/pages/
├── index/
│   └── TaskList.vue (任务列表页)
├── inspection/
│   └── InspectionPage.vue (巡检执行页)
├── record/
│   └── RecordList.vue (记录页，预留)
└── profile/
    └── Profile.vue (我的页，预留)

RuoYi-App/components/
├── TaskCard.vue (任务卡片)
├── RoutePointDialog.vue (路线点位对话框)
└── EmptyState.vue (空状态)

RuoYi-App/services/
├── TaskService.js (任务数据服务)
└── InspectionService.js (巡检操作服务)
```

### 3.3 数据库方案
**逻辑外键设计**（不使用物理外键）:

**现有表（Story 4.1）**:
- inspection_route (巡检路线)
- inspection_point (巡检点位)
- inspection_item (巡查项目)
- inspection_task (巡检任务)
- sync_metadata (同步元数据)

**需要新增的表**:
- inspection_route_point (路线点位关联表，逻辑关系)
- inspection_record (巡检记录)
- inspection_item_result (巡查项目结果)

**SQL变更文件**:
```
ruoyi-flex/script/sql/postgresql/change/
└── epic4/
    └── story-4.2/
        ├── 001_create_additional_tables.sql
        ├── 002_add_permissions.sql
        └── 003_insert_sample_data.sql
```

## 4. 开发计划

### Phase 1: 后端API开发
**工作内容**:
1. 扩展Story 4.1的MobileDataController
   - 增强GET /api/mobile/tasks（支持筛选）
   - 增强GET /api/mobile/data-version（包含任务版本）

2. 创建MobileTaskController
   - GET /api/mobile/tasks/{taskId}
   - POST /api/mobile/tasks/{taskId}/start

3. 创建MobileRecordController
   - POST /api/mobile/inspection-records/upload

4. 增强Service层
   - IMobileDataService新增方法
   - MobileDataServiceImpl实现

5. SQL变更
   - 创建路线点位关联表
   - 创建巡检记录表
   - 创建巡查项目结果表
   - 添加菜单权限配置

**预计时间**: 2-3小时

### Phase 2: 移动端服务开发
**工作内容**:
1. 扩展DatabaseService
   - 添加路线点位关联表操作
   - 添加巡检记录表操作
   - 添加巡查项目结果表操作

2. 创建TaskService
   - getTaskList（查询任务）
   - getTaskDetail（查询任务详情）
   - getTasksByDate（按日期查询）
   - updateTaskStatus（更新任务状态）

3. 创建InspectionService
   - startInspection（开始巡检）
   - continueInspection（继续巡检）
   - exitInspection（退出巡检）
   - getCurrentPoint（获取当前点位）

**预计时间**: 1-2小时

### Phase 3: 移动端页面开发
**工作内容**:
1. 修改App.vue
   - 添加底部导航栏
   - 配置路由

2. 创建TaskList.vue
   - 顶部标题栏（日期、刷新）
   - 筛选器（日期选择、状态筛选）
   - 任务列表（循环渲染TaskCard）
   - 空状态提示

3. 创建TaskCard.vue
   - 路线信息显示
   - 进度条显示
   - 操作按钮（根据状态动态显示）
   - 点击事件处理

4. 创建InspectionPage.vue（基础框架）
   - 顶部导航栏
   - 巡检进度卡片
   - 当前点位信息卡片
   - 巡查项目列表（暂不实现具体逻辑）
   - 底部操作按钮组

**预计时间**: 3-4小时

### Phase 4: 集成测试与优化
**工作内容**:
1. 测试完整流程
   - 登录 → 数据同步 → 查看任务列表
   - 筛选功能测试
   - 任务操作测试（开始、继续）

2. 性能优化
   - 列表虚拟滚动（如果任务数量大）
   - 图片懒加载
   - 内存优化

3. 问题修复
   - 根据测试结果修复Bug

**预计时间**: 1-2小时

## 5. 权限配置

### 5.1 移动端API权限
**权限编码**（遵循 `模块:资源:操作` 格式）:
```
mobile:task:list      - 查看任务列表
mobile:task:detail    - 查看任务详情
mobile:task:start     - 开始巡检
mobile:record:upload  - 上传巡检记录
```

### 5.2 SQL权限脚本
```sql
-- 菜单配置
INSERT INTO sys_menu (menu_name, menu_type, path, component, permission, visible, status, ...) 
VALUES ('移动端任务管理', 'M', '/mobile/task', 'mobile/task/index', '', '1', '0', ...);

-- 按钮权限
INSERT INTO sys_role_menu (role_id, menu_id) 
SELECT role_id, menu_id FROM sys_menu 
WHERE menu_name IN ('移动端任务管理');

-- 角色权限分配（移动端角色）
INSERT INTO sys_user_role (user_id, role_id)
SELECT u.user_id, r.role_id 
FROM sys_user u, sys_role r 
WHERE u.user_name = 'inspector' AND r.role_key = 'mobile_inspector';
```

## 6. 数据模型

### 6.1 inspection_route_point（路线点位关联表）
```sql
CREATE TABLE inspection_route_point (
    route_id BIGINT NOT NULL,    -- 路线ID（逻辑外键）
    point_id BIGINT NOT NULL,    -- 点位ID（逻辑外键）
    point_order INT NOT NULL,    -- 点位顺序
    sync_time TIMESTAMP,         -- 同步时间
    version INT                  -- 版本号
);
-- 索引
CREATE INDEX idx_route_point_route ON inspection_route_point(route_id);
CREATE INDEX idx_route_point_point ON inspection_route_point(point_id);
```

### 6.2 inspection_record（巡检记录表）
```sql
CREATE TABLE inspection_record (
    record_id BIGINT PRIMARY KEY,           -- 记录ID
    task_id BIGINT NOT NULL,                -- 任务ID（逻辑外键）
    point_id BIGINT NOT NULL,               -- 点位ID（逻辑外键）
    inspector_id BIGINT NOT NULL,           -- 巡检员ID
    verification_method VARCHAR(20),        -- 验证方式（NFC/QRCODE）
    nfc_uid VARCHAR(50),                    -- NFC卡UID
    qrcode_content TEXT,                    -- 二维码内容
    inspection_time TIMESTAMP NOT NULL,     -- 巡检时间
    image_urls TEXT,                        -- 图片URL列表
    video_urls TEXT,                        -- 视频URL列表
    remark VARCHAR(500),                    -- 备注
    longitude DECIMAL(10, 6),               -- GPS经度
    latitude DECIMAL(10, 6),                -- GPS纬度
    sync_status VARCHAR(20) DEFAULT 'PENDING',  -- 同步状态
    sync_time TIMESTAMP,                    -- 同步时间
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    create_by VARCHAR(64),
    update_by VARCHAR(64),
    tenant_id BIGINT,
    version INT DEFAULT 1                   -- 乐观锁
);
-- 索引
CREATE INDEX idx_record_task ON inspection_record(task_id);
CREATE INDEX idx_record_point ON inspection_record(point_id);
CREATE INDEX idx_record_inspector ON inspection_record(inspector_id);
CREATE INDEX idx_record_sync ON inspection_record(sync_status);
```

### 6.3 inspection_item_result（巡查项目结果表）
```sql
CREATE TABLE inspection_item_result (
    result_id BIGINT PRIMARY KEY,           -- 结果ID
    record_id BIGINT NOT NULL,              -- 记录ID（逻辑外键）
    item_id BIGINT NOT NULL,                -- 项目ID（逻辑外键）
    item_name VARCHAR(100) NOT NULL,        -- 项目名称
    item_type VARCHAR(20) NOT NULL,         -- 项目类型（status/numeric/text）
    actual_value VARCHAR(200) NOT NULL,     -- 实际值
    is_abnormal SMALLINT DEFAULT 0,         -- 是否异常
    abnormal_remark VARCHAR(500),           -- 异常说明
    sync_status VARCHAR(20) DEFAULT 'PENDING',
    sync_time TIMESTAMP,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    update_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    create_by VARCHAR(64),
    update_by VARCHAR(64),
    tenant_id BIGINT,
    version INT DEFAULT 1
);
-- 索引
CREATE INDEX idx_result_record ON inspection_item_result(record_id);
CREATE INDEX idx_result_item ON inspection_item_result(item_id);
CREATE INDEX idx_result_sync ON inspection_item_result(sync_status);
```

## 7. 风险评估与缓解

### 7.1 风险1：大量任务数据导致列表卡顿
**缓解措施**:
- 使用分页加载（每次加载20条）
- 任务卡片轻量化设计
- 进度计算使用SQL聚合（避免N+1查询）

### 7.2 风险2：离线模式下数据一致性
**缓解措施**:
- 所有操作先保存本地
- 记录sync_status字段
- 网络恢复时自动同步

### 7.3 风险3：SQLite数据库锁
**缓解措施**:
- 使用单例数据库连接
- 控制事务粒度
- 异常处理和重试

## 8. 开发注意事项

### 8.1 通用规范
1. **API路径**：使用脚手架路径`/api/mobile/xxx`，不调整
2. **权限控制**：移动端API使用`@SaIgnore`注解（无需权限验证）
3. **外键设计**：使用逻辑外键，不使用物理外键
4. **文件修改**：克制修改，仅修改相关功能文件
5. **代码风格**：参考ruoyi-demo和Story 2.x风格

### 8.2 移动端规范
1. **平台适配**：使用条件编译（#ifdef APP-PLUS / #ifdef H5）
2. **组件复用**：使用uni-ui组件库
3. **状态管理**：使用Pinia进行状态管理
4. **网络处理**：处理网络异常和离线状态
5. **性能优化**：图片懒加载、列表虚拟滚动

### 8.3 数据库规范
1. **多租户**：所有表包含tenant_id字段
2. **乐观锁**：所有业务表包含version字段
3. **审计字段**：所有表包含create_time、update_time、create_by、update_by
4. **索引**：为常用查询字段创建索引
5. **同步字段**：包含sync_time字段用于数据同步

## 9. 测试策略

### 9.1 单元测试
- TaskService测试
- InspectionService测试
- DatabaseService测试

### 9.2 集成测试
- 登录 → 数据同步 → 查看任务列表
- 筛选功能测试
- 任务操作测试

### 9.3 性能测试
- 100个任务列表加载性能
- 1000个任务列表滚动性能

### 9.4 兼容性测试
- Android 8-14
- iOS（如果有需要）
- H5浏览器

## 10. 总结

**开发优先级**:
1. Phase 1: 后端API开发（优先级最高）
2. Phase 2: 移动端服务开发
3. Phase 3: 移动端页面开发
4. Phase 4: 测试与优化

**关键决策**:
- 遵循Story 4.1的架构和风格
- 扩展而非重构现有代码
- 优先实现核心功能（任务列表、开始巡检）
- 预留扩展点（为Story 4.3-4.6做准备）

**成功标准**:
- 任务列表正确显示和筛选
- 开始巡检功能正常
- 离线模式可用
- 性能满足要求（>60fps）
- 代码质量符合规范

---
**分析完成时间**: 2025-11-25  
**分析人员**: James (Developer Agent)

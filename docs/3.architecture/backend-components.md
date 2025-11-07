# 后端服务组件架构文档

**文档版本**: 1.0
**创建日期**: 2025-11-05
**所属项目**: 设备巡检管理系统

---

## 概述

本文档定义了**设备巡检管理系统**后端的核心服务组件架构。后端采用**三层架构**（Controller - Service - Mapper），本文档重点描述 **Service 层**的核心业务组件。

---

## 1. 用户权限服务组件

### 组件名称
- `UserManagementService`
- `DepartmentService`
- `RoleService`

### 职责
- 用户增删改查、密码修改、状态管理
- 部门树形结构管理、数据权限隔离
- 角色权限分配、菜单权限管理

### 关键方法

```java
// UserManagementService
public interface UserManagementService {
    /**
     * 创建用户
     */
    UserDTO createUser(CreateUserRequest request);

    /**
     * 更新用户信息
     */
    void updateUser(Long userId, UpdateUserRequest request);

    /**
     * 删除用户
     */
    void deleteUser(Long userId);

    /**
     * 分页查询用户列表（支持部门数据权限过滤）
     */
    PageResult<UserDTO> listUsers(UserQueryRequest query);

    /**
     * 重置用户密码
     */
    void resetPassword(Long userId, String newPassword);

    /**
     * 修改用户状态（启用/停用）
     */
    void changeStatus(Long userId, Integer status);
}

// RoleService
public interface RoleService {
    /**
     * 分配菜单权限给角色
     */
    void assignPermissions(Long roleId, List<Long> menuIds);

    /**
     * 获取用户可见菜单（基于角色权限）
     */
    List<MenuDTO> getUserMenus(Long userId);

    /**
     * 检查用户是否有某个权限
     */
    boolean hasPermission(Long userId, String permission);
}

// DepartmentService
public interface DepartmentService {
    /**
     * 获取部门树（用于前端树形展示）
     */
    List<DepartmentDTO> getDepartmentTree();

    /**
     * 获取所有子部门ID（包含自身，用于数据权限过滤）
     */
    List<Long> getSubDepartmentIds(Long deptId);

    /**
     * 新增部门
     */
    DepartmentDTO createDepartment(CreateDepartmentRequest request);

    /**
     * 更新部门信息
     */
    void updateDepartment(Long deptId, UpdateDepartmentRequest request);
}
```

### 依赖关系
- **依赖**: `UserMapper`、`DepartmentMapper`、`RoleMapper`、`UserRoleMapper`
- **被依赖**: `InspectionTaskService`、`InspectionRecordService`（分配巡检员时需要查询用户）

### 设计说明

#### 数据权限过滤
- 使用 MyBatis-Flex 拦截器自动添加 `WHERE dept_id IN (当前用户可见部门ID列表)`
- `DepartmentService.getSubDepartmentIds()` 方法递归查询所有子部门ID
- 超级管理员（roleKey='admin'）不受数据权限限制

#### 密码安全
- 密码使用 BCrypt 加密存储
- 密码修改需验证原密码
- 重置密码需要管理员权限

---

## 2. 巡检配置服务组件

### 组件名称
- `InspectionPointService`
- `InspectionRouteService`
- `InspectionCycleService`
- `InspectionTimePeriodService`

### 职责
- **点位管理**: 巡检点位增删改查、NFC 卡片绑定、配置锁定
- **路线管理**: 巡检路线增删改查、点位关联、时段绑定、周期引用
- **周期管理**: 周期规则（可复用配置）增删改查、周期预览
- **时段管理**: 时段定义增删改查、时段信息批量生成

### 关键方法

```java
// InspectionPointService
public interface InspectionPointService {
    /**
     * 创建巡检点位
     */
    InspectionPointDTO createPoint(CreatePointRequest request);

    /**
     * 更新巡检点位（需检查锁定状态）
     */
    void updatePoint(Long pointId, UpdatePointRequest request);

    /**
     * 删除巡检点位（需检查是否被路线引用）
     */
    void deletePoint(Long pointId);

    /**
     * 锁定点位配置（任务生成时调用）
     */
    void lockPoint(Long pointId);

    /**
     * 解锁点位配置（任务完成/过期时调用）
     */
    void unlockPoint(Long pointId);

    /**
     * 批量导入点位（Excel）
     */
    BatchImportResult batchImportPoints(MultipartFile file);

    /**
     * 查询点位列表（支持部门数据权限过滤）
     */
    PageResult<InspectionPointDTO> listPoints(PointQueryRequest query);
}

// InspectionRouteService
public interface InspectionRouteService {
    /**
     * 创建巡检路线（绑定 periodId 和 cycleId）
     */
    InspectionRouteDTO createRoute(CreateRouteRequest request);

    /**
     * 更新巡检路线（需检查锁定状态）
     */
    void updateRoute(Long routeId, UpdateRouteRequest request);

    /**
     * 删除巡检路线（需检查是否有未完成任务）
     */
    void deleteRoute(Long routeId);

    /**
     * 锁定路线配置（任务生成时调用）
     */
    void lockRoute(Long routeId);

    /**
     * 解锁路线配置（任务完成/过期时调用）
     */
    void unlockRoute(Long routeId);

    /**
     * 查询路线详情（包含点位列表、时段信息、周期信息）
     */
    InspectionRouteDTO getRouteDetail(Long routeId);

    /**
     * 预览路线任务（显示未来10次巡检日期及时段）
     */
    RoutePreviewDTO previewRoute(Long routeId);
}

// InspectionCycleService（可复用配置）
public interface InspectionCycleService {
    /**
     * 创建周期规则（不绑定 routeId，可复用配置）
     */
    InspectionCycleDTO createCycle(CreateCycleRequest request);

    /**
     * 更新周期规则
     */
    void updateCycle(Long cycleId, UpdateCycleRequest request);

    /**
     * 删除周期规则（需检查是否被路线引用）
     */
    void deleteCycle(Long cycleId);

    /**
     * 预览周期（需要传入 routeId 获取时段信息）
     */
    PreviewResultDTO previewCycle(PreviewCycleRequest request);

    /**
     * 查询引用该周期的路线列表
     */
    List<InspectionRouteDTO> getRoutesUsingCycle(Long cycleId);

    /**
     * 根据周期规则计算未来 N 天的巡检日期
     */
    List<LocalDate> calculateInspectionDates(InspectionCycle cycle, LocalDate startDate, int days);
}

// InspectionTimePeriodService
public interface InspectionTimePeriodService {
    /**
     * 创建时段定义
     */
    InspectionTimePeriodDTO createTimePeriod(CreateTimePeriodRequest request);

    /**
     * 更新时段定义
     */
    void updateTimePeriod(Long periodId, UpdateTimePeriodRequest request);

    /**
     * 删除时段定义（需检查是否被路线引用）
     */
    void deleteTimePeriod(Long periodId);

    /**
     * 批量生成时段信息
     * @param request 包含开始时间、间隔、次数等参数
     * @return 生成的时段信息列表（自动标记跨天）
     */
    List<InspectionTimeSlotDTO> batchGenerateSlots(BatchGenerateRequest request);

    /**
     * 查询时段详情（包含所有时段信息）
     */
    InspectionTimePeriodDTO getTimePeriodDetail(Long periodId);

    /**
     * 查询引用该时段的路线列表
     */
    List<InspectionRouteDTO> getRoutesUsingPeriod(Long periodId);
}
```

### 依赖关系
- **依赖**: `InspectionPointMapper`、`InspectionRouteMapper`、`InspectionCycleMapper`、`InspectionTimePeriodMapper`、`RoutePointMapper`
- **被依赖**: `InspectionTaskGenerationEngine`（任务生成时需要查询路线、周期、时段配置）

### 设计说明

#### 配置锁定机制
- **锁定时机**: 任务生成时调用 `lockRoute(routeId)` 和 `lockPoint(pointId)`
- **解锁时机**: 任务完成或过期时调用 `unlockRoute(routeId)` 和 `unlockPoint(pointId)`
- **锁定实现**: `UPDATE inspection_route SET lock_count = lock_count + 1 WHERE route_id = ?`
- **解锁实现**: `UPDATE inspection_route SET lock_count = lock_count - 1 WHERE route_id = ?`
- **锁定判断**: `lock_count > 0` 时禁止修改配置，前端显示提示信息

#### 可复用配置设计
- **周期规则**: `InspectionCycle` 不属于特定路线，一个周期可以被多条路线引用
- **时段定义**: `InspectionTimePeriod` 不属于特定路线，一个时段可以被多条路线引用
- **引用统计**: 删除周期/时段前需检查是否有路线在使用（`getRoutesUsingCycle()`、`getRoutesUsingPeriod()`）
- **级联更新**: 修改周期/时段配置会影响所有引用该配置的路线，需谨慎操作

#### 灵活组合设计
- **路线绑定**: 路线通过 `periodId` 和 `cycleId` 引用时段和周期
- **组合示例**:
  - 生产车间路线 → 早中晚三班（periodId=1）+ 每3天一次（cycleId=1）
  - 办公区域路线 → 早中晚三班（periodId=1）+ 每3天一次（cycleId=1）✅ 复用同一周期
  - 仓库路线 → 两班倒（periodId=2）+ 每周一次（cycleId=2）

#### 批量生成时段逻辑
```java
// 示例：批量生成 12 个时段，间隔 2 小时，从 2025-01-01 08:00 开始
BatchGenerateRequest request = new BatchGenerateRequest();
request.setPeriodId(1);
request.setStartDate("2025-01-01");
request.setStartTime("08:00");
request.setInterval(2);  // 2小时
request.setCount(12);  // 12个时段

// 生成结果：
// 1. 2025-01-01 08:00 - 10:00 (isCrossDay=0)
// 2. 2025-01-01 10:00 - 12:00 (isCrossDay=0)
// ...
// 8. 2025-01-01 22:00 - 00:00 (isCrossDay=1) ⭐ 自动标记跨天
// 9. 2025-01-02 00:00 - 02:00 (isCrossDay=1)
// ...
```

---

## 3. 任务生成引擎

### 组件名称
- `InspectionTaskGenerationEngine`

### 职责
- **定时任务生成**: 每日凌晨根据周期规则自动生成当天任务
- **周期规则计算**: 支持 5 种周期类型（每几天/每几周/每几月/临时/定期）
- **时段任务展开**: 如果路线绑定时段定义，生成多个时段任务
- **配置锁定管理**: 任务生成时锁定路线和点位配置，任务完成/过期时解锁

### 关键方法

```java
@Service
public class InspectionTaskGenerationEngine {

    @Autowired
    private InspectionRouteService routeService;

    @Autowired
    private InspectionCycleService cycleService;

    @Autowired
    private InspectionTimePeriodService timePeriodService;

    @Autowired
    private InspectionTaskMapper taskMapper;

    /**
     * 每日凌晨 00:05 执行，生成当天所有任务
     * XXL-Job 配置：
     * - CRON 表达式: 0 5 0 * * ?
     * - 路由策略: 第一个
     * - 阻塞处理策略: 单机串行
     */
    @XxlJob("generateDailyTasksJobHandler")
    public void generateDailyTasks() {
        LocalDate today = LocalDate.now();
        log.info("开始生成 {} 的巡检任务", today);

        // 1. 查询所有启用状态的路线
        List<InspectionRoute> routes = routeService.listEnabledRoutes();

        int totalTaskCount = 0;
        for (InspectionRoute route : routes) {
            // 2. 生成单条路线的任务
            List<InspectionTask> tasks = generateTasksForRoute(route, today);
            totalTaskCount += tasks.size();
        }

        log.info("任务生成完成，共生成 {} 条任务", totalTaskCount);
    }

    /**
     * 为单条路线生成当天任务（考虑时段展开）
     */
    public List<InspectionTask> generateTasksForRoute(InspectionRoute route, LocalDate taskDate) {
        List<InspectionTask> tasks = new ArrayList<>();

        // 1. 获取路线关联的周期规则
        if (route.getCycleId() == null) {
            return tasks;  // 未绑定周期，不生成任务
        }

        InspectionCycle cycle = cycleService.getCycleById(route.getCycleId());

        // 2. 根据周期规则判断当天是否需要巡检
        if (!shouldInspectOnDate(cycle, taskDate)) {
            return tasks;  // 不需要巡检
        }

        // 3. 锁定路线和点位配置
        lockRouteAndPoints(route.getRouteId());

        // 4. 获取路线关联的时段定义
        if (route.getPeriodId() == null) {
            // 未绑定时段，生成一条不限时段的任务
            InspectionTask task = createTask(route, cycle, taskDate, null);
            taskMapper.insert(task);
            tasks.add(task);
        } else {
            // 绑定了时段，为每个时段信息生成一条任务
            InspectionTimePeriod period = timePeriodService.getTimePeriodDetail(route.getPeriodId());
            for (InspectionTimeSlot slot : period.getTimeSlots()) {
                InspectionTask task = createTask(route, cycle, taskDate, slot);
                taskMapper.insert(task);
                tasks.add(task);
            }
        }

        return tasks;
    }

    /**
     * 根据周期规则计算未来 N 天的巡检日期
     */
    public List<LocalDate> calculateInspectionDates(InspectionCycle cycle, LocalDate startDate, int days) {
        List<LocalDate> dates = new ArrayList<>();
        LocalDate effectiveStart = LocalDate.parse(cycle.getEffectiveStartDate());
        LocalDate effectiveEnd = cycle.getEffectiveEndDate() != null
            ? LocalDate.parse(cycle.getEffectiveEndDate())
            : startDate.plusYears(10);  // 无结束日期，默认10年后

        for (int i = 0; i < days; i++) {
            LocalDate currentDate = startDate.plusDays(i);

            // 检查日期是否在生效范围内
            if (currentDate.isBefore(effectiveStart) || currentDate.isAfter(effectiveEnd)) {
                continue;
            }

            // 根据周期类型判断是否需要巡检
            if (shouldInspectOnDate(cycle, currentDate)) {
                dates.add(currentDate);
            }
        }

        return dates;
    }

    /**
     * 判断指定日期是否需要巡检
     */
    private boolean shouldInspectOnDate(InspectionCycle cycle, LocalDate date) {
        LocalDate effectiveStart = LocalDate.parse(cycle.getEffectiveStartDate());

        switch (cycle.getCycleType()) {
            case "daily":
                // 每几天：(当前日期 - 生效开始日期) % 间隔 == 0
                long daysBetween = ChronoUnit.DAYS.between(effectiveStart, date);
                return daysBetween % cycle.getInterval() == 0;

            case "weekly":
                // 每几周：检查星期几是否匹配
                String[] weekdays = cycle.getWeekdays().split(",");
                String currentWeekday = String.valueOf(date.getDayOfWeek().getValue());
                if (!Arrays.asList(weekdays).contains(currentWeekday)) {
                    return false;
                }
                // 检查周数间隔
                long weeksBetween = ChronoUnit.WEEKS.between(effectiveStart, date);
                return weeksBetween % cycle.getInterval() == 0;

            case "monthly":
                // 每几月：检查日期是否匹配
                String[] monthDays = cycle.getMonthDays().split(",");
                String currentDay = String.valueOf(date.getDayOfMonth());
                if (!Arrays.asList(monthDays).contains(currentDay)) {
                    return false;
                }
                // 检查月数间隔
                long monthsBetween = ChronoUnit.MONTHS.between(effectiveStart, date);
                return monthsBetween % cycle.getInterval() == 0;

            case "temporary":
                // 临时巡检：在日期范围内
                LocalDate startDate = LocalDate.parse(cycle.getStartDate());
                LocalDate endDate = LocalDate.parse(cycle.getEndDate());
                return !date.isBefore(startDate) && !date.isAfter(endDate);

            case "specific":
                // 定期巡检：在指定日期列表中
                String[] specificDates = cycle.getSpecificDates().split(",");
                String currentDate = date.toString();
                return Arrays.asList(specificDates).contains(currentDate);

            default:
                return false;
        }
    }

    /**
     * 锁定路线和点位配置
     */
    public void lockRouteAndPoints(Long routeId) {
        // 锁定路线
        routeService.lockRoute(routeId);

        // 锁定路线上的所有点位
        InspectionRoute route = routeService.getRouteDetail(routeId);
        for (RoutePoint rp : route.getPoints()) {
            routeService.lockPoint(rp.getPointId());
        }
    }

    /**
     * 解锁路线和点位配置
     */
    public void unlockRouteAndPoints(Long routeId) {
        // 解锁路线
        routeService.unlockRoute(routeId);

        // 解锁路线上的所有点位
        InspectionRoute route = routeService.getRouteDetail(routeId);
        for (RoutePoint rp : route.getPoints()) {
            routeService.unlockPoint(rp.getPointId());
        }
    }

    /**
     * 创建任务对象
     */
    private InspectionTask createTask(InspectionRoute route, InspectionCycle cycle,
                                      LocalDate taskDate, InspectionTimeSlot slot) {
        InspectionTask task = new InspectionTask();
        task.setCycleId(cycle.getCycleId());
        task.setRouteId(route.getRouteId());
        task.setTaskDate(taskDate.toString());
        task.setSlotId(slot != null ? slot.getSlotId() : null);
        task.setAssignedInspectorId(cycle.getAssignedInspectorId());
        task.setTaskStatus(TaskStatus.PENDING.getValue());
        task.setCreateTime(LocalDateTime.now());
        return task;
    }
}
```

### 依赖关系
- **依赖**: `InspectionRouteService`、`InspectionCycleService`、`InspectionTimePeriodService`、`InspectionTaskMapper`
- **被调用**: XXL-Job 定时调度器

### 设计说明

#### 任务生成流程
```mermaid
graph TD
    A[定时触发: 每日00:05] --> B[查询所有启用路线]
    B --> C{遍历路线}
    C --> D[获取路线的周期规则]
    D --> E{判断当天是否需要巡检}
    E -->|否| C
    E -->|是| F[锁定路线和点位配置]
    F --> G{路线是否绑定时段?}
    G -->|否| H[生成1条不限时段任务]
    G -->|是| I[获取时段定义]
    I --> J[为每个时段生成1条任务]
    J --> K[插入任务到数据库]
    H --> K
    K --> C
    C --> L[任务生成完成]
```

#### 周期计算示例

**每3天一次**:
```java
生效开始日期: 2025-01-01
当前日期: 2025-01-07
计算: (2025-01-07 - 2025-01-01) = 6天
判断: 6 % 3 == 0 ✅ 需要巡检

当前日期: 2025-01-08
计算: (2025-01-08 - 2025-01-01) = 7天
判断: 7 % 3 == 1 ❌ 不需要巡检
```

**每周一、三、五**:
```java
weekdays: "1,3,5"  // 周一=1、周三=3、周五=5
当前日期: 2025-01-06 (周一)
判断: 6的星期几是1，在[1,3,5]中 ✅ 需要巡检
```

**每月1号和15号**:
```java
monthDays: "1,15"
当前日期: 2025-01-15
判断: 15号在[1,15]中 ✅ 需要巡检
```

#### 时段任务展开示例

**场景**: 生产车间路线绑定"早中晚三班"时段定义

```java
时段定义: 早中晚三班 (periodId=1)
时段信息:
  - 早班: 08:00-16:00 (slotId=1)
  - 中班: 16:00-00:00 (slotId=2)
  - 晚班: 00:00-08:00 (slotId=3, isCrossDay=1)

生成任务:
  - 任务1: routeId=1, taskDate=2025-01-15, slotId=1 (早班)
  - 任务2: routeId=1, taskDate=2025-01-15, slotId=2 (中班)
  - 任务3: routeId=1, taskDate=2025-01-15, slotId=3 (晚班，跨天到1月16日)
```

---

## 4. 记录管理服务组件

### 组件名称
- `InspectionRecordService`
- `InspectionItemResultService`

### 职责
- **记录上传**: 接收移动端上传的巡检记录（支持批量上传）
- **记录查询**: 支持按任务、点位、巡检员、日期范围查询
- **异常分析**: 统计异常项目数量、异常趋势分析
- **数据同步**: 处理离线数据同步（`syncStatus` 状态管理）

### 关键方法

```java
// InspectionRecordService
public interface InspectionRecordService {
    /**
     * 创建巡检记录（单条）
     */
    InspectionRecordDTO createRecord(CreateRecordRequest request);

    /**
     * 批量上传巡检记录（离线同步）
     */
    BatchUploadResult batchUploadRecords(List<CreateRecordRequest> records);

    /**
     * 查询巡检记录列表（支持多维度筛选）
     */
    PageResult<InspectionRecordDTO> listRecords(RecordQueryRequest query);

    /**
     * 查询巡检记录详情（包含巡查项目结果）
     */
    InspectionRecordDTO getRecordDetail(Long recordId);

    /**
     * 异常统计（按时间范围、点位、项目类型）
     */
    StatisticsDTO getAbnormalStatistics(StatisticsQueryRequest query);

    /**
     * 删除巡检记录（仅限管理员）
     */
    void deleteRecord(Long recordId);
}

// InspectionItemResultService
public interface InspectionItemResultService {
    /**
     * 查询记录的巡查项目结果列表
     */
    List<InspectionItemResultDTO> getItemResults(Long recordId);

    /**
     * 查询异常项目趋势（某个点位的历史异常数据）
     */
    AbnormalTrendDTO getAbnormalTrend(Long pointId, String startDate, String endDate);

    /**
     * 查询数值型项目的统计数据（最大值、最小值、平均值）
     */
    NumericStatisticsDTO getNumericStatistics(Long itemId, String startDate, String endDate);
}
```

### 依赖关系
- **依赖**: `InspectionRecordMapper`、`InspectionItemResultMapper`、`InspectionTaskService`、`InspectionPointService`
- **被依赖**: `NotificationService`（异常告警推送）

### 设计说明

#### NFC 验证逻辑
```java
@Override
public InspectionRecordDTO createRecord(CreateRecordRequest request) {
    // 1. 验证任务是否存在且状态正确
    InspectionTask task = taskService.getTaskById(request.getTaskId());
    if (task == null || task.getTaskStatus() == TaskStatus.COMPLETED) {
        throw new BusinessException("任务不存在或已完成");
    }

    // 2. 验证点位是否属于该任务的路线
    InspectionRoute route = routeService.getRouteDetail(task.getRouteId());
    boolean pointInRoute = route.getPoints().stream()
        .anyMatch(p -> p.getPointId().equals(request.getPointId()));
    if (!pointInRoute) {
        throw new BusinessException("该点位不属于此任务路线");
    }

    // 3. 验证 NFC UID 是否匹配
    InspectionPoint point = pointService.getPointById(request.getPointId());
    if (!point.getNfcUid().equals(request.getNfcUid())) {
        throw new BusinessException("NFC 卡片不匹配，请确认点位正确");
    }

    // 4. 保存巡检记录
    InspectionRecord record = new InspectionRecord();
    BeanUtils.copyProperties(request, record);
    record.setSyncStatus(1);  // 已同步（移动端上传时已设置）
    recordMapper.insert(record);

    // 5. 保存巡查项目结果
    for (InspectionItemResultRequest itemResult : request.getItemResults()) {
        InspectionItemResult result = new InspectionItemResult();
        BeanUtils.copyProperties(itemResult, result);
        result.setRecordId(record.getRecordId());
        itemResultMapper.insert(result);
    }

    // 6. 更新任务状态
    taskService.updateTaskStatus(task.getTaskId(), TaskStatus.IN_PROGRESS);

    // 7. 异常告警推送
    if (hasAbnormalItem(request.getItemResults())) {
        notificationService.pushAbnormalAlert(record.getRecordId());
    }

    return convertToDTO(record);
}
```

#### 批量上传处理
```java
@Override
@Transactional
public BatchUploadResult batchUploadRecords(List<CreateRecordRequest> records) {
    BatchUploadResult result = new BatchUploadResult();
    result.setTotalCount(records.size());

    for (CreateRecordRequest record : records) {
        try {
            createRecord(record);
            result.setSuccessCount(result.getSuccessCount() + 1);
        } catch (Exception e) {
            log.error("上传记录失败: {}", record, e);
            result.setFailedCount(result.getFailedCount() + 1);
            result.addFailedRecord(record, e.getMessage());
        }
    }

    return result;
}
```

#### 异常统计示例
```java
@Override
public StatisticsDTO getAbnormalStatistics(StatisticsQueryRequest query) {
    // 查询异常项目数量（按日期分组）
    List<AbnormalDailyCount> dailyCounts = itemResultMapper.selectAbnormalCountByDate(
        query.getStartDate(),
        query.getEndDate(),
        query.getPointId()
    );

    // 查询异常项目分布（按项目类型分组）
    List<AbnormalItemTypeCount> typeCounts = itemResultMapper.selectAbnormalCountByType(
        query.getStartDate(),
        query.getEndDate(),
        query.getPointId()
    );

    StatisticsDTO statistics = new StatisticsDTO();
    statistics.setDailyCounts(dailyCounts);
    statistics.setTypeCounts(typeCounts);
    statistics.setTotalAbnormalCount(dailyCounts.stream().mapToInt(AbnormalDailyCount::getCount).sum());

    return statistics;
}
```

---

## 5. 通知推送服务组件

### 组件名称
- `NotificationService`
- `PushService`
- `PushServiceAdapter`

### 职责
- **任务提醒推送**: 任务生成后推送给指定巡检员
- **异常告警推送**: 巡检记录上传后，如有异常项目，推送给部门管理员
- **推送记录管理**: 记录所有推送通知（标题、内容、推送状态、已读状态）

### 关键方法

```java
// NotificationService
public interface NotificationService {
    /**
     * 推送任务提醒
     */
    void pushTaskReminder(Long taskId, Long inspectorId);

    /**
     * 推送异常告警
     */
    void pushAbnormalAlert(Long recordId, List<Long> managerIds);

    /**
     * 标记通知已读
     */
    void markAsRead(Long notificationId);

    /**
     * 查询用户的通知列表
     */
    PageResult<NotificationDTO> listNotifications(Long userId, NotificationQueryRequest query);

    /**
     * 查询未读通知数量
     */
    Integer getUnreadCount(Long userId);
}

// PushService（适配器接口）
public interface PushService {
    /**
     * 发送推送通知（统一接口）
     */
    void sendPush(Long userId, String title, String content);

    /**
     * 批量发送推送通知
     */
    void batchSendPush(List<Long> userIds, String title, String content);
}

// PushServiceAdapter（适配器实现）
@Component
public class PushServiceAdapter implements PushService {

    @Value("${push.type}")
    private String pushType;  // getui / jpush / mqtt

    @Autowired(required = false)
    private GetuiPushService getuiPushService;

    @Autowired(required = false)
    private JpushPushService jpushPushService;

    @Autowired(required = false)
    private MqttPushService mqttPushService;

    @Override
    public void sendPush(Long userId, String title, String content) {
        switch (pushType) {
            case "getui":
                getuiPushService.push(userId, title, content);
                break;
            case "jpush":
                jpushPushService.push(userId, title, content);
                break;
            case "mqtt":
                mqttPushService.push(userId, title, content);
                break;
            default:
                log.warn("未配置推送服务类型，跳过推送");
        }
    }
}
```

### 依赖关系
- **依赖**: `NotificationMapper`、`PushServiceAdapter`、`UserService`
- **被调用**: `InspectionTaskGenerationEngine`、`InspectionRecordService`

### 设计说明

#### 适配器模式
- 通过 `PushServiceAdapter` 接口适配不同推送服务（个推、极光、MQTT）
- 配置文件中指定推送类型：`push.type=getui`
- 各推送服务实现独立的 `GetuiPushService`、`JpushPushService`、`MqttPushService`

#### 推送失败重试
```java
@Override
public void pushTaskReminder(Long taskId, Long inspectorId) {
    // 1. 创建通知记录
    Notification notification = new Notification();
    notification.setNotificationType(NotificationType.TASK_REMINDER);
    notification.setUserId(inspectorId);
    notification.setTitle("新巡检任务");
    notification.setContent("您有新的巡检任务，请及时处理");
    notification.setRelatedTaskId(taskId);
    notification.setPushStatus(PushStatus.PENDING);
    notification.setReadStatus(ReadStatus.UNREAD);
    notificationMapper.insert(notification);

    // 2. 发送推送
    try {
        pushService.sendPush(inspectorId, notification.getTitle(), notification.getContent());

        // 推送成功，更新状态
        notification.setPushStatus(PushStatus.SENT);
        notification.setPushTime(LocalDateTime.now());
        notificationMapper.updateById(notification);
    } catch (Exception e) {
        log.error("推送失败: {}", notification, e);

        // 推送失败，标记状态（定时任务会重试）
        notification.setPushStatus(PushStatus.FAILED);
        notificationMapper.updateById(notification);
    }
}

// 定时重试推送失败的通知
/**
 * XXL-Job 配置：
 * - CRON 表达式: 0 */10 * * * ?  (每10分钟执行一次)
 * - 路由策略: 第一个
 * - 阻塞处理策略: 单机串行
 */
@XxlJob("retryFailedPushJobHandler")
public void retryFailedPush() {
    List<Notification> failedNotifications = notificationMapper.selectFailedNotifications();

    for (Notification notification : failedNotifications) {
        try {
            pushService.sendPush(notification.getUserId(), notification.getTitle(), notification.getContent());

            notification.setPushStatus(PushStatus.SENT);
            notification.setPushTime(LocalDateTime.now());
            notificationMapper.updateById(notification);
        } catch (Exception e) {
            log.error("重试推送失败: {}", notification, e);
        }
    }
}
```

---

## 组件间通信机制

### 1. Service 层调用
- **直接依赖注入**: 使用 `@Autowired` 注入其他 Service
- **事务管理**: 使用 `@Transactional` 注解确保事务一致性
- **异常处理**: 使用统一的 `BusinessException` 异常类

### 2. 事件驱动通信
- 使用 Spring Event 实现模块解耦
- 示例：任务生成完成 → 发布 `TaskGeneratedEvent` → `NotificationService` 监听事件 → 发送推送通知

```java
// 事件定义
public class TaskGeneratedEvent extends ApplicationEvent {
    private Long taskId;
    private Long inspectorId;

    public TaskGeneratedEvent(Object source, Long taskId, Long inspectorId) {
        super(source);
        this.taskId = taskId;
        this.inspectorId = inspectorId;
    }
}

// 事件发布
@Service
public class InspectionTaskGenerationEngine {
    @Autowired
    private ApplicationEventPublisher eventPublisher;

    private void publishTaskGeneratedEvent(InspectionTask task) {
        eventPublisher.publishEvent(new TaskGeneratedEvent(this, task.getTaskId(), task.getAssignedInspectorId()));
    }
}

// 事件监听
@Component
public class TaskGeneratedEventListener {
    @Autowired
    private NotificationService notificationService;

    @EventListener
    @Async
    public void handleTaskGeneratedEvent(TaskGeneratedEvent event) {
        notificationService.pushTaskReminder(event.getTaskId(), event.getInspectorId());
    }
}
```

### 3. 数据权限过滤
- 使用 MyBatis-Flex 拦截器自动添加部门过滤条件
- 超级管理员（roleKey='admin'）不受限制

```java
@Component
public class DataScopeInterceptor implements Interceptor {
    @Override
    public Object intercept(Invocation invocation) throws Throwable {
        // 获取当前用户
        Long userId = SecurityUtils.getUserId();
        User user = userService.getUserById(userId);

        // 超级管理员不过滤
        if (user.isAdmin()) {
            return invocation.proceed();
        }

        // 获取用户可见部门ID列表
        List<Long> visibleDeptIds = departmentService.getSubDepartmentIds(user.getDeptId());

        // 添加SQL过滤条件：WHERE dept_id IN (...)
        // ...

        return invocation.proceed();
    }
}
```

---

## 6. 暂停管理服务组件 ⭐️ 新增

### 组件名称
- `InspectionSuspensionService`

### 职责
- 点位/路线暂停申请管理
- 暂停状态查询和恢复
- 自动恢复定时任务

### 关键方法

```java
// InspectionSuspensionService
public interface InspectionSuspensionService {
    /**
     * 创建暂停申请
     * @param request 暂停申请信息（suspensionType、pointId/routeId、suspensionReason 等）
     * @return 暂停记录 DTO
     */
    InspectionSuspensionDTO createSuspension(CreateSuspensionRequest request);

    /**
     * 恢复暂停（手动恢复）
     * @param suspensionId 暂停记录 ID
     * @param recoveryNote 恢复备注
     */
    void recoverSuspension(Long suspensionId, String recoveryNote);

    /**
     * 取消暂停（暂停申请错误，取消）
     * @param suspensionId 暂停记录 ID
     */
    void cancelSuspension(Long suspensionId);

    /**
     * 查询暂停列表
     * @param query 查询条件（suspensionType、status、deptId 等）
     * @return 分页结果
     */
    PageResult<InspectionSuspensionDTO> listSuspensions(SuspensionQueryRequest query);

    /**
     * 检查点位是否暂停中
     * @param pointId 点位 ID
     * @return 是否暂停中
     */
    boolean isPointSuspended(Long pointId);

    /**
     * 检查路线是否暂停中
     * @param routeId 路线 ID
     * @return 是否暂停中
     */
    boolean isRouteSuspended(Long routeId);

    /**
     * 自动恢复已过期的暂停（定时任务调用）
     * 每小时执行一次，检查 estimatedEndTime < 当前时间 且 status = 0 的记录
     */
    void autoRecoverExpiredSuspensions();
}
```

### 依赖关系
- **依赖**: `InspectionSuspensionMapper`、`InspectionPointService`、`InspectionRouteService`
- **被依赖**: `InspectionTaskGenerationEngine`（任务生成前检查暂停状态）

### 设计说明

#### 暂停业务流程

```java
@Service
public class InspectionSuspensionServiceImpl implements InspectionSuspensionService {

    @Autowired
    private InspectionSuspensionMapper suspensionMapper;

    @Autowired
    private InspectionPointService pointService;

    @Autowired
    private InspectionRouteService routeService;

    @Override
    @Transactional
    public InspectionSuspensionDTO createSuspension(CreateSuspensionRequest request) {
        // 1. 参数校验
        if ("point".equals(request.getSuspensionType()) && request.getPointId() == null) {
            throw new BusinessException("点位暂停必须指定点位ID");
        }
        if ("route".equals(request.getSuspensionType()) && request.getRouteId() == null) {
            throw new BusinessException("路线暂停必须指定路线ID");
        }

        // 2. 检查是否已存在暂停中的记录
        if ("point".equals(request.getSuspensionType())) {
            boolean suspended = isPointSuspended(request.getPointId());
            if (suspended) {
                throw new BusinessException("该点位已有暂停中的记录，无法重复申请");
            }
        } else {
            boolean suspended = isRouteSuspended(request.getRouteId());
            if (suspended) {
                throw new BusinessException("该路线已有暂停中的记录，无法重复申请");
            }
        }

        // 3. 创建暂停记录
        InspectionSuspension suspension = new InspectionSuspension();
        BeanUtils.copyProperties(request, suspension);
        suspension.setStatus(SuspensionStatus.ACTIVE.getValue());
        suspension.setCreateTime(LocalDateTime.now());
        suspension.setCreateBy(SecurityUtils.getUserId());
        suspensionMapper.insert(suspension);

        // 4. 返回结果
        return convertToDTO(suspension);
    }

    @Override
    @Transactional
    public void recoverSuspension(Long suspensionId, String recoveryNote) {
        // 1. 查询暂停记录
        InspectionSuspension suspension = suspensionMapper.selectById(suspensionId);
        if (suspension == null) {
            throw new BusinessException("暂停记录不存在");
        }

        if (suspension.getStatus() != SuspensionStatus.ACTIVE.getValue()) {
            throw new BusinessException("该暂停记录已恢复或取消，无法重复操作");
        }

        // 2. 更新状态
        suspension.setStatus(SuspensionStatus.RECOVERED.getValue());
        suspension.setActualEndTime(LocalDateTime.now());
        suspension.setRecoveryNote(recoveryNote);
        suspension.setUpdateTime(LocalDateTime.now());
        suspension.setUpdateBy(SecurityUtils.getUserId());
        suspensionMapper.updateById(suspension);
    }

    @Override
    public boolean isPointSuspended(Long pointId) {
        // 查询是否存在 status = 0（暂停中）的点位暂停记录
        QueryWrapper wrapper = QueryWrapper.create()
            .eq(InspectionSuspension::getSuspensionType, "point")
            .eq(InspectionSuspension::getPointId, pointId)
            .eq(InspectionSuspension::getStatus, SuspensionStatus.ACTIVE.getValue())
            .eq(InspectionSuspension::getDeleted, 0);

        return suspensionMapper.selectCountByQuery(wrapper) > 0;
    }

    @Override
    public boolean isRouteSuspended(Long routeId) {
        // 查询是否存在 status = 0（暂停中）的路线暂停记录
        QueryWrapper wrapper = QueryWrapper.create()
            .eq(InspectionSuspension::getSuspensionType, "route")
            .eq(InspectionSuspension::getRouteId, routeId)
            .eq(InspectionSuspension::getStatus, SuspensionStatus.ACTIVE.getValue())
            .eq(InspectionSuspension::getDeleted, 0);

        return suspensionMapper.selectCountByQuery(wrapper) > 0;
    }

    /**
     * 自动恢复已过期的暂停（定时任务）
     * XXL-Job 配置：
     * - CRON 表达式: 0 0 * * * ?（每小时执行一次）
     * - 路由策略: 第一个
     * - 阻塞处理策略: 单机串行
     */
    @XxlJob("autoRecoverExpiredSuspensionsJobHandler")
    @Override
    public void autoRecoverExpiredSuspensions() {
        log.info("开始自动恢复已过期的暂停记录");

        // 查询 estimatedEndTime < 当前时间 且 status = 0 的记录
        QueryWrapper wrapper = QueryWrapper.create()
            .eq(InspectionSuspension::getStatus, SuspensionStatus.ACTIVE.getValue())
            .lt(InspectionSuspension::getEstimatedEndTime, LocalDateTime.now())
            .eq(InspectionSuspension::getDeleted, 0);

        List<InspectionSuspension> expiredSuspensions = suspensionMapper.selectListByQuery(wrapper);

        int recoveredCount = 0;
        for (InspectionSuspension suspension : expiredSuspensions) {
            try {
                suspension.setStatus(SuspensionStatus.RECOVERED.getValue());
                suspension.setActualEndTime(LocalDateTime.now());
                suspension.setRecoveryNote("系统自动恢复（预计结束时间已过）");
                suspension.setUpdateTime(LocalDateTime.now());
                suspensionMapper.updateById(suspension);
                recoveredCount++;
            } catch (Exception e) {
                log.error("自动恢复暂停记录失败: suspensionId={}", suspension.getSuspensionId(), e);
            }
        }

        log.info("自动恢复完成，共恢复 {} 条暂停记录", recoveredCount);
    }
}
```

#### 任务生成引擎集成

在 `InspectionTaskGenerationEngine.generateTasksForRoute()` 方法中添加暂停检查：

```java
@Service
public class InspectionTaskGenerationEngine {

    @Autowired
    private InspectionSuspensionService suspensionService;

    public List<InspectionTask> generateTasksForRoute(InspectionRoute route, LocalDate taskDate) {
        List<InspectionTask> tasks = new ArrayList<>();

        // 1. 检查路线是否暂停中
        if (suspensionService.isRouteSuspended(route.getRouteId())) {
            log.info("路线 {} 暂停中，跳过任务生成", route.getRouteName());
            return tasks;  // 返回空列表
        }

        // 2. 检查路线上的点位是否有暂停的
        boolean hasPointSuspended = route.getPoints().stream()
            .anyMatch(point -> suspensionService.isPointSuspended(point.getPointId()));

        if (hasPointSuspended) {
            log.info("路线 {} 包含暂停中的点位，跳过任务生成", route.getRouteName());
            return tasks;  // 返回空列表
        }

        // 3. 继续正常的任务生成逻辑
        // ...
    }
}
```

---

## 7. 存储配额服务组件 ⭐️ 新增

### 组件名称
- `StorageQuotaService`

### 职责
- 租户存储配额管理
- 文件存储统计
- 文件上传前配额检查

### 关键方法

```java
// StorageQuotaService
public interface StorageQuotaService {
    /**
     * 查询存储配额信息
     * @param tenantId 租户 ID
     * @return 存储配额信息（配额、已用、可用、使用率）
     */
    StorageQuotaDTO getStorageQuota(Long tenantId);

    /**
     * 查询文件存储统计
     * @param tenantId 租户 ID
     * @return 文件统计信息（总文件数、图片数量、视频数量、总大小）
     */
    StorageStatsDTO getStorageStats(Long tenantId);

    /**
     * 检查存储配额（上传前调用）
     * @param tenantId 租户 ID
     * @param fileSize 文件大小（字节）
     * @throws BusinessException 配额不足时抛出异常（错误码 4001）
     */
    void checkStorageQuota(Long tenantId, long fileSize);

    /**
     * 增加已用存储（文件上传成功后调用）
     * @param tenantId 租户 ID
     * @param fileSize 文件大小（字节）
     */
    void increaseStorageUsed(Long tenantId, long fileSize);

    /**
     * 减少已用存储（文件删除后调用）
     * @param tenantId 租户 ID
     * @param fileSize 文件大小（字节）
     */
    void decreaseStorageUsed(Long tenantId, long fileSize);

    /**
     * 重新计算已用存储（校准）
     * @param tenantId 租户 ID
     */
    void recalculateStorageUsed(Long tenantId);
}
```

### 依赖关系
- **依赖**: `SysTenantMapper`、`InspectionRecordMapper`
- **被依赖**: `FileUploadService`（文件上传前检查配额）

### 设计说明

#### 存储配额检查流程

```java
@Service
public class StorageQuotaServiceImpl implements StorageQuotaService {

    @Autowired
    private SysTenantMapper tenantMapper;

    @Autowired
    private InspectionRecordMapper recordMapper;

    @Override
    public StorageQuotaDTO getStorageQuota(Long tenantId) {
        // 1. 查询租户信息
        SysTenant tenant = tenantMapper.selectById(tenantId);
        if (tenant == null) {
            throw new BusinessException("租户不存在");
        }

        // 2. 构建返回结果
        StorageQuotaDTO dto = new StorageQuotaDTO();
        dto.setTenantId(tenant.getTenantId());
        dto.setTenantName(tenant.getTenantName());
        dto.setStorageQuota(tenant.getStorageQuota());
        dto.setStorageUsed(tenant.getStorageUsed());
        dto.setStorageAvailable(tenant.getStorageQuota() - tenant.getStorageUsed());

        // 3. 计算使用率
        double usagePercentage = (double) tenant.getStorageUsed() / tenant.getStorageQuota() * 100;
        dto.setUsagePercentage(Math.round(usagePercentage * 100) / 100.0);

        // 4. 格式化显示
        dto.setQuotaFormatted(FileUtils.formatFileSize(tenant.getStorageQuota()));
        dto.setUsedFormatted(FileUtils.formatFileSize(tenant.getStorageUsed()));
        dto.setAvailableFormatted(FileUtils.formatFileSize(dto.getStorageAvailable()));

        return dto;
    }

    @Override
    public StorageStatsDTO getStorageStats(Long tenantId) {
        // 统计该租户下所有巡检记录的文件信息
        // 需要遍历 InspectionRecord 表的 imageUrls 和 videoUrls 字段
        // MVP 阶段简化实现，仅返回基本统计

        StorageStatsDTO stats = new StorageStatsDTO();
        // TODO: 实现详细统计逻辑
        return stats;
    }

    @Override
    public void checkStorageQuota(Long tenantId, long fileSize) {
        // 1. 查询租户信息
        SysTenant tenant = tenantMapper.selectById(tenantId);
        if (tenant == null) {
            throw new BusinessException("租户不存在");
        }

        // 2. 检查配额
        long availableSpace = tenant.getStorageQuota() - tenant.getStorageUsed();
        if (fileSize > availableSpace) {
            throw new BusinessException(4001, "存储空间不足，请清理文件或联系管理员扩容");
        }
    }

    @Override
    @Transactional
    public void increaseStorageUsed(Long tenantId, long fileSize) {
        // 使用乐观锁更新存储使用量
        tenantMapper.update(null,
            UpdateChain.of(SysTenant.class)
                .set(SysTenant::getStorageUsed, QueryMethods.number(SysTenant::getStorageUsed).add(fileSize))
                .set(SysTenant::getUpdateTime, LocalDateTime.now())
                .where(SysTenant::getTenantId).eq(tenantId)
        );
    }

    @Override
    @Transactional
    public void decreaseStorageUsed(Long tenantId, long fileSize) {
        // 使用乐观锁更新存储使用量
        tenantMapper.update(null,
            UpdateChain.of(SysTenant.class)
                .set(SysTenant::getStorageUsed, QueryMethods.number(SysTenant::getStorageUsed).subtract(fileSize))
                .set(SysTenant::getUpdateTime, LocalDateTime.now())
                .where(SysTenant::getTenantId).eq(tenantId)
        );
    }

    @Override
    @Transactional
    public void recalculateStorageUsed(Long tenantId) {
        // 重新计算所有文件的实际大小（用于校准）
        // TODO: 实现校准逻辑
        log.info("开始重新计算租户 {} 的存储使用量", tenantId);
    }
}
```

#### 文件上传服务集成

```java
@Service
public class FileUploadService {

    @Autowired
    private StorageQuotaService storageQuotaService;

    public String uploadImage(MultipartFile file, Long tenantId) {
        // 1. 检查存储配额
        storageQuotaService.checkStorageQuota(tenantId, file.getSize());

        // 2. 检查文件大小（5MB）
        if (file.getSize() > 5 * 1024 * 1024) {
            throw new BusinessException(4002, "图片大小超出限制（最大5MB）");
        }

        // 3. 检查文件类型
        String contentType = file.getContentType();
        if (!isImageType(contentType)) {
            throw new BusinessException(4003, "仅支持 JPG、PNG、WebP 格式");
        }

        // 4. 上传文件到存储服务
        String fileUrl = doUpload(file);

        // 5. 更新存储使用量
        storageQuotaService.increaseStorageUsed(tenantId, file.getSize());

        return fileUrl;
    }
}
```

---

## 8. 任务快照服务组件 ⭐️ 新增

### 组件名称
- `InspectionTaskSnapshotService`

### 职责
- 任务配置快照创建
- 快照数据查询
- 移动端离线数据下载

### 关键方法

```java
// InspectionTaskSnapshotService
public interface InspectionTaskSnapshotService {
    /**
     * 创建任务配置快照（任务生成时调用）
     * @param task 巡检任务
     */
    void createSnapshot(InspectionTask task);

    /**
     * 查询任务快照
     * @param taskId 任务 ID
     * @return 快照数据
     */
    InspectionTaskSnapshotDTO getSnapshot(Long taskId);

    /**
     * 批量查询任务快照（移动端离线下载）
     * @param taskIds 任务 ID 列表
     * @return 快照数据列表
     */
    List<InspectionTaskSnapshotDTO> batchGetSnapshots(List<Long> taskIds);
}
```

### 依赖关系
- **依赖**: `InspectionTaskSnapshotMapper`、`InspectionRouteService`、`InspectionPointService`、`InspectionTimePeriodService`、`InspectionCycleService`
- **被依赖**: `InspectionTaskGenerationEngine`（任务生成时创建快照）、移动端 API（下载任务配置）

### 设计说明

#### 快照创建逻辑

```java
@Service
public class InspectionTaskSnapshotServiceImpl implements InspectionTaskSnapshotService {

    @Autowired
    private InspectionTaskSnapshotMapper snapshotMapper;

    @Autowired
    private InspectionRouteService routeService;

    @Autowired
    private InspectionPointService pointService;

    @Autowired
    private InspectionTimePeriodService timePeriodService;

    @Autowired
    private InspectionCycleService cycleService;

    @Override
    @Transactional
    public void createSnapshot(InspectionTask task) {
        // 1. 获取路线详情
        InspectionRoute route = routeService.getRouteDetail(task.getRouteId());

        // 2. 构建路线快照
        RouteSnapshot routeSnapshot = new RouteSnapshot();
        routeSnapshot.setRouteId(route.getRouteId());
        routeSnapshot.setRouteName(route.getRouteName());
        routeSnapshot.setRouteCode(route.getRouteCode());
        routeSnapshot.setDeptId(route.getDeptId());

        // 3. 构建点位快照（按 orderNum 排序，包含巡查项目）
        List<PointSnapshot> pointsSnapshot = new ArrayList<>();
        for (RoutePoint rp : route.getPoints()) {
            InspectionPoint point = pointService.getPointDetail(rp.getPointId());

            PointSnapshot ps = new PointSnapshot();
            ps.setPointId(point.getPointId());
            ps.setPointName(point.getPointName());
            ps.setPointCode(point.getPointCode());
            ps.setNfcUid(point.getNfcUid());
            ps.setLocation(point.getLocation());
            ps.setOrderNum(rp.getOrderNum());

            // 包含巡查项目列表
            List<ItemSnapshot> itemSnapshots = new ArrayList<>();
            for (InspectionItem item : point.getInspectionItems()) {
                ItemSnapshot is = new ItemSnapshot();
                BeanUtils.copyProperties(item, is);
                itemSnapshots.add(is);
            }
            ps.setInspectionItems(itemSnapshots);

            pointsSnapshot.add(ps);
        }

        // 4. 构建时段快照（如果有）
        TimePeriodSnapshot timePeriodSnapshot = null;
        if (task.getSlotId() != null) {
            InspectionTimeSlot slot = timePeriodService.getTimeSlotById(task.getSlotId());
            timePeriodSnapshot = new TimePeriodSnapshot();
            timePeriodSnapshot.setPeriodId(route.getPeriodId());
            timePeriodSnapshot.setPeriodName(route.getPeriod().getPeriodName());
            timePeriodSnapshot.setSlotId(slot.getSlotId());
            timePeriodSnapshot.setStartTime(slot.getStartTime());
            timePeriodSnapshot.setEndTime(slot.getEndTime());
            timePeriodSnapshot.setIsCrossDay(slot.getIsCrossDay());
        }

        // 5. 构建周期快照
        InspectionCycle cycle = cycleService.getCycleById(route.getCycleId());
        CycleSnapshot cycleSnapshot = new CycleSnapshot();
        cycleSnapshot.setCycleId(cycle.getCycleId());
        cycleSnapshot.setCycleName(cycle.getCycleName());
        cycleSnapshot.setCycleType(cycle.getCycleType());
        cycleSnapshot.setInterval(cycle.getInterval());

        // 6. 保存快照到数据库（使用 JSONB 存储）
        InspectionTaskSnapshot snapshot = new InspectionTaskSnapshot();
        snapshot.setTaskId(task.getTaskId());
        snapshot.setRouteSnapshot(routeSnapshot);  // 自动转为 JSONB
        snapshot.setPointsSnapshot(pointsSnapshot);  // 自动转为 JSONB
        snapshot.setTimePeriodSnapshot(timePeriodSnapshot);  // 自动转为 JSONB
        snapshot.setCycleSnapshot(cycleSnapshot);  // 自动转为 JSONB
        snapshot.setCreatedAt(LocalDateTime.now());

        snapshotMapper.insert(snapshot);
    }

    @Override
    public InspectionTaskSnapshotDTO getSnapshot(Long taskId) {
        InspectionTaskSnapshot snapshot = snapshotMapper.selectOne(
            QueryWrapper.create()
                .eq(InspectionTaskSnapshot::getTaskId, taskId)
                .eq(InspectionTaskSnapshot::getDeleted, 0)
        );

        if (snapshot == null) {
            throw new BusinessException("任务快照不存在");
        }

        return convertToDTO(snapshot);
    }

    @Override
    public List<InspectionTaskSnapshotDTO> batchGetSnapshots(List<Long> taskIds) {
        List<InspectionTaskSnapshot> snapshots = snapshotMapper.selectListByQuery(
            QueryWrapper.create()
                .in(InspectionTaskSnapshot::getTaskId, taskIds)
                .eq(InspectionTaskSnapshot::getDeleted, 0)
        );

        return snapshots.stream()
            .map(this::convertToDTO)
            .collect(Collectors.toList());
    }
}
```

#### 任务生成引擎集成

在 `InspectionTaskGenerationEngine.generateTasksForRoute()` 方法中添加快照创建：

```java
@Service
public class InspectionTaskGenerationEngine {

    @Autowired
    private InspectionTaskSnapshotService snapshotService;

    public List<InspectionTask> generateTasksForRoute(InspectionRoute route, LocalDate taskDate) {
        List<InspectionTask> tasks = new ArrayList<>();

        // ... 任务生成逻辑 ...

        // 为每个生成的任务创建配置快照
        for (InspectionTask task : tasks) {
            snapshotService.createSnapshot(task);
        }

        return tasks;
    }
}
```

---

## 9. 二维码生成服务组件 ⭐️ 新增

### 组件名称
- `QRCodeService`

### 职责
- 点位二维码生成（单个/批量）
- 二维码图片输出（PNG格式）
- PDF打印模板生成（A4纸,8个/页）
- 批量生成异步任务管理
- 校验和生成（防伪）

### 关键方法

```java
// QRCodeService
public interface QRCodeService {
    /**
     * 生成单个点位二维码
     * @param pointId 点位ID
     * @return 二维码图片的Base64编码
     */
    String generateQRCode(Long pointId);

    /**
     * 下载单个点位二维码（PNG图片）
     * @param pointId 点位ID
     * @return 二维码图片字节数组
     */
    byte[] downloadQRCode(Long pointId);

    /**
     * 批量生成二维码（异步任务）
     * @param request 批量生成请求（pointIds、format: PNG/PDF）
     * @return 任务ID
     */
    String batchGenerateQRCode(BatchGenerateQRCodeRequest request);

    /**
     * 查询批量生成任务状态
     * @param taskId 任务ID
     * @return 任务状态（0=处理中,1=已完成,2=失败）
     */
    BatchTaskStatusDTO queryBatchTask(String taskId);

    /**
     * 下载批量生成结果
     * @param taskId 任务ID
     * @return ZIP压缩包或PDF文件字节数组
     */
    byte[] downloadBatchResult(String taskId);

    /**
     * 生成点位二维码内容（JSON格式）
     * @param pointId 点位ID
     * @param pointCode 点位编号
     * @return JSON字符串
     */
    String generateQRCodeContent(Long pointId, String pointCode);

    /**
     * 生成校验和（防伪）
     * @param pointId 点位ID
     * @param pointCode 点位编号
     * @return 校验和（MD5前8位）
     */
    String generateChecksum(Long pointId, String pointCode);

    /**
     * 验证二维码内容
     * @param qrcodeContent 二维码JSON内容
     * @return 验证结果（true=有效,false=无效）
     */
    boolean verifyQRCode(String qrcodeContent);
}
```

### 依赖关系
- **依赖**: `InspectionPointService`、`ZXing库`、`PDFBox库`
- **被依赖**: 前端点位管理页面、移动端二维码扫描

### 设计说明

#### 二维码内容格式

```json
{
  "type": "inspection_point",
  "pointId": 1001,
  "pointCode": "P001",
  "checksum": "a1b2c3d4"
}
```

#### 校验和生成规则

```java
// 校验和 = MD5(pointId + "_" + pointCode + "_" + SECRET_KEY).substring(0, 8)
private static final String SECRET_KEY = "YOUR_SECRET_KEY_HERE";

public String generateChecksum(Long pointId, String pointCode) {
    String raw = pointId + "_" + pointCode + "_" + SECRET_KEY;
    String md5 = DigestUtils.md5Hex(raw);
    return md5.substring(0, 8);
}
```

#### 单个二维码生成逻辑

```java
@Service
public class QRCodeServiceImpl implements QRCodeService {

    @Autowired
    private InspectionPointService pointService;

    private static final String SECRET_KEY = "YOUR_SECRET_KEY_HERE";
    private static final int QR_CODE_SIZE = 300; // 像素

    @Override
    public String generateQRCode(Long pointId) {
        // 1. 查询点位信息
        InspectionPoint point = pointService.getPointById(pointId);
        if (point == null) {
            throw new BusinessException("点位不存在");
        }

        // 2. 生成二维码内容
        String content = generateQRCodeContent(pointId, point.getPointCode());

        try {
            // 3. 使用ZXing生成二维码
            Map<EncodeHintType, Object> hints = new HashMap<>();
            hints.put(EncodeHintType.ERROR_CORRECTION, ErrorCorrectionLevel.M);
            hints.put(EncodeHintType.CHARACTER_SET, "UTF-8");
            hints.put(EncodeHintType.MARGIN, 1);

            BitMatrix bitMatrix = new MultiFormatWriter().encode(
                content,
                BarcodeFormat.QR_CODE,
                QR_CODE_SIZE,
                QR_CODE_SIZE,
                hints
            );

            // 4. 转换为BufferedImage
            BufferedImage image = new BufferedImage(QR_CODE_SIZE, QR_CODE_SIZE, BufferedImage.TYPE_INT_RGB);
            for (int x = 0; x < QR_CODE_SIZE; x++) {
                for (int y = 0; y < QR_CODE_SIZE; y++) {
                    image.setRGB(x, y, bitMatrix.get(x, y) ? 0xFF000000 : 0xFFFFFFFF);
                }
            }

            // 5. 添加文字标签（点位名称）
            Graphics2D graphics = image.createGraphics();
            graphics.setColor(Color.BLACK);
            graphics.setFont(new Font("微软雅黑", Font.BOLD, 18));
            String label = point.getPointName() + " (" + point.getPointCode() + ")";
            FontMetrics fm = graphics.getFontMetrics();
            int textWidth = fm.stringWidth(label);
            graphics.drawString(label, (QR_CODE_SIZE - textWidth) / 2, QR_CODE_SIZE - 10);
            graphics.dispose();

            // 6. 转换为Base64
            ByteArrayOutputStream baos = new ByteArrayOutputStream();
            ImageIO.write(image, "PNG", baos);
            byte[] imageBytes = baos.toByteArray();
            return Base64.getEncoder().encodeToString(imageBytes);

        } catch (Exception e) {
            log.error("二维码生成失败: pointId={}", pointId, e);
            throw new BusinessException("二维码生成失败");
        }
    }

    @Override
    public String generateQRCodeContent(Long pointId, String pointCode) {
        String checksum = generateChecksum(pointId, pointCode);

        JSONObject json = new JSONObject();
        json.put("type", "inspection_point");
        json.put("pointId", pointId);
        json.put("pointCode", pointCode);
        json.put("checksum", checksum);

        return json.toString();
    }

    @Override
    public String generateChecksum(Long pointId, String pointCode) {
        String raw = pointId + "_" + pointCode + "_" + SECRET_KEY;
        String md5 = DigestUtils.md5Hex(raw);
        return md5.substring(0, 8);
    }

    @Override
    public boolean verifyQRCode(String qrcodeContent) {
        try {
            JSONObject json = new JSONObject(qrcodeContent);

            Long pointId = json.getLong("pointId");
            String pointCode = json.getString("pointCode");
            String checksum = json.getString("checksum");

            // 重新计算校验和
            String expectedChecksum = generateChecksum(pointId, pointCode);

            return expectedChecksum.equals(checksum);

        } catch (Exception e) {
            log.error("二维码验证失败: content={}", qrcodeContent, e);
            return false;
        }
    }
}
```

#### 记录上传服务集成

在 `InspectionRecordService` 中添加二维码验证逻辑：

```java
@Override
public InspectionRecordDTO createRecord(CreateRecordRequest request) {
    // 1. 验证任务...
    InspectionTask task = taskService.getTaskById(request.getTaskId());

    // 2. 验证点位...
    InspectionRoute route = routeService.getRouteDetail(task.getRouteId());

    // 3. 根据验证方式进行验证 ⭐️ 新增双模式验证
    if ("NFC".equals(request.getVerificationMethod())) {
        // NFC验证
        InspectionPoint point = pointService.getPointById(request.getPointId());
        if (!point.getNfcUid().equals(request.getNfcUid())) {
            throw new BusinessException("NFC 卡片不匹配");
        }

    } else if ("QRCODE".equals(request.getVerificationMethod())) {
        // 二维码验证
        if (!qrCodeService.verifyQRCode(request.getQrcodeContent())) {
            throw new BusinessException("二维码无效或已被篡改");
        }

        // 验证pointId是否匹配
        JSONObject json = new JSONObject(request.getQrcodeContent());
        Long qrPointId = json.getLong("pointId");
        if (!qrPointId.equals(request.getPointId())) {
            throw new BusinessException("二维码点位不匹配");
        }
    }

    // 4-7. 保存记录、项目结果、更新任务、告警推送...
}
```

---

## 总结

本文档定义了设备巡检管理系统后端的 **9 大核心服务组件** ⭐️：

1. **用户权限服务组件**: 用户、部门、角色管理，数据权限隔离
2. **巡检配置服务组件**: 点位、路线、周期、时段管理，配置锁定机制
3. **任务生成引擎**: 定时任务生成，周期计算，时段展开
4. **记录管理服务组件**: 记录上传、查询、异常分析、**双模式验证** ⭐️
5. **通知推送服务组件**: 任务提醒、异常告警、推送适配器
6. **暂停管理服务组件** ⭐️: 点位/路线暂停申请、自动恢复
7. **存储配额服务组件** ⭐️: 租户存储配额管理、文件上传配额检查
8. **任务快照服务组件** ⭐️: 配置快照创建、离线数据下载
9. **二维码生成服务组件** ⭐️: 二维码生成、批量生成、PDF打印、校验和验证

这些组件遵循**单一职责原则**，通过**依赖注入**和**事件驱动**实现松耦合，确保系统的可维护性和可扩展性。

**新增组件说明** ⭐️：
- **暂停管理**：支持维护期间临时停止任务生成，定时任务自动恢复
- **存储配额**：租户级别存储限制，文件上传前检查配额，防止存储溢出
- **任务快照**：任务生成时创建配置快照，确保移动端离线巡检的配置一致性
- **二维码生成**：NFC不可用时的替代验证方案，支持批量生成、PDF打印模板、防伪校验


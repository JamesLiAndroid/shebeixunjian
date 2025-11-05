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
     */
    @Scheduled(cron = "0 5 0 * * ?")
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
- **被调用**: Quartz 定时调度器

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
@Scheduled(cron = "0 */10 * * * ?")  // 每10分钟执行一次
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

## 总结

本文档定义了设备巡检管理系统后端的 5 大核心服务组件：

1. **用户权限服务组件**: 用户、部门、角色管理，数据权限隔离
2. **巡检配置服务组件**: 点位、路线、周期、时段管理，配置锁定机制
3. **任务生成引擎**: 定时任务生成，周期计算，时段展开
4. **记录管理服务组件**: 记录上传、查询、异常分析
5. **通知推送服务组件**: 任务提醒、异常告警、推送适配器

这些组件遵循**单一职责原则**，通过**依赖注入**和**事件驱动**实现松耦合，确保系统的可维护性和可扩展性。

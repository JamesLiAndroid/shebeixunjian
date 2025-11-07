# Story 3.4 补充说明文档

**文档版本**: 1.0
**创建日期**: 2025-11-02
**说明**: 本文档为Story 3.4的重要补充，包含架构调整和技术选型

---

## 📌 补充1: 定时任务框架选型 - EasyRetry vs XXL-Job

### 框架对比表

| 对比维度 | XXL-Job | SnailJob (原EasyRetry) | 推荐度 |
|---------|---------|------------------------|--------|
| **成熟度** | ⭐⭐⭐⭐⭐ 23.4k Star | ⭐⭐⭐⭐ 新兴框架 | XXL-Job |
| **架构模式** | 中心式调度（单节点工作） | 分区模式（多节点负载均衡） | SnailJob |
| **学习成本** | ⭐⭐ 低，开箱即用 | ⭐⭐⭐ 中等 | XXL-Job |
| **任务重试** | ❌ 无内置重试模块 | ✅ 内置分布式任务重试 | SnailJob |
| **工作流编排** | ❌ 不支持 | ✅ 支持DAG工作流 | SnailJob |
| **多语言支持** | ⚠️ 仅Java | ✅ Java/Python/Go | SnailJob |
| **RuoYi集成** | ✅ 官方集成，开箱即用 | ⚠️ 需自行集成 | **XXL-Job** |
| **信创支持** | ⚠️ 部分支持 | ✅ 首个支持信创 | SnailJob |
| **迁移成本** | - | ✅ 提供XXL-Job迁移工具 | SnailJob |

### 选型建议：**XXL-Job** ✅

**推荐理由**:

1. **RuoYi-Flex官方集成**
   - 框架内置XXL-Job支持，无需额外配置
   - 配置简单，开箱即用

2. **满足项目核心需求**
   - ✅ 支持Web界面动态修改Cron表达式
   - ✅ 失败重试（配置重试次数）
   - ✅ 失败告警（邮件/钉钉）
   - ✅ 手动触发

3. **成熟稳定**
   - 大量生产环境验证
   - 社区活跃，问题易解决

4. **无需复杂功能**
   - 本项目不需要DAG工作流编排
   - 任务逻辑简单（单个定时任务）

**未来扩展**: 如需要复杂工作流，可使用SnailJob官方迁移工具快速迁移

---

## 📌 补充2: 任务生成方式架构重大调整

### 架构调整说明

**原设计**:
- 定时任务（XXL-Job）是主流程
- 每天凌晨2点自动生成所有任务
- 手动生成是辅助功能

**调整后设计**:
- **手动生成是主流程**（Web界面操作）
- **定时任务是辅助**（补充遗漏，避免冲突）

### 新架构图

```
┌─────────────────────────────────────────────────────────────┐
│                    任务生成方式                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  主流程（推荐）          辅助流程（补充遗漏）                 │
│  ┌──────────────┐       ┌──────────────┐                   │
│  │ 手动生成任务  │       │ 定时自动生成  │                   │
│  │              │       │              │                   │
│  │ • Web界面操作│       │ • 可配置时间  │                   │
│  │ • 选择日期范围│       │ • 默认关闭   │                   │
│  │ • 选择部门   │       │ • 补充遗漏   │                   │
│  │ • 选择路线   │       │ • 避开高峰   │                   │
│  │ • 点击生成   │       │ • 冲突检测   │                   │
│  └──────────────┘       └──────────────┘                   │
│         ↓                       ↓                           │
│  ┌─────────────────────────────────────┐                   │
│  │      统一的任务生成引擎              │                   │
│  │  • 周期规则匹配算法                 │                   │
│  │  • 批量生成任务记录                 │                   │
│  │  • 配置快照保存                     │                   │
│  │  • 路线锁定                         │                   │
│  └─────────────────────────────────────┘                   │
└─────────────────────────────────────────────────────────────┘
```

### 调整理由

1. **避免冲突风险**
   - 定时任务执行时，可能有人正在巡检
   - 如果生成新任务，可能产生未知冲突
   - 手动生成可由管理员掌控时机

2. **提升灵活性**
   - 管理员可根据实际情况决定何时生成
   - 可精确控制日期范围、部门、路线
   - 避免生成不必要的任务

3. **性能可控**
   - 手动生成可选择业务低峰期执行
   - 可控制生成范围，避免长时间计算

---

## 📌 补充3: 手动任务生成界面设计

### 界面原型

```
┌────────────────────────────────────────────────────────────┐
│ 巡检任务管理 > 任务生成                                      │
├────────────────────────────────────────────────────────────┤
│                                                             │
│ 【生成条件】                                                 │
│ ┌──────────────────────────────────────────────────────┐   │
│ │ 日期范围*: [2025-11-01] 至 [2025-11-10]  (最多30天) │   │
│ │                                                       │   │
│ │ 所属部门*: [▼ 一号车间                    ]           │   │
│ │           (选择部门后，下方路线列表自动过滤)           │   │
│ │                                                       │   │
│ │ 巡检路线*: [☑ 一号车间日常巡检     ]                  │   │
│ │           [☑ 一号车间设备点检     ]                  │   │
│ │           [☐ 一号车间月度检查     ]                  │   │
│ │           已选择 2 条路线                             │   │
│ │                                                       │   │
│ │ 覆盖已有任务: [关]                                    │   │
│ │ (开启后，已存在的任务将被删除并重新生成)               │   │
│ └──────────────────────────────────────────────────────┘   │
│                                                             │
│ 【预估生成数量】                                             │
│ ┌──────────────────────────────────────────────────────┐   │
│ │ 🔍 正在计算预估任务数...                              │   │
│ │                                                       │   │
│ │ 预计生成: 约 25 个任务                                │   │
│ │ - 一号车间日常巡检: 10个 (每日周期)                   │   │
│ │ - 一号车间设备点检: 15个 (每周一三五)                 │   │
│ │                                                       │   │
│ │ ⚠️ 已存在 3 个任务 (覆盖模式: 关)                    │   │
│ └──────────────────────────────────────────────────────┘   │
│                                                             │
│              [ 取消 ]        [ 开始生成 ]                   │
└────────────────────────────────────────────────────────────┘
```

### 生成进度界面（异步生成）

```
┌────────────────────────────────────────────────────────────┐
│ 任务生成中...                                                │
├────────────────────────────────────────────────────────────┤
│                                                             │
│ ████████████████░░░░░░░░░░  60%                            │
│                                                             │
│ 正在处理: 一号车间设备点检                                   │
│ 进度: 15/25 个任务                                          │
│ 已耗时: 12秒                                                │
│                                                             │
│ 详细日志:                                                    │
│ ✅ 2025-11-01 一号车间日常巡检 - 已生成                     │
│ ✅ 2025-11-02 一号车间日常巡检 - 已生成                     │
│ ⚠️ 2025-11-03 一号车间日常巡检 - 已存在，跳过              │
│ ✅ 2025-11-01 一号车间设备点检 - 已生成                     │
│ ...                                                         │
│                                                             │
│              [ 在后台运行 ]      [ 取消生成 ]               │
└────────────────────────────────────────────────────────────┘
```

### 技术实现：异步生成 + 进度轮询

**后端API**:
```java
@RestController
@RequestMapping("/api/inspection-task")
public class InspectionTaskController {

    @Autowired
    private InspectionTaskGenerationService generationService;

    // 提交异步任务
    @PostMapping("/generate-async")
    public R<String> generateTasksAsync(@RequestBody TaskGenerationRequest request) {
        // 生成任务ID
        String taskId = UUID.randomUUID().toString();

        // 异步执行
        CompletableFuture.runAsync(() -> {
            generationService.generateTasks(taskId, request);
        });

        return R.ok("任务已提交", taskId);
    }

    // 查询进度
    @GetMapping("/generation-progress/{taskId}")
    public R<GenerationProgress> getProgress(@PathVariable String taskId) {
        GenerationProgress progress = generationService.getProgress(taskId);
        return R.ok(progress);
    }
}
```

**进度数据结构**:
```json
{
  "task_id": "uuid-xxx",
  "status": "IN_PROGRESS",  // IN_PROGRESS / COMPLETED / FAILED
  "percentage": 60,
  "current_step": "正在处理: 一号车间设备点检",
  "processed_count": 15,
  "total_count": 25,
  "elapsed_time_ms": 12000,
  "logs": [
    {"time": "12:00:01", "level": "INFO", "message": "2025-11-01 一号车间日常巡检 - 已生成"},
    {"time": "12:00:02", "level": "WARN", "message": "2025-11-03 一号车间日常巡检 - 已存在，跳过"}
  ]
}
```

**前端轮询**:
```javascript
// 提交任务
const { data: taskId } = await generateTasksAsync(request);

// 轮询进度（每500ms查询一次）
const timer = setInterval(async () => {
  const { data: progress } = await getGenerationProgress(taskId);

  // 更新进度条
  progressBar.value = progress.percentage;
  currentStep.value = progress.currentStep;
  logs.value = progress.logs;

  // 完成或失败时停止轮询
  if (progress.status === 'COMPLETED' || progress.status === 'FAILED') {
    clearInterval(timer);
    showResult(progress);
  }
}, 500);
```

---

## 📌 补充4: 定时任务配置界面

### 配置界面原型

```
┌────────────────────────────────────────────────────────────┐
│ 系统设置 > 定时任务配置                                      │
├────────────────────────────────────────────────────────────┤
│                                                             │
│ 【自动任务生成配置】                                         │
│ ┌──────────────────────────────────────────────────────┐   │
│ │ 启用定时任务: [关]  ← 默认关闭                        │   │
│ │                                                       │   │
│ │ 执行时间:     [02] : [00]                            │   │
│ │              (小时) (分钟)                            │   │
│ │                                                       │   │
│ │ Cron表达式:   0 0 2 * * ?  (自动生成)                │   │
│ │                                                       │   │
│ │ 执行策略:     [▼ 仅补充遗漏的任务      ]              │   │
│ │              选项:                                    │   │
│ │              - 仅补充遗漏的任务（推荐）               │   │
│ │              - 生成所有符合周期的任务                 │   │
│ │                                                       │   │
│ │ 冲突检测:     [☑] 跳过进行中的任务                   │   │
│ │              (如果任务状态为IN_PROGRESS，不覆盖)      │   │
│ │                                                       │   │
│ │ 失败告警:     [☑] 启用邮件通知                       │   │
│ │              收件人: admin@example.com                │   │
│ │                                                       │   │
│ │              [☑] 启用钉钉通知                        │   │
│ │              Webhook: https://oapi.dingtalk.com/...   │   │
│ └──────────────────────────────────────────────────────┘   │
│                                                             │
│ 【执行历史】                                                 │
│ ┌──────────────┬──────────┬──────────┬──────────────┐      │
│ │ 执行时间      │ 状态     │ 生成任务  │ 详情         │      │
│ ├──────────────┼──────────┼──────────┼──────────────┤      │
│ │ 11-02 02:00  │ ✅ 成功  │ 25个     │ [查看日志]   │      │
│ │ 11-01 02:00  │ ✅ 成功  │ 28个     │ [查看日志]   │      │
│ │ 10-31 02:00  │ ⚠️ 部分  │ 20个     │ [查看日志]   │      │
│ └──────────────┴──────────┴──────────┴──────────────┘      │
│                                                             │
│              [ 保存配置 ]      [ 立即执行一次 ]             │
└────────────────────────────────────────────────────────────┘
```

### 配置数据存储

**系统参数表** (`sys_config`):
```sql
INSERT INTO sys_config (config_key, config_value, config_name, remark) VALUES
('task.auto.generation.enabled', 'false', '定时任务开关', '是否启用自动任务生成'),
('task.auto.generation.cron', '0 0 2 * * ?', 'Cron表达式', '定时任务执行时间'),
('task.auto.generation.strategy', 'ONLY_MISSING', '执行策略', 'ONLY_MISSING=仅补充遗漏, ALL=生成所有'),
('task.auto.generation.skip_in_progress', 'true', '冲突检测', '跳过进行中的任务'),
('task.auto.generation.alert_email', 'admin@example.com', '告警邮箱', '失败告警邮件地址'),
('task.auto.generation.alert_dingtalk', 'https://oapi.dingtalk.com/...', '钉钉Webhook', '失败告警钉钉地址');
```

### 动态注册定时任务

**XXL-Job动态Cron配置**:
```java
@Service
public class DynamicScheduleService {

    @Autowired
    private ISysConfigService configService;

    @Autowired
    private XxlJobSpringExecutor xxlJobExecutor;

    // 更新Cron表达式
    public void updateSchedule(String cron) {
        // 1. 保存到配置表
        configService.updateConfigByKey("task.auto.generation.cron", cron);

        // 2. 调用XXL-Job API更新Cron
        // XXL-Job管理后台提供API: POST /jobinfo/update
        updateXxlJobCron("InspectionTaskAutoGenerationJob", cron);

        log.info("定时任务Cron表达式已更新: {}", cron);
    }

    // 启用/禁用定时任务
    public void toggleSchedule(boolean enabled) {
        configService.updateConfigByKey("task.auto.generation.enabled",
            String.valueOf(enabled));

        if (enabled) {
            startXxlJob("InspectionTaskAutoGenerationJob");
        } else {
            stopXxlJob("InspectionTaskAutoGenerationJob");
        }
    }
}
```

### "仅补充遗漏"策略实现

```java
@XxlJob("inspectionTaskAutoGenerationJob")
public void autoGenerateTask() {
    String strategy = configService.selectConfigByKey("task.auto.generation.strategy");
    boolean skipInProgress = Boolean.parseBoolean(
        configService.selectConfigByKey("task.auto.generation.skip_in_progress")
    );

    LocalDate targetDate = LocalDate.now();

    // 查询所有有效路线
    List<Route> routes = routeMapper.selectValidRoutes(targetDate);

    for (Route route : routes) {
        // 检查是否匹配周期规则
        if (!matchCycleRule(route.getCycle(), targetDate)) {
            continue;  // 不匹配，跳过
        }

        // 检查是否已存在任务
        InspectionTask existingTask = taskMapper.selectByRouteAndDate(
            route.getRouteId(),
            targetDate
        );

        if (existingTask != null) {
            if ("ONLY_MISSING".equals(strategy)) {
                log.info("任务已存在，跳过生成。route_id={}", route.getRouteId());
                continue;  // 仅补充遗漏策略：跳过已存在的
            }

            if (skipInProgress && existingTask.getStatus() == TaskStatus.IN_PROGRESS) {
                log.warn("任务进行中，跳过覆盖。task_id={}", existingTask.getTaskId());
                continue;  // 冲突检测：跳过进行中的任务
            }
        }

        // 生成任务
        generateTask(route, targetDate);
    }
}
```

---

## 📌 补充5: 算法性能优化

### 优化目标

| 场景 | 优化前 | 优化后 | 提升 |
|------|--------|--------|------|
| 10天×50路线 | ~30秒 | ~3秒 | 10倍 |
| 30天×100路线 | ~180秒 | ~15秒 | 12倍 |
| 30天×500路线 | ~900秒 | ~60秒 | 15倍 |

### 优化1: 批量查询 + 内存计算

**优化前**（N+1查询问题）:
```java
// 糟糕的实现
List<Route> routes = routeMapper.selectByIds(routeIds);
for (Route route : routes) {
    Cycle cycle = cycleMapper.selectById(route.getCycleId());  // N次查询
    Period period = periodMapper.selectById(route.getPeriodId()); // N次查询
}
```

**优化后**（JOIN查询）:
```java
// 优化的实现 - 一次查询获取所有数据
List<RouteWithFullInfo> routes = routeMapper.selectWithCycleAndPeriod(routeIds);

// SQL
SELECT
  r.*,
  c.cycle_type, c.config_json, c.cycle_name,
  p.period_name, p.period_info_json
FROM inspection_route r
JOIN inspection_cycle c ON r.cycle_id = c.cycle_id
JOIN inspection_time_period p ON r.period_id = p.period_id
WHERE r.route_id IN (...)
```

### 优化2: 批量检查已存在任务

**优化前**:
```java
for (TaskToGenerate task : tasksToGenerate) {
    int count = taskMapper.countExisting(task.getRouteId(), task.getTaskDate());
    if (count > 0) {
        // 移除
    }
}
// 执行N次SQL查询
```

**优化后**:
```java
// 一次查询获取所有已存在任务的唯一键
Set<String> existingKeys = taskMapper.selectExistingTaskKeys(
    startDate, endDate, routeIds
);

// 内存中过滤
tasksToGenerate.removeIf(task ->
    existingKeys.contains(task.getRouteId() + "_" + task.getTaskDate())
);

// SQL
SELECT CONCAT(route_id, '_', task_date) AS unique_key
FROM inspection_task
WHERE task_date BETWEEN ? AND ?
  AND route_id IN (...)
  AND is_deleted = 0
```

### 优化3: 批量插入

**优化前**:
```java
for (InspectionTask task : tasks) {
    inspectionTaskMapper.insert(task);  // N次INSERT
}
```

**优化后**:
```java
// 分批100条插入
Lists.partition(tasks, 100).forEach(batch -> {
    inspectionTaskMapper.insertBatch(batch);
});

// MyBatis-Flex批量插入
<insert id="insertBatch">
  INSERT INTO inspection_task
    (tenant_id, route_id, task_date, status, ...)
  VALUES
  <foreach collection="list" item="task" separator=",">
    (#{task.tenantId}, #{task.routeId}, #{task.taskDate}, ...)
  </foreach>
</insert>
```

### 优化4: 并行计算（适用于大数据量）

```java
// 使用并行流加速周期匹配计算
List<TaskToGenerate> tasks = routes.parallelStream()
    .flatMap(route -> {
        return Stream.iterate(startDate, date -> date.plusDays(1))
            .limit(ChronoUnit.DAYS.between(startDate, endDate) + 1)
            .filter(date -> matchCycleRule(route.getCycle(), date))
            .map(date -> new TaskToGenerate(route, date));
    })
    .collect(Collectors.toList());
```

---

## 📌 补充6: 完整任务生成算法流程图

见附件流程图文件（已在前文展示）

---

## 📝 新增需求识别

根据架构调整，识别出以下新增需求：

### 新需求1: 定时任务配置管理界面

**需求描述**:
- 管理员可在Web界面配置定时任务执行时间
- 支持启用/禁用定时任务
- 支持选择执行策略（仅补充遗漏/生成所有）
- 支持配置冲突检测规则

**涉及功能**:
- 系统参数管理
- XXL-Job动态Cron配置
- 定时任务开关

### 新需求2: 异步任务生成进度监控

**需求描述**:
- 手动生成任务时，支持实时查看进度
- 支持在后台运行（用户可离开页面）
- 支持取消正在执行的任务

**涉及功能**:
- 异步任务执行
- 进度轮询/WebSocket推送
- 任务取消机制

### 新需求3: 任务生成预估

**需求描述**:
- 用户填写生成条件后，点击"预估"按钮
- 系统计算预估生成的任务数量
- 显示每条路线的预估任务数

**涉及功能**:
- 周期规则匹配算法（不实际生成任务）
- 已存在任务统计

---

## 🔄 Story 3.4 调整后的验收标准

### 核心功能验收

**手动生成任务**:
- [ ] 界面可正常选择日期范围、部门、路线
- [ ] 日期范围限制≤30天
- [ ] 路线列表根据部门自动过滤
- [ ] 预估功能准确计算任务数量
- [ ] 异步生成任务，实时显示进度
- [ ] 进度条/日志正确更新
- [ ] 生成完成后显示结果报告

**定时任务配置**:
- [ ] 可启用/禁用定时任务
- [ ] 可配置执行时间（自动生成Cron）
- [ ] 可选择执行策略
- [ ] 可配置冲突检测规则
- [ ] 配置保存后立即生效

**性能验收**:
- [ ] 30天×100路线生成时间≤15秒
- [ ] 批量查询使用JOIN，避免N+1查询
- [ ] 批量插入每批100条
- [ ] 进度轮询间隔500ms，不影响性能

**异常验收**:
- [ ] 日期范围>30天提示错误
- [ ] 未选择路线提示错误
- [ ] 生成失败显示详细错误信息
- [ ] 取消生成功能正常

---

## 📚 参考资料

1. XXL-Job官方文档: https://www.xuxueli.com/xxl-job/
2. SnailJob (EasyRetry)官方文档: https://snailjob.opensnail.com/
3. MyBatis-Flex批量操作: https://mybatis-flex.com/
4. CompletableFuture异步编程: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html

---

**文档结束**

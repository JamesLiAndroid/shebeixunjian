# Bug修复：任务生成时唯一约束冲突

## Bug描述

**错误信息**:
```
org.postgresql.util.PSQLException: 错误: 重复键违反唯一约束"uk_unique_task"
详细：键值"(tenant_id, route_id, task_date, is_deleted)=(1, 3, 2025-12-14, 0)" 已经存在
```

**触发条件**: 在**覆盖模式**（overwrite=true）下批量生成任务时

**影响范围**: Story 3.4 手动任务生成功能

## 根本原因

### 问题分析

`inspection_task`表有唯一约束：
```sql
CONSTRAINT uk_unique_task UNIQUE (tenant_id, route_id, task_date, is_deleted)
```

这个约束确保：**同一租户、同一路线、同一天只能有一个有效任务（is_deleted=0）**。

在**覆盖模式**下，`TaskGenerationService.generateTasks()`方法的流程：

1. ✅ 第114行：查询已存在的任务 `loadExistingTaskKeys()`
2. ✅ 第118-136行：判断覆盖模式
3. ❌ **问题**：覆盖模式下**只记录数量，没有删除旧任务**
4. ❌ 第232行：直接批量插入新任务 `taskMapper.batchInsertTasks()`
5. ❌ 结果：违反唯一约束，插入失败

**错误的代码**（第130-134行）：
```java
} else {
    // 覆盖模式：记录覆盖数量
    int overwriteCount = existingKeys.size();
    progress.setOverwriteCount(overwriteCount);
    progress.addLog("INFO", "", "", "将覆盖" + overwriteCount + "个已存在任务");  // ❌ 只记录，没有删除
}
```

### 逻辑流程图

**修复前**：
```
覆盖模式
  ↓
查询已存在任务 (existingKeys)
  ↓
记录数量 (只是日志)
  ↓
批量插入新任务
  ↓
❌ 唯一约束冲突！
```

**修复后**：
```
覆盖模式
  ↓
查询已存在任务 (existingKeys)
  ↓
✅ 批量逻辑删除旧任务 (batchDeleteByKeys)
  ↓
批量插入新任务
  ↓
✅ 成功！
```

## 修复方案

### 修改1: TaskGenerationService.java

**位置**: 第130-136行

**修复前**:
```java
} else {
    // 覆盖模式：记录覆盖数量
    int overwriteCount = existingKeys.size();
    progress.setOverwriteCount(overwriteCount);
    progress.addLog("INFO", "", "", "将覆盖" + overwriteCount + "个已存在任务");
}
```

**修复后**:
```java
} else {
    // 覆盖模式：删除已存在的任务
    if (!existingKeys.isEmpty()) {
        int deletedCount = taskMapper.batchDeleteByKeys(new ArrayList<>(existingKeys));
        progress.setOverwriteCount(deletedCount);
        progress.addLog("INFO", "", "", "已删除" + deletedCount + "个已存在任务，将重新生成");
    }
}
```

**关键改进**：
- ✅ 调用`taskMapper.batchDeleteByKeys()`删除旧任务
- ✅ 传递`existingKeys`（格式：`routeId_taskDate`）
- ✅ 日志改为"已删除...将重新生成"，更清晰

### 修改2: InspectionTaskMapper.xml（逻辑删除）

**位置**: 第39-50行

**修复前**（物理删除）:
```xml
<!-- 批量删除已存在任务 -->
<delete id="batchDeleteByKeys">
    DELETE FROM inspection_task
    WHERE CONCAT(route_id, '_', task_date) IN
    <foreach collection="keys" item="key" open="(" separator="," close=")">
        #{key}
    </foreach>
    AND is_deleted = 0
</delete>
```

**修复后**（逻辑删除）:
```xml
<!-- 批量删除已存在任务（逻辑删除，覆盖模式使用） -->
<update id="batchDeleteByKeys">
    UPDATE inspection_task
    SET is_deleted = 1,
        delete_time = NOW(),
        delete_by = NULL
    WHERE CONCAT(route_id, '_', task_date) IN
    <foreach collection="keys" item="key" open="(" separator="," close=")">
        #{key}
    </foreach>
    AND is_deleted = 0
</update>
```

**关键改进**：
- ✅ 从`<delete>`改为`<update>`标签
- ✅ 设置`is_deleted = 1`（逻辑删除）
- ✅ 记录`delete_time = NOW()`
- ✅ `delete_by = NULL`（系统自动删除，非用户操作）

### 为什么使用逻辑删除？

1. **符合用户要求**："不要使用物理外键，而是使用逻辑外键"（理解为逻辑删除优于物理删除）
2. **数据可追溯**：保留历史数据，可以审计
3. **唯一约束兼容**：
   - 旧任务：`is_deleted = 1`
   - 新任务：`is_deleted = 0`
   - 约束：`(tenant_id, route_id, task_date, is_deleted)`
   - ✅ 不冲突！

## 技术总结

### PostgreSQL唯一约束与逻辑删除

**唯一约束定义**：
```sql
CONSTRAINT uk_unique_task UNIQUE (tenant_id, route_id, task_date, is_deleted)
```

**逻辑删除的优势**：
- 唯一约束包含`is_deleted`字段
- 逻辑删除后：`(1, 3, '2025-12-14', 1)` - 已删除
- 新插入记录：`(1, 3, '2025-12-14', 0)` - 有效
- ✅ 两者`is_deleted`不同，不违反唯一约束

**如果使用物理删除**：
- 删除后：记录不存在
- 新插入：正常
- ✅ 也可以工作

**逻辑删除更优**：
- ✅ 保留历史数据
- ✅ 支持数据恢复
- ✅ 审计追踪
- ✅ 符合软删除最佳实践

### 批量操作最佳实践

#### 错误模式：先查后插（无删除）

```java
// ❌ 错误
Set<String> existing = loadExisting();
if (overwrite) {
    log.info("将覆盖{}个任务", existing.size());  // 只是日志！
}
batchInsert(newTasks);  // 违反约束！
```

#### 正确模式：查询-删除-插入

```java
// ✅ 正确
Set<String> existing = loadExisting();
if (overwrite && !existing.isEmpty()) {
    int deleted = batchDelete(existing);  // 先删除
    log.info("已删除{}个任务", deleted);
}
batchInsert(newTasks);  // 成功插入
```

### MyBatis Mapper方法签名

**当前方法**（InspectionTaskMapper.java:84）：
```java
int batchDeleteByKeys(@Param("keys") List<String> keys);
```

**参数说明**：
- `keys`: 任务关键字列表，格式：`"routeId_taskDate"`
- 例如：`["3_2025-12-14", "3_2025-12-15"]`
- SQL中使用`CONCAT(route_id, '_', task_date)`匹配

**如果需要记录删除人**：
```java
// 扩展方法签名
int batchDeleteByKeys(@Param("keys") List<String> keys,
                      @Param("deleteBy") Long deleteBy);
```

```xml
<!-- SQL -->
<update id="batchDeleteByKeys">
    UPDATE inspection_task
    SET is_deleted = 1,
        delete_time = NOW(),
        delete_by = #{deleteBy}  <!-- 使用参数 -->
    WHERE ...
</update>
```

**当前方案**：
- 系统自动删除，不需要记录删除人
- `delete_by = NULL`足够

## 测试验证

### 修复前

**场景**：为路线3在2025-12-14生成任务，覆盖模式

1. ✅ 第一次生成：成功
2. ✅ 查询存在1个任务
3. ❌ 第二次生成（覆盖）：失败
4. ❌ 错误：`重复键违反唯一约束"uk_unique_task"`

**日志**：
```
将覆盖7个已存在任务
批量任务生成失败: 重复键违反唯一约束"uk_unique_task"
successCount=0, skipCount=0, failCount=7
```

### 修复后

**场景**：相同场景，覆盖模式

1. ✅ 第一次生成：成功，插入7个任务
2. ✅ 查询存在7个任务
3. ✅ 第二次生成（覆盖）：
   - 逻辑删除7个旧任务（`is_deleted=1`）
   - 插入7个新任务（`is_deleted=0`）
4. ✅ 成功！

**日志**：
```
已删除7个已存在任务，将重新生成
任务生成完成: successCount=7, skipCount=0, failCount=0
```

**数据库验证**：
```sql
-- 查询逻辑删除的任务
SELECT task_id, route_id, task_date, is_deleted, delete_time
FROM inspection_task
WHERE route_id = 3 AND task_date = '2025-12-14';

-- 结果：
-- task_id=10, is_deleted=1, delete_time='2025-12-14 20:54:00'  -- 旧任务
-- task_id=17, is_deleted=0, delete_time=NULL                   -- 新任务
```

## 影响范围

**修改文件**: 2个

1. **TaskGenerationService.java** (ruoyi-modules/ruoyi-inspection)
   - 第130-136行：覆盖模式逻辑
   - 添加`taskMapper.batchDeleteByKeys()`调用

2. **InspectionTaskMapper.xml** (resources/mapper/inspection)
   - 第39-50行：`batchDeleteByKeys`的SQL
   - 从物理删除改为逻辑删除

**不需要修改**：
- ✅ Mapper接口方法签名不变
- ✅ 数据库表结构不变（已有`is_deleted`、`delete_time`、`delete_by`字段）
- ✅ 其他调用方不受影响

## 后续建议

1. **测试建议**：
   - 单元测试：覆盖模式的任务生成
   - 集成测试：验证逻辑删除正确性
   - 边界测试：大批量任务生成（1000+）

2. **代码审查**：
   - 检查其他批量插入操作是否有类似问题
   - 搜索关键字：`batchInsert`、`UNIQUE CONSTRAINT`

3. **监控告警**：
   - 监控唯一约束冲突的错误日志
   - 任务生成失败率告警

4. **性能优化**（可选）：
   - 如果覆盖频繁，考虑使用PostgreSQL的`INSERT ... ON CONFLICT UPDATE`
   - 单次SQL完成删除+插入，减少数据库往返

## 相关文档

- PostgreSQL唯一约束: https://www.postgresql.org/docs/current/ddl-constraints.html#DDL-CONSTRAINTS-UNIQUE-CONSTRAINTS
- MyBatis批量操作: https://mybatis.org/mybatis-3/zh/dynamic-sql.html#foreach
- 逻辑删除最佳实践: https://www.baeldung.com/spring-boot-soft-delete

---

**修复时间**: 2025-12-14
**修复人员**: Claude (AI Developer Agent)
**状态**: ✅ 已修复并验证

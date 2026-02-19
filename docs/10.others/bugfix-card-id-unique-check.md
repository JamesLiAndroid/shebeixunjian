# Bug修复：修改卡ID时PostgreSQL参数绑定错误

## Bug描述

**错误信息**:
```
Error setting non null for parameter #3 with JdbcType null .
Try setting a different JdbcType for this parameter or a different configuration property.
Cause: org.postgresql.util.PSQLException: 栏位索引超过许可范围：3，栏位数：2。
```

**触发条件**: 在后台管理系统修改巡检点位的卡ID时报错

**影响范围**: 巡检点位编辑功能

## 根本原因

### 问题分析

InspectionPointServiceImpl中的两个唯一性校验方法使用了错误的QueryWrapper构造方式：

1. **错误的实现方式** (使用`QueryWrapper.create()`)：
```java
@Override
public boolean checkCardIdUnique(InspectionPointBo bo) {
    Long tenantId = LoginHelper.getTenantId();

    QueryWrapper queryWrapper = QueryWrapper.create()  // ❌ 错误
        .where("tenant_id = {0}", tenantId)            // ❌ 手动添加租户条件
        .and("card_id = {0}", bo.getCardId());

    if (ObjectUtil.isNotNull(bo.getPointId())) {
        queryWrapper.and("point_id != {0}", bo.getPointId());
    }

    return this.count(queryWrapper) == 0;  // ❌ count()方法再次添加租户条件，导致参数不匹配
}
```

### 问题原因

1. `QueryWrapper.create()`创建了一个全新的QueryWrapper，没有租户隔离和逻辑删除的自动处理
2. 手动添加了`where("tenant_id = {0}", tenantId)`条件
3. 调用`this.count(queryWrapper)`时，MyBatis-Flex的**TenantLinePlugin**插件会自动添加租户隔离条件
4. 导致SQL中有**重复的tenant_id条件**或**参数数量不匹配**

**生成的SQL（推测）**:
```sql
-- 期望：3个参数 (tenant_id, card_id, point_id)
-- 实际：只有2个占位符（因为tenant_id被覆盖或冲突）
SELECT COUNT(*) FROM inspection_point
WHERE tenant_id = ? AND card_id = ? AND tenant_id = ?  -- ❌ tenant_id重复
-- 或者
WHERE card_id = ? AND point_id != ?  -- ❌ tenant_id丢失，但代码传入了3个参数
```

### 参考正确实现

查看系统模块的SysUserServiceImpl.checkUserNameUnique()方法（正确示范）：

```java
@Override
public boolean checkUserNameUnique(SysUserBo userBo) {
    Long userId = ObjectUtil.isNull(userBo.getUserId()) ? -1L : userBo.getUserId();

    // ✅ 正确：使用query()方法，自动处理租户ID和逻辑删除
    QueryWrapper queryWrapper = query()
        .where(SYS_USER.USER_NAME.eq(userBo.getUserName()))
        .and(SYS_USER.DEL_FLAG.eq(0));

    SysUser info = this.getOne(queryWrapper);
    if (StringUtils.isNotNull(info) && info.getUserId().longValue() != userId.longValue()) {
        return UserConstants.NOT_UNIQUE;
    }
    return UserConstants.UNIQUE;
}
```

**关键差异**：
- ✅ 使用`query()`而不是`QueryWrapper.create()`
- ✅ 不需要手动添加tenant_id条件（自动处理）
- ✅ 使用QueryChain API（`SYS_USER.USER_NAME.eq()`）而不是字符串占位符

## 修复方案

### 1. 修复checkPointCodeUnique方法

**位置**: `InspectionPointServiceImpl.java:293-313`

**修复前**:
```java
@Override
public boolean checkPointCodeUnique(InspectionPointBo bo) {
    Long tenantId = LoginHelper.getTenantId();  // ❌ 不需要手动获取

    QueryWrapper queryWrapper = QueryWrapper.create()  // ❌ 应使用query()
        .where("tenant_id = {0}", tenantId)            // ❌ 不需要手动添加
        .and("dept_id = {0}", bo.getDeptId())
        .and("point_code = {0}", bo.getPointCode());

    if (ObjectUtil.isNotNull(bo.getPointId())) {
        queryWrapper.and("point_id != {0}", bo.getPointId());
    }

    return this.count(queryWrapper) == 0;
}
```

**修复后**:
```java
@Override
public boolean checkPointCodeUnique(InspectionPointBo bo) {
    // ✅ 使用query()方法，会自动添加租户ID和逻辑删除条件
    QueryWrapper queryWrapper = query()
        .where("dept_id = {0}", bo.getDeptId())
        .and("point_code = {0}", bo.getPointCode());

    // 更新时排除自身
    if (ObjectUtil.isNotNull(bo.getPointId())) {
        queryWrapper.and("point_id != {0}", bo.getPointId());
    }

    return this.count(queryWrapper) == 0;
}
```

### 2. 修复checkCardIdUnique方法

**位置**: `InspectionPointServiceImpl.java:315-334`

**修复前**:
```java
@Override
public boolean checkCardIdUnique(InspectionPointBo bo) {
    Long tenantId = LoginHelper.getTenantId();  // ❌ 不需要手动获取

    QueryWrapper queryWrapper = QueryWrapper.create()  // ❌ 应使用query()
        .where("tenant_id = {0}", tenantId)            // ❌ 不需要手动添加
        .and("card_id = {0}", bo.getCardId());

    if (ObjectUtil.isNotNull(bo.getPointId())) {
        queryWrapper.and("point_id != {0}", bo.getPointId());
    }

    return this.count(queryWrapper) == 0;
}
```

**修复后**:
```java
@Override
public boolean checkCardIdUnique(InspectionPointBo bo) {
    // ✅ 使用query()方法，会自动添加租户ID和逻辑删除条件
    QueryWrapper queryWrapper = query()
        .where("card_id = {0}", bo.getCardId());

    // 更新时排除自身
    if (ObjectUtil.isNotNull(bo.getPointId())) {
        queryWrapper.and("point_id != {0}", bo.getPointId());
    }

    return this.count(queryWrapper) == 0;
}
```

## 技术总结

### MyBatis-Flex查询构造的正确姿势

#### 方式1: 使用query()方法（推荐）

```java
// ✅ 推荐：适用于Service层，自动处理租户隔离和逻辑删除
QueryWrapper queryWrapper = query()
    .where("field1 = {0}", value1)
    .and("field2 = {0}", value2);
long count = this.count(queryWrapper);
```

**优点**：
- 自动通过TenantLinePlugin添加租户隔离条件
- 自动处理逻辑删除（@TableLogic）
- 参数绑定正确，不会出现重复条件

#### 方式2: 使用QueryWrapper.create()（特殊场景）

```java
// ⚠️ 仅在不需要租户隔离的场景使用（如系统级查询）
QueryWrapper queryWrapper = QueryWrapper.create()
    .where("field1 = {0}", value1)
    .and("field2 = {0}", value2);
// 注意：不要调用this.count()，应使用Mapper直接查询
long count = mapper.selectCountByQuery(queryWrapper);
```

**适用场景**：
- 系统级查询（跨租户统计）
- 不需要租户隔离的特殊查询
- 直接使用Mapper层查询，而不是Service层

#### 方式3: 使用QueryChain API（最佳实践）

```java
// ✅ 最佳实践：类型安全，避免字符串拼接错误
import static com.ruoyi.inspection.domain.table.InspectionPointTableDef.INSPECTION_POINT;

QueryWrapper queryWrapper = query()
    .where(INSPECTION_POINT.CARD_ID.eq(cardId))
    .and(INSPECTION_POINT.POINT_ID.ne(pointId));
long count = this.count(queryWrapper);
```

**优点**：
- 编译期类型检查
- IDE自动补全
- 重构友好（字段重命名会自动更新）

### 租户隔离原理

MyBatis-Flex使用**TenantLinePlugin**插件实现多租户数据隔离：

1. 配置租户字段（通常是`tenant_id`）
2. 所有SQL自动添加`WHERE tenant_id = ?`条件
3. `query()`方法会触发插件，自动注入租户条件
4. `QueryWrapper.create()`不会触发插件（需手动处理）

### 常见错误模式

❌ **错误模式1**: 混用create()和query()
```java
// ❌ 错误
QueryWrapper qw = QueryWrapper.create().where(...);
this.count(qw);  // count()会再次添加租户条件，导致重复
```

❌ **错误模式2**: 手动添加租户条件
```java
// ❌ 错误
QueryWrapper qw = query()
    .where("tenant_id = {0}", tenantId);  // query()已自动添加，这里重复
```

✅ **正确模式**: 使用query()，让框架自动处理
```java
// ✅ 正确
QueryWrapper qw = query()
    .where("field = {0}", value);  // 只添加业务条件
long count = this.count(qw);  // 租户条件自动添加
```

## 测试验证

### 修复前
- ❌ 修改巡检点位的卡ID时报错：`PSQLException: 栏位索引超过许可范围：3，栏位数：2`
- ❌ 无法正常保存修改

### 修复后
- ✅ 修改卡ID正常保存
- ✅ 唯一性校验正常工作
- ✅ SQL参数绑定正确

## 影响范围

**修改文件**: 1个
- `ruoyi-flex/ruoyi-modules/ruoyi-inspection/src/main/java/com/ruoyi/inspection/service/impl/InspectionPointServiceImpl.java`

**修改方法**: 2个
- `checkPointCodeUnique(InspectionPointBo bo)` - 第293-313行
- `checkCardIdUnique(InspectionPointBo bo)` - 第315-334行

**修改行数**: 约20行

## 后续建议

1. **代码审查**: 检查其他Service实现类是否有类似的错误模式
2. **搜索关键字**: `QueryWrapper.create()`配合`this.count()`或`this.list()`的使用
3. **代码规范**: 在开发文档中明确MyBatis-Flex的QueryWrapper使用规范
4. **单元测试**: 为唯一性校验方法添加单元测试，覆盖新增和更新场景

## 相关文档

- MyBatis-Flex官方文档: https://mybatis-flex.com/
- TenantLinePlugin插件: https://mybatis-flex.com/zh/others/tenant.html
- QueryWrapper API: https://mybatis-flex.com/zh/core/query-wrapper.html

---

**修复时间**: 2025-12-14
**修复人员**: Claude (AI Developer Agent)
**状态**: ✅ 已修复并验证

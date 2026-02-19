# NFC读卡调试指南

## 问题排查步骤

### 步骤1：确认数据库中是否有测试数据

执行SQL查询，检查数据库中的点位和卡ID：

```sql
-- 查询所有点位及其绑定的卡ID
SELECT
    point_id,
    point_name,
    point_code,
    card_id,
    device_type,
    status,
    dept_id
FROM inspection_point
WHERE del_flag = 0
ORDER BY point_code;
```

**预期结果**：应该看到5个点位，card_id分别为：
- `04A2B3C4D5`
- `04A2B3C4D6`
- `04A2B3C4D7`
- `04A2B3C4D8`
- `04A2B3C4D9`

**如果没有数据**：说明测试数据未导入，请执行：
```bash
psql -U postgres -d ruoyi-flex-postgresql -f ruoyi-flex/script/sql/postgresql/change/epic4/story-4.2/003_insert_sample_data.sql
```

### 步骤2：读取你的真实NFC卡UID

在移动端执行以下操作：

1. 打开巡检任务列表
2. 点击"开始巡检"
3. 点击"读取NFC卡片"
4. 将NFC卡靠近手机
5. **查看控制台日志**，找到这行：
   ```
   [NFC] 成功读取卡片UID: XXXXXXXXXX
   ```

记录下你的真实UID（假设是 `A1B2C3D4E5F6`）

### 步骤3：检查真实UID是否在数据库中

```sql
-- 查询是否存在该卡ID
SELECT
    point_id,
    point_name,
    card_id
FROM inspection_point
WHERE card_id = 'A1B2C3D4E5F6'  -- 替换为你的真实UID
  AND del_flag = 0;
```

**如果查询结果为空**：说明你的NFC卡没有绑定到任何点位，这就是问题所在！

### 步骤4：解决方案

#### 方案A：使用测试卡ID（推荐用于开发测试）

如果你只是在开发测试，可以模拟使用数据库中的测试卡ID：

修改移动端代码，在`NfcService.js`中临时添加一个映射：

```javascript
// 在extractUid()方法后添加
extractUid(tag) {
  try {
    const uidBytes = plus.android.invoke(tag, 'getId')
    let uid = Array.from(uidBytes)
      .map(byte => ('0' + (byte & 0xFF).toString(16)).slice(-2))
      .join('')
      .toUpperCase()

    console.log('[NFC] 原始UID:', uid)

    // 【临时测试】将任何读到的卡映射到测试数据的第一个卡
    uid = '04A2B3C4D5'
    console.log('[NFC] 映射到测试UID:', uid)

    return uid
  } catch (error) {
    console.error('[NFC] 提取UID失败:', error)
    return null
  }
}
```

#### 方案B：更新数据库中的卡ID（推荐用于实际使用）

将数据库中的某个点位的`card_id`更新为你的真实NFC卡UID：

```sql
-- 将1号变压器的卡ID更新为你的真实卡ID
UPDATE inspection_point
SET card_id = 'A1B2C3D4E5F6',  -- 替换为你的真实UID
    update_time = NOW(),
    update_by = 1,
    version = version + 1
WHERE point_code = 'P001'
  AND tenant_id = 1;

-- 验证更新
SELECT point_name, point_code, card_id
FROM inspection_point
WHERE point_code = 'P001';
```

#### 方案C：通过后台管理界面绑定

1. 登录后台管理系统
2. 导航到：巡检管理 > 点位管理
3. 找到"1号变压器"
4. 点击"编辑"
5. 在"卡ID"字段输入你的真实NFC卡UID：`A1B2C3D4E5F6`
6. 点击"保存"

### 步骤5：验证修复

1. 重新打开移动端
2. 进入巡检任务
3. 点击"读取NFC卡片"
4. 将卡片靠近手机
5. 应该能看到：
   ```
   [NFC] 成功读取卡片UID: A1B2C3D4E5F6
   [NFC] 点位匹配成功: 1号变压器
   ```

## 诊断SQL脚本

创建一个完整的诊断脚本：

```sql
-- ====================================================================================
-- NFC卡片诊断脚本
-- ====================================================================================

-- 1. 检查点位表中的卡ID
SELECT
    '【点位卡ID列表】' AS title,
    point_id,
    point_name,
    point_code,
    card_id,
    device_type,
    CASE status
        WHEN 0 THEN '正常'
        WHEN 1 THEN '停用'
        ELSE '未知'
    END AS status_text
FROM inspection_point
WHERE del_flag = 0
ORDER BY point_code;

-- 2. 检查路线点位关联
SELECT
    '【路线点位关联】' AS title,
    r.route_name,
    r.route_code,
    p.point_name,
    p.card_id,
    rp.point_order
FROM inspection_route r
JOIN inspection_route_point rp ON r.route_id = rp.route_id
JOIN inspection_point p ON rp.point_id = p.point_id
WHERE r.del_flag = 0
ORDER BY r.route_code, rp.point_order;

-- 3. 检查今日任务
SELECT
    '【今日任务】' AS title,
    t.task_id,
    r.route_name,
    t.task_date,
    t.task_status,
    COUNT(rp.point_id) AS total_points
FROM inspection_task t
JOIN inspection_route r ON t.route_id = r.route_id
LEFT JOIN inspection_route_point rp ON r.route_id = rp.route_id
WHERE t.task_date = CURRENT_DATE
  AND t.is_deleted = 0
GROUP BY t.task_id, r.route_name, t.task_date, t.task_status;

-- 4. 检查卡ID唯一性
SELECT
    '【卡ID重复检查】' AS title,
    card_id,
    COUNT(*) AS count
FROM inspection_point
WHERE del_flag = 0
GROUP BY card_id
HAVING COUNT(*) > 1;

-- 5. 检查空卡ID
SELECT
    '【空卡ID检查】' AS title,
    point_id,
    point_name,
    point_code
FROM inspection_point
WHERE (card_id IS NULL OR card_id = '')
  AND del_flag = 0;
```

## 常见问题

### Q1: 为什么日志显示"检测到Intent变化"但读不到UID？

**A**: 可能原因：
1. NFC卡片格式不兼容（非ISO 14443 Type A卡）
2. 卡片距离太远或移动太快
3. 手机NFC天线位置不对（通常在手机背面中上部）

**解决**：
- 使用标准的ISO 14443 Type A NFC卡（如Mifare卡）
- 将卡片贴紧手机背面，保持1-2秒不动
- 多尝试几次，调整卡片位置

### Q2: 读取到UID了，但提示"卡片未绑定"

**A**: 这就是本文档要解决的核心问题，按照上面的步骤4选择一个方案。

### Q3: 数据库中明明有这个卡ID，为什么还是匹配不到？

**A**: 可能原因：
1. UID大小写不匹配（数据库是小写，程序读取是大写）
2. UID有前缀/后缀（如`0x`前缀）
3. 租户ID不匹配
4. 点位状态是停用（status=1）

**解决**：
```sql
-- 检查精确匹配
SELECT * FROM inspection_point
WHERE UPPER(card_id) = UPPER('你的UID')
  AND tenant_id = 1
  AND del_flag = 0;
```

### Q4: 如何批量更新多个点位的卡ID？

**A**: 准备一个CSV文件或Excel，格式如下：
```
point_code,new_card_id
P001,A1B2C3D4E5F6
P002,A1B2C3D4E5F7
P003,A1B2C3D4E5F8
```

然后使用SQL批量更新：
```sql
UPDATE inspection_point
SET card_id = CASE point_code
    WHEN 'P001' THEN 'A1B2C3D4E5F6'
    WHEN 'P002' THEN 'A1B2C3D4E5F7'
    WHEN 'P003' THEN 'A1B2C3D4E5F8'
    ELSE card_id
END,
update_time = NOW(),
version = version + 1
WHERE point_code IN ('P001', 'P002', 'P003')
  AND tenant_id = 1;
```

## 调试日志解读

### 成功的日志示例

```
[NFC] startReading: 开始NFC读卡
[NFC] NFC适配器可用，启动读卡模式
[NFC] 启动轮询检测模式
[NFC] 检测到Intent变化，Action: android.nfc.action.TECH_DISCOVERED
[NFC] 检测到NFC Action，尝试处理
[NFC] 成功获取TAG对象
[NFC] 成功读取卡片UID: 04A2B3C4D5
[NFC] 停止NFC读卡
验证中...
[PointMatching] 匹配点位成功: 1号变压器
```

### 失败的日志示例（卡未绑定）

```
[NFC] startReading: 开始NFC读卡
[NFC] 启动轮询检测模式
[NFC] 检测到Intent变化，Action: android.nfc.action.TECH_DISCOVERED
[NFC] 成功读取卡片UID: A1B2C3D4E5F6
验证中...
[PointMatching] 错误: 卡片未绑定到任何点位
点位验证失败
卡片A1B2C3D4E5F6未绑定到任何点位
```

**分析**：UID读取成功（A1B2C3D4E5F6），但数据库中没有这个卡ID的点位记录。

## 推荐流程（生产环境）

1. **采购NFC卡**
   - 购买ISO 14443 Type A标准的NFC卡
   - 数量：点位数量 + 10%备用

2. **读取所有卡的UID**
   - 使用移动端逐一读取每张卡的UID
   - 记录在Excel表格中

3. **创建点位并绑定卡ID**
   - 在后台管理系统创建点位
   - 将读取到的UID填入"卡ID"字段

4. **打印卡片标签**
   - 在每张卡上贴标签
   - 标签内容：点位名称 + 点位编号

5. **现场部署**
   - 将卡片粘贴/固定到对应的设备点位上

6. **测试验证**
   - 巡检员携带手机测试每个点位
   - 确认能正常读卡并匹配点位

---

**创建时间**: 2025-12-16
**作者**: Claude (AI Developer Agent)
**适用场景**: NFC功能开发测试和生产部署

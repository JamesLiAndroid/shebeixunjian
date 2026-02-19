# Story 4.3 验证计划

> 生成时间：2026-02-17
> 验证方案：方案 A（系统化全量验证）

## 目标

验证 Story 4.3 "NFC读卡识别与点位匹配" 的所有 13 个 AC 实现情况，更新文档状态。

## 验证范围

- 核心功能（AC1-4）：NFC 检测、读卡操作
- 业务逻辑（AC5-9）：点位匹配、UI 交互
- 高级功能（AC10-13）：记录保存、GPS、顺序检查、异常处理

## 验证方法

代码审查 + 文档对比

---

## 阶段 1：核心 NFC 功能验证（AC1-4）

### 验证文件
- `RuoYi-App/services/NfcService.js`（已读取 1013 行）
- `RuoYi-App/pages/inspection/InspectionPage.vue`（需继续读取）

### AC1 - 设备NFC检测
- [ ] 验证 `checkPlatform()` 方法：检测 Android/iOS 平台
- [ ] 验证 `initNfc()` 方法：使用 `NfcAdapter.getDefaultAdapter()`
- [ ] 验证设备不支持 NFC 的提示逻辑
- [ ] 验证设备支持但未开启 NFC 的提示逻辑
- [ ] 验证扫描模式保存到 SharedPreferences

### AC2 - 扫描模式UI显示
- [ ] 验证 InspectionPage.vue 中的扫描模式显示逻辑
- [ ] 验证 NFC 模式按钮："读取NFC卡"（蓝色）
- [ ] 验证二维码模式按钮："扫描二维码"（绿色）
- [ ] 验证右上角切换按钮
- [ ] 验证 NFC 未开启时的黄色提示条

### AC3 - 扫描模式切换
- [ ] 验证 `switchScanMode()` 方法
- [ ] 验证切换确认对话框
- [ ] 验证模式保存到 SharedPreferences
- [ ] 验证页面 UI 刷新逻辑
- [ ] 验证点位验证状态清空

### AC4 - 读卡操作
- [ ] 验证 `startReading()` 方法
- [ ] 验证按钮状态变化（文字、颜色、动画）
- [ ] 验证 Reader Mode API 启用
- [ ] 验证屏幕常亮控制
- [ ] 验证 NFC 卡读取回调
- [ ] 验证 UID 解析（字节数组转十六进制）
- [ ] 验证读卡成功音效和震动反馈

---

## 阶段 2：业务逻辑验证（AC5-9）

### 验证文件
- `RuoYi-App/services/NfcService.js`（onScanSuccess 方法）
- `RuoYi-App/services/PointMatchingService.js`（需读取）
- `RuoYi-App/pages/inspection/InspectionPage.vue`（需继续读取）

### AC5 - 匹配逻辑
- [ ] 验证 `pointMatchingService.matchPoint()` 方法
- [ ] 验证查询条件：当前路线 + 卡ID
- [ ] 验证查询结果为空的处理
- [ ] 验证多个结果的处理（取 sequence_num 最小）

### AC6 - 匹配成功处理
- [ ] 验证点位信息卡片更新
- [ ] 验证巡查项目列表加载
- [ ] 验证"添加备注"按钮激活
- [ ] 验证已巡检过的提示
- [ ] 验证强制拍照标签显示

### AC7 - 匹配失败处理
- [ ] 验证错误对话框显示
- [ ] 验证错误信息格式
- [ ] 验证"重新读卡"和"手动输入"按钮
- [ ] 验证点位信息卡片保持初始状态

### AC8 - 手动输入
- [ ] 验证 ManualInputDialog 组件
- [ ] 验证输入框规则（0-9、A-F、a-f）
- [ ] 验证自动转大写
- [ ] 验证最大长度限制（20字符）
- [ ] 验证输入后的匹配逻辑

### AC9 - 强制拍照逻辑
- [ ] 验证 `is_photo_required` 检查
- [ ] 验证"必须拍照"标签显示
- [ ] 验证自动弹出拍照界面
- [ ] 验证拍照完成前的限制逻辑
- [ ] 验证关闭拍照界面的警告

---

## 阶段 3：高级功能验证（AC10-13）

### 验证文件
- `RuoYi-App/services/InspectionRecordService.js`（需读取）
- `RuoYi-App/pages/inspection/InspectionPage.vue`（需继续读取）

### AC10 - 记录保存
- [ ] 验证 `saveNfcRecord()` 方法
- [ ] 验证保存到 `inspection_record` 表
- [ ] 验证字段完整性（task_id、point_id、card_id等）
- [ ] 验证巡检进度更新

### AC11 - GPS定位
- [ ] 验证定位权限检查
- [ ] 验证 GPS 坐标获取
- [ ] 验证经纬度字段保存
- [ ] 验证定位图标和精度显示
- [ ] 验证无定位权限时的处理

### AC12 - 顺序检查
- [ ] 验证 sequence_num 检查逻辑
- [ ] 验证顺序提醒对话框
- [ ] 验证跳检标记逻辑
- [ ] 验证继续巡检和返回选项

### AC13 - 异常处理
- [ ] 验证读卡超时处理（10秒）
- [ ] 验证 NFC 卡损坏处理
- [ ] 验证多张卡同时靠近处理
- [ ] 验证接触不良重试机制
- [ ] 验证读卡中断处理
- [ ] 验证空卡/无效格式处理
- [ ] 验证 NFC 天线位置引导

---

## 验证标准

### 完全实现（✅）
- 代码中存在对应的实现
- 实现逻辑符合 AC 描述
- 关键功能点全部覆盖

### 部分实现（⚠️）
- 代码中存在部分实现
- 部分功能点缺失或不完整
- 需要补充说明

### 未实现（❌）
- 代码中未找到对应实现
- 或实现与 AC 描述不符

---

## 文档更新计划

### 更新内容
1. Story 4.3 状态行：
   - 从 `Approved` 更新为 `✅ Completed - 2026-02-17 (X/13 ACs完全实现，Y/13 ACs部分实现)`
2. AC 复选框：
   - 完全实现的 AC：`[ ]` → `[x]`
   - 部分实现的 AC：保持 `[ ]`，添加说明
3. 生成验证报告：
   - 文件：`docs/4.userStory/epic4/story-4.3-ac-verification-report.md`
   - 内容：每个 AC 的验证结果、实现位置、代码片段

---

## 任务管理

### 更新 Task #31
- 状态：in_progress → completed（验证完成后）
- 添加验证结果摘要

### 完成 Task #30
- 生成 Story 4.3.1 完成报告（之前未完成）

---

## 预计时间

- 阶段 1：15-20 分钟
- 阶段 2：15-20 分钟
- 阶段 3：10-15 分钟
- 文档更新：5-10 分钟
- **总计**：45-65 分钟

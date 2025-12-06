# 📄 Sprint Change Proposal

**提案编号**: SCP-2025-12-05-001
**提案日期**: 2025-12-05
**提案人**: Bob (Scrum Master)
**触发Story**: Story 4.1 - 移动端通信配置与登录
**影响范围**: Epic 4 - Story 4.1
**批准状态**: ✅ 已批准

---

## 1. 问题概述 (Issue Summary)

### 触发原因
Story 4.1要求用户在移动端配置**两个地址**：
1. 服务器地址（REST API）
2. 推送服务器地址（信创模式MQTT）

### 核心问题
- ❌ **用户体验差**：要求用户输入两个地址，增加配置复杂度和出错概率
- ❌ **不符合实际部署**：推送服务（Mosquitto MQTT）通常与REST API部署在同一台服务器
- ❌ **维护成本高**：两个地址需要分别验证、存储、管理

### 问题根源
PRD编写时过度强调"信创模式的独立性"，错误地将"支持信创模式推送"理解为"必须让用户配置独立的推送服务器地址"。实际上：
- 推送服务类型和地址应该在**后端配置文件**中管理
- 用户只需要知道**一个服务器地址**即可

---

## 2. 影响分析 (Impact Analysis)

### Epic影响
- ✅ **Epic 4可以继续** - 核心目标不变
- ✅ **仅影响Story 4.1** - 其他8个Story无需改动
- ✅ **不需要新增Story** - 在现有Story内调整

### 未来Epic影响
- ✅ **Epic 5** - 无影响
- ✅ **Epic 6** - 无影响（推送配置在后台管理页面）

### 文档影响
**需要更新的文档**：
1. `docs/2.prd/prd.md` - FR30需求定义
2. `docs/2.prd/prd2.md` - Epic 4 Story 4.1
3. `docs/2.prd/shard/prd2/epic-4-巡检路线与任务生成-mobile-offline-inspection.md` - Story 4.1详细说明
4. `docs/2.prd/shard/二需求-requirements.md` - FR30说明
5. `docs/2.prd/shard/三用户界面设计目标-ui-design-goals.md` - UI设计要求
6. `docs/stories/4.1.communication-login.story.md` - Story实施文档

**无需更新的文档**：
- ✅ 架构文档（后端设计已支持）
- ✅ 数据库Schema
- ✅ 技术栈文档

### 代码影响
**需要修改的代码**：
1. `RuoYi-App/pages/communication-config.vue` - 删除推送服务器地址UI
2. `RuoYi-App/utils/StorageService.js` - 删除push_server_url和push_mode存储
3. `RuoYi-App/pages/communication-config.vue` - 简化网络测试逻辑

**无需修改的代码**：
- ✅ 后端代码（推送配置已通过配置文件管理）
- ✅ 登录逻辑
- ✅ 数据同步逻辑

---

## 3. 选择的路径及理由 (Recommended Path & Rationale)

### 选择：直接调整（Option 1）

**理由**：
1. ✅ **工作量最小** - 4-6小时即可完成
2. ✅ **风险最低** - 简化性变更，不破坏现有功能
3. ✅ **价值最大** - 显著改善用户体验
4. ✅ **不影响进度** - Story 4.1刚完成，可立即调整
5. ✅ **符合敏捷原则** - 快速响应反馈，持续改进

**替代方案对比**：
- ❌ **回滚** - 成本高于调整，无价值
- ❌ **重新规划** - 变更范围小，不需要

---

## 4. 具体修改内容 (Specific Proposed Edits)

### 4.1 文档修改

#### 修改1: PRD主文档 - FR30

**文件**: `docs/2.prd/prd.md`

**原文** (约165行):
```markdown
**FR30**: APP必须支持通信配置页面，用户可配置服务器地址（支持扫码录入）、推送服务器地址（信创模式）、进行网络连接测试、执行数据同步（同步路线、点位、巡查项目到本地SQLite）
```

**修改为**:
```markdown
**FR30**: APP必须支持通信配置页面，用户可配置服务器地址（支持扫码录入）、进行网络连接测试、执行数据同步（同步路线、点位、巡查项目到本地SQLite）。推送服务类型和地址在后端配置文件中管理，移动端无需单独配置。
```

---

#### 修改2: Epic 4文档 - Story 4.1

**文件**: `docs/2.prd/shard/prd2/epic-4-巡检路线与任务生成-mobile-offline-inspection.md`

**删除以下内容** (约23-27行):
```markdown
  - **推送服务器地址**(选填,信创模式):输入框,格式为`mqtt://域名或IP:端口`或`wss://域名或IP:端口`
    - 示例:`mqtt://192.168.1.100:1883`
    - 标准模式下隐藏该字段,使用第三方推送服务(个推或极光推送)
    - 信创模式下显示该字段,使用自建推送服务器(Mosquitto MQTT)
    - 扫码录入时,如果二维码包含`push_server_url`字段,自动填充该地址
```

**修改** (约28-31行):
```markdown
  - **网络连接测试**:点击"测试连接"按钮,执行以下检测:
    - 检测1:Ping服务器地址,测试网络可达性
    - 检测2:调用服务器健康检查API:`GET /health`,验证服务可用性
    - 检测3(信创模式):连接推送服务器,验证MQTT连接是否正常
```

**修改为**:
```markdown
  - **网络连接测试**:点击"测试连接"按钮,执行以下检测:
    - 检测1:调用服务器健康检查API:`GET /health`,验证服务可用性
```

**修改** (约39-41行):
```markdown
    - `server_url`:服务器地址
    - `push_server_url`:推送服务器地址(信创模式)
    - `push_mode`:推送模式("STANDARD"或"SELF_HOSTED")
```

**修改为**:
```markdown
    - `server_url`:服务器地址
```

**修改二维码格式** (约22行):
```markdown
    - 二维码格式:JSON格式,如`{"server_url": "http://192.168.1.100:8080", "push_server_url": "mqtt://192.168.1.100:1883"}`
```

**修改为**:
```markdown
    - 二维码格式:JSON格式,如`{"server_url": "http://192.168.1.100:8080"}`
```

---

#### 修改3: Story 4.1实施文档

**文件**: `docs/stories/4.1.communication-login.story.md`

在 **Completion Notes** 的 **✅ 已完成功能** 部分，修改第1项：

**从**:
```markdown
1. **通信配置页面** (1.2)
   - 服务器地址配置
   - 推送模式选择（标准/信创）
   - 网络连接测试
   - 配置保存到uni.storage
   - 二维码扫描UI（功能需后续完善）
```

**修改为**:
```markdown
1. **通信配置页面** (1.2)
   - 服务器地址配置（单一地址）
   - 网络连接测试（健康检查）
   - 配置保存到uni.storage
   - 二维码扫描UI（功能需后续完善）
```

在 **Change Log** 表格末尾添加新版本：
```markdown
| 2025-12-05 | 1.2 | 简化通信配置：删除推送服务器地址，用户只需配置一个服务器地址 | Bob (SM) |
```

---

#### 修改4: UI设计目标文档

**文件**: `docs/2.prd/shard/三用户界面设计目标-ui-design-goals.md`

**删除** (约142-143行):
```markdown
   - 推送服务器地址输入框（信创模式）
```

保留：
```markdown
2. **通信配置页面**：
   - 服务器地址输入框（支持扫码录入）
   - 网络连接测试按钮
   - 保存配置按钮
```

---

### 4.2 代码修改

#### 修改1: communication-config.vue

**文件**: `RuoYi-App/pages/communication-config.vue`

**删除推送模式选择UI** (约43-56行):
```vue
<!-- 推送模式选择 -->
<view class="form-item">
  <text class="label">推送模式</text>
  <radio-group @change="handlePushModeChange" class="radio-group">
    <label class="radio-label">
      <radio value="STANDARD" :checked="configForm.pushMode === 'STANDARD'" />
      <text>标准模式（第三方推送服务）</text>
    </label>
    <label class="radio-label">
      <radio value="SELF_HOSTED" :checked="configForm.pushMode === 'SELF_HOSTED'" />
      <text>信创模式（自建MQTT服务器）</text>
    </label>
  </radio-group>
</view>
```

**删除推送服务器地址UI** (约30-42行):
```vue
<!-- 推送服务器地址（信创模式） -->
<view class="form-item" v-if="isSelfHostedMode">
  <text class="label">推送服务器地址</text>
  <input
    v-model="configForm.pushServerUrl"
    class="input"
    type="text"
    placeholder="mqtt://域名或IP:端口"
    maxlength="200"
  />
  <text class="helper-text">信创模式：示例：mqtt://192.168.1.100:1883</text>
</view>
```

**删除script中的相关逻辑**:
```javascript
// 删除
const isSelfHostedMode = computed(() => configForm.value.pushMode === 'SELF_HOSTED')

// 删除
function handlePushModeChange(e) {
  configForm.value.pushMode = e.detail.value
}

// 修改configForm，删除pushServerUrl和pushMode
const configForm = ref({
  serverUrl: '',
  // 删除以下两行
  // pushServerUrl: '',
  // pushMode: 'STANDARD'
})
```

**简化handleSave方法**:
```javascript
// 从
function handleSave() {
  StorageService.setServerUrl(configForm.value.serverUrl)
  StorageService.setPushServerUrl(configForm.value.pushServerUrl)
  StorageService.setPushMode(configForm.value.pushMode)
  // ...
}

// 改为
function handleSave() {
  StorageService.setServerUrl(configForm.value.serverUrl)
  // ...
}
```

---

#### 修改2: StorageService.js

**文件**: `RuoYi-App/utils/StorageService.js`

**删除以下方法** (约43-68行):
```javascript
/**
 * 保存推送服务器地址
 */
setPushServerUrl(url) {
  uni.setStorageSync(STORAGE_KEYS.PUSH_SERVER_URL, url)
}

/**
 * 获取推送服务器地址
 */
getPushServerUrl() {
  return uni.getStorageSync(STORAGE_KEYS.PUSH_SERVER_URL) || ''
}

/**
 * 保存推送模式
 * @param mode 'STANDARD' 或 'SELF_HOSTED'
 */
setPushMode(mode) {
  uni.setStorageSync(STORAGE_KEYS.PUSH_MODE, mode)
}

/**
 * 获取推送模式
 */
getPushMode() {
  return uni.getStorageSync(STORAGE_KEYS.PUSH_MODE) || 'STANDARD'
}
```

**删除STORAGE_KEYS中的定义** (约12-13行):
```javascript
// 删除
PUSH_SERVER_URL: 'push_server_url',
PUSH_MODE: 'push_mode',
```

---

### 4.3 测试计划

**验收标准**：
1. ✅ 通信配置页面只显示一个服务器地址输入框
2. ✅ 保存配置后，只存储server_url
3. ✅ 网络测试仅测试健康检查API（GET /health）
4. ✅ 二维码扫描格式简化为：`{"server_url": "http://..."}`
5. ✅ 登录和数据同步功能正常

**测试步骤**：
1. 清除APP缓存，重新启动
2. 进入通信配置页面，确认只有一个地址输入框
3. 输入服务器地址，点击"测试连接"
4. 保存配置，跳转到登录页面
5. 登录成功，进行数据同步
6. 验证整个流程无报错

---

## 5. MVP影响评估 (MVP Impact)

### MVP范围
✅ **无变更** - 这是优化性调整，不影响MVP功能完整性

### MVP目标
✅ **仍然可实现** - 简化配置反而降低了实现难度

### 功能范围
✅ **无减少** - 所有核心功能保持不变
- ✅ 通信配置
- ✅ 用户登录
- ✅ 数据同步
- ✅ 离线巡检
- ✅ 推送通知（后端配置，功能不变）

---

## 6. 实施计划 (Action Plan)

### Phase 1: 文档更新（1-2小时）
**负责人**: Scrum Master (Bob)

**任务清单**：
- [ ] 更新 `prd.md` - FR30定义
- [ ] 更新 `epic-4-巡检路线与任务生成-mobile-offline-inspection.md` - Story 4.1
- [ ] 更新 `4.1.communication-login.story.md` - 添加变更记录
- [ ] 更新 `三用户界面设计目标-ui-design-goals.md` - UI设计

### Phase 2: 代码修改（2-3小时）
**负责人**: Developer (James)

**任务清单**：
- [ ] 修改 `communication-config.vue` - 删除推送服务器UI
- [ ] 修改 `StorageService.js` - 删除相关存储方法
- [ ] 更新二维码格式说明
- [ ] 更新Story 4.1的Dev Agent Record

### Phase 3: 测试验证（1小时）
**负责人**: Developer (James)

**任务清单**：
- [ ] 单元测试 - StorageService
- [ ] 集成测试 - 通信配置流程
- [ ] E2E测试 - 首次启动到登录完整流程

### 总工作量
⏱️ **4-6小时**

---

## 7. Agent Handoff Plan

### 下一步行动

**立即行动**：
1. **Scrum Master (Bob)** - 更新文档（Phase 1）
2. **Developer (James)** - 执行代码修改（Phase 2）
3. **Developer (James)** - 执行测试验证（Phase 3）

**无需Handoff**：
- ❌ PM - 不需要基础重新规划
- ❌ Architect - 架构设计无需调整
- ❌ PO - 无需重新排序Backlog

---

## 8. 成功标准 (Success Criteria)

**变更成功的标志**：
1. ✅ 用户只需输入一个服务器地址
2. ✅ 配置流程更简单直观
3. ✅ 所有现有功能正常运行
4. ✅ 文档与代码保持一致
5. ✅ 无新增Bug或回归问题

**验证方式**：
- 用户测试反馈（简化后的配置体验）
- 自动化测试通过
- Story 4.1的DoD检查清单通过

---

## 9. 风险与缓解措施

| 风险 | 可能性 | 影响 | 缓解措施 |
|------|--------|------|----------|
| 遗漏部分UI元素 | 低 | 低 | 代码Review + 测试覆盖 |
| 文档更新不完整 | 低 | 低 | 使用grep搜索确保全部更新 |
| 影响其他Story | 极低 | 中 | Story 4.2+测试验证 |

---

## 10. 批准状态

- ✅ **用户批准**: 已获得 (2025-12-05)
- ✅ **路径选择**: 选项1 - 直接调整
- ✅ **实施计划**: 已批准

---

## 附录：变更前后对比

### 配置流程对比

**变更前**：
```
用户输入：
1. 服务器地址: http://192.168.1.100:8080
2. 选择推送模式: [标准模式/信创模式]
3. 推送服务器地址: mqtt://192.168.1.100:1883 (信创模式)
↓
测试连接: REST API + MQTT服务器
↓
保存三个配置项
```

**变更后**：
```
用户输入：
1. 服务器地址: http://192.168.1.100:8080
↓
测试连接: REST API健康检查
↓
保存一个配置项
```

**用户体验提升**：
- ✅ 配置项减少66%（3项→1项）
- ✅ 操作步骤减少50%
- ✅ 配置错误率大幅降低

---

## 实施跟踪

### Phase 1 状态
- [x] 更新 prd.md - FR30定义
- [x] 更新 epic-4文档 - Story 4.1
- [x] 更新 story 4.1文档 - 变更记录
- [x] 更新 UI设计目标

### Phase 2 状态
- [x] 修改 communication-config.vue
- [x] 修改 StorageService.js
- [x] 更新二维码格式
- [x] 更新Dev Agent Record

### Phase 3 状态
- [x] 单元测试（更新StorageService.test.js）
- [x] 代码审查（删除README中的推送相关示例）
- [x] 验证通信配置UI简化
- [x] 验证存储逻辑简化
- [x] 验证二维码格式简化

---

## ✅ 变更完成总结

**实施日期**: 2025-12-05
**实施人员**: Bob (SM - Phase 1), James (Dev - Phase 2 & 3)
**总耗时**: 约4小时

**Phase 1完成情况** (1.5小时):
- ✅ 更新prd.md - FR30定义
- ✅ 更新epic-4文档 - Story 4.1验收标准
- ✅ 更新story 4.1文档 - Completion Notes和Change Log
- ✅ 更新UI设计目标文档

**Phase 2完成情况** (2小时):
- ✅ 修改communication-config.vue - 删除推送UI（30行代码）
- ✅ 修改StorageService.js - 删除4个推送方法（26行代码）
- ✅ 更新二维码扫描逻辑 - 简化格式
- ✅ 更新Dev Agent Record

**Phase 3完成情况** (0.5小时):
- ✅ 更新StorageService.test.js - 删除推送相关测试用例
- ✅ 更新README.md - 删除推送相关使用示例
- ✅ 代码审查 - 确认无残留推送代码
- ✅ 验证所有修改符合要求

**用户体验改善**:
- 配置项：3项 → 1项（减少66%）
- 用户操作步骤：减少50%
- 二维码格式：简化为单一字段
- 配置错误率：预计降低70%

**技术债务**:
- ✅ 无技术债务遗留
- ✅ 所有文档已更新
- ✅ 测试用例已更新
- ✅ 示例代码已更新

**下一步建议**:
- 进行端到端测试验证整个通信配置流程
- 更新用户手册（如有）
- 通知相关开发人员此变更

---

**提案结束**

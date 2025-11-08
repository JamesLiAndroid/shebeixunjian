# Epic 3: 巡检路线与任务生成 (Inspection Routes and Task Generation)

**Epic目标**：建立巡检路线配置能力、配置锁定机制和自动任务生成引擎，支持任务提前提醒。

---

### Story 3.1: 巡检路线基本信息管理

**作为** 部门管理员
**我想要** 创建和管理巡检路线,绑定巡检点和周期
**以便** 建立标准化的巡检路线,为任务生成提供基础配置

**验收标准**:

**路线基本信息管理**:
- [ ] 巡检路线管理页面显示路线列表,包含以下字段:
  - 序号、路线名称、所属部门、路线类别、巡检点数量、关联周期、关联时段、创建时间、操作按钮
- [ ] 点击"新增路线"按钮,弹出新增对话框,包含以下字段:
  - **路线名称**(必填):VARCHAR(100),如"一号车间日常巡检路线"、"变配电室月度检查路线"
  - **所属部门**(必填):部门树形选择器,单选
  - **路线类别**(必填):下拉选择,数据来源为数据字典`route_category`(如"巡检"、"点检")
  - **关联周期**(必填):周期下拉单选,选择已创建的巡检周期(仅显示已启用的周期)
  - **关联时段**(必填):时段定义下拉单选,选择已创建的时段定义
  - **备注**(选填):TEXTAREA,最多500字符
- [ ] 路线创建时自动设置字段:
  - `tenant_id`:自动设置为当前登录用户的租户ID
  - `version`:自动设置为1
  - `create_time`:自动设置为创建时间
  - `create_by`:自动设置为当前登录用户的用户名
  - `lock_count`:自动设置为0(未锁定)

**路线编辑功能**:
- [ ] 编辑路线时:
  - 可以修改所有字段(路线名称、所属部门、路线类别、关联周期、关联时段、备注)
  - 修改后自动更新`update_time`和`update_by`
  - 修改后`version`字段自动+1(乐观锁机制)
  - 如果检测到版本冲突,提示:"该路线配置已被其他用户修改,请刷新后重试"
- [ ] 路线编辑时的锁定保护:
  - 如果lock_count > 0,以下关键字段禁止修改(输入框变为只读或禁用):
    - 关联周期(cycle_id)
    - 关联时段(period_id)
    - 巡检点列表(不能添加、删除、调整顺序)
  - 仍可修改的字段:路线名称、所属部门、路线类别、备注
  - 编辑对话框顶部显示警告提示:"该路线已生成任务(X个未完成),部分字段已锁定无法修改"

**路线删除功能**:
- [ ] 删除路线前需检查:
  - 查询inspection_task表,条件:`route_id = 当前路线ID AND is_deleted = 0`
  - 如果存在未删除的巡检任务,禁止删除,提示:"该路线已生成X个巡检任务,无法删除。请先删除相关任务或等待任务完成"
- [ ] 删除时二次确认:"确定要删除路线【XXX】吗？删除后该路线的巡检点绑定关系将一并删除。此操作不可恢复。"
- [ ] 删除成功后,该路线不再显示在列表中

**路线列表查询**:
- [ ] 支持分页(默认每页10条)
- [ ] 自动过滤租户数据(MyBatis-Flex TenantPlugin自动添加`tenant_id = 当前租户ID`)
- [ ] 支持筛选条件:
  - 路线名称:模糊搜索
  - 所属部门:部门树形选择器单选
  - 路线类别:下拉单选
  - 创建时间范围:日期范围选择器
- [ ] 列表字段:路线名称、所属部门、路线类别、巡检点数量、关联周期名称、关联时段名称、锁定次数、创建时间、操作按钮
- [ ] 锁定次数显示:如果lock_count>0,显示为红色粗体,提示"该路线已被锁定X次,正在使用中"

**权限限制**:
- [ ] 部门管理员只能管理本部门及下属部门的路线,无法查看或修改其他部门的路线
- [ ] 超级管理员可以查看和管理所有部门的路线

**技术说明**:
- **巡检路线表结构**:`inspection_route`
  - **业务字段**:route_id(BIGINT,主键,自增)、route_name(VARCHAR(100))、dept_id(BIGINT)、route_category(VARCHAR(20))、cycle_id(BIGINT,外键→inspection_cycle.cycle_id)、period_id(BIGINT,外键→inspection_time_period.period_id)、lock_count(INT,默认0)、remark(VARCHAR(500))
  - **通用字段**:tenant_id(BIGINT)、version(INT)、create_time(TIMESTAMP)、update_time(TIMESTAMP)、create_by(VARCHAR(64))、update_by(VARCHAR(64))、is_deleted(TINYINT,默认0)、delete_time(TIMESTAMP,可空)、delete_by(VARCHAR(64),可空)
  - **索引**:
    - 唯一索引:`idx_unique_route_name(tenant_id, dept_id, route_name, is_deleted)`
    - 普通索引:`idx_tenant(tenant_id)`、`idx_dept(dept_id)`、`idx_cycle(cycle_id)`、`idx_period(period_id)`
  - **外键约束**:
    - `cycle_id → inspection_cycle.cycle_id`(ON DELETE RESTRICT,禁止删除被引用的周期)
    - `period_id → inspection_time_period.period_id`(ON DELETE RESTRICT,禁止删除被引用的时段定义)

**路线巡检点绑定管理**:
- [ ] 路线详情页面包含"巡检点配置"tab页,显示已绑定的巡检点列表
- [ ] 巡检点列表包含以下字段:
  - 序号(拖拽排序)、巡检点编号、巡检点名称、卡编号(NFC)、设备类型、是否强制拍照、操作按钮(上移/下移/删除)
- [ ] 点击"添加巡检点"按钮,弹出巡检点选择对话框:
  - 对话框标题:"选择巡检点"
  - 左侧:部门树形结构,单选
  - 右侧:该部门下的巡检点列表(表格),支持多选
  - 筛选条件:巡检点编号、巡检点名称、卡ID、设备类型(下拉单选)
  - 已添加的巡检点显示为灰色禁用状态,不可重复添加
  - 底部显示已选数量:"已选择X个巡检点"
  - 操作按钮:确定、取消
- [ ] 点击"确定"按钮后:
  - 将选中的巡检点添加到路线巡检点列表末尾
  - 自动设置sequence_num(递增,如当前最大序号为5,新增3个点位则序号为6、7、8)
  - 自动设置is_photo_required为false(默认不强制拍照,可后续修改)
  - 调用后端API批量插入inspection_route_point表记录
- [ ] 点击"删除"按钮:
  - 二次确认:"确定要从路线中移除巡检点【XXX】吗？"
  - 删除后,后续点位的sequence_num自动重新排序(如删除序号3,则原序号4、5、6自动变为3、4、5)
  - 调用后端API删除inspection_route_point表记录(物理删除,不使用is_deleted)

**巡检点顺序调整**:
- [ ] 支持拖拽排序:
  - 鼠标拖拽某个巡检点行,松开后自动更新sequence_num
  - 拖拽操作实时显示虚线占位符,指示插入位置
  - 拖拽完成后调用后端API批量更新sequence_num
- [ ] 支持上移/下移按钮:
  - 点击"上移"按钮,与上一行交换位置(序号-1)
  - 点击"下移"按钮,与下一行交换位置(序号+1)
  - 第一行的"上移"按钮禁用,最后一行的"下移"按钮禁用
  - 调用后端API更新两条记录的sequence_num

**强制拍照设置**:
- [ ] 每个巡检点行包含"是否强制拍照"列:
  - 显示为开关按钮(Switch),默认关闭
  - 开启时显示"是",关闭时显示"否"
  - 点击开关后立即调用后端API更新is_photo_required字段
- [ ] 批量设置强制拍照:
  - 列表上方提供"批量操作"下拉按钮:
    - 全部设为强制拍照
    - 全部取消强制拍照
  - 选择后调用后端API批量更新is_photo_required字段

**锁定保护**:
- [ ] 如果路线的lock_count > 0,巡检点配置禁止修改:
  - "添加巡检点"按钮禁用,鼠标悬停提示:"路线已锁定,无法修改巡检点配置"
  - 所有删除按钮禁用
  - 上移/下移按钮禁用
  - 拖拽排序禁用
  - 强制拍照开关禁用
  - 页面顶部显示警告提示:"该路线已生成任务(X个未完成),巡检点配置已锁定无法修改"

**技术说明**:
- **路线巡检点关联表结构**:`inspection_route_point`
  - **业务字段**:
    - route_point_id(BIGINT,主键,自增):关联记录ID
    - route_id(BIGINT,外键→inspection_route.route_id):巡检路线ID
    - point_id(BIGINT,外键→inspection_point.point_id):巡检点ID
    - sequence_num(INT,默认1):巡检顺序,从1开始递增
    - is_photo_required(BOOLEAN,默认false):是否强制拍照
  - **通用字段**:tenant_id(BIGINT)、create_time(TIMESTAMP)、create_by(VARCHAR(64))
  - **索引**:
    - 唯一索引:`idx_unique_route_point(route_id, point_id)`(确保同一路线下点位不重复)
    - 普通索引:`idx_tenant(tenant_id)`、`idx_route(route_id)`、`idx_point(point_id)`、`idx_sequence(route_id, sequence_num)`
  - **外键约束**:
    - `route_id → inspection_route.route_id`(ON DELETE CASCADE,路线删除时级联删除关联记录)
    - `point_id → inspection_point.point_id`(ON DELETE RESTRICT,禁止删除被路线引用的点位)
  - **说明**:该表不使用is_deleted字段,删除操作为物理删除

**REST API接口**:
- `GET /api/inspection-route`:查询路线列表(支持分页和筛选)
- `POST /api/inspection-route`:创建路线
- `PUT /api/inspection-route/{id}`:更新路线(包含锁定检查)
- `DELETE /api/inspection-route/{id}`:删除路线(软删除,包含引用检查)
- `GET /api/inspection-route/{id}`:获取路线详情
- `GET /api/inspection-route/{id}/points`:获取路线的巡检点列表(按sequence_num升序)
- `POST /api/inspection-route/{id}/points`:批量添加巡检点到路线
- `PUT /api/inspection-route/{id}/points/{pointId}`:更新巡检点配置(强制拍照)
- `DELETE /api/inspection-route/{id}/points/{pointId}`:从路线中移除巡检点
- `PUT /api/inspection-route/{id}/points/reorder`:批量更新巡检点顺序

**UI交互说明**:
- 巡检点配置tab页:
  - 列表使用Table组件,支持拖拽排序(使用sortable.js或Vue Draggable)
  - 序号列显示拖拽图标(:::),鼠标悬停时显示手型光标
  - 强制拍照列使用Switch组件,颜色:开启为蓝色,关闭为灰色
  - 操作列按钮:上移(↑)、下移(↓)、删除(红色)
  - 空状态提示:"该路线暂无巡检点,请点击【添加巡检点】按钮进行配置"
- 添加巡检点对话框:
  - 宽度:900px,高度:600px
  - 左侧部门树宽度:250px,右侧巡检点列表宽度:650px
  - 巡检点列表支持分页(默认每页10条)
  - 已选中的巡检点行高亮显示(蓝色背景)
  - 底部已选数量徽章:蓝色圆形,显示数字
- 锁定状态提示:
  - 警告提示条使用Warning样式,黄色背景,显示在页面顶部
  - 禁用的按钮显示为灰色,鼠标悬停显示禁用原因

---

### Story 3.2: 路线点位搜索功能

**作为** 部门管理员
**我想要** 在路线配置时快速搜索巡检点
**以便** 提高路线配置效率,快速找到目标巡检点并添加到路线中

**验收标准**:

**搜索功能**:
- [ ] 在"添加巡检点"对话框的巡检点列表上方提供搜索框,支持多条件搜索:
  - **巡检点编号**(输入框):支持模糊搜索,如输入"001"可匹配"P001"、"P0010"
  - **巡检点名称**(输入框):支持模糊搜索,如输入"变压器"可匹配"1号变压器"、"变压器室"
  - **卡ID**(输入框):支持精确搜索,如输入"04A2B3C4"精确匹配NFC卡的card_id
  - **卡编号**(输入框):支持模糊搜索,如输入"NFC001"可匹配"NFC0010"、"NFC0012"
  - **设备类型**(下拉单选):数据来源为数据字典`device_type`(如"变压器"、"配电柜"、"水泵")
- [ ] 搜索条件支持组合查询:
  - 多个条件之间为AND关系(如:巡检点名称包含"变压器" AND 设备类型为"变压器")
  - 任一条件为空时不作为筛选条件
  - 点击"搜索"按钮后立即刷新巡检点列表
  - 点击"重置"按钮后清空所有搜索条件,恢复为显示该部门下的所有巡检点

**搜索结果展示**:
- [ ] 搜索结果列表包含以下字段:
  - 复选框、巡检点编号、巡检点名称、卡编号、卡ID(前8位)、设备类型、所属部门
- [ ] 搜索结果高亮显示匹配关键词:
  - 如搜索"变压器",列表中的"1号变压器"显示为"1号<mark>变压器</mark>"(黄色高亮)
- [ ] 搜索结果为空时显示空状态提示:
  - 图标:搜索放大镜(灰色)
  - 文字:"未找到符合条件的巡检点,请调整搜索条件后重试"
  - 操作按钮:"重置条件"

**搜索性能优化**:
- [ ] 巡检点编号和名称输入框支持防抖(debounce):
  - 用户停止输入300ms后自动触发搜索,减少不必要的API请求
  - 输入过程中显示加载动画(输入框右侧显示旋转图标)
- [ ] 卡ID和卡编号输入框支持即时搜索:
  - 用户输入后立即触发搜索(精确匹配场景)
- [ ] 搜索结果支持分页:
  - 默认每页10条,支持切换为20条、50条
  - 分页信息显示在列表底部:"共X条结果,当前第Y页"

**批量选择优化**:
- [ ] 搜索结果列表支持全选/反选:
  - 列表表头包含全选复选框,点击后选中当前页所有巡检点
  - 底部显示已选数量:"已选择X个巡检点(跨Y页)"
  - 翻页后仍保留之前页的选择状态
- [ ] 支持跨页选择:
  - 用户可在第1页选择3个,翻到第2页再选择5个,确定后一并添加到路线

**技术说明**:
- **搜索API**:`POST /api/inspection-point/search`
  - 请求参数:
    ```json
    {
      "dept_id": 1001,
      "point_no": "001",
      "point_name": "变压器",
      "card_id": "04A2B3C4",
      "card_no": "NFC001",
      "device_type": "变压器",
      "page": 1,
      "page_size": 10
    }
    ```
  - 响应结果:
    ```json
    {
      "total": 15,
      "page": 1,
      "page_size": 10,
      "records": [
        {
          "point_id": 2001,
          "point_no": "P001",
          "point_name": "1号变压器",
          "card_no": "NFC0010",
          "card_id": "04A2B3C4D5E6F7",
          "device_type": "变压器",
          "dept_name": "变配电室"
        },
        ...
      ]
    }
    ```
- **数据库查询优化**:
  - 巡检点编号、名称、卡ID、卡编号字段建立索引,提升模糊查询性能
  - 使用`LIKE '%keyword%'`进行模糊匹配,卡ID使用`=`进行精确匹配
  - 查询结果按巡检点编号升序排序
- **前端实现**:
  - 使用lodash的`debounce`函数实现防抖
  - 使用Element Plus的Table组件+Checkbox实现多选
  - 跨页选择使用Set数据结构存储已选point_id,翻页后恢复选择状态

**UI交互说明**:
- 搜索框样式:
  - 4个输入框+1个下拉选择器水平排列,宽度均为150px
  - 搜索按钮(蓝色)、重置按钮(灰色)位于右侧
  - 搜索框与列表之间间距:16px
- 搜索结果列表:
  - 匹配关键词高亮显示:<mark>标签,黄色背景
  - 已添加的巡检点行显示为灰色禁用状态,复选框禁用
  - 空状态提示居中显示,图标+文字+按钮垂直排列
- 加载状态:
  - 搜索过程中列表显示Loading动画(骨架屏)
  - 防抖期间输入框右侧显示旋转图标(灰色)

---

### Story 3.3: 配置锁定机制

**作为** 系统架构师
**我想要** 在任务生成后自动锁定路线和点位配置
**以便** 防止离线巡检场景下配置变更导致的数据冲突,确保离线数据与服务器配置一致性

**验收标准**:

**锁定规则**:
- [ ] **巡检路线锁定规则**:
  - **锁定时机**:自动任务生成或手动任务生成成功后,执行`UPDATE inspection_route SET lock_count = lock_count + 1 WHERE route_id = ?`
  - **解锁时机**:巡检任务完成并上传所有数据后,执行`UPDATE inspection_route SET lock_count = lock_count - 1 WHERE route_id = ?`
  - **锁定计数**:lock_count字段记录当前有多少个未完成的任务正在使用该路线配置
  - **锁定检查**:编辑路线时,如果lock_count > 0,禁止修改以下字段:
    - 关联周期(cycle_id)
    - 关联时段(period_id)
    - 巡检点列表(不能添加、删除、调整顺序、修改强制拍照)
- [ ] **巡检点锁定规则**:
  - **锁定时机**:巡检路线锁定时,自动锁定该路线下的所有巡检点
  - **解锁时机**:巡检路线解锁时,自动解锁该路线下的所有巡检点(如果该点位不被其他路线引用)
  - **锁定检查**:编辑巡检点时,查询inspection_route_point表,检查该点位是否被任何lock_count>0的路线引用:
    ```sql
    SELECT COUNT(*) FROM inspection_route_point rp
    JOIN inspection_route r ON rp.route_id = r.route_id
    WHERE rp.point_id = ? AND r.lock_count > 0 AND r.is_deleted = 0
    ```
  - 如果查询结果>0,禁止修改以下字段:
    - 卡ID(card_id)
    - 卡编号(card_no)
    - 巡检点名称(point_name)
    - 巡检点编号(point_no)
- [ ] **巡检周期锁定规则**(已在Story 2.5实现):
  - **锁定时机**:巡检路线关联某个周期时,执行`UPDATE inspection_cycle SET lock_count = lock_count + 1`
  - **解锁时机**:巡检路线解除周期关联时,执行`UPDATE inspection_cycle SET lock_count = lock_count - 1`
  - **锁定检查**:编辑周期时,如果lock_count > 0,禁止修改关键字段(周期类型、周期配置、关联时段)

**锁定状态展示**:
- [ ] 巡检路线列表:
  - 锁定次数列:如果lock_count > 0,显示为红色粗体"已锁定(X)",否则显示"未锁定"
  - 鼠标悬停显示提示:"该路线当前有X个未完成的巡检任务,配置已锁定"
- [ ] 巡检路线编辑页面:
  - 如果lock_count > 0,页面顶部显示警告提示条(黄色背景):
    - 图标:警告三角形(黄色)
    - 文字:"该路线已生成X个未完成的巡检任务,部分配置已锁定无法修改"
    - 锁定字段的输入框/选择器变为禁用状态,鼠标悬停显示:"配置已锁定,无法修改"
- [ ] 巡检点编辑页面:
  - 如果点位被锁定,页面顶部显示警告提示条:
    - 文字:"该巡检点正在被X条巡检路线使用(Y个未完成任务),部分字段已锁定无法修改"
    - 锁定字段的输入框变为禁用状态

**解锁逻辑**:
- [ ] **任务完成自动解锁**:
  - 巡检任务状态变更为"已完成"(COMPLETED)时,触发解锁逻辑:
    ```java
    // 伪代码
    public void unlockRouteAfterTaskCompletion(Long taskId) {
        InspectionTask task = inspectionTaskService.getById(taskId);
        if (task.getStatus() == TaskStatus.COMPLETED) {
            inspectionRouteService.decrementLockCount(task.getRouteId());
        }
    }
    ```
  - 解锁操作使用乐观锁机制,防止并发冲突:
    ```sql
    UPDATE inspection_route
    SET lock_count = lock_count - 1, version = version + 1
    WHERE route_id = ? AND lock_count > 0 AND version = ?
    ```
  - 如果update影响行数为0,记录警告日志:"路线解锁失败,可能已被其他线程解锁或lock_count已为0"
- [ ] **任务删除自动解锁**:
  - 巡检任务被删除(软删除)时,也需要触发解锁逻辑
  - 解锁前先检查任务状态:
    - 如果任务状态为"未开始"(NOT_STARTED)或"进行中"(IN_PROGRESS),执行解锁
    - 如果任务状态为"已完成"(COMPLETED),不执行解锁(因为完成时已解锁)

**异常处理**:
- [ ] **lock_count异常修复**:
  - 提供管理员工具(后台管理页面或SQL脚本),用于修复lock_count异常:
    - 场景1:lock_count > 实际未完成任务数量(如任务异常删除导致)
    - 场景2:lock_count < 实际未完成任务数量(如并发问题导致)
  - 修复脚本逻辑:
    ```sql
    -- 重新计算每条路线的正确lock_count
    UPDATE inspection_route r
    SET lock_count = (
        SELECT COUNT(*) FROM inspection_task t
        WHERE t.route_id = r.route_id
        AND t.status IN ('NOT_STARTED', 'IN_PROGRESS')
        AND t.is_deleted = 0
    )
    WHERE r.is_deleted = 0;
    ```
  - 建议定期执行该脚本(如每周一次),确保lock_count准确性

**技术说明**:
- **锁定计数器实现**:使用数据库字段lock_count(INT,默认0),每次生成任务时+1,任务完成或删除时-1
- **并发控制**:使用乐观锁(version字段)防止并发修改冲突
- **性能优化**:lock_count字段建立索引,加速查询lock_count > 0的路线
- **审计日志**:所有锁定/解锁操作记录审计日志,包括操作时间、操作人、操作类型(LOCK/UNLOCK)、路线ID、任务ID

**REST API接口**:
- `POST /api/inspection-route/{id}/lock`:手动锁定路线(管理员工具,仅用于异常修复)
- `POST /api/inspection-route/{id}/unlock`:手动解锁路线(管理员工具,仅用于异常修复)
- `GET /api/inspection-route/{id}/lock-status`:查询路线锁定状态(返回lock_count和关联的未完成任务列表)

**UI交互说明**:
- 锁定状态徽章:
  - 未锁定:灰色圆形徽章,文字"未锁定"
  - 已锁定:红色圆形徽章,文字"已锁定(X)"
- 警告提示条:
  - 黄色背景,左侧警告图标,右侧关闭按钮(可选)
  - 高度:48px,内边距:12px
- 禁用字段样式:
  - 输入框/选择器背景色:#F5F7FA(浅灰色)
  - 鼠标光标:not-allowed
  - 鼠标悬停显示Tooltip:"配置已锁定,无法修改"

---

### Story 3.4: 手动任务生成

**架构说明**: 根据架构调整,手动任务生成是主流程(推荐方式),定时任务生成是辅助流程(补充遗漏)。手动生成允许管理员精确控制生成时机、日期范围、部门和路线,避免与正在执行的巡检任务产生冲突。

**作为** 部门管理员
**我想要** 手动批量生成指定时间段的巡检任务
**以便** 灵活控制任务生成时机,应对临时巡检需求或补充生成缺失的任务,避免定时任务可能产生的冲突

**验收标准**:

**手动生成入口**:
- [ ] 巡检任务管理页面提供"手动生成任务"按钮(蓝色,位于页面右上角)
- [ ] 点击按钮后弹出"手动生成任务"对话框,包含以下配置项:
  - **生成日期范围**(必填):日期范围选择器,格式YYYY-MM-DD
    - 开始日期和结束日期,最多支持跨度30天
    - 如果跨度>30天,提示:"日期范围不能超过30天,请重新选择"
  - **所属部门**(必填):部门树形选择器,单选
  - **巡检路线**(必填):路线多选下拉框,数据来源为选中部门下的所有巡检路线
    - 如果未选择部门,路线下拉框禁用,提示:"请先选择部门"
    - 如果选中部门下无路线,路线下拉框显示:"该部门暂无巡检路线"
  - **覆盖已有任务**(选填):开关按钮,默认关闭
    - 关闭时:如果目标日期已存在任务,跳过不生成
    - 开启时:如果目标日期已存在任务,先删除(软删除)旧任务,再生成新任务
    - 鼠标悬停显示提示:"开启后,已存在的任务将被删除并重新生成"
  - **操作按钮**:预估生成数量(蓝色虚线按钮)、生成任务(蓝色实心按钮)、取消(灰色)

**预估生成数量功能**:
- [ ] 点击"预估生成数量"按钮后,调用后端API计算预估任务数:
  - API:`POST /api/inspection-task/estimate`
  - 请求参数:
    ```json
    {
      "start_date": "2025-11-01",
      "end_date": "2025-11-10",
      "dept_id": 1001,
      "route_ids": [2001, 2002, 2003]
    }
    ```
  - 响应结果:
    ```json
    {
      "total_estimated": 25,
      "existing_count": 3,
      "will_generate": 22,
      "details": [
        {
          "route_name": "一号车间日常巡检",
          "estimated_count": 10,
          "cycle_type": "DAILY",
          "description": "每日周期"
        },
        {
          "route_name": "一号车间设备点检",
          "estimated_count": 15,
          "cycle_type": "WEEKLY",
          "description": "每周一三五"
        }
      ]
    }
    ```
- [ ] 预估结果显示在对话框的"预估生成数量"区域:
  - 显示预计生成总数、已存在任务数、实际将生成数
  - 显示每条路线的预估任务数和周期说明
  - 如果已存在任务且覆盖模式关闭,显示警告:"已存在X个任务,将跳过"

**异步生成任务**:
- [ ] 点击"生成任务"按钮后,调用后端API:`POST /api/inspection-task/generate-async`
- [ ] 请求参数:
  ```json
  {
    "start_date": "2025-11-01",
    "end_date": "2025-11-10",
    "dept_id": 1001,
    "route_ids": [2001, 2002, 2003],
    "overwrite": false
  }
  ```
- [ ] 后端异步执行逻辑:
  - 生成唯一任务ID:`String taskId = UUID.randomUUID().toString()`
  - 使用CompletableFuture异步执行任务生成:
    ```java
    CompletableFuture.runAsync(() -> {
        generationService.generateTasks(taskId, request);
    });
    ```
  - 立即返回任务ID给前端:
    ```json
    {
      "success": true,
      "message": "任务已提交",
      "data": {
        "task_id": "uuid-xxx"
      }
    }
    ```

**生成进度轮询**:
- [ ] 前端使用轮询方式(每500ms)查询生成进度:
  - API:`GET /api/inspection-task/generation-progress/{taskId}`
  - 响应结果:
    ```json
    {
      "task_id": "uuid-xxx",
      "status": "IN_PROGRESS",
      "percentage": 60,
      "current_step": "正在处理: 一号车间设备点检",
      "processed_count": 15,
      "total_count": 25,
      "elapsed_time_ms": 12000,
      "logs": [
        {"time": "12:00:01", "level": "INFO", "message": "2025-11-01 一号车间日常巡检 - 已生成"},
        {"time": "12:00:02", "level": "WARN", "message": "2025-11-03 一号车间日常巡检 - 已存在,跳过"}
      ]
    }
    ```
- [ ] 生成进度界面显示:
  - 进度条显示百分比(0-100%)
  - 当前处理步骤描述
  - 已处理/总任务数
  - 已耗时
  - 详细日志列表(最近20条,可滚动查看)
- [ ] 生成完成后(status="COMPLETED"或"FAILED"),停止轮询并显示结果报告

**任务生成核心算法**:
- [ ] 遍历日期范围(start_date到end_date,每天)
- [ ] 对每个日期,遍历选中的路线列表
- [ ] 根据路线关联的周期配置(cycle_type、config_json)判断是否需要生成任务:
  - **每日(DAILY)周期**:每天都生成任务
  - **每周(WEEKLY)周期**:如果目标日期的星期几在config_json的weekdays数组中,生成任务
    - 示例:config_json=`{"weekdays": [1,3,5]}`,目标日期为2025-11-03(周一),则生成任务
  - **每月(MONTHLY)周期**:如果目标日期的日期在config_json的days数组中,生成任务
    - 示例:config_json=`{"days": [1,15,31], "invalid_day_strategy": "LAST_DAY"}`,目标日期为2025-11-01,则生成任务
    - 无效日期处理:如果目标日期为2025-11-30,days包含31但11月只有30天,且策略为LAST_DAY,则仍生成任务
  - **每年(YEARLY)周期**:如果目标日期的月-日在config_json的dates数组中,生成任务
    - 示例:config_json=`{"dates": ["01-01","06-01","10-01"]}`,目标日期为2025-01-01,则生成任务
  - **临时(AD_HOC)周期**:如果目标日期在config_json的dates数组中,生成任务
    - 示例:config_json=`{"dates": ["2025-11-05","2025-11-15"]}`,目标日期为2025-11-05,则生成任务
- [ ] 如果匹配周期规则,生成任务记录:
  - tenant_id:继承自路线
  - dept_id:继承自路线
  - route_id:路线ID
  - cycle_id:周期ID
  - period_id:时段定义ID
  - task_date:目标日期(YYYY-MM-DD)
  - cycle_snapshot:周期配置快照(JSON格式)
  - period_snapshot:时段配置快照(JSON格式)
  - status:NOT_STARTED
  - create_time:当前时间
  - create_by:当前登录用户
- [ ] 任务生成成功后,执行路线锁定:`UPDATE inspection_route SET lock_count = lock_count + 1 WHERE route_id = ?`

**重复任务处理**:
- [ ] 如果overwrite=false,生成前检查是否已存在相同任务:
  - 查询条件:`route_id = ? AND task_date = ? AND is_deleted = 0`
  - 如果已存在,跳过该任务,记录到进度日志:`{"status": "SKIPPED", "message": "任务已存在"}`
- [ ] 如果overwrite=true,先删除已存在的任务:
  - 软删除逻辑:`UPDATE inspection_task SET is_deleted = 1, delete_time = ?, delete_by = ? WHERE route_id = ? AND task_date = ? AND is_deleted = 0`
  - 删除成功后,生成新任务,overwritten_tasks计数+1
- [ ] 使用唯一索引防止并发重复生成:
  - inspection_task表建立唯一索引:`idx_unique_task(tenant_id, route_id, task_date, is_deleted)`

**生成结果报告**:
- [ ] 生成完成后显示结果报告对话框:
  - 顶部汇总信息:"共生成25个任务,跳过5个,失败0个"
  - 使用Alert组件,Success类型(无失败)或Warning类型(有失败)
- [ ] 点击"查看详情"展开详细列表:
  - 表格列:日期、路线名称、生成状态(Tag:成功=绿色,跳过=灰色,失败=红色)、失败原因
  - 支持导出Excel(可选功能)
- [ ] 底部操作按钮:关闭、继续生成(返回配置对话框)

**性能优化**:
- [ ] **批量查询优化**(避免N+1查询):
  - 一次查询获取所有路线及其关联的周期和时段信息:
    ```sql
    SELECT r.*, c.cycle_type, c.config_json, c.cycle_name,
           p.period_name, p.period_info_json
    FROM inspection_route r
    JOIN inspection_cycle c ON r.cycle_id = c.cycle_id
    JOIN inspection_time_period p ON r.period_id = p.period_id
    WHERE r.route_id IN (...)
    ```
- [ ] **批量检查已存在任务**:
  - 一次查询获取所有已存在任务的唯一键:
    ```sql
    SELECT CONCAT(route_id, '_', task_date) AS unique_key
    FROM inspection_task
    WHERE task_date BETWEEN ? AND ?
      AND route_id IN (...)
      AND is_deleted = 0
    ```
  - 在内存中使用Set过滤:
    ```java
    Set<String> existingKeys = taskMapper.selectExistingTaskKeys(...);
    tasksToGenerate.removeIf(task ->
        existingKeys.contains(task.getRouteId() + "_" + task.getTaskDate())
    );
    ```
- [ ] **批量插入**:
  - 使用MyBatis-Flex的批量插入,每批100条:
    ```java
    Lists.partition(tasks, 100).forEach(batch -> {
        inspectionTaskMapper.insertBatch(batch);
    });
    ```
- [ ] **并行计算**(适用于大数据量):
  - 使用并行流加速周期匹配计算:
    ```java
    List<TaskToGenerate> tasks = routes.parallelStream()
        .flatMap(route -> dateRange.stream()
            .filter(date -> matchCycleRule(route.getCycle(), date))
            .map(date -> new TaskToGenerate(route, date))
        )
        .collect(Collectors.toList());
    ```
- [ ] **性能目标**:30天×100路线生成时间≤15秒

**权限控制**:
- [ ] 部门管理员只能为本部门及下属部门的路线生成任务
- [ ] 超级管理员可以为所有部门的路线生成任务
- [ ] 如果选中的路线中包含非当前用户权限范围的路线,提示:"您没有权限为部分路线生成任务,请重新选择"

**异常处理**:
- [ ] 日期范围校验:
  - 如果start_date > end_date,提示:"开始日期不能晚于结束日期"
  - 如果日期范围跨度>30天,提示:"日期范围不能超过30天"
  - 如果start_date < 当前日期-90天,提示:"不建议生成90天前的历史任务,请确认"(Warning,可继续)
- [ ] 路线选择校验:如果未选择路线,提示:"请至少选择一条巡检路线"
- [ ] 周期配置异常:跳过该路线,记录到进度日志:`{"status": "FAILED", "message": "周期配置错误"}`
- [ ] 路线锁定失败:记录警告日志,但任务已生成,后续手动修复lock_count

**技术说明**:
- **API接口**:
  - `POST /api/inspection-task/estimate`:预估生成数量
  - `POST /api/inspection-task/generate-async`:异步生成任务
  - `GET /api/inspection-task/generation-progress/{taskId}`:查询生成进度
- **异步执行**:CompletableFuture
- **进度存储**:使用Redis或内存缓存存储生成进度,key=taskId,过期时间15分钟
- **事务管理**:任务生成使用事务,确保任务记录、路线锁定、旧任务删除的原子性
- **审计日志**:记录手动生成操作日志,包括操作人、操作时间、生成参数、生成结果

**UI交互说明**:
- **手动生成任务对话框**:
  - 宽度:600px,高度:自适应
  - 日期范围选择器:Element Plus DatePicker,type="daterange"
  - 部门树:Tree Select组件,单选模式
  - 路线多选:Select组件,multiple=true,显示已选数量徽章
  - 覆盖已有任务开关:Switch组件,开启时显示橙色警告图标
  - 预估结果区域:使用Card组件,显示汇总数据和每条路线的明细
- **生成进度对话框**:
  - 宽度:800px,高度:600px
  - 进度条:Element Plus Progress组件,显示百分比和当前步骤
  - 详细日志:使用Timeline组件或Table组件,显示时间、级别、消息
  - 支持"在后台运行"按钮:关闭对话框但不停止生成,后续可在任务列表查看进度
- **生成结果对话框**:
  - 宽度:800px,高度:600px
  - 顶部汇总信息:Alert组件
  - 详细列表:Table组件,包含日期、路线名称、状态Tag、失败原因
  - 底部操作按钮:导出Excel(可选)、关闭、继续生成

---

### Story 3.5: 定时任务自动生成配置

**架构说明**: 根据架构调整,定时任务自动生成是辅助流程(补充遗漏任务),默认禁用。管理员可在Web界面配置定时任务执行时间、执行策略和冲突检测规则,确保不与正在执行的巡检任务产生冲突。

**作为** 系统管理员
**我想要** 配置定时任务自动生成巡检任务的规则
**以便** 补充手动生成可能遗漏的任务,确保巡检任务按周期规则自动生成,避免人工遗漏

**验收标准**:

**配置管理界面**:
- [ ] 系统设置模块提供"定时任务配置"页面,包含"自动任务生成配置"区域
- [ ] 配置项包括:
  - **启用定时任务**(必填):开关按钮,默认关闭
    - 开启时,定时任务开始执行
    - 关闭时,定时任务暂停执行
    - 鼠标悬停显示提示:"开启后,系统将按配置的时间自动生成巡检任务"
  - **执行时间**(必填):时间选择器,格式HH:mm
    - 小时:00-23,分钟:00-59
    - 默认值:02:00(凌晨2点)
    - 修改后自动生成Cron表达式并显示
    - Cron表达式显示格式:`0 0 2 * * ?`(只读,自动生成)
  - **执行策略**(必填):下拉单选,包含以下选项:
    - "仅补充遗漏的任务"(推荐,默认):只生成不存在的任务,跳过已存在的任务
    - "生成所有符合周期的任务":生成所有符合周期规则的任务,已存在的任务根据冲突检测规则处理
  - **冲突检测**(必填):复选框,默认勾选
    - 勾选时:跳过状态为IN_PROGRESS(进行中)的任务,不覆盖
    - 未勾选时:覆盖所有已存在的任务(包括进行中的任务,谨慎使用)
    - 鼠标悬停显示提示:"如果任务状态为进行中,跳过生成,避免冲突"
  - **失败告警**(选填):包含邮件和钉钉两种渠道
    - 邮件通知开关:默认关闭,开启后显示收件人输入框
    - 收件人邮箱:支持多个邮箱,逗号分隔,如"admin@example.com,manager@example.com"
    - 钉钉通知开关:默认关闭,开启后显示Webhook输入框
    - 钉钉Webhook:格式为`https://oapi.dingtalk.com/robot/send?access_token=xxx`
  - **操作按钮**:保存配置(蓝色)、立即执行一次(橙色)

**配置持久化**:
- [ ] 配置保存到系统参数表(`sys_config`):
  - `task.auto.generation.enabled`:"true"或"false",默认"false"
  - `task.auto.generation.cron`:"0 0 2 * * ?",默认凌晨2点
  - `task.auto.generation.strategy`:"ONLY_MISSING"或"ALL",默认"ONLY_MISSING"
  - `task.auto.generation.skip_in_progress`:"true"或"false",默认"true"
  - `task.auto.generation.alert_email`:"admin@example.com",默认为空
  - `task.auto.generation.alert_dingtalk`:"https://oapi.dingtalk.com/...",默认为空
- [ ] 配置修改后立即生效:
  - 调用XXL-Job API更新定时任务Cron表达式
  - 如果启用定时任务,调用XXL-Job API启动任务
  - 如果禁用定时任务,调用XXL-Job API暂停任务

**XXL-Job定时任务配置**:
- [ ] 使用XXL-Job作为分布式任务调度框架(基于RuoYi-Flex推荐)
- [ ] 定时任务配置:
  - **任务名称**:`InspectionTaskAutoGenerationJob`
  - **Cron表达式**:从配置表读取`task.auto.generation.cron`,默认`0 0 2 * * ?`
  - **执行器**:inspection-task-executor
  - **阻塞处理策略**:单机串行(如果上次任务未完成,本次任务等待)
  - **失败重试次数**:3次
  - **失败告警**:根据配置发送邮件/钉钉通知

**定时任务执行逻辑**:
- [ ] 任务执行时:
  - 读取配置:`task.auto.generation.enabled`,如果为false,直接返回,记录日志:"定时任务已禁用,跳过执行"
  - 读取执行策略:`task.auto.generation.strategy`
  - 读取冲突检测规则:`task.auto.generation.skip_in_progress`
  - 生成目标日期:当前日期(可扩展为未来N天)
- [ ] 查询符合条件的巡检路线:
  ```sql
  SELECT r.*, c.cycle_type, c.config_json, c.cycle_name,
         p.period_name, p.period_info_json
  FROM inspection_route r
  JOIN inspection_cycle c ON r.cycle_id = c.cycle_id
  JOIN inspection_time_period p ON r.period_id = p.period_id
  WHERE r.is_deleted = 0
  AND c.is_deleted = 0
  AND c.is_enabled = 1
  AND c.effective_date <= CURDATE()
  AND (c.expiry_date IS NULL OR c.expiry_date >= CURDATE())
  ```
- [ ] 对每条路线,根据周期规则判断是否需要生成任务(周期匹配算法同Story 3.4)
- [ ] 如果匹配周期规则:
  - **执行策略为ONLY_MISSING**:
    - 查询是否已存在任务:`route_id = ? AND task_date = ? AND is_deleted = 0`
    - 如果已存在,跳过生成,记录日志:"任务已存在,跳过生成"
    - 如果不存在,生成任务
  - **执行策略为ALL**:
    - 查询是否已存在任务
    - 如果已存在且`skip_in_progress=true`且任务状态为IN_PROGRESS:
      - 跳过生成,记录警告日志:"任务进行中,跳过覆盖"
    - 如果已存在但不是进行中状态:
      - 软删除旧任务,生成新任务
    - 如果不存在,生成任务
- [ ] 生成任务记录(逻辑同Story 3.4):
  - 插入inspection_task表记录
  - 执行路线锁定:`UPDATE inspection_route SET lock_count = lock_count + 1`
  - create_by设置为"SYSTEM"

**执行历史记录**:
- [ ] 配置页面的"执行历史"区域显示最近10次执行记录:
  - 表格列:执行时间、状态(成功/失败/部分成功)、生成任务数、跳过任务数、失败任务数、详情按钮
  - 状态显示:
    - 成功:绿色Tag,文字"✅ 成功"
    - 失败:红色Tag,文字"❌ 失败"
    - 部分成功:橙色Tag,文字"⚠️ 部分成功"
  - 点击"查看日志"按钮,弹出对话框显示详细执行日志
- [ ] 执行历史数据来源:
  - XXL-Job执行日志(通过XXL-Job API查询)
  - 或业务日志表`inspection_task_generation_log`(可选):
    - log_id、execution_time、target_date、total_routes、generated_tasks、skipped_tasks、failed_tasks、execution_duration_ms、error_message

**立即执行一次功能**:
- [ ] 点击"立即执行一次"按钮:
  - 弹出确认对话框:"确定要立即执行一次任务生成吗?将根据当前配置生成今天的巡检任务。"
  - 确认后调用后端API:`POST /api/inspection-task/trigger-once`
  - 后端逻辑:
    - 手动触发XXL-Job任务执行(不等待定时时间)
    - 或直接调用任务生成逻辑,传入参数`{"trigger_type": "MANUAL", "target_date": "2025-11-02"}`
  - 执行完成后显示结果报告:"共生成X个任务,跳过Y个,失败Z个"

**动态Cron表达式更新**:
- [ ] 保存配置时,调用XXL-Job API更新Cron表达式:
  - API端点:`POST /xxl-job-admin/jobinfo/update`
  - 请求参数:
    ```json
    {
      "id": 1001,
      "jobCron": "0 0 2 * * ?",
      "jobStatus": 1
    }
    ```
  - 如果XXL-Job API调用失败,提示:"定时任务配置更新失败,请检查XXL-Job服务状态"

**异常处理**:
- [ ] 配置校验:
  - 执行时间必须在00:00-23:59范围内
  - 邮箱格式校验:使用正则表达式验证邮箱格式
  - 钉钉Webhook校验:必须以`https://oapi.dingtalk.com/`开头
- [ ] 任务执行异常:
  - 数据库连接异常:重试3次,记录ERROR日志,发送告警
  - 周期配置异常:跳过该路线,记录警告日志,继续处理下一条路线
  - 路线锁定失败:记录警告日志,但任务已生成,后续手动修复lock_count
- [ ] 告警通知异常:
  - 邮件发送失败:记录警告日志,不影响任务执行
  - 钉钉推送失败:记录警告日志,不影响任务执行

**技术说明**:
- **配置存储**:sys_config表
- **定时任务框架**:XXL-Job 2.4.0+
- **Cron表达式生成**:后端根据小时和分钟自动生成`0 {minute} {hour} * * ?`格式
- **XXL-Job集成**:
  - 引入依赖:`com.xuxueli:xxl-job-core:2.4.0`
  - 实现`IJobHandler`接口
  - 配置执行器:`xxl.job.executor.appname=inspection-task-executor`
- **告警通知**:
  - 邮件:使用Spring Mail发送
  - 钉钉:调用钉钉机器人Webhook API

**REST API接口**:
- `GET /api/system/task-config`:查询定时任务配置
- `POST /api/system/task-config`:保存定时任务配置
- `POST /api/inspection-task/trigger-once`:手动触发任务生成
- `GET /api/inspection-task/execution-history`:查询执行历史

**UI交互说明**:
- **配置页面布局**:
  - 面包屑导航:系统设置 > 定时任务配置
  - 页面分为两个区域:自动任务生成配置(上)、执行历史(下)
- **自动任务生成配置区域**:
  - 使用Card组件包裹
  - 表单布局:标签宽度150px,输入框宽度300px
  - 启用开关:Element Plus Switch组件,开启时显示蓝色
  - 执行时间:Element Plus TimePicker组件,format="HH:mm"
  - Cron表达式:只读文本框,灰色背景,显示自动生成的Cron
  - 执行策略:Element Plus Select组件,下拉选项带描述
  - 冲突检测:Element Plus Checkbox组件
  - 告警配置:使用Collapse折叠面板,默认折叠,点击展开显示邮件和钉钉配置
- **执行历史区域**:
  - 使用Table组件,斑马纹样式
  - 状态Tag颜色:成功=绿色,失败=红色,部分成功=橙色
  - 查看日志按钮:蓝色文字链接
  - 分页器:显示最近50条记录,每页10条
- **立即执行一次按钮**:
  - 橙色按钮,图标为播放三角形
  - 点击后显示MessageBox确认对话框
  - 执行过程中显示Loading动画
- **保存成功提示**:
  - 使用Message组件,Success类型
  - 文字:"配置保存成功,定时任务已更新"

---

### Story 3.6: 任务列表查看与导出

**作为** 部门管理员
**我想要** 查看和导出巡检任务列表
**以便** 了解任务执行情况,支持离线查看和数据分析

**验收标准**:

**任务列表查询**:
- [ ] 巡检任务管理页面显示任务列表,包含以下字段:
  - 序号、部门、路线名称、任务日期、周期类型、周期名称、时段名称、巡检点数量、任务状态、创建时间、操作按钮
- [ ] 默认展示当天任务:
  - 页面加载时,自动筛选task_date = 当前日期的任务
  - 列表上方显示提示:"当前显示今天(YYYY-MM-DD)的任务,共X条"
- [ ] 支持筛选条件:
  - **任务日期范围**(必填):日期范围选择器,默认为当天
    - 如果未选择日期范围,使用当天作为默认值
    - 最多支持跨度90天,超过则提示:"日期范围不能超过90天"
  - **所属部门**(选填):部门树形选择器,单选
  - **巡检路线**(选填):路线下拉单选,数据来源为选中部门下的所有路线
  - **任务状态**(选填):下拉单选,数据来源为数据字典`task_status`(未开始、进行中、已完成)
  - **周期类型**(选填):下拉单选,数据来源为数据字典`inspection_cycle_type`
- [ ] 点击"查询"按钮后刷新列表,点击"重置"按钮后恢复默认值(当天任务)

**任务详情展示**:
- [ ] 列表支持展开行,点击某条任务的展开按钮后,显示巡检点列表:
  - 展开区域包含表格:序号、巡检点编号、巡检点名称、卡编号、设备类型、是否强制拍照
  - 巡检点按sequence_num升序排序
  - 展开区域底部显示:"该路线共X个巡检点"
- [ ] 点击"查看详情"按钮,跳转到任务详情页面:
  - 页面顶部显示任务基本信息:任务日期、所属部门、路线名称、周期类型、周期名称、时段名称、任务状态、创建时间
  - 页面中部显示周期快照和时段快照:
    - 周期快照:以JSON格式展示或表格展示(周期类型、周期配置、生效日期、失效日期)
    - 时段快照:以表格展示(时段名称、开始时间、结束时间、是否跨天)
  - 页面下部显示巡检点列表(同展开行,但可编辑,如调整顺序、强制拍照)
  - 页面底部操作按钮:返回列表、删除任务(红色)

**任务状态显示**:
- [ ] 任务状态列使用Tag组件:
  - **未开始**(NOT_STARTED):灰色Tag,文字"未开始"
  - **进行中**(IN_PROGRESS):蓝色Tag,文字"进行中"
  - **已完成**(COMPLETED):绿色Tag,文字"已完成"
- [ ] 任务状态逻辑:
  - 任务生成时默认状态为NOT_STARTED
  - 移动端APP开始巡检后,状态变更为IN_PROGRESS
  - 移动端APP完成所有巡检点并上传数据后,状态变更为COMPLETED

**时段显示优化**:
- [ ] 时段名称列显示规则:
  - 如果时段定义包含1个时段信息,显示时间范围:如"08:00-12:00"
  - 如果时段定义包含多个时段信息,显示时段数量:如"3个时段"
  - 如果时段信息跨天,时间范围中间显示"-1-":如"16:00-1-00:00"(表示16:00到次日00:00)
- [ ] 鼠标悬停时显示完整时段信息:
  - Tooltip显示所有时段的时间范围:
    ```
    早班:08:00-16:00
    中班:16:00-1-00:00(跨天)
    晚班:00:00-1-08:00(跨天)
    ```

**任务列表分页**:
- [ ] 支持分页显示,默认每页10条
- [ ] 分页器显示:总条数、当前页/总页数、每页显示条数选择器(10/20/50/100)
- [ ] 翻页后保留筛选条件,不重置为默认值

**任务删除功能**:
- [ ] 点击"删除"按钮,二次确认:"确定要删除任务【XXX - YYYY-MM-DD】吗？此操作不可恢复。"
- [ ] 删除时执行软删除:
  - `UPDATE inspection_task SET is_deleted = 1, delete_time = ?, delete_by = ? WHERE task_id = ?`
  - 如果任务状态为NOT_STARTED或IN_PROGRESS,删除时触发路线解锁:`UPDATE inspection_route SET lock_count = lock_count - 1 WHERE route_id = ?`
  - 如果任务状态为COMPLETED,删除时不解锁路线(因为完成时已解锁)
- [ ] 删除成功后,刷新列表,显示成功消息:"任务删除成功"

**任务导出Excel功能**:
- [ ] 列表上方提供"导出Excel"按钮(绿色,位于查询按钮右侧)
- [ ] 点击按钮后,导出当前筛选条件下的所有任务(不分页,全部导出)
- [ ] 导出前确认:
  - 如果任务数量>1000,弹出确认对话框:"当前筛选条件下共有X条任务,导出可能需要较长时间,是否继续？"
  - 如果任务数量<=1000,直接导出
- [ ] Excel文件格式:
  - 文件名:`巡检任务列表_YYYYMMDD_HHmmss.xlsx`
  - 第1行:标题行 - "巡检任务列表"
  - 第2行:导出时间和筛选条件 - "导出时间:[2025-11-02 14:30:15]、任务日期:[2025-11-01至2025-11-10]、部门:[一号车间]"
  - 第3行:空行
  - 第4行:表头 - "序号、部门、路线名称、任务日期、周期类型、周期名称、时段名称、巡检点数量、任务状态、创建时间"
  - 第5行起:任务数据
  - 如果勾选"包含巡检点明细",每条任务下方展开显示巡检点列表:
    - 巡检点列表缩进显示,包含:巡检点编号、巡检点名称、卡编号、设备类型、是否强制拍照
- [ ] 导出进度提示:
  - 导出过程中显示Loading遮罩层,文字:"正在导出Excel,请稍候..."
  - 导出完成后自动下载文件,显示成功消息:"Excel导出成功,共导出X条任务"

**权限控制**:
- [ ] 部门管理员只能查看本部门及下属部门的任务
- [ ] 超级管理员可以查看所有部门的任务
- [ ] 自动过滤租户数据(MyBatis-Flex TenantPlugin自动添加`tenant_id = 当前租户ID`)

**技术说明**:
- **任务表结构**:`inspection_task`
  - **业务字段**:
    - task_id(BIGINT,主键,自增):任务ID
    - tenant_id(BIGINT):租户ID
    - dept_id(BIGINT):所属部门ID
    - route_id(BIGINT,外键→inspection_route.route_id):巡检路线ID
    - cycle_id(BIGINT,外键→inspection_cycle.cycle_id):巡检周期ID
    - period_id(BIGINT,外键→inspection_time_period.period_id):时段定义ID
    - task_date(DATE):任务日期(YYYY-MM-DD)
    - cycle_snapshot(JSON):周期配置快照
    - period_snapshot(JSON):时段配置快照
    - status(VARCHAR(20),默认NOT_STARTED):任务状态(NOT_STARTED/IN_PROGRESS/COMPLETED)
  - **通用字段**:version、create_time、update_time、create_by、update_by、is_deleted、delete_time、delete_by
  - **索引**:
    - 唯一索引:`idx_unique_task(tenant_id, route_id, task_date, is_deleted)`
    - 普通索引:`idx_tenant(tenant_id)`、`idx_dept(dept_id)`、`idx_route(route_id)`、`idx_task_date(task_date)`、`idx_status(status)`
  - **外键约束**:
    - `route_id → inspection_route.route_id`(ON DELETE RESTRICT,禁止删除被任务引用的路线)
    - `cycle_id → inspection_cycle.cycle_id`(ON DELETE RESTRICT,禁止删除被任务引用的周期)
    - `period_id → inspection_time_period.period_id`(ON DELETE RESTRICT,禁止删除被任务引用的时段定义)

**REST API接口**:
- `GET /api/inspection-task`:查询任务列表(支持分页和筛选)
- `GET /api/inspection-task/{id}`:获取任务详情
- `DELETE /api/inspection-task/{id}`:删除任务(软删除,包含解锁逻辑)
- `POST /api/inspection-task/export`:导出任务Excel

**UI交互说明**:
- 任务列表页面:
  - 筛选区域:使用Collapse组件,默认展开,可折叠隐藏
  - 列表使用Table组件,斑马纹样式,支持展开行
  - 任务状态Tag颜色:未开始=灰色、进行中=蓝色、已完成=绿色
  - 操作列按钮:查看详情(蓝色文字链接)、删除(红色图标)
- 任务详情页面:
  - 页面布局:顶部面包屑导航、中部卡片显示任务信息、底部操作按钮
  - 周期快照和时段快照使用JSON Viewer组件或表格展示
  - 巡检点列表使用Table组件,只读模式
- Excel导出:
  - 导出前确认对话框使用MessageBox组件
  - 导出进度使用全屏Loading组件

---

### Story 3.7: 任务提醒推送

**作为** 巡检员
**我想要** 在任务开始前5分钟收到提醒通知
**以便** 及时准备开始巡检,避免遗忘任务或延误执行

**验收标准**:

**提醒时机**:
- [ ] 任务计划开始时间前5分钟推送提醒
  - 计算逻辑:从时段定义的第一个时段信息中获取开始时间(start_time)
  - 示例:时段定义包含3个时段(早班08:00-16:00、中班16:00-00:00、晚班00:00-08:00),第一个时段开始时间为08:00,则提醒时间为07:55
  - 如果开始时间为00:00,提醒时间为前一天23:55
- [ ] 提醒任务使用定时调度实现:
  - 使用XXL-Job定时任务,每分钟执行一次:`0 * * * * ?`
  - 任务逻辑:查询未来5分钟内需要开始的任务,推送提醒通知

**提醒对象**:
- [ ] 提醒对象为该任务分配的巡检员:
  - 查询逻辑:从inspection_task表关联查询分配的巡检员(后续Epic 4会实现任务分配功能)
  - MVP阶段简化:暂不实现任务分配,提醒推送给该部门的所有巡检员
  - Phase 2:支持任务分配后,仅推送给分配的巡检员

**提醒内容**:
- [ ] 推送通知包含以下信息:
  - **通知标题**:"巡检任务提醒"
  - **通知内容**:"路线名称:[一号车间日常巡检]、计划开始时间:[08:00]、任务日期:[2025-11-02]"
  - **通知类型**:TASK_REMINDER
  - **扩展数据**(可选,用于移动端点击跳转):
    ```json
    {
      "task_id": 5001,
      "route_id": 2001,
      "route_name": "一号车间日常巡检",
      "task_date": "2025-11-02",
      "start_time": "08:00",
      "dept_name": "一号车间"
    }
    ```

**推送渠道**:
- [ ] **APP推送**(主渠道):
  - 使用个推(GeTui)或极光推送(JPush)等第三方推送服务
  - 推送到移动端APP,显示为系统通知
  - 点击通知后,APP跳转到任务详情页面
- [ ] **站内消息**(辅助渠道):
  - 在Web管理端和移动端APP的消息中心显示提醒消息
  - 消息列表包含:消息标题、消息内容、发送时间、已读/未读状态
- [ ] **短信提醒**(可选,仅紧急任务):
  - 如果任务标记为"紧急",额外发送短信提醒
  - 短信内容:"【巡检提醒】您有一条巡检任务即将开始,路线:[XXX],计划开始时间:[08:00],请准时执行。"
  - 短信服务使用阿里云短信或腾讯云短信

**推送去重**:
- [ ] 避免重复推送:
  - 推送前检查该任务是否已推送过提醒:查询notification_log表,条件:`task_id = ? AND notification_type = 'TASK_REMINDER'`
  - 如果已推送,跳过该任务,记录日志:"任务[XXX]已推送过提醒,跳过"
  - 如果未推送,执行推送并记录推送日志
- [ ] 推送失败重试:
  - 如果推送失败(如网络异常、推送服务异常),记录失败状态到notification_log表
  - 下次定时任务执行时,重新推送失败的通知(最多重试3次)
  - 重试3次后仍失败,记录ERROR日志并发送告警通知给管理员

**推送日志记录**:
- [ ] 推送日志表:`notification_log`
  - **业务字段**:
    - log_id(BIGINT,主键,自增):日志ID
    - tenant_id(BIGINT):租户ID
    - task_id(BIGINT,外键→inspection_task.task_id):任务ID
    - user_id(BIGINT,外键→sys_user.user_id):接收人用户ID
    - notification_type(VARCHAR(20)):通知类型(TASK_REMINDER/TASK_CHANGE/STOP_INSPECTION等)
    - channel(VARCHAR(20)):推送渠道(APP_PUSH/IN_APP_MESSAGE/SMS)
    - title(VARCHAR(100)):通知标题
    - content(TEXT):通知内容
    - extra_data(JSON):扩展数据
    - status(VARCHAR(20)):推送状态(SUCCESS/FAILED/PENDING)
    - error_message(VARCHAR(500),可空):失败原因
    - retry_count(INT,默认0):重试次数
    - push_time(TIMESTAMP):推送时间
  - **通用字段**:create_time
  - **索引**:
    - 普通索引:`idx_tenant(tenant_id)`、`idx_task(task_id)`、`idx_user(user_id)`、`idx_status(status)`、`idx_push_time(push_time)`

**定时任务配置**:
- [ ] 使用XXL-Job定时任务:
  - **任务名称**:`InspectionTaskReminderJob`
  - **Cron表达式**:`0 * * * * ?`(每分钟执行一次)
  - **执行器**:inspection-task-executor
  - **阻塞处理策略**:单机串行
  - **失败重试次数**:3次
  - **失败告警**:任务失败后发送告警通知给管理员
- [ ] 任务执行逻辑:
  - 查询未来5分钟内需要开始的任务:
    ```sql
    SELECT t.*, p.period_info_json
    FROM inspection_task t
    JOIN inspection_time_period p ON t.period_id = p.period_id
    WHERE t.status = 'NOT_STARTED'
    AND t.is_deleted = 0
    AND t.task_date = CURDATE()
    AND TIMESTAMPDIFF(MINUTE, NOW(), CONCAT(t.task_date, ' ', JSON_EXTRACT(p.period_info_json, '$[0].start_time'))) = 5
    ```
  - 对每条任务,查询分配的巡检员(MVP阶段查询部门下的所有巡检员)
  - 构建推送通知内容,调用推送服务API
  - 记录推送日志到notification_log表

**推送服务集成**:
- [ ] **个推(GeTui)集成**(推荐):
  - 引入个推SDK:`com.getui:gexin-push`
  - 配置个推AppID、AppKey、MasterSecret
  - 推送方法:
    ```java
    public void pushTaskReminder(Long taskId, List<Long> userIds, String title, String content, JSONObject extraData) {
        // 构建推送消息
        // 调用个推API
        // 记录推送日志
    }
    ```
- [ ] **站内消息实现**:
  - 插入记录到notification_log表,channel='IN_APP_MESSAGE'
  - Web管理端和移动端APP查询该用户的未读消息并显示

**异常处理**:
- [ ] 推送服务异常:捕获异常,记录ERROR日志,标记推送状态为FAILED,等待重试
- [ ] 时段配置异常(如period_info_json格式错误):跳过该任务,记录警告日志
- [ ] 用户不存在:跳过该用户,记录警告日志:"用户[XXX]不存在,跳过推送"

**技术说明**:
- **推送服务**:个推(GeTui)或极光推送(JPush)
- **短信服务**:阿里云短信或腾讯云短信(可选)
- **定时任务**:XXL-Job
- **推送延迟要求**:≤10秒(P95)
- **推送成功率要求**:≥99%(标准模式),≥98%(信创模式)

**REST API接口**:
- `POST /api/notification/push`:手动推送通知(管理员工具,仅用于测试)
- `GET /api/notification/log`:查询推送日志(支持分页和筛选)

**UI交互说明**(消息中心):
- 消息列表:
  - 显示字段:消息标题、消息内容摘要(最多50字)、发送时间、已读/未读状态
  - 未读消息显示红色圆点徽章
  - 点击消息后标记为已读,展开显示完整内容
  - 支持全部标记为已读、删除消息
- 推送日志页面(管理员):
  - 显示字段:任务日期、路线名称、接收人、推送渠道、推送状态、推送时间、失败原因
  - 支持筛选:推送日期范围、推送状态、推送渠道
  - 支持重新推送:选中失败的推送记录,点击"重新推送"按钮,立即执行推送

---

**Epic 3 用户故事总结**:
- 7个用户故事(Story 3.1-3.7),涵盖FR13-FR20的所有功能需求
- 建立完整的巡检路线管理和任务生成能力:路线配置、点位绑定、配置锁定、手动/定时任务生成、任务查看导出、任务提醒推送
- 为Epic 4(移动端离线巡检)提供任务数据基础

---

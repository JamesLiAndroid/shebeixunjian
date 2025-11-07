# 设备巡检管理系统 PRD续篇5 (Epic 6: 推送通知与运维管理)

**文档版本**: 1.0
**创建日期**: 2025-11-04
**说明**: 本文档为prd4.md的续篇，包含Epic 6的用户故事(Story 6.1-6.4)

---

## Epic 6: 推送通知与运维管理 (Push Notification & Operations Management)

**Epic目标**: 建立完整的系统运维管理能力，包括停检管理、推送通知配置、消息推送、存储配额管理，确保系统在SaaS和私有化模式下的稳定运行和成本可控。

**覆盖功能需求**: FR21(停检管理)、FR22(停检任务过滤)、FR27(推送配置)、FR28(推送消息管理)、FR29(自动推送)、FR45(存储配额管理)

---

### Story 6.1: 停检管理

**作为** 部门管理员
**我想要** 配置停检路线或停检点位，设置停检时间范围和停检原因
**以便** 在设备检修、天气原因等情况下临时停止巡检任务，避免生成无效任务和影响考核

**验收标准**:

**停检管理入口**:
- [ ] 在系统管理菜单中添加"停检管理"菜单项
- [ ] 点击进入停检管理页面，URL:`/system/inspection-suspend`
- [ ] 页面顶部显示面包屑导航:"系统管理 > 停检管理"

**停检配置列表**:
- [ ] 停检配置列表显示所有停检记录，包含以下字段:
  - 序号、停检对象类型、停检对象、所属部门、停检起始时间、停检截止时间、停检原因、创建人、创建时间、状态、操作按钮
- [ ] 列表字段详细说明:
  - **停检对象类型**(VARCHAR(20)):显示"路线"或"点位"
  - **停检对象**(VARCHAR(200)):
    - 路线停检:显示路线名称
    - 点位停检:显示点位编号+点位名称,格式:"P001 - 1号变压器"
  - **所属部门**(VARCHAR(100)):显示停检对象所属部门名称
  - **停检起始时间**(TIMESTAMP):显示停检开始时间,格式:YYYY-MM-DD HH:mm:ss
  - **停检截止时间**(TIMESTAMP):显示停检结束时间,格式:YYYY-MM-DD HH:mm:ss
  - **停检原因**(VARCHAR(200)):显示停检原因(如"设备检修"、"恶劣天气"、"其他原因")
  - **创建人**(VARCHAR(100)):显示创建停检配置的管理员姓名
  - **创建时间**(TIMESTAMP):显示停检配置创建时间,格式:YYYY-MM-DD HH:mm:ss
  - **状态**(VARCHAR(20)):显示停检状态标签
    - 未生效(PENDING):灰色标签(当前时间<停检起始时间)
    - 停检中(ACTIVE):红色标签(停检起始时间≤当前时间≤停检截止时间)
    - 已过期(EXPIRED):灰色标签(当前时间>停检截止时间)
  - **操作按钮**:编辑、删除

**停检配置筛选**:
- [ ] 支持多条件组合查询:
  - **停检对象类型**(选填):下拉单选(路线/点位)
  - **所属部门**(选填):部门树形选择器,单选
  - **停检状态**(选填):下拉多选(未生效/停检中/已过期)
  - **停检时间范围**(选填):日期时间范围选择器
  - **关键词**(选填):支持停检对象、停检原因模糊搜索
- [ ] 筛选条件交互:
  - 点击"查询"按钮后刷新列表
  - 点击"重置"按钮后清空所有筛选条件

**新增停检配置**:
- [ ] 列表页面顶部提供"新增停检"按钮
- [ ] 点击按钮,弹出新增停检对话框,包含以下字段:
  - **停检对象类型**(必填):单选(路线/点位)
  - **选择停检路线**(条件必填):路线下拉选择器,单选
    - 仅在停检对象类型为"路线"时显示
    - 下拉选项显示:路线名称+所属部门
    - 支持路线名称模糊搜索
  - **选择停检点位**(条件必填):点位下拉选择器,支持多选
    - 仅在停检对象类型为"点位"时显示
    - 下拉选项显示:点位编号+点位名称+所属路线
    - 支持点位编号、点位名称模糊搜索
    - 可批量选择同一路线的多个点位
  - **停检起始时间**(必填):日期时间选择器,精确到秒
    - 默认值:当前时间
    - 不能早于当前时间(避免设置过去的停检)
  - **停检截止时间**(必填):日期时间选择器,精确到秒
    - 默认值:停检起始时间+24小时
    - 必须晚于停检起始时间
  - **停检原因**(必填):下拉单选+文本输入
    - 下拉选项:设备检修、恶劣天气、安全隐患、其他原因
    - 如果选择"其他原因",显示文本输入框填写详细原因
    - 最多200个字符
- [ ] 对话框底部显示操作按钮:"取消"、"确定"
- [ ] 点击"确定"按钮:
  - 校验必填字段
  - 校验时间范围逻辑(截止时间>起始时间)
  - 提交数据到后端
  - 成功后关闭对话框,刷新列表,显示成功提示:"停检配置已创建"

**编辑停检配置**:
- [ ] 点击列表操作列的"编辑"按钮,弹出编辑停检对话框
- [ ] 对话框字段与新增对话框相同,预填当前配置数据
- [ ] 停检对象类型和停检对象不可修改(仅可修改时间和原因)
- [ ] 点击"确定"按钮:
  - 校验必填字段和时间范围
  - 提交更新数据到后端
  - 成功后关闭对话框,刷新列表,显示成功提示:"停检配置已更新"

**删除停检配置**:
- [ ] 点击列表操作列的"删除"按钮,弹出确认对话框
- [ ] 确认对话框显示:"确定要删除该停检配置吗?删除后将立即恢复相关路线/点位的巡检任务生成。"
- [ ] 点击"确定"按钮:
  - 提交删除请求到后端
  - 成功后刷新列表,显示成功提示:"停检配置已删除"

**停检配置列表展示**:
- [ ] 支持分页显示:
  - 默认每页显示20条记录
  - 支持切换为10条、20条、50条、100条
- [ ] 列表排序:
  - 默认按创建时间降序排列(最新的配置在最上方)
  - 支持按停检起始时间、停检截止时间排序
- [ ] 列表样式:
  - 使用斑马纹样式
  - 状态标签使用不同颜色区分(未生效:灰色、停检中:红色、已过期:灰色)
  - 停检中的记录行背景色高亮显示(浅红色)

**停检策略说明**:
- [ ] 停检期间的任务处理策略:
  - **未生成任务**(停检生效前未生成的任务):
    - 策略:不生成任务
    - 理由:停检的业务本质是"这段时间不需要巡检",不应产生无用任务记录
    - 优点:移动端任务列表清爽,节省存储空间和同步流量,符合业务逻辑
  - **已生成任务**(停检生效前已生成的任务):
    - 策略:标记任务为"已取消"状态
    - 移动端:任务列表显示"已取消"标签+停检原因,无法执行巡检
    - 记录保留:保留任务记录便于追溯,但标记为取消状态
  - **停检记录追溯**:通过停检配置表(`inspection_suspend`)记录停检历史,满足审计和合规性要求

**停检任务过滤(FR22)**:
- [ ] 后端定时任务生成巡检任务时,自动过滤停检路线和点位:
  - 查询当前时间范围内生效的停检配置(停检起始时间≤任务计划时间≤停检截止时间)
  - **路线停检**:如果路线处于停检中,不生成该路线的任务
  - **点位停检**:如果点位处于停检中,生成任务时排除该点位
    - 如果路线的所有点位都停检,则不生成任务
    - 如果路线的部分点位停检,生成任务但排除停检点位
- [ ] 后端在停检配置创建/生效时,处理已生成任务:
  - 查询停检时间范围内已生成的任务(状态为"待开始")
  - 将这些任务标记为"已取消"状态(`status=CANCELLED`)
  - 记录取消原因:`cancel_reason="停检:{停检原因}"`
  - 推送通知给巡检员:"任务已取消:【{路线名称}】因{停检原因}已设置停检,该任务已取消。"
- [ ] 移动端同步任务时:
  - API返回任务时,包含任务状态和取消原因
  - APP显示已取消任务:
    - 任务卡片显示灰色+删除线
    - 任务状态标签:"已取消"(红色)
    - 显示取消原因
    - 无法点击执行巡检

**停检影响统计**:
- [ ] 停检配置创建后,后端自动计算停检影响统计:
  - **影响任务周期数**(affected_task_count):
    - 计算逻辑:根据停检时间范围和路线的巡检周期配置,计算本应生成但因停检未生成的任务数量
    - 示例:某路线设置"每日一次",停检时间为2025-11-05至2025-11-10(6天),则影响任务周期数=6
    - 如果是点位停检,影响周期数=该点位所在路线在停检期间的任务周期数
  - **已取消任务数**(cancelled_task_count):
    - 计算逻辑:停检生效时,查询停检时间范围内已生成但未开始的任务数量
    - 这些任务将被标记为"已取消"状态
  - **影响统计更新**:
    - 停检配置创建时:计算初始影响统计
    - 停检配置编辑时:重新计算影响统计
    - 停检过期后:统计数据不再变化,作为历史记录保留
- [ ] 停检配置列表显示影响统计:
  - 在列表中增加"影响任务数"列,显示:已取消X个+未生成Y个
  - 悬停显示详细说明

**停检历史查询**:
- [ ] 在巡检路线详情页面,增加"停检历史"tab标签页:
  - 显示该路线的所有停检记录(包括已过期的)
  - 列表字段:停检起始时间、停检截止时间、停检时长、停检原因、影响任务数、创建人、状态
  - 支持按时间范围筛选
- [ ] 在巡检点位详情页面,增加"停检历史"tab标签页:
  - 显示该点位的所有停检记录
  - 列表字段与路线停检历史相同
- [ ] 在巡检记录统计报表页面,增加"停检影响分析"模块:
  - **停检影响统计卡片**:
    - 本月停检次数:X次
    - 本月停检时长:Y天
    - 本月影响任务数:Z个
    - 本月停检率:停检时长/应巡检时长×100%
  - **停检原因分布图表**:
    - 图表类型:饼图(Pie Chart)
    - 图表数据:各停检原因的数量和占比
    - 示例:设备检修40%、恶劣天气30%、安全隐患20%、其他10%
  - **停检趋势图表**:
    - 图表类型:折线图(Line Chart)
    - 图表数据:最近12个月的每月停检次数和停检时长
    - 横轴:月份,纵轴:停检次数/停检天数

**停检通知推送**:
- [ ] 创建停检配置后,自动推送通知给受影响的巡检员:
  - 通知标题:"停检通知"
  - 通知内容:"【{路线名称/点位名称}】已设置停检,停检时间:{起始时间}至{截止时间},停检原因:{原因}。该时间段内相关巡检任务将不再生成,已生成的{X}个任务已取消。"
  - 推送对象:该路线或点位所在路线的所有巡检员
  - 推送优先级:重要
- [ ] 删除停检配置后,推送恢复通知:
  - 通知标题:"停检解除通知"
  - 通知内容:"【{路线名称/点位名称}】停检已解除,巡检任务将恢复生成。"
  - 推送对象:该路线或点位所在路线的所有巡检员
- [ ] 移动端APP停检提示:
  - 在任务列表页面顶部,如果当前有生效的停检,显示提示横幅:
    - "当前有{X}条路线/{Y}个点位处于停检中,点击查看详情"
    - 点击横幅,跳转到停检列表页面
  - 停检列表页面(APP端):
    - 显示当前租户的所有生效停检配置
    - 列表字段:停检对象、停检原因、停检截止时间
    - 仅查看,不可编辑

**权限控制**:
- [ ] 部门管理员只能创建/编辑/删除本部门及下属部门的停检配置
- [ ] 超级管理员可以创建/编辑/删除所有部门的停检配置
- [ ] 如果尝试操作无权限的配置,显示403错误提示

**技术说明**:
- **停检配置表结构**:`inspection_suspend`
  - **业务字段**:
    - suspend_id(BIGINT,主键,自增):停检配置ID
    - suspend_type(VARCHAR(20)):停检对象类型(ROUTE=路线,POINT=点位)
    - route_id(BIGINT,外键→inspection_route.route_id):路线ID(路线停检时填写)
    - point_id(BIGINT,外键→inspection_point.point_id):点位ID(点位停检时填写)
    - dept_id(BIGINT,外键→dept.dept_id):所属部门ID
    - start_time(TIMESTAMP):停检起始时间
    - end_time(TIMESTAMP):停检截止时间
    - suspend_reason(VARCHAR(200)):停检原因
    - status(VARCHAR(20)):停检状态(PENDING=未生效,ACTIVE=停检中,EXPIRED=已过期)
    - affected_task_count(INT):影响任务周期数(本应生成但未生成的任务数)
    - cancelled_task_count(INT):已取消任务数(停检生效前已生成的任务数)
    - suspend_duration_hours(DECIMAL(10,2)):停检时长(小时)
    - creator_id(BIGINT,外键→user.user_id):创建人ID
    - creator_name(VARCHAR(100)):创建人姓名(冗余字段)
  - **通用字段**:tenant_id(BIGINT)、create_time(TIMESTAMP)、update_time(TIMESTAMP)
  - **索引**:
    - 普通索引:`idx_tenant(tenant_id)`、`idx_route(route_id)`、`idx_point(point_id)`、`idx_dept(dept_id)`
    - 组合索引:`idx_time_status(start_time, end_time, status)`(优化停检查询)
  - **外键约束**:
    - `route_id → inspection_route.route_id`(ON DELETE CASCADE,路线删除时级联删除停检配置)
    - `point_id → inspection_point.point_id`(ON DELETE CASCADE,点位删除时级联删除停检配置)
    - `dept_id → dept.dept_id`(ON DELETE CASCADE,部门删除时级联删除停检配置)

- **停检状态自动更新**:
  - 定时任务(每分钟执行一次):
    - 更新未生效→停检中:`UPDATE inspection_suspend SET status='ACTIVE' WHERE status='PENDING' AND start_time<=NOW()`
    - 更新停检中→已过期:`UPDATE inspection_suspend SET status='EXPIRED' WHERE status='ACTIVE' AND end_time<=NOW()`

- **巡检任务表增加字段**:`inspection_task`
  - 新增字段:
    - cancel_reason(VARCHAR(200)):任务取消原因(任务状态为CANCELLED时填写)
  - 任务状态枚举增加:CANCELLED(已取消)

**REST API接口**:
- `GET /api/inspection-suspend`:查询停检配置列表
  - 请求参数:
    ```json
    {
      "suspend_type": "ROUTE",
      "dept_id": 1001,
      "status_list": ["ACTIVE"],
      "start_time": "2025-11-01 00:00:00",
      "end_time": "2025-11-30 23:59:59",
      "keyword": "变压器",
      "page": 1,
      "page_size": 20
    }
    ```
  - 响应结果:
    ```json
    {
      "total": 35,
      "page": 1,
      "page_size": 20,
      "records": [
        {
          "suspend_id": 1001,
          "suspend_type": "ROUTE",
          "route_id": 2001,
          "route_name": "一号车间日常巡检",
          "dept_name": "一号车间",
          "start_time": "2025-11-05 08:00:00",
          "end_time": "2025-11-05 18:00:00",
          "suspend_reason": "设备检修",
          "status": "ACTIVE",
          "affected_task_count": 3,
          "cancelled_task_count": 1,
          "suspend_duration_hours": 10.0,
          "creator_name": "张三",
          "create_time": "2025-11-04 15:30:00"
        },
        ...
      ]
    }
    ```

- `POST /api/inspection-suspend`:创建停检配置
  - 请求参数:
    ```json
    {
      "suspend_type": "POINT",
      "point_ids": [3001, 3002, 3003],
      "start_time": "2025-11-05 08:00:00",
      "end_time": "2025-11-05 18:00:00",
      "suspend_reason": "设备检修"
    }
    ```
  - 响应结果:
    ```json
    {
      "suspend_ids": [1001, 1002, 1003],
      "message": "停检配置已创建"
    }
    ```

- `PUT /api/inspection-suspend/{id}`:更新停检配置
  - 请求参数:
    ```json
    {
      "start_time": "2025-11-05 09:00:00",
      "end_time": "2025-11-05 17:00:00",
      "suspend_reason": "设备检修延期"
    }
    ```
  - 响应结果:
    ```json
    {
      "message": "停检配置已更新"
    }
    ```

- `DELETE /api/inspection-suspend/{id}`:删除停检配置
  - 响应结果:
    ```json
    {
      "message": "停检配置已删除"
    }
    ```

- `GET /api/inspection-suspend/check`:检查停检状态(用于任务生成)
  - 请求参数:
    ```json
    {
      "route_id": 2001,
      "point_ids": [3001, 3002, 3003],
      "check_time": "2025-11-05 10:00:00"
    }
    ```
  - 响应结果:
    ```json
    {
      "is_route_suspended": true,
      "route_suspend_reason": "设备检修",
      "suspended_points": [
        {
          "point_id": 3001,
          "suspend_reason": "恶劣天气"
        }
      ]
    }
    ```

- `GET /api/inspection-suspend/history`:查询停检历史(用于路线/点位详情页面)
  - 请求参数:
    ```json
    {
      "route_id": 2001,
      "point_id": 3001,
      "start_date": "2025-01-01",
      "end_date": "2025-12-31",
      "page": 1,
      "page_size": 20
    }
    ```
  - 响应结果:
    ```json
    {
      "total": 12,
      "records": [
        {
          "suspend_id": 1001,
          "start_time": "2025-11-05 08:00:00",
          "end_time": "2025-11-05 18:00:00",
          "suspend_duration_hours": 10.0,
          "suspend_reason": "设备检修",
          "affected_task_count": 3,
          "cancelled_task_count": 1,
          "creator_name": "张三",
          "status": "EXPIRED"
        },
        ...
      ]
    }
    ```

- `GET /api/inspection-suspend/statistics`:获取停检影响分析统计(用于统计报表页面)
  - 请求参数:
    ```json
    {
      "start_date": "2025-11-01",
      "end_date": "2025-11-30",
      "dept_id": 1001
    }
    ```
  - 响应结果:
    ```json
    {
      "suspend_count": 25,
      "suspend_duration_days": 15.5,
      "affected_task_count": 78,
      "cancelled_task_count": 12,
      "suspend_rate": 5.2,
      "reason_distribution": [
        {"reason": "设备检修", "count": 10, "percentage": 40.0},
        {"reason": "恶劣天气", "count": 8, "percentage": 32.0},
        {"reason": "安全隐患", "count": 5, "percentage": 20.0},
        {"reason": "其他原因", "count": 2, "percentage": 8.0}
      ]
    }
    ```

- `GET /api/inspection-suspend/trend`:获取停检趋势(用于统计报表页面)
  - 请求参数:
    ```json
    {
      "start_date": "2025-01-01",
      "end_date": "2025-12-31",
      "dept_id": 1001
    }
    ```
  - 响应结果:
    ```json
    {
      "trend": [
        {"month": "2025-01", "suspend_count": 5, "suspend_duration_days": 3.5},
        {"month": "2025-02", "suspend_count": 3, "suspend_duration_days": 2.0},
        ...
        {"month": "2025-11", "suspend_count": 8, "suspend_duration_days": 4.2}
      ]
    }
    ```

- `GET /api/mobile/inspection-suspend/active`:移动端查询当前生效的停检(用于APP停检提示)
  - 请求参数:无
  - 响应结果:
    ```json
    {
      "suspend_count": 3,
      "suspends": [
        {
          "suspend_id": 1001,
          "suspend_type": "ROUTE",
          "object_name": "一号车间日常巡检",
          "suspend_reason": "设备检修",
          "end_time": "2025-11-05 18:00:00"
        },
        {
          "suspend_id": 1002,
          "suspend_type": "POINT",
          "object_name": "P001 - 1号变压器",
          "suspend_reason": "恶劣天气",
          "end_time": "2025-11-05 20:00:00"
        },
        ...
      ]
    }
    ```

**UI交互说明**:
- **停检配置列表**:
  - 使用Element Plus的Table组件
  - 状态标签:使用Tag组件,不同状态不同颜色
  - 停检中的记录行背景色:#FFF5F5(浅红色)
- **新增/编辑对话框**:
  - 对话框宽度:600px,高度:500px
  - 停检对象类型:使用Radio组件
  - 路线/点位选择器:使用Select组件,支持搜索和多选
  - 时间选择器:使用DateTimePicker组件,format="YYYY-MM-DD HH:mm:ss"
  - 停检原因:使用Select+Input组件组合
- **删除确认对话框**:
  - 使用MessageBox.confirm
  - 确认按钮:红色
  - 取消按钮:灰色

---
### Story 6.2: APP推送配置管理

**作为** 系统管理员
**我想要** 配置APP推送服务,支持标准模式和信创模式两种推送方式
**以便** 在SaaS和私有化部署环境中都能实现可靠的消息推送功能

**验收标准**:

**推送配置入口**:
- [ ] 在系统管理菜单中添加"推送配置"菜单项
- [ ] 点击进入推送配置页面,URL:`/system/push-config`
- [ ] 页面顶部显示面包屑导航:"系统管理 > 推送配置"

**推送模式选择**:
- [ ] 推送配置页面顶部显示推送模式切换区域:
  - **标准模式**(单选):适用于SaaS/互联网环境
    - 说明文字:"使用第三方推送服务(个推或极光推送),适用于SaaS部署,无需自建推送服务器"
  - **信创模式**(单选):适用于私有化/离线环境
    - 说明文字:"使用独立推送服务器(基于MQTT),适用于私有化部署,支持完全离线运行"
- [ ] 切换模式后,显示对应模式的配置表单

**标准模式配置表单**:
- [ ] 标准模式下显示以下配置字段:
  - **推送服务商**(必填):单选(个推/极光推送)
    - 默认值:个推
  - **AppKey**(必填):文本输入框
    - 说明:"在推送服务商平台创建应用后获得的AppKey"
    - 最多100个字符
  - **AppSecret**(必填):密码输入框
    - 说明:"在推送服务商平台创建应用后获得的AppSecret"
    - 最多100个字符
    - 输入时显示为*号,支持显示/隐藏切换
  - **MasterSecret**(必填):密码输入框(仅极光推送需要)
    - 条件显示:仅当推送服务商选择"极光推送"时显示
    - 最多100个字符
  - **测试推送**(可选):按钮
    - 点击后发送测试推送消息到指定设备
    - 输入设备ClientId或RegistrationId
    - 显示推送结果(成功/失败+错误信息)
- [ ] 表单底部显示操作按钮:"保存配置"、"测试连接"

**信创模式配置表单**:
- [ ] 信创模式下显示以下配置字段:
  - **推送服务器地址**(必填):文本输入框
    - 说明:"MQTT推送服务器地址,格式:tcp://ip:port或ssl://ip:port"
    - 默认值:tcp://localhost:1883
    - 最多200个字符
  - **MQTT用户名**(选填):文本输入框
    - 说明:"MQTT服务器认证用户名(如果MQTT服务器开启了认证)"
    - 最多100个字符
  - **MQTT密码**(选填):密码输入框
    - 说明:"MQTT服务器认证密码"
    - 最多100个字符
    - 输入时显示为*号,支持显示/隐藏切换
  - **MQTT主题前缀**(必填):文本输入框
    - 说明:"推送消息的主题前缀,格式:inspection/push/"
    - 默认值:inspection/push/
    - 最多50个字符
  - **连接超时时间**(必填):数字输入框
    - 说明:"MQTT连接超时时间(秒)"
    - 默认值:10
    - 范围:5-60秒
  - **心跳间隔**(必填):数字输入框
    - 说明:"MQTT心跳间隔(秒)"
    - 默认值:60
    - 范围:30-300秒
  - **测试连接**(可选):按钮
    - 点击后测试MQTT服务器连接
    - 显示连接结果(成功/失败+错误信息)
- [ ] 表单底部显示操作按钮:"保存配置"、"测试连接"

**保存推送配置**:
- [ ] 点击"保存配置"按钮:
  - 校验必填字段
  - 校验字段格式(服务器地址、主题前缀等)
  - 提交配置数据到后端
  - 成功后显示成功提示:"推送配置已保存"
  - 失败后显示错误提示

**测试推送连接**:
- [ ] 点击"测试连接"按钮:
  - 标准模式:调用推送服务商API测试连接
  - 信创模式:测试MQTT服务器连接
  - 显示测试结果对话框:
    - 成功:"推送服务连接成功,配置正确"
    - 失败:"推送服务连接失败,错误信息:XXX"

**推送配置状态显示**:
- [ ] 推送配置页面顶部显示当前配置状态卡片:
  - **推送模式**:标准模式/信创模式
  - **配置状态**:已配置/未配置
  - **最后更新时间**:YYYY-MM-DD HH:mm:ss
  - **最后测试时间**:YYYY-MM-DD HH:mm:ss
  - **测试结果**:成功(绿色)/失败(红色)

**信创模式推送服务器部署说明**:
- [ ] 推送配置页面底部显示信创模式部署说明折叠面板:
  - 标题:"信创模式推送服务器部署说明"
  - 内容:
    - 推送服务器技术选型:基于Mosquitto MQTT Broker
    - 部署方式:Docker Compose一键部署
    - 部署命令:
      ```bash
      cd deploy/mqtt
      docker-compose up -d
      ```
    - 配置文件:mosquitto.conf
    - 端口说明:1883(TCP)、8883(SSL)
    - 客户端接入:APP使用MQTT客户端订阅主题`inspection/push/{user_id}`
    - 服务端推送:后端使用MQTT客户端发布消息到主题

**权限控制**:
- [ ] 仅超级管理员可以访问推送配置页面
- [ ] 部门管理员无权访问,访问时显示403错误提示

**技术说明**:
- **推送配置表结构**:`system_push_config`
  - **业务字段**:
    - config_id(BIGINT,主键,自增):配置ID
    - push_mode(VARCHAR(20)):推送模式(STANDARD=标准模式,INFOMAX=信创模式)
    - push_provider(VARCHAR(20)):推送服务商(GETUI=个推,JPUSH=极光推送),仅标准模式
    - app_key(VARCHAR(100)):AppKey,仅标准模式
    - app_secret(VARCHAR(100)):AppSecret(加密存储),仅标准模式
    - master_secret(VARCHAR(100)):MasterSecret(加密存储),仅标准模式+极光推送
    - mqtt_server_url(VARCHAR(200)):MQTT服务器地址,仅信创模式
    - mqtt_username(VARCHAR(100)):MQTT用户名,仅信创模式
    - mqtt_password(VARCHAR(100)):MQTT密码(加密存储),仅信创模式
    - mqtt_topic_prefix(VARCHAR(50)):MQTT主题前缀,仅信创模式
    - mqtt_timeout(INT):MQTT连接超时时间(秒),仅信创模式
    - mqtt_keepalive(INT):MQTT心跳间隔(秒),仅信创模式
    - config_status(VARCHAR(20)):配置状态(CONFIGURED=已配置,NOT_CONFIGURED=未配置)
    - last_test_time(TIMESTAMP):最后测试时间
    - last_test_result(VARCHAR(20)):最后测试结果(SUCCESS=成功,FAILED=失败)
  - **通用字段**:tenant_id(BIGINT)、create_time(TIMESTAMP)、update_time(TIMESTAMP)
  - **索引**:
    - 普通索引:`idx_tenant(tenant_id)`
  - **唯一约束**:
    - `uk_tenant_mode(tenant_id, push_mode)`(每个租户每种模式仅一条配置)

- **敏感信息加密**:
  - AppSecret、MasterSecret、MQTT密码使用AES-256加密存储
  - 加密密钥从环境变量读取:`PUSH_CONFIG_ENCRYPT_KEY`
  - 解密逻辑在后端Service层,前端不可见明文

**REST API接口**:
- `GET /api/system/push-config`:获取推送配置
  - 请求参数:无
  - 响应结果:
    ```json
    {
      "push_mode": "STANDARD",
      "push_provider": "GETUI",
      "app_key": "xxxxxxxxxxxxxx",
      "app_secret": "******",
      "config_status": "CONFIGURED",
      "last_test_time": "2025-11-04 15:30:00",
      "last_test_result": "SUCCESS"
    }
    ```

- `POST /api/system/push-config`:保存推送配置
  - 请求参数(标准模式):
    ```json
    {
      "push_mode": "STANDARD",
      "push_provider": "GETUI",
      "app_key": "xxxxxxxxxxxxxx",
      "app_secret": "xxxxxxxxxxxxxx"
    }
    ```
  - 请求参数(信创模式):
    ```json
    {
      "push_mode": "INFOMAX",
      "mqtt_server_url": "tcp://192.168.1.100:1883",
      "mqtt_username": "admin",
      "mqtt_password": "password",
      "mqtt_topic_prefix": "inspection/push/",
      "mqtt_timeout": 10,
      "mqtt_keepalive": 60
    }
    ```
  - 响应结果:
    ```json
    {
      "message": "推送配置已保存"
    }
    ```

- `POST /api/system/push-config/test`:测试推送连接
  - 请求参数:无(使用当前保存的配置)
  - 响应结果:
    ```json
    {
      "test_result": "SUCCESS",
      "message": "推送服务连接成功",
      "test_time": "2025-11-04 15:35:00"
    }
    ```

**UI交互说明**:
- **推送模式切换**:
  - 使用Element Plus的Radio组件,水平排列
  - 切换时显示确认对话框:"切换推送模式将清空当前配置,是否继续?"
- **配置表单**:
  - 使用Element Plus的Form组件
  - 密码输入框:使用Input组件,type="password",支持显示/隐藏图标
  - 测试连接按钮:使用Button组件,loading状态显示"测试中..."
- **配置状态卡片**:
  - 使用Card组件,背景色浅蓝色
  - 测试结果:成功显示绿色图标✅,失败显示红色图标❌
- **部署说明折叠面板**:
  - 使用Collapse组件
  - 代码块:使用code标签,支持复制按钮

---
### Story 6.3: 推送消息管理

**作为** 部门管理员
**我想要** 发送推送消息到指定部门或巡检员,以及系统自动推送任务提醒和通知
**以便** 及时通知巡检员执行任务,告知重要变更和系统通知

**验收标准**:

**推送消息管理入口**:
- [ ] 在系统管理菜单中添加"推送消息"菜单项
- [ ] 点击进入推送消息管理页面,URL:`/system/push-message`
- [ ] 页面顶部显示面包屑导航:"系统管理 > 推送消息"

**推送消息列表**:
- [ ] 推送消息列表显示所有推送记录,包含以下字段:
  - 序号、消息标题、消息类型、推送对象、推送时间、推送状态、成功数/失败数、操作按钮
- [ ] 列表字段详细说明:
  - **消息标题**(VARCHAR(100)):显示推送消息标题
  - **消息类型**(VARCHAR(20)):显示消息类型标签
    - 手动推送(MANUAL):蓝色标签
    - 任务提醒(TASK_REMINDER):绿色标签
    - 停检通知(SUSPEND_NOTICE):橙色标签
    - 任务变更(TASK_CHANGE):紫色标签
    - 系统通知(SYSTEM_NOTICE):灰色标签
  - **推送对象**(VARCHAR(200)):显示推送目标
    - 指定部门:显示部门名称
    - 指定人员:显示人员姓名(多人显示"张三等X人")
    - 全部人员:显示"全部巡检员"
  - **推送时间**(TIMESTAMP):显示推送时间,格式:YYYY-MM-DD HH:mm:ss
  - **推送状态**(VARCHAR(20)):显示推送状态标签
    - 推送中(SENDING):蓝色标签
    - 推送成功(SUCCESS):绿色标签
    - 部分失败(PARTIAL_FAILED):橙色标签
    - 推送失败(FAILED):红色标签
  - **成功数/失败数**:显示推送结果统计,格式:"成功X人/失败Y人"
  - **操作按钮**:查看详情

**推送消息筛选**:
- [ ] 支持多条件组合查询:
  - **消息类型**(选填):下拉多选(手动推送/任务提醒/停检通知/任务变更/系统通知)
  - **推送状态**(选填):下拉多选(推送中/推送成功/部分失败/推送失败)
  - **推送时间范围**(选填):日期时间范围选择器
  - **关键词**(选填):支持消息标题、消息内容模糊搜索
- [ ] 筛选条件交互:
  - 点击"查询"按钮后刷新列表
  - 点击"重置"按钮后清空所有筛选条件

**手动发送推送消息**:
- [ ] 列表页面顶部提供"发送推送"按钮
- [ ] 点击按钮,弹出发送推送对话框,包含以下字段:
  - **消息标题**(必填):文本输入框
    - 最多100个字符
    - 提示:"请输入推送消息标题"
  - **消息内容**(必填):多行文本输入框
    - 最多500个字符
    - 提示:"请输入推送消息内容"
    - 显示字符计数:已输入X/500字符
  - **优先级**(必填):单选(普通/重要/紧急)
    - 普通:默认选项
    - 重要:橙色高亮
    - 紧急:红色高亮
  - **推送对象**(必填):单选+级联选择
    - 指定部门:选择部门后,推送给该部门及下属部门的所有巡检员
      - 使用部门树形选择器,支持单选或多选
    - 指定人员:选择具体巡检员
      - 使用人员下拉选择器,支持多选
      - 支持工号、姓名模糊搜索
    - 全部人员:推送给所有巡检员
- [ ] 对话框底部显示推送对象预览:"预计推送X人"
- [ ] 对话框底部显示操作按钮:"取消"、"立即发送"

**发送推送消息**:
- [ ] 点击"立即发送"按钮:
  - 校验必填字段
  - 校验字符长度
  - 提交推送请求到后端
  - 后端异步执行推送任务:
    - 查询推送对象的设备Token(ClientId或RegistrationId)
    - 调用推送服务API发送消息
    - 记录推送结果(成功/失败)
  - 前端显示"推送任务已提交"提示
  - 关闭对话框,刷新列表

**推送消息详情查看**:
- [ ] 点击列表操作列的"查看详情"按钮,弹出推送详情对话框
- [ ] 对话框显示以下内容:
  - **消息标题**:XXX
  - **消息内容**:XXX(支持换行显示)
  - **消息类型**:手动推送/任务提醒/停检通知/任务变更/系统通知
  - **优先级**:普通/重要/紧急
  - **推送对象**:部门/人员/全部
  - **推送时间**:YYYY-MM-DD HH:mm:ss
  - **推送状态**:推送中/推送成功/部分失败/推送失败
  - **推送结果统计**:
    - 总推送人数:X人
    - 推送成功:Y人
    - 推送失败:Z人
    - 成功率:Y/X×100%
  - **推送失败明细**(如果有失败):
    - 失败人员列表:工号、姓名、失败原因
- [ ] 对话框底部显示"关闭"按钮

**自动推送任务提醒(FR29)**:
- [ ] 系统定时任务每分钟扫描一次,检查是否有需要推送任务提醒的任务:
  - 查询条件:任务开始时间-5分钟≤当前时间≤任务开始时间
  - 查询结果:待开始的巡检任务列表
  - 推送逻辑:
    - 消息标题:"任务提醒"
    - 消息内容:"您有一个巡检任务即将开始,路线:【{路线名称}】,计划开始时间:{任务开始时间},请准时开始巡检。"
    - 推送对象:该任务的巡检员
    - 消息类型:TASK_REMINDER
    - 优先级:重要
  - 推送后标记任务已推送,避免重复推送

**自动推送停检通知(FR29)**:
- [ ] 创建停检配置后,自动推送停检通知:
  - 消息标题:"停检通知"
  - 消息内容:"【{路线名称/点位名称}】已设置停检,停检时间:{起始时间}至{截止时间},停检原因:{原因}。该时间段内相关巡检任务将不再生成。"
  - 推送对象:该路线或点位所在路线的所有巡检员
  - 消息类型:SUSPEND_NOTICE
  - 优先级:重要
- [ ] 删除停检配置后,推送恢复通知:
  - 消息标题:"停检解除通知"
  - 消息内容:"【{路线名称/点位名称}】停检已解除,巡检任务将恢复生成。"

**自动推送任务变更通知(FR29)**:
- [ ] 修改巡检路线配置后,推送任务变更通知:
  - 消息标题:"任务变更通知"
  - 消息内容:"巡检路线【{路线名称}】配置已变更,请在下次巡检前同步最新数据。"
  - 推送对象:该路线的所有巡检员
  - 消息类型:TASK_CHANGE
  - 优先级:重要
- [ ] 删除巡检路线后,推送任务删除通知:
  - 消息标题:"任务删除通知"
  - 消息内容:"巡检路线【{路线名称}】已被删除,相关巡检任务已取消。"

**推送消息列表展示**:
- [ ] 支持分页显示:
  - 默认每页显示20条记录
  - 支持切换为10条、20条、50条、100条
- [ ] 列表排序:
  - 默认按推送时间降序排列(最新的推送在最上方)
  - 支持按推送时间排序
- [ ] 列表样式:
  - 使用斑马纹样式
  - 消息类型和推送状态使用不同颜色的标签区分

**权限控制**:
- [ ] 部门管理员可以发送推送给本部门及下属部门的巡检员
- [ ] 超级管理员可以发送推送给所有巡检员
- [ ] 部门管理员只能查看本部门发送的推送记录
- [ ] 超级管理员可以查看所有推送记录

**技术说明**:
- **推送消息表结构**:`push_message`
  - **业务字段**:
    - message_id(BIGINT,主键,自增):消息ID
    - message_title(VARCHAR(100)):消息标题
    - message_content(VARCHAR(500)):消息内容
    - message_type(VARCHAR(20)):消息类型(MANUAL/TASK_REMINDER/SUSPEND_NOTICE/TASK_CHANGE/SYSTEM_NOTICE)
    - priority(VARCHAR(20)):优先级(NORMAL=普通,IMPORTANT=重要,URGENT=紧急)
    - target_type(VARCHAR(20)):推送对象类型(DEPT=部门,USER=人员,ALL=全部)
    - target_ids(VARCHAR(500)):推送对象ID列表(逗号分隔)
    - target_count(INT):推送对象数量
    - success_count(INT):推送成功数量
    - failed_count(INT):推送失败数量
    - push_status(VARCHAR(20)):推送状态(SENDING/SUCCESS/PARTIAL_FAILED/FAILED)
    - push_time(TIMESTAMP):推送时间
    - sender_id(BIGINT,外键→user.user_id):发送人ID
    - sender_name(VARCHAR(100)):发送人姓名(冗余字段)
  - **通用字段**:tenant_id(BIGINT)、create_time(TIMESTAMP)、update_time(TIMESTAMP)
  - **索引**:
    - 普通索引:`idx_tenant(tenant_id)`、`idx_type(message_type)`、`idx_status(push_status)`
    - 组合索引:`idx_push_time(push_time, message_type)`(优化查询)

- **推送结果明细表结构**:`push_message_detail`
  - **业务字段**:
    - detail_id(BIGINT,主键,自增):明细ID
    - message_id(BIGINT,外键→push_message.message_id):消息ID
    - user_id(BIGINT,外键→user.user_id):接收人ID
    - user_name(VARCHAR(100)):接收人姓名
    - device_token(VARCHAR(200)):设备Token
    - push_result(VARCHAR(20)):推送结果(SUCCESS=成功,FAILED=失败)
    - failed_reason(VARCHAR(200)):失败原因
    - push_time(TIMESTAMP):推送时间
  - **通用字段**:tenant_id(BIGINT)、create_time(TIMESTAMP)
  - **索引**:
    - 普通索引:`idx_tenant(tenant_id)`、`idx_message(message_id)`、`idx_user(user_id)`

- **推送服务集成**:
  - 标准模式:调用个推/极光推送SDK
  - 信创模式:使用MQTT客户端发布消息到主题`inspection/push/{user_id}`

**REST API接口**:
- `GET /api/push-message`:查询推送消息列表
  - 请求参数:
    ```json
    {
      "message_type_list": ["MANUAL", "TASK_REMINDER"],
      "push_status_list": ["SUCCESS"],
      "start_time": "2025-11-01 00:00:00",
      "end_time": "2025-11-07 23:59:59",
      "keyword": "任务提醒",
      "page": 1,
      "page_size": 20
    }
    ```
  - 响应结果:
    ```json
    {
      "total": 45,
      "page": 1,
      "page_size": 20,
      "records": [
        {
          "message_id": 1001,
          "message_title": "任务提醒",
          "message_type": "TASK_REMINDER",
          "target_type": "USER",
          "target_count": 5,
          "success_count": 5,
          "failed_count": 0,
          "push_status": "SUCCESS",
          "push_time": "2025-11-05 07:55:00",
          "sender_name": "系统"
        },
        ...
      ]
    }
    ```

- `POST /api/push-message/send`:发送推送消息
  - 请求参数:
    ```json
    {
      "message_title": "重要通知",
      "message_content": "请各位巡检员及时查看最新巡检任务",
      "priority": "IMPORTANT",
      "target_type": "DEPT",
      "target_ids": [1001, 1002]
    }
    ```
  - 响应结果:
    ```json
    {
      "message_id": 1002,
      "target_count": 15,
      "message": "推送任务已提交"
    }
    ```

- `GET /api/push-message/{id}`:获取推送消息详情
  - 响应结果:
    ```json
    {
      "message_id": 1001,
      "message_title": "任务提醒",
      "message_content": "您有一个巡检任务即将开始...",
      "message_type": "TASK_REMINDER",
      "priority": "IMPORTANT",
      "target_type": "USER",
      "target_count": 5,
      "success_count": 5,
      "failed_count": 0,
      "push_status": "SUCCESS",
      "push_time": "2025-11-05 07:55:00",
      "sender_name": "系统",
      "failed_details": []
    }
    ```

- `GET /api/push-message/{id}/details`:获取推送结果明细
  - 响应结果:
    ```json
    {
      "details": [
        {
          "user_name": "张三",
          "push_result": "SUCCESS",
          "push_time": "2025-11-05 07:55:01"
        },
        {
          "user_name": "李四",
          "push_result": "FAILED",
          "failed_reason": "设备Token无效",
          "push_time": "2025-11-05 07:55:02"
        },
        ...
      ]
    }
    ```

**UI交互说明**:
- **推送消息列表**:
  - 使用Element Plus的Table组件
  - 消息类型和推送状态:使用Tag组件,不同类型/状态不同颜色
- **发送推送对话框**:
  - 对话框宽度:600px,高度:550px
  - 消息标题:使用Input组件
  - 消息内容:使用Textarea组件,rows=5,显示字符计数
  - 优先级:使用Radio组件,不同优先级不同颜色
  - 推送对象:使用Radio+Select/TreeSelect组件组合
  - 推送对象预览:使用Alert组件,蓝色背景
- **推送详情对话框**:
  - 对话框宽度:700px,高度:600px
  - 推送结果统计:使用Statistic组件,显示数字+百分比
  - 推送失败明细:使用Table组件,显示失败人员列表

---
### Story 6.4: SaaS存储配额管理

**作为** SaaS平台运营管理员
**我想要** 管理SaaS客户的存储配额,实现自动压缩、超量预警、历史数据清理
**以便** 控制运营成本,确保SaaS定价可持续,同时为客户提供良好的存储体验

**验收标准**:

**存储配额管理入口**:
- [ ] 在系统管理菜单中添加"存储配额"菜单项(仅SaaS模式显示)
- [ ] 点击进入存储配额管理页面,URL:`/system/storage-quota`
- [ ] 页面顶部显示面包屑导航:"系统管理 > 存储配额"

**存储配额策略配置**:
- [ ] 存储配额管理页面顶部显示配额策略配置卡片:
  - **基础配额**(必填):数字输入框,单位:GB
    - 默认值:10GB
    - 范围:1-1000GB
    - 说明:"每个SaaS客户基础套餐包含的存储空间"
  - **扩容单位**(必填):数字输入框,单位:GB
    - 默认值:10GB
    - 范围:1-100GB
    - 说明:"超出基础配额后按此单位付费扩容"
  - **扩容单价**(必填):数字输入框,单位:元/年
    - 默认值:100元
    - 范围:1-10000元
    - 说明:"每个扩容单位的年费价格"
- [ ] 配置卡片底部显示操作按钮:"保存配置"

**存储用量统计卡片**:
- [ ] 存储配额管理页面中部显示存储用量统计卡片,包含以下信息:
  - **总配额**:X GB(基础配额+已扩容配额)
  - **已使用**:Y GB
  - **剩余配额**:Z GB
  - **使用率**:Y/X×100%
  - **存储用量饼图**:
    - 已使用:蓝色扇区,显示已使用容量和百分比
    - 剩余配额:灰色扇区,显示剩余容量和百分比
  - **存储用量趋势图**:
    - 图表类型:折线图(Line Chart)
    - 图表数据:最近30天的每日存储用量(横轴:日期,纵轴:存储用量GB)
    - 图表交互:悬停显示当日详细数据
- [ ] 统计卡片样式:
  - 卡片背景白色,边框圆角8px,阴影效果
  - 使用率根据值显示不同颜色:
    - <80%:绿色
    - 80%-95%:橙色
    - ≥95%:红色

**存储配额扩容**:
- [ ] 存储用量统计卡片底部显示"申请扩容"按钮
- [ ] 点击按钮,弹出扩容申请对话框,包含以下字段:
  - **当前配额**:X GB
  - **当前用量**:Y GB(使用率Z%)
  - **扩容容量**(必填):数字输入框,单位:扩容单位
    - 默认值:1
    - 范围:1-100
    - 说明:"每个扩容单位={扩容单位}GB"
  - **扩容后总配额**:X+扩容容量×扩容单位 GB
  - **扩容费用**:扩容容量×扩容单价 元/年
  - **扩容理由**(选填):多行文本输入框
    - 最多200个字符
- [ ] 对话框底部显示操作按钮:"取消"、"提交申请"
- [ ] 点击"提交申请"按钮:
  - 校验必填字段
  - 提交扩容申请到后端
  - 后端创建扩容工单,状态为"待审核"
  - 成功后关闭对话框,显示提示:"扩容申请已提交,请等待审核"

**自动压缩与优化配置**:
- [ ] 存储配额管理页面下部显示自动压缩配置卡片:
  - **图片压缩配置**:
    - 启用图片压缩:开关(默认开启)
    - 压缩分辨率:下拉选择(1920×1080/1280×720/800×600)
    - JPEG质量:滑块(50-100%,默认85%)
    - 单张大小限制:数字输入框(100-5000KB,默认500KB)
  - **视频压缩配置**:
    - 启用视频压缩:开关(默认开启)
    - 压缩分辨率:下拉选择(1080p/720p/480p,默认720p)
    - 视频编码:下拉选择(H.264/H.265,默认H.264)
    - 码率:数字输入框(500-5000kbps,默认1500kbps)
    - 单次录像时长限制:数字输入框(30-300秒,默认120秒)
  - **缩略图生成配置**:
    - 启用缩略图生成:开关(默认开启)
    - 缩略图尺寸:下拉选择(200×200/300×300/400×400,默认200×200)
- [ ] 配置卡片底部显示操作按钮:"保存配置"

**超量预警配置**:
- [ ] 存储配额管理页面下部显示超量预警配置卡片:
  - **80%预警**:
    - 启用80%预警:开关(默认开启)
    - 预警方式:多选(APP推送/邮件通知)
    - 预警接收人:多选(超级管理员/指定人员)
  - **95%限制**:
    - 启用95%限制:开关(默认开启)
    - 限制行为:禁止新增图片视频上传
    - 提示消息:"存储空间不足,请联系管理员扩容"
  - **100%冻结**:
    - 启用100%冻结:开关(默认开启)
    - 冻结行为:系统进入只读模式,仅允许查看历史数据
    - 提示消息:"存储空间已满,系统已冻结,请联系管理员扩容"
- [ ] 配置卡片底部显示操作按钮:"保存配置"

**历史数据清理**:
- [ ] 存储配额管理页面底部显示历史数据清理区域:
  - **自动归档配置**:
    - 启用自动归档:开关(默认关闭)
    - 归档规则:下拉选择(3个月前/6个月前/1年前,默认3个月前)
    - 归档目标:低成本存储(OSS归档存储或删除)
    - 执行时间:定时任务每天凌晨2点执行
  - **手动清理**:
    - 清理日期范围:日期范围选择器
    - 清理对象:多选(巡检记录/巡检图片/巡检视频)
    - 预计释放空间:X GB
    - 操作按钮:"预览清理数据"、"执行清理"
- [ ] 点击"执行清理"按钮:
  - 弹出确认对话框:"确定要删除选定日期范围的数据吗?删除后数据将进入回收站保留30天,30天后永久删除。"
  - 点击"确定":
    - 提交清理请求到后端
    - 后端异步执行清理任务:
      - 将数据标记为已删除,移入回收站
      - 更新存储用量统计
    - 前端显示"清理任务已提交"提示

**回收站管理**:
- [ ] 存储配额管理页面底部显示回收站入口:"查看回收站"
- [ ] 点击进入回收站页面,URL:`/system/storage-quota/recycle-bin`
- [ ] 回收站页面显示已删除的数据列表:
  - 序号、数据类型、数据标题、删除时间、过期时间、数据大小、操作按钮
  - 操作按钮:还原、永久删除
- [ ] 点击"还原"按钮:
  - 恢复数据到正常状态
  - 更新存储用量统计
- [ ] 点击"永久删除"按钮:
  - 弹出确认对话框:"确定要永久删除该数据吗?删除后无法恢复。"
  - 点击"确定":
    - 从数据库和存储中删除数据
    - 更新存储用量统计

**私有化部署存储监控**:
- [ ] 私有化部署模式下,存储配额管理页面显示存储监控卡片:
  - **服务器总容量**:X TB
  - **已使用容量**:Y TB
  - **剩余容量**:Z TB
  - **使用率**:Y/X×100%
  - **存储用量趋势图**:最近30天的每日存储用量
  - **预计可用时长**:根据增长趋势预测,格式:"约X个月"
- [ ] 监控卡片底部显示提示:"私有化部署不受配额限制,请根据服务器容量自行管理存储空间。"

**权限控制**:
- [ ] 仅超级管理员可以访问存储配额管理页面
- [ ] 部门管理员无权访问,访问时显示403错误提示

**技术说明**:
- **存储配额配置表结构**:`storage_quota_config`
  - **业务字段**:
    - config_id(BIGINT,主键,自增):配置ID
    - base_quota(BIGINT):基础配额(字节)
    - expansion_unit(BIGINT):扩容单位(字节)
    - expansion_price(DECIMAL(10,2)):扩容单价(元/年)
    - image_compress_enabled(BOOLEAN):启用图片压缩
    - image_max_resolution(VARCHAR(20)):图片压缩分辨率
    - image_jpeg_quality(INT):JPEG质量(0-100)
    - image_max_size(BIGINT):单张图片大小限制(字节)
    - video_compress_enabled(BOOLEAN):启用视频压缩
    - video_max_resolution(VARCHAR(20)):视频压缩分辨率
    - video_codec(VARCHAR(20)):视频编码(H.264/H.265)
    - video_bitrate(INT):视频码率(kbps)
    - video_max_duration(INT):单次录像时长限制(秒)
    - thumbnail_enabled(BOOLEAN):启用缩略图生成
    - thumbnail_size(VARCHAR(20)):缩略图尺寸
    - warning_80_enabled(BOOLEAN):启用80%预警
    - warning_95_enabled(BOOLEAN):启用95%限制
    - warning_100_enabled(BOOLEAN):启用100%冻结
    - auto_archive_enabled(BOOLEAN):启用自动归档
    - auto_archive_rule(VARCHAR(20)):归档规则(MONTHS_3/MONTHS_6/YEAR_1)
  - **通用字段**:tenant_id(BIGINT)、create_time(TIMESTAMP)、update_time(TIMESTAMP)
  - **索引**:
    - 普通索引:`idx_tenant(tenant_id)`

- **存储用量统计表结构**:`storage_usage_stat`
  - **业务字段**:
    - stat_id(BIGINT,主键,自增):统计ID
    - stat_date(DATE):统计日期
    - total_quota(BIGINT):总配额(字节)
    - used_size(BIGINT):已使用容量(字节)
    - image_size(BIGINT):图片占用容量(字节)
    - video_size(BIGINT):视频占用容量(字节)
    - image_count(INT):图片数量
    - video_count(INT):视频数量
    - usage_rate(DECIMAL(5,2)):使用率(%)
  - **通用字段**:tenant_id(BIGINT)、create_time(TIMESTAMP)
  - **索引**:
    - 普通索引:`idx_tenant(tenant_id)`
    - 组合索引:`idx_tenant_date(tenant_id, stat_date)`(优化趋势查询)

- **存储配额扩容记录表结构**:`storage_quota_expansion`
  - **业务字段**:
    - expansion_id(BIGINT,主键,自增):扩容ID
    - expansion_size(BIGINT):扩容容量(字节)
    - expansion_price(DECIMAL(10,2)):扩容费用(元)
    - expansion_reason(VARCHAR(200)):扩容理由
    - status(VARCHAR(20)):申请状态(PENDING=待审核,APPROVED=已批准,REJECTED=已拒绝)
    - applicant_id(BIGINT,外键→user.user_id):申请人ID
    - applicant_name(VARCHAR(100)):申请人姓名
    - apply_time(TIMESTAMP):申请时间
    - approve_time(TIMESTAMP):审核时间
    - approver_name(VARCHAR(100)):审核人姓名
  - **通用字段**:tenant_id(BIGINT)、create_time(TIMESTAMP)、update_time(TIMESTAMP)
  - **索引**:
    - 普通索引:`idx_tenant(tenant_id)`、`idx_status(status)`

- **图片视频压缩**:
  - 图片压缩:使用ImageMagick或Thumbnailator库
  - 视频压缩:使用FFmpeg
  - 压缩时机:上传时异步压缩
  - 压缩策略:先压缩再存储,不保留原图

**REST API接口**:
- `GET /api/storage-quota/config`:获取存储配额配置
  - 响应结果:
    ```json
    {
      "base_quota": 10737418240,
      "expansion_unit": 10737418240,
      "expansion_price": 100.00,
      "image_compress_enabled": true,
      "image_max_resolution": "1920x1080",
      "image_jpeg_quality": 85,
      "video_compress_enabled": true,
      "video_max_resolution": "720p"
    }
    ```

- `POST /api/storage-quota/config`:保存存储配额配置
  - 请求参数:同上
  - 响应结果:
    ```json
    {
      "message": "存储配额配置已保存"
    }
    ```

- `GET /api/storage-quota/usage`:获取存储用量统计
  - 响应结果:
    ```json
    {
      "total_quota": 10737418240,
      "used_size": 8589934592,
      "remaining_size": 2147483648,
      "usage_rate": 80.0,
      "image_size": 6442450944,
      "video_size": 2147483648,
      "image_count": 5000,
      "video_count": 100
    }
    ```

- `GET /api/storage-quota/usage-trend`:获取存储用量趋势
  - 请求参数:days=30(查询最近30天)
  - 响应结果:
    ```json
    {
      "trend": [
        {"date": "2025-10-05", "used_size": 7516192768},
        {"date": "2025-10-06", "used_size": 7784628224},
        ...
        {"date": "2025-11-04", "used_size": 8589934592}
      ]
    }
    ```

- `POST /api/storage-quota/expansion`:提交扩容申请
  - 请求参数:
    ```json
    {
      "expansion_count": 2,
      "expansion_reason": "业务增长,存储用量接近上限"
    }
    ```
  - 响应结果:
    ```json
    {
      "expansion_id": 1001,
      "message": "扩容申请已提交,请等待审核"
    }
    ```

- `POST /api/storage-quota/cleanup`:执行历史数据清理
  - 请求参数:
    ```json
    {
      "start_date": "2025-01-01",
      "end_date": "2025-03-31",
      "cleanup_types": ["RECORD", "IMAGE", "VIDEO"]
    }
    ```
  - 响应结果:
    ```json
    {
      "estimated_size": 2147483648,
      "message": "清理任务已提交"
    }
    ```

**UI交互说明**:
- **存储用量统计卡片**:
  - 使用Element Plus的Card组件
  - 饼图:使用ECharts库,颜色:已使用(蓝色)、剩余(灰色)
  - 趋势图:使用ECharts库,折线图,颜色:蓝色
  - 使用率:使用Progress组件,颜色根据值自动变化
- **配额策略配置**:
  - 使用Form组件,数字输入框:InputNumber组件
- **自动压缩配置**:
  - 启用开关:使用Switch组件
  - 滑块:使用Slider组件,显示当前值
- **扩容申请对话框**:
  - 对话框宽度:600px,高度:500px
  - 扩容费用:使用Statistic组件,红色高亮显示
- **历史数据清理**:
  - 日期范围选择器:使用DatePicker组件,type="daterange"
  - 预计释放空间:使用Alert组件,蓝色背景

---

**Epic 6 用户故事总结**:
- 4个用户故事,涵盖FR21-FR22、FR27-FR29、FR45的所有功能需求
- 建立完整的推送通知与运维管理能力:停检管理、推送配置(双模式)、推送消息管理、SaaS存储配额管理
- 为SaaS和私有化部署提供灵活的推送解决方案,同时确保SaaS模式的成本可控和定价可持续

---

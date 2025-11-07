# 设备巡检管理系统 PRD续篇 (Epic 2-4详细用户故事)

**文档版本**: 1.1
**创建日期**: 2025-11-02
**更新日期**: 2025-11-04
**说明**: 本文档为prd.md的续篇，包含Epic 2的Story 2.6、Epic 3完整用户故事、Epic 4完整用户故事
**注意**: Epic 5和Epic 6的用户故事分别在prd3.md、prd4.md、prd5.md中

---

## Epic 2: 巡检配置管理 (续)

### Story 2.6: 巡检周期预览功能

**作为** 部门管理员
**我想要** 预览巡检周期未来的生成日期
**以便** 验证周期配置是否正确,确保任务生成符合预期,避免配置错误导致任务遗漏或重复

**验收标准**:

**周期预览功能**:
- [ ] 巡检周期列表和详情页面提供"预览"按钮
- [ ] 点击"预览"按钮,弹出周期预览对话框,包含以下内容:
  - 对话框标题:"周期预览 - [周期名称]"
  - 顶部显示周期配置摘要:
    - 周期类型、关联时段、生效日期、失效日期
    - 周期配置详情(如每周一三五、每月1日15日等)
  - 中部显示预览列表:
    - 表格列:序号、执行日期(YYYY-MM-DD)、星期几、时段列表(显示时段名称或时间范围)
    - 默认显示未来10次执行日期
    - 支持分页或滚动加载(可选择显示20次、30次、50次)
  - 底部操作按钮:
    - 导出Excel按钮(可选功能)
    - 关闭按钮

**预览计算规则**:
- [ ] **每日(DAILY)周期**:
  - 从生效日期开始,每天生成一次
  - 如果当前日期 >= 生效日期,则从当前日期开始计算
  - 如果失效日期不为空,不显示超过失效日期的日期
  - 示例:生效日期2025-11-01,失效日期2025-11-10,预览显示2025-11-01至2025-11-10共10次
- [ ] **每周(WEEKLY)周期**:
  - 从生效日期开始,找到第一个匹配的星期几
  - 根据config_json中的weekdays数组(如[1,3,5])计算符合条件的日期
  - 示例:每周一三五,生效日期2025-11-01(周六),预览显示:
    - 2025-11-03(周一)
    - 2025-11-05(周三)
    - 2025-11-07(周五)
    - 2025-11-10(周一)
    - ...
- [ ] **每月(MONTHLY)周期**:
  - 从生效日期开始,找到第一个匹配的日期
  - 根据config_json中的days数组(如[1,15,31])计算符合条件的日期
  - 无效日期处理策略:
    - SKIP:如果当月无此日期(如2月31日),跳过不显示
    - LAST_DAY:如果当月无此日期,显示当月最后一天
  - 示例:每月1日、15日、31日,失效日期策略LAST_DAY,预览显示:
    - 2025-11-01
    - 2025-11-15
    - 2025-11-30(11月没有31日,使用最后一天)
    - 2025-12-01
    - 2025-12-15
    - 2025-12-31
    - 2026-01-01
    - ...
- [ ] **每年(YEARLY)周期**:
  - 从生效日期开始,找到第一个匹配的日期
  - 根据config_json中的dates数组(如["01-01","06-01","10-01"])计算符合条件的日期
  - 无效日期处理策略同每月周期
  - 示例:每年1月1日、6月1日、10月1日,预览显示:
    - 2025-01-01
    - 2025-06-01
    - 2025-10-01
    - 2026-01-01
    - 2026-06-01
    - 2026-10-01
    - ...
- [ ] **临时(AD_HOC)周期**:
  - 直接显示config_json中的dates数组(如["2025-11-05","2025-11-15","2025-11-20"])
  - 按日期升序排序
  - 临时周期通常数量固定,显示全部日期即可
  - 示例:临时巡检日期为2025-11-05、2025-11-15、2025-11-20,预览显示:
    - 2025-11-05
    - 2025-11-15
    - 2025-11-20

**预览日期范围限制**:
- [ ] 生效日期校验:
  - 如果生效日期 > 当前日期,预览从生效日期开始计算
  - 如果生效日期 <= 当前日期,预览从当前日期开始计算(避免显示过去的日期)
- [ ] 失效日期校验:
  - 如果失效日期不为空,预览列表不显示超过失效日期的日期
  - 如果失效日期为空,预览显示未来N次(默认10次)
- [ ] 预览数量上限:
  - 默认显示10次
  - 用户可选择20次、30次、50次
  - 如果周期配置错误(如每周选择了0个星期),提示"周期配置不完整,无法生成预览"

**关联时段显示**:
- [ ] 预览列表的"时段列表"列显示关联时段的详细信息:
  - 如果时段定义包含1个时段信息,显示时间范围:如"08:00-12:00"
  - 如果时段定义包含多个时段信息,显示时段数量:如"3个时段(早班/中班/晚班)"
  - 点击可展开显示所有时段的时间范围
  - 示例:
    - 时段定义"早中晚三班",包含3个时段信息:
      - 早班:08:00-16:00
      - 中班:16:00-00:00(跨天)
      - 晚班:00:00-08:00(跨天)
    - 预览列表显示:"3个时段",点击展开显示详细时间

**周期配置校验提示**:
- [ ] 如果周期配置不完整,预览时给出友好提示:
  - 每周周期:如果weekdays为空,提示"请先选择执行星期"
  - 每月周期:如果days为空,提示"请先选择执行日期"
  - 每年周期:如果dates为空,提示"请先选择执行月份和日期"
  - 临时周期:如果dates为空,提示"请先选择执行日期"
  - 时段未关联:如果period_id为空,提示"请先选择关联时段"
- [ ] 如果周期配置正确但预览结果为空:
  - 可能原因:生效日期晚于当前日期很久,且失效日期在生效日期之前(配置错误)
  - 提示:"周期配置可能有误,未来10次执行日期为空,请检查生效日期和失效日期"

**导出功能(可选)**:
- [ ] 点击"导出Excel"按钮,生成Excel文件:
  - 文件名格式:`周期预览_[周期名称]_YYYYMMDD_HHmmss.xlsx`
  - Excel内容:
    - 第1行:标题行 - "周期预览 - [周期名称]"
    - 第2行:周期配置摘要 - "周期类型:[每周]、关联时段:[早中晚三班]、生效日期:[2025-11-01]、失效日期:[永久有效]"
    - 第3行:周期配置详情 - "执行星期:[周一、周三、周五]"
    - 第4行:空行
    - 第5行:表头 - "序号、执行日期、星期几、时段列表"
    - 第6行起:预览数据
  - 用户可选择导出10次、20次、30次、50次或全部(如果有失效日期)

**技术说明**:
- **预览计算算法**:
  - 后端提供RESTful API:`POST /api/inspection-cycle/{id}/preview`
  - 请求参数:
    ```json
    {
      "preview_count": 10,  // 预览数量,默认10
      "start_date": "2025-11-01"  // 可选,默认为当前日期或生效日期
    }
    ```
  - 响应结果:
    ```json
    {
      "cycle_info": {
        "cycle_id": 1001,
        "cycle_name": "每日巡检",
        "cycle_type": "DAILY",
        "period_name": "早中晚三班",
        "effective_date": "2025-11-01",
        "expiry_date": null,
        "config_display": "每天执行"
      },
      "preview_list": [
        {
          "sequence": 1,
          "execution_date": "2025-11-01",
          "weekday": "周五",
          "time_slots": [
            {"slot_name": "早班", "time_range": "08:00-16:00"},
            {"slot_name": "中班", "time_range": "16:00-00:00", "is_cross_day": true},
            {"slot_name": "晚班", "time_range": "00:00-08:00", "is_cross_day": true}
          ]
        },
        {
          "sequence": 2,
          "execution_date": "2025-11-02",
          "weekday": "周六",
          "time_slots": [...]
        },
        ...
      ]
    }
    ```
- **日期计算工具**:使用Java 8的`java.time`包(LocalDate、DayOfWeek等)进行日期计算
- **周期规则解析**:根据cycle_type和config_json动态计算符合条件的日期
- **性能优化**:预览计算在内存中进行,不涉及数据库查询(除了读取周期配置和时段信息)
- **前端展示**:使用Element Plus的Table组件展示预览列表,支持展开行显示时段详情

**REST API接口**:
- `POST /api/inspection-cycle/{id}/preview`:生成周期预览数据
- `POST /api/inspection-cycle/{id}/preview/export`:导出周期预览Excel(可选功能)

**UI交互说明**:
- 周期预览对话框:
  - 宽度:800px
  - 高度:600px,内容区域可滚动
  - 顶部周期配置摘要使用卡片样式,背景色浅灰色
  - 预览列表使用表格,斑马纹样式,便于查看
  - 星期几列显示颜色:周六周日显示橙色,工作日显示默认颜色
  - 时段列表列:
    - 如果只有1个时段,直接显示时间范围
    - 如果有多个时段,显示"X个时段",鼠标悬停显示详情,或点击展开行显示详情
  - 底部操作按钮:导出Excel按钮(蓝色)、关闭按钮(灰色)
- 预览数量选择器:
  - 表格上方提供下拉选择:"显示10次 / 20次 / 30次 / 50次"
  - 选择后立即刷新预览列表
- 空状态提示:
  - 如果预览列表为空,显示空状态图标和文字:"未找到符合条件的执行日期,请检查周期配置"
- 加载状态:
  - 点击"预览"按钮后,对话框显示加载动画,等待后端计算完成

---

### Story 2.7: 点位二维码生成与管理

**作为** 部门管理员
**我想要** 为巡检点位生成二维码并支持批量导出打印
**以便** 在现场标识点位,支持移动端扫码验证,作为NFC的替代验证方式

**验收标准**:

**单个点位二维码生成**:
- [ ] 巡检点位列表和详情页面添加"生成二维码"操作按钮
- [ ] 点击"生成二维码"按钮,弹出二维码预览对话框:
  - 对话框标题:"点位二维码 - [点位名称]"
  - 中央显示二维码图片:
    - 尺寸:300x300px
    - 格式:PNG
    - 二维码下方显示点位编号(如"P001")
    - 使用ZXing库生成(com.google.zxing:core:3.5.0)
  - 二维码内容为JSON格式:
    ```json
    {
      "type": "inspection_point",
      "pointId": 1001,
      "pointCode": "P001",
      "checksum": "a1b2c3d4"
    }
    ```
  - 底部操作按钮:
    - "下载PNG"(蓝色):下载单个二维码图片
    - "复制内容"(灰色):复制二维码JSON内容到剪贴板
    - "关闭"(灰色)
- [ ] 点击"下载PNG"按钮:
  - 生成带点位信息的完整图片(400x450px):
    - 上部:白色背景,黑色文字显示点位信息
      - 第1行:点位名称(字号20px,加粗)
      - 第2行:点位编号(字号16px)
      - 第3行:所属部门(字号14px,灰色)
    - 中部:二维码图片(300x300px,居中)
    - 下部:白色背景,灰色文字显示系统信息
      - "设备巡检管理系统"(字号12px,居中)
  - 文件名格式:`点位二维码_${pointCode}_${timestamp}.png`
  - 使用浏览器下载功能保存到本地

**批量二维码生成与导出**:
- [ ] 巡检点位列表页面添加"批量生成二维码"按钮(顶部工具栏)
- [ ] 点击"批量生成二维码"按钮,弹出批量生成对话框:
  - 对话框标题:"批量生成二维码"
  - 筛选条件区域:
    - 部门选择:树形下拉选择器,支持多选(默认选择当前用户部门及其子部门)
    - 状态筛选:全部/启用/停用(默认"启用")
    - 按钮:"查询"(蓝色)、"重置"(灰色)
  - 点位列表区域:
    - 表格列:复选框、点位编号、点位名称、所属部门、状态
    - 支持全选/反选
    - 分页显示(每页20条)
  - 底部操作按钮:
    - "生成选中项"(蓝色,禁用状态:未选中任何点位)
    - "取消"(灰色)
- [ ] 点击"生成选中项"按钮:
  - 显示进度对话框:
    - 标题:"正在生成二维码..."
    - 进度条:显示当前进度(如"3/10")
    - 状态文字:"正在生成 P001 - 1号变压器"
    - 取消按钮(可中断生成)
  - 后端批量生成二维码图片:
    - 使用异步任务处理(避免超时)
    - 每个点位生成一张完整图片(400x450px,格式同单个生成)
    - 将所有图片打包为ZIP文件
  - 生成完成后:
    - 关闭进度对话框
    - 显示成功提示:"二维码生成成功,共X个点位"
    - 自动下载ZIP文件:`点位二维码批量_${timestamp}.zip`

**二维码打印模板导出**:
- [ ] 批量生成对话框添加"导出打印模板"按钮(底部,蓝色虚线边框)
- [ ] 点击"导出打印模板"按钮:
  - 生成PDF文件,包含所有选中点位的二维码
  - PDF布局:
    - 纸张:A4(210x297mm)
    - 方向:纵向
    - 每页显示:2列x4行=8个二维码
    - 单个二维码区域:
      - 宽度:90mm,高度:65mm
      - 上部:点位信息(名称、编号、部门)
      - 中部:二维码图片(60x60mm,居中)
      - 下部:系统信息
    - 页边距:左右各10mm,上下各15mm
    - 二维码之间间距:5mm(方便裁剪)
  - 文件名格式:`点位二维码打印模板_${timestamp}.pdf`
  - 使用PDFBox库生成(org.apache.pdfbox:pdfbox:2.0.27)

**二维码校验和生成**:
- [ ] 后端生成二维码时,计算校验和(checksum):
  - 原始字符串:`{pointId}_{pointCode}_{SECRET_KEY}`
  - SECRET_KEY配置在application.yml中:`inspection.qrcode.secret-key`
  - MD5哈希后取前8位:`DigestUtils.md5Hex(原始字符串).substring(0, 8)`
- [ ] 校验和用于移动端验证(防止二维码伪造)

**技术说明**:
- **二维码生成**:
  - 后端使用ZXing库:`com.google.zxing:core:3.5.0`
  - 生成参数:
    - 纠错级别:ERROR_CORRECT_M(中等,15%容错)
    - 字符编码:UTF-8
    - 边距:2(二维码周围空白区域)
  - 代码示例:
    ```java
    Map<EncodeHintType, Object> hints = new HashMap<>();
    hints.put(EncodeHintType.ERROR_CORRECTION, ErrorCorrectionLevel.M);
    hints.put(EncodeHintType.CHARACTER_SET, "UTF-8");
    hints.put(EncodeHintType.MARGIN, 2);
    BitMatrix bitMatrix = new MultiFormatWriter().encode(
        qrcodeContent, BarcodeFormat.QR_CODE, 300, 300, hints
    );
    ```
- **图片合成**:
  - 使用Java BufferedImage + Graphics2D
  - 绘制点位信息文字、二维码图片、系统信息
- **PDF生成**:
  - 使用PDFBox库:`org.apache.pdfbox:pdfbox:2.0.27`
  - 嵌入自定义字体(支持中文):SimSun.ttf
- **ZIP打包**:
  - 使用Java ZipOutputStream
  - 文件名使用点位编号避免冲突
- **异步任务**:
  - 批量生成使用Spring @Async异步任务
  - 返回任务ID,前端轮询查询进度
  - 超时时间:10分钟

**REST API接口**:
- `GET /api/inspection-point/{id}/qrcode`:获取单个点位二维码(返回Base64编码的PNG图片)
- `GET /api/inspection-point/{id}/qrcode/download`:下载单个点位二维码PNG图片
- `POST /api/inspection-point/qrcode/batch`:批量生成二维码
  - 请求体:
    ```json
    {
      "pointIds": [1, 2, 3, 4, 5],
      "format": "zip"  // zip(图片打包) 或 pdf(打印模板)
    }
    ```
  - 响应:
    ```json
    {
      "code": 200,
      "data": {
        "taskId": "task_12345",
        "status": "processing"  // processing(处理中) / completed(完成) / failed(失败)
      }
    }
    ```
- `GET /api/inspection-point/qrcode/batch/{taskId}`:查询批量生成进度
  - 响应:
    ```json
    {
      "code": 200,
      "data": {
        "taskId": "task_12345",
        "status": "completed",
        "total": 10,
        "completed": 10,
        "downloadUrl": "/api/files/download/qrcode_batch_20250115.zip"
      }
    }
    ```

**UI交互说明**:
- **单个二维码预览对话框**:
  - 宽度:500px,圆角8dp
  - 二维码图片:白色背景,居中显示,周围4dp灰色边框
  - 点位编号:显示在二维码下方,字号14sp,灰色
  - 按钮组:水平排列,间距8dp
- **批量生成对话框**:
  - 宽度:900px,高度:700px
  - 筛选条件区域:高度60px,浅灰色背景
  - 点位列表区域:高度500px,可滚动
  - 底部操作区域:高度60px,白色背景,顶部阴影
- **进度对话框**:
  - 宽度:400px,圆角8dp
  - 进度条:蓝色,高度8dp,圆角4dp
  - 状态文字:灰色,字号14sp,显示在进度条下方
  - 取消按钮:红色文字,虚线边框
- **按钮状态**:
  - "生成选中项"按钮:
    - 启用状态:蓝色背景,白色文字
    - 禁用状态:灰色背景,白色文字,鼠标悬停显示Tooltip:"请至少选择一个点位"
- **导出打印模板按钮**:
  - 蓝色虚线边框,白色背景,蓝色文字
  - 图标:打印机图标
  - 鼠标悬停:蓝色背景,白色文字

**用户引导**:
- [ ] 首次进入点位列表页面时,显示引导提示(可关闭):
  - 高亮"批量生成二维码"按钮
  - 提示文字:"点击此按钮可批量生成点位二维码,支持导出ZIP或PDF打印模板"
  - 引导仅显示一次,使用localStorage记录

---

**Epic 2 用户故事总结**:
- 7个用户故事,涵盖FR6-FR12的所有功能需求,新增二维码生成功能
- 建立完整的巡检配置能力:巡检点位、巡查项目、时段定义、巡检周期、周期预览、点位二维码
- 为Epic 3(巡检路线与任务生成)提供必要的基础数据和配置能力

---

## Epic 3: 巡检路线与任务生成 (Inspection Routes and Task Generation)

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

## Epic 4: 巡检路线与任务生成 (Mobile Offline Inspection)

**Epic目标**: 实现离线优先的移动端巡检APP，支持NFC/二维码双重验证方式、离线数据存储、数据同步和规范化工作流程。当设备不支持NFC或NFC故障时，自动切换到二维码扫描模式，确保巡检任务顺利进行。

**涵盖功能需求**: FR30-FR42, FR44

---

### Story 4.1: 移动端通信配置与登录

**作为** 巡检员
**我想要** 在APP中配置服务器地址并登录系统
**以便** 连接到公司的巡检管理系统,同步巡检数据并开始巡检工作

**验收标准**:

**通信配置页面**:
- [ ] APP首次启动时,进入"通信配置"页面,包含以下配置项:
  - **服务器地址**(必填):输入框,格式为`http://域名或IP:端口`或`https://域名或IP:端口`
    - 示例:`http://192.168.1.100:8080`或`https://inspection.company.com`
    - 支持扫码录入:点击输入框右侧的"扫码"图标,启动摄像头扫描二维码,自动填充服务器地址
    - 二维码格式:JSON格式,如`{"server_url": "http://192.168.1.100:8080", "push_server_url": "mqtt://192.168.1.100:1883"}`
  - **推送服务器地址**(选填,信创模式):输入框,格式为`mqtt://域名或IP:端口`或`wss://域名或IP:端口`
    - 示例:`mqtt://192.168.1.100:1883`
    - 标准模式下隐藏该字段,使用第三方推送服务(个推或极光推送)
    - 信创模式下显示该字段,使用自建推送服务器(Mosquitto MQTT)
    - 扫码录入时,如果二维码包含`push_server_url`字段,自动填充该地址
  - **网络连接测试**:点击"测试连接"按钮,执行以下检测:
    - 检测1:Ping服务器地址,测试网络可达性
    - 检测2:调用服务器健康检查API:`GET /api/health`,验证服务可用性
    - 检测3(信创模式):连接推送服务器,验证MQTT连接是否正常
    - 测试成功:显示绿色✅图标,文字"连接成功"
    - 测试失败:显示红色❌图标,文字"连接失败:具体错误原因"(如"无法访问服务器"、"服务器地址格式错误")
  - **操作按钮**:保存配置(蓝色)、退出(灰色)

**配置持久化**:
- [ ] 点击"保存配置"按钮后,配置信息保存到APP本地存储:
  - 使用SharedPreferences(Android)存储配置:
    - `server_url`:服务器地址
    - `push_server_url`:推送服务器地址(信创模式)
    - `push_mode`:推送模式("STANDARD"或"SELF_HOSTED")
  - 配置保存后跳转到登录页面
- [ ] 配置完成后,后续启动APP直接进入登录页面,不再显示通信配置页面
- [ ] 登录页面提供"修改服务器配置"按钮(右上角齿轮图标),点击后返回通信配置页面

**用户名密码登录**:
- [ ] 登录页面包含以下元素:
  - APP Logo和名称(顶部居中)
  - **用户名**(必填):输入框,支持中文、英文、数字
  - **密码**(必填):输入框,密码类型,支持明文/密文切换(眼睛图标)
  - **记住密码**(选填):复选框,默认勾选
    - 勾选时:登录成功后,用户名和密码保存到本地存储(使用Android Keystore加密存储密码)
    - 未勾选时:仅保存用户名,密码不保存
  - **登录按钮**(蓝色,全宽按钮)
  - **修改服务器配置链接**(右上角齿轮图标)
- [ ] 登录逻辑:
  - 点击"登录"按钮后,调用后端API:`POST /api/auth/login`
  - 请求参数:
    ```json
    {
      "username": "zhangsan",
      "password": "123456"
    }
    ```
  - 响应结果(成功):
    ```json
    {
      "success": true,
      "message": "登录成功",
      "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
        "user_id": 1001,
        "username": "zhangsan",
        "real_name": "张三",
        "dept_id": 2001,
        "dept_name": "一号车间",
        "roles": ["巡检员"]
      }
    }
    ```
  - 登录成功后:
    - 保存Token到本地存储(SharedPreferences)
    - 保存用户信息到本地存储(user_id、username、real_name、dept_id、dept_name)
    - 如果勾选"记住密码",使用Android Keystore加密存储用户名和密码
    - 跳转到"数据同步"页面

**数据更新检查**:
- [ ] 登录成功后,先检查服务器数据是否有更新:
  - 调用后端API:`GET /api/mobile/data-version`
  - 请求参数:无
  - 响应结果:
    ```json
    {
      "routes_version": "2025-11-02T14:30:15",
      "points_version": "2025-11-02T14:28:10",
      "items_version": "2025-10-25T10:15:00",
      "tasks_version": "2025-11-02T15:00:00"
    }
    ```
  - 对比本地保存的版本号(上次同步时间戳):
    - 如果版本号相同:无需同步,直接进入主页面
    - 如果版本号不同:强制进入数据同步页面,必须完成同步才能继续使用
    - 如果本地无版本号(首次登录):自动进入数据同步页面,执行全量同步
  - **数据一致性原则**:以服务器数据为准,本地数据必须与服务器保持一致

**数据同步页面**:
- [ ] 检测到数据更新时,自动进入数据同步页面,显示同步说明:
  - 顶部标题:"检测到数据更新"
  - 更新说明(显示有变化的数据):
    - "巡检路线已更新(最后更新:2025-11-02 14:30)"
    - "巡检点位已更新(最后更新:2025-11-02 14:28)"
    - "巡检任务已更新(最后更新:2025-11-02 15:00)"
  - 重要提示(红色文字):"为确保数据准确性,必须同步最新数据后才能开始巡检"
  - 底部按钮:仅显示"开始同步"按钮(蓝色),不提供"稍后同步"选项
- [ ] 点击"开始同步"后,显示同步进度:
  - 顶部标题:"正在同步数据..."
  - 同步进度条:显示百分比(0-100%)
  - 同步项列表(仅同步有更新的数据):
    - [ ] 同步巡检路线数据:调用`GET /api/mobile/routes`
    - [ ] 同步巡检点位数据:调用`GET /api/mobile/points`
    - [ ] 同步巡查项目数据:调用`GET /api/mobile/inspection-items`
    - [ ] 同步当前任务数据:调用`GET /api/mobile/tasks?status=NOT_STARTED,IN_PROGRESS`
  - 每个同步项显示状态:
    - 未开始:灰色○图标
    - 同步中:蓝色旋转◐图标
    - 成功:绿色✅图标
    - 失败:红色❌图标,点击显示错误详情
  - 底部按钮:
    - 同步成功:显示"开始巡检"按钮(蓝色),点击进入主页面
    - 同步失败:显示"重新同步"按钮(橙色),点击后重新执行同步
  - **禁止跳过**:同步页面不提供返回按钮和关闭按钮,必须完成同步才能继续
  - **离线处理**:如果用户当前处于离线状态,提示"当前无网络连接,请连接网络后进行数据同步",提供"退出应用"按钮

**数据同步实现**:
- [ ] 使用Android的SQLite数据库存储同步数据:
  - 创建表:`inspection_route`(巡检路线)
  - 创建表:`inspection_point`(巡检点位)
  - 创建表:`inspection_item`(巡查项目)
  - 创建表:`inspection_task`(巡检任务)
  - 创建表:`inspection_record`(巡检记录,离线数据)
  - 创建表:`sync_metadata`(同步元数据,保存各表的最后同步时间戳)
- [ ] 同步策略(**强制覆盖本地数据**):
  - **首次同步**(本地无数据):执行全量同步
    - 清空本地数据库中的路线、点位、项目表(避免脏数据)
    - 批量插入最新数据到本地SQLite
    - 保存各表的版本号到sync_metadata表
  - **增量同步**(本地有数据):仅同步有更新的表,**以服务器数据为准强制覆盖**
    - 对比服务器版本号与本地版本号
    - 如果路线表有更新:清空并重新插入路线数据(强制覆盖)
    - 如果点位表有更新:清空并重新插入点位数据(强制覆盖)
    - 如果项目表有更新:清空并重新插入项目数据(强制覆盖)
    - 如果任务表有更新:删除本地已完成的任务,清空未开始任务,重新插入最新任务(强制覆盖)
    - 更新本地版本号
  - **进行中任务的特殊处理**:
    - 如果本地有状态为IN_PROGRESS的任务,且服务器端该任务已不存在或已变更:
      - 保留本地IN_PROGRESS任务数据(避免丢失离线巡检中的数据)
      - 将该任务标记为"待上传"状态
      - 同步完成后提示用户:"检测到X个进行中的任务配置已变更,请尽快完成并上传,或联系管理员处理"
- [ ] 任务数据同步规则:
  - 仅同步未开始(NOT_STARTED)和进行中(IN_PROGRESS)的任务
  - 已完成(COMPLETED)的任务不同步(节省空间)
  - 本地已完成的任务不删除,保留用于历史查询
- [ ] 同步性能优化:
  - 使用批量插入(Batch Insert),每批100条记录
  - 使用事务(Transaction)保证数据一致性
  - 性能目标:
    - 首次全量同步:100条路线+500个点位+200个项目+50个任务≤10秒(4G网络)
    - 增量同步:仅同步有变化的表,≤5秒(4G网络)

**登录状态保持**:
- [ ] APP启动时检查登录状态:
  - 如果本地存储包含有效Token(未过期):
    - 调用`GET /api/mobile/data-version`检查数据更新
    - 如果有更新:强制进入数据同步页面,必须完成同步才能继续使用
    - 如果无更新:直接进入主页面
  - 如果Token过期或不存在:
    - 显示登录页面
    - 如果勾选了"记住密码",自动填充用户名和密码
- [ ] Token过期处理:
  - Token有效期:7天(后端配置)
  - Token过期后,APP自动跳转到登录页面,提示"登录已过期,请重新登录"
  - 支持Token刷新机制(可选):调用`POST /api/auth/refresh`,使用旧Token换取新Token

**异常处理**:
- [ ] 服务器地址格式错误:提示"服务器地址格式不正确,请输入http://或https://开头的完整地址"
- [ ] 网络连接失败:提示"无法连接到服务器,请检查网络设置或服务器地址是否正确"
- [ ] 用户名或密码错误:提示"用户名或密码错误,请重新输入"
- [ ] 登录接口超时(>10秒):提示"登录超时,请检查网络连接后重试"
- [ ] 数据同步失败:
  - 部分同步失败:显示警告,允许用户选择"继续使用(使用旧数据)"或"重新同步"
  - 全部同步失败:强制用户重新同步,不允许跳过

**安全说明**:
- [ ] 密码加密存储:
  - 使用Android Keystore存储密码加密密钥
  - 使用AES-256加密密码后保存到SharedPreferences
  - 解密时使用Keystore中的密钥
- [ ] Token安全:
  - Token使用JWT格式,包含用户ID、用户名、过期时间、签名
  - 所有API请求头包含`Authorization: Bearer <token>`
  - 后端验证Token签名和过期时间
- [ ] HTTPS支持:
  - 标准模式强制使用HTTPS,拒绝HTTP连接
  - 信创模式(私有化部署)可使用HTTP,由客户自行配置证书

**技术说明**:
- **开发框架**:Android原生开发(Java/Kotlin)
- **本地存储**:
  - SharedPreferences:存储配置、Token、用户信息
  - Android Keystore:加密存储密码
  - SQLite:存储巡检数据(路线、点位、项目、任务、离线记录)
- **网络库**:Retrofit + OkHttp
- **二维码扫描**:ZXing库
- **推送SDK**:
  - 标准模式:个推SDK或极光推送SDK
  - 信创模式:Eclipse Paho MQTT库(连接Mosquitto)

**REST API接口**:
- `GET /api/health`:健康检查
- `POST /api/auth/login`:用户登录
- `POST /api/auth/refresh`:刷新Token(可选)
- `GET /api/mobile/data-version`:获取数据版本信息(各表最后更新时间戳)
- `GET /api/mobile/routes`:获取巡检路线列表(包含关联的点位列表)
- `GET /api/mobile/points`:获取巡检点位列表(包含NFC卡ID、设备信息)
- `GET /api/mobile/inspection-items`:获取巡查项目列表(包含项目类型、配置)
- `GET /api/mobile/tasks`:获取巡检任务列表(支持状态筛选)

**UI交互说明**:
- **通信配置页面**:
  - 背景色:白色,顶部显示APP Logo
  - 输入框:Material Design风格,带浮动标签
  - 扫码按钮:输入框右侧,二维码图标,蓝色
  - 测试连接按钮:虚线边框,蓝色文字,点击后显示Loading动画
  - 测试结果:输入框下方显示,成功=绿色文字,失败=红色文字
- **登录页面**:
  - 布局:顶部Logo+标题,中间输入框,底部登录按钮
  - Logo大小:120dp×120dp
  - 输入框高度:48dp,圆角4dp
  - 记住密码复选框:Material Design Checkbox,蓝色主题
  - 登录按钮:高度48dp,圆角24dp,全宽,蓝色背景
- **数据同步页面**:
  - 进度条:Material Design LinearProgressIndicator,蓝色
  - 同步项列表:使用RecyclerView,每项包含图标、描述、状态
  - 状态图标:Material Design Icons,大小24dp
  - 开始巡检按钮:高度48dp,圆角24dp,全宽,蓝色背景

---

### Story 4.2: 巡检任务与路线列表

**作为** 巡检员
**我想要** 查看我的巡检任务和路线列表
**以便** 选择需要执行的巡检任务,进入巡检页面开始工作

**验收标准**:

**主页面布局**:
- [ ] 登录成功并完成数据同步后,进入主页面,采用底部导航栏(BottomNavigationBar)设计:
  - **任务**(首页):显示巡检任务列表
  - **记录**:显示历史巡检记录(Story 4.6实现)
  - **我的**:显示个人信息、离线数据管理、设置等
- [ ] 默认进入"任务"页面

**任务列表页面**:
- [ ] 顶部标题栏:
  - 左侧:APP名称或Logo
  - 中间:当前日期(YYYY-MM-DD 周X)
  - 右侧:刷新按钮(同步图标),点击后检查数据更新并同步
- [ ] 任务筛选器(顶部卡片):
  - **日期选择**:日期选择器,默认显示"今天",支持选择其他日期
  - **状态筛选**:Chip组合,包含"全部"、"未开始"、"进行中"、"已完成"
    - 默认选中"全部"
    - 点击Chip后筛选任务列表
- [ ] 任务列表展示:
  - 使用RecyclerView显示任务卡片列表
  - 每个任务卡片包含:
    - **路线名称**(大号粗体):如"一号车间日常巡检"
    - **任务日期**:如"2025-11-02 周六"
    - **时段信息**:如"早班(08:00-16:00)"或"3个时段"
    - **点位进度**:
      - 进度条:显示已检/应检比例(如"5/10")
      - 进度百分比:如"已完成50%"
      - 颜色:未开始=灰色,进行中=蓝色,已完成=绿色
    - **任务状态标签**(Tag):
      - 未开始:灰色,文字"未开始"
      - 进行中:蓝色,文字"进行中(X/Y)"
      - 已完成:绿色,文字"已完成"
    - **操作按钮**:
      - 未开始:"开始巡检"(蓝色按钮)
      - 进行中:"继续巡检"(橙色按钮)
      - 已完成:"查看详情"(灰色按钮)
- [ ] 任务列表排序规则:
  - 优先显示进行中的任务(置顶)
  - 其次显示未开始的任务(按时段开始时间升序)
  - 最后显示已完成的任务(按完成时间降序)
- [ ] 空状态提示:
  - 如果当天无任务:显示空状态图标,文字"今天暂无巡检任务"
  - 如果筛选结果为空:显示空状态图标,文字"未找到符合条件的任务"

**任务数据来源**:
- [ ] 从本地SQLite数据库读取任务列表:
  - 表:`inspection_task`
  - 查询条件:
    - `user_id = 当前登录用户ID`(如果任务表有分配字段)
    - `task_date = 选择的日期`
    - `status IN ('NOT_STARTED', 'IN_PROGRESS', 'COMPLETED')`(根据筛选器)
  - 关联查询:
    - 关联`inspection_route`表获取路线名称
    - 从`period_snapshot`字段解析时段信息
    - 计算点位进度:从本地巡检记录表统计已检点位数
- [ ] 任务分配逻辑(MVP阶段简化):
  - 如果任务表没有`assigned_user_id`字段:显示该用户所属部门的所有任务
  - 如果任务表有`assigned_user_id`字段:仅显示分配给当前用户的任务
  - Phase 2可扩展:支持Web管理端分配任务给特定巡检员

**开始巡检功能**:
- [ ] 点击任务卡片的"开始巡检"或"继续巡检"按钮:
  - 弹出二次确认对话框:"确定要开始巡检【一号车间日常巡检】吗?"
  - 确认后:
    - 更新任务状态为IN_PROGRESS:`UPDATE inspection_task SET status = 'IN_PROGRESS', start_time = ? WHERE task_id = ?`
    - 记录开始时间到本地数据库
    - 跳转到巡检执行页面(Story 4.3-4.5实现)
- [ ] 继续巡检逻辑:
  - 如果任务状态为IN_PROGRESS:直接进入巡检执行页面
  - 自动定位到上次巡检的点位(从本地巡检记录表读取最后一条记录的点位序号+1)

**巡检执行页面布局**(基础结构,详细功能在后续Story实现):
- [ ] 顶部导航栏:
  - 左侧:返回按钮(返回任务列表)
  - 中间:路线名称(如"一号车间日常巡检")
  - 右侧:更多菜单(三个点图标):
    - 跳检
    - 查看路线点位
    - 退出巡检
- [ ] 巡检进度卡片(顶部):
  - 当前点位进度:"1/10 已完成10%"
  - 进度条:视觉化显示进度
  - 任务信息:日期、时段
- [ ] 当前点位信息卡片(中部):
  - 点位序号:"第1个点位"
  - 点位名称:如"1号变压器"(初始显示"请读取NFC卡")
  - 点位编号:如"P001"
  - 设备类型:如"变压器"
  - 卡ID:如"04A2B3C4D5E6F7"(读卡后显示)
  - 是否强制拍照:如果强制拍照,显示红色"必须拍照"标签
- [ ] 巡查项目列表(中下部):
  - 显示该点位的所有巡查项目
  - 每个项目显示:项目名称、项目类型(状态型/数值型/文本型)、填写状态(未填写/已填写)
  - 项目卡片可点击,弹出填写弹框(Story 4.4实现)
- [ ] 底部操作按钮组(固定底部):
  - **读取NFC卡**(蓝色大按钮,全宽):点击后启动NFC读卡(Story 4.3实现)
  - **添加备注**(灰色按钮):读卡后激活(Story 4.5实现)
  - **完成当前点位**(绿色按钮):填写完成后激活,点击后跳转下一点位

**路线点位查看功能**:
- [ ] 点击顶部菜单的"查看路线点位",弹出对话框显示完整路线点位列表:
  - 对话框标题:"路线点位列表"
  - 列表显示:
    - 序号、点位名称、点位编号、设备类型、巡检状态(未检/已检)
    - 已检的点位显示绿色✅图标
    - 未检的点位显示灰色○图标
    - 当前点位高亮显示(蓝色背景)
  - 点击某个点位:可快速跳转到该点位(弹出确认对话框:"确定要跳转到【XXX】点位吗?")
  - 底部显示:总点位数、已检数、未检数
  - 关闭按钮

**退出巡检功能**:
- [ ] 点击顶部菜单的"退出巡检",弹出确认对话框:
  - 标题:"退出巡检"
  - 内容:"当前巡检任务尚未完成(已检5/10),确定要退出吗?"
  - 提示:"离线数据已保存,下次可继续巡检"
  - 按钮:"取消"(灰色)、"确定退出"(红色)
- [ ] 确定退出后:
  - 保存当前进度到本地数据库
  - 返回任务列表页面
  - 任务状态保持为IN_PROGRESS

**离线支持**:
- [ ] 所有数据从本地SQLite读取,无需网络连接
- [ ] 巡检过程中的所有操作(读卡、填写项目、拍照、备注)保存到本地数据库
- [ ] 顶部显示离线状态指示器:
  - 在线:显示绿色WiFi图标
  - 离线:显示灰色断开图标,文字"离线模式"

**数据上传入口**:
- [ ] 任务列表页面提供"上传离线数据"按钮(右上角上传图标):
  - 点击后显示离线数据数量:"待上传X条巡检记录"
  - 点击"开始上传"按钮,执行数据同步(Story 4.6实现)

**性能优化**:
- [ ] 任务列表使用RecyclerView+ViewHolder模式,支持大量任务流畅滚动
- [ ] 点位进度计算使用SQL聚合查询,避免多次查询:
  ```sql
  SELECT task_id, COUNT(*) as checked_count
  FROM inspection_record
  WHERE task_id IN (...)
  GROUP BY task_id
  ```
- [ ] 图片和视频仅显示缩略图,点击后加载原图(节省内存)

**技术说明**:
- **UI组件**:
  - RecyclerView:任务列表
  - CardView:任务卡片、点位信息卡片
  - BottomNavigationView:底部导航栏
  - ProgressBar:进度条
  - Chip:状态筛选器
- **本地数据库查询**:
  - 使用Room或原生SQLite
  - 任务列表:LEFT JOIN route表
  - 点位进度:聚合查询inspection_record表
- **状态管理**:
  - 使用ViewModel+LiveData管理任务列表状态
  - 任务状态变更时自动刷新列表

**REST API接口**(仅用于数据上传,后续Story实现):
- `POST /api/mobile/inspection-records/upload`:上传巡检记录(批量)

**UI交互说明**:
- **任务列表页面**:
  - 背景色:浅灰色(#F5F5F5)
  - 任务卡片:白色,圆角8dp,阴影elevation=2dp
  - 卡片间距:12dp
  - 任务状态Tag:圆角12dp,高度24dp
  - 操作按钮:高度40dp,圆角20dp
- **巡检执行页面**:
  - 背景色:白色
  - 进度卡片:蓝色渐变背景,白色文字
  - 点位信息卡片:白色,圆角8dp,阴影elevation=2dp
  - 巡查项目列表:每项高度56dp,分隔线1dp
  - 底部按钮组:固定底部,背景色白色,顶部阴影
  - 读取NFC卡按钮:高度56dp,圆角28dp,蓝色背景
- **路线点位对话框**:
  - 宽度:match_parent(左右边距16dp)
  - 高度:wrap_content(最大高度80%屏幕)
  - 列表项高度:48dp
  - 当前点位高亮:蓝色背景(#E3F2FD)
  - 已检点位:绿色✅图标(24dp)
  - 未检点位:灰色○图标(24dp)

---

### Story 4.3: NFC读卡识别与点位匹配

**作为** 巡检员
**我想要** 使用NFC读取点位卡片并自动识别点位信息
**以便** 确保巡检到达现场,防止作弊,准确记录巡检数据

**验收标准**:

**NFC功能检测与替代方案**:
- [ ] APP启动时检测设备是否支持NFC功能:
  - 使用Android NFC API检查:`NfcAdapter.getDefaultAdapter(context)`
  - 如果设备不支持NFC:
    - 显示提示对话框,标题"NFC功能提示"
    - 内容:"您的设备不支持NFC功能,将使用二维码扫描方式进行点位验证"
    - 按钮:"知道了"(蓝色)
    - 点击后进入应用,自动切换到二维码扫描模式
    - 在SharedPreferences中保存扫描模式:`scan_mode = "qrcode"`
  - 如果设备支持NFC但未开启:
    - 显示提示对话框,标题"开启NFC功能"
    - 内容:"检测到您的设备支持NFC功能但未开启,建议开启NFC以获得最佳体验。您也可以使用二维码扫描方式"
    - 按钮:"去开启"(蓝色)、"使用二维码"(灰色)
    - 点击"去开启":跳转到系统NFC设置页面
    - 点击"使用二维码":保存扫描模式为二维码,进入应用
  - 如果NFC已开启:
    - 正常进入应用,扫描模式为NFC
    - 保存扫描模式:`scan_mode = "nfc"`
- [ ] 进入巡检执行页面时,根据扫描模式显示不同UI:
  - **NFC模式**:
    - 显示"读取NFC卡"按钮(蓝色大按钮)
    - 右上角显示"切换扫码"图标按钮(可切换到二维码模式)
    - 如果NFC已关闭:底部显示黄色提示条,文字"NFC未开启",提供"去开启"和"切换扫码"按钮
  - **二维码模式**:
    - 显示"扫描二维码"按钮(绿色大按钮)
    - 右上角显示"切换NFC"图标按钮(仅设备支持NFC时显示,可切换回NFC模式)
- [ ] 扫描模式切换功能:
  - 点击右上角切换按钮,弹出确认对话框:
    - 标题:"切换扫描模式"
    - 内容:"是否切换到XXX模式?切换后需要重新验证点位"
    - 按钮:"确定"(蓝色)、"取消"(灰色)
  - 点击"确定"后:
    - 更新扫描模式到SharedPreferences
    - 刷新巡检执行页面UI
    - 清空当前点位验证状态

**读取NFC卡功能**:
- [ ] 点击"读取NFC卡"按钮:
  - 按钮文字变为"请将手机靠近NFC卡...",背景色从蓝色变为绿色
  - 按钮显示动画:呼吸灯效果(透明度0.5-1.0循环)
  - 启动NFC前台调度模式(Foreground Dispatch):
    ```java
    nfcAdapter.enableForegroundDispatch(activity, pendingIntent, intentFilters, techLists);
    ```
  - 屏幕保持常亮,防止锁屏
- [ ] NFC卡靠近手机时:
  - 触发NFC读取回调:`onNewIntent(Intent intent)`
  - 解析NFC卡数据:
    - 读取卡片UID(Unique Identifier):字节数组转十六进制字符串
    - 示例:`byte[] id = tag.getId()` → 转换为 `"04A2B3C4D5E6F7"`
  - 播放读卡成功音效(短促的"嘀"声)
  - 手机震动反馈(100ms)
  - 按钮恢复正常状态

**点位自动匹配**:
- [ ] 读取到卡ID后,立即在本地数据库中匹配点位信息:
  - 查询条件1:匹配当前路线下的点位
    ```sql
    SELECT p.* FROM inspection_point p
    JOIN inspection_route_point rp ON p.point_id = rp.point_id
    WHERE rp.route_id = ? AND p.card_id = ?
    ORDER BY rp.sequence_num
    ```
  - 如果查询结果为空:卡ID不在当前路线中
  - 如果查询结果有多个:取sequence_num最小的点位(理论上不应出现重复)
- [ ] 匹配成功:
  - 更新点位信息卡片:
    - 点位名称:如"1号变压器"(从灰色"请读取NFC卡"变为黑色点位名称)
    - 点位编号:如"P001"
    - 设备类型:如"变压器"
    - 卡ID:显示读取到的卡ID(如"04A2B3C4D5E6F7")
    - 如果设置了强制拍照:显示红色"必须拍照"标签
  - 加载该点位的巡查项目列表:
    - 从本地数据库查询:`SELECT * FROM inspection_item WHERE point_id = ?`
    - 显示在巡查项目列表区域
  - "添加备注"按钮激活(从灰色变为蓝色可点击)
  - 如果该点位已巡检过:
    - 显示提示:"该点位已巡检过(X分钟前),确定要重新巡检吗?"
    - 提供"重新巡检"和"跳过"按钮
- [ ] 匹配失败:
  - 弹出错误对话框:
    - 标题:"卡ID不匹配"(红色图标)
    - 内容:"读取到的卡ID【04A2B3C4D5E6F7】不在当前路线中,请检查是否读取了正确的NFC卡"
    - 按钮:"重新读卡"(蓝色)、"手动输入卡ID"(灰色)
  - 点位信息卡片保持初始状态(显示"请读取NFC卡")

**手动输入卡ID功能**:
- [ ] 点击"手动输入卡ID"按钮,弹出输入对话框:
  - 对话框标题:"手动输入卡ID"
  - 输入框:提示文字"请输入卡ID(十六进制)",如"04A2B3C4D5E6F7"
  - 输入规则:
    - 仅允许输入0-9、A-F、a-f字符
    - 自动转大写
    - 最大长度:20个字符
  - 按钮:"确定"(蓝色)、"取消"(灰色)
- [ ] 点击"确定"后:
  - 使用输入的卡ID进行点位匹配(逻辑同自动匹配)
  - 如果匹配成功:更新点位信息
  - 如果匹配失败:提示"卡ID不存在或不在本路线中"

**强制拍照检测**:
- [ ] 如果匹配到的点位设置了`is_photo_required = true`:
  - 点位信息卡片显示红色"必须拍照"标签
  - 自动弹出拍照界面(Story 4.4实现)
  - 拍照完成前,不允许填写巡查项目和完成当前点位
  - 如果用户关闭拍照界面:
    - 弹出警告:"该点位必须拍照,请完成拍照后继续"
    - 提供"重新拍照"和"退出巡检"按钮

**巡检记录保存**:
- [ ] 读卡成功并匹配到点位后,立即保存巡检记录到本地数据库:
  - 表:`inspection_record`
  - 字段:
    - `record_id`:UUID生成
    - `task_id`:当前任务ID
    - `point_id`:匹配到的点位ID
    - `card_id`:读取到的卡ID
    - `check_time`:读卡时间(当前时间戳)
    - `longitude`:当前GPS经度(如果有GPS权限)
    - `latitude`:当前GPS纬度(如果有GPS权限)
    - `is_photo_required`:是否强制拍照
    - `photo_count`:拍照数量(初始为0)
    - `status`:巡检状态("PENDING"待完成/"COMPLETED"已完成)
  - 插入记录后,更新巡检进度(已检点位数+1)

**GPS定位记录**(可选功能):
- [ ] 如果APP有定位权限:
  - 读卡时自动获取当前GPS坐标
  - 保存到巡检记录的longitude、latitude字段
  - 在点位信息卡片显示定位图标+精度(如"GPS定位(精度±10m)")
- [ ] 如果无定位权限或定位失败:
  - 经纬度字段保存为NULL
  - 不影响巡检流程

**顺序巡检提醒**:
- [ ] 如果读取到的点位不是当前应该巡检的点位(sequence_num不连续):
  - 弹出提示对话框:
    - 标题:"点位顺序提醒"(黄色图标)
    - 内容:"当前应巡检第X个点位,您读取的是第Y个点位,是否跳过第X个点位?"
    - 按钮:"继续巡检第Y个点位"(蓝色)、"返回巡检第X个点位"(灰色)
  - 点击"继续巡检第Y个点位":
    - 将第X个点位标记为跳检(自动记录跳检原因:"未按顺序巡检")
    - 继续巡检第Y个点位
  - 点击"返回巡检第X个点位":
    - 清空当前读卡数据,返回初始状态
    - 提示:"请读取第X个点位的NFC卡"

**NFC读卡超时**:
- [ ] 点击"读取NFC卡"按钮后,如果30秒内未读取到卡:
  - 按钮自动恢复正常状态
  - 显示Toast提示:"读卡超时,请重新点击读卡按钮"
  - 屏幕取消常亮

**异常处理**:
- [ ] NFC卡损坏或数据异常:
  - 捕获异常:`TagLostException`、`IOException`
  - 提示:"读卡失败,请检查NFC卡是否损坏或重新读取"
  - 记录错误日志
- [ ] 多张NFC卡同时靠近:
  - 提示:"检测到多张NFC卡,请单独读取一张卡"
- [ ] 手机NFC天线位置:
  - 首次进入巡检页面时,显示引导提示(可关闭):
    - 图示:手机背面NFC天线位置(一般在摄像头附近或中央)
    - 文字:"请将手机背面靠近NFC卡中心位置,距离1-3cm"

**技术说明**:
- **NFC技术**:
  - 使用Android NFC API:`android.nfc.*`
  - 支持的NFC标准:ISO 14443A/B(常用RFID卡)
  - 读取模式:Foreground Dispatch(前台调度模式)
  - 卡片UID读取:`tag.getId()`转十六进制
- **数据库操作**:
  - 点位匹配:使用JOIN查询,确保卡ID在当前路线中
  - 巡检记录:实时插入本地SQLite
  - 事务保证:读卡+保存记录使用事务
- **权限要求**:
  - 必需权限:`android.permission.NFC`
  - 可选权限:`android.permission.ACCESS_FINE_LOCATION`(GPS定位)
  - 可选权限:`android.permission.VIBRATE`(震动反馈)
- **性能优化**:
  - NFC读卡回调在主线程,数据库操作使用异步线程
  - 点位匹配查询添加索引:`idx_card_id(card_id)`

**REST API接口**(无,本功能完全离线):
- 无需调用后端API,所有数据从本地SQLite读取

**UI交互说明**:
- **读取NFC卡按钮**:
  - 正常状态:蓝色背景,白色文字"读取NFC卡",高度56dp
  - 读卡中状态:绿色背景,白色文字"请将手机靠近NFC卡...",呼吸灯动画
  - 成功状态:短暂显示绿色✅图标(0.5秒),然后恢复正常状态
  - 失败状态:短暂显示红色❌图标(0.5秒),然后恢复正常状态
- **点位信息卡片**:
  - 未读卡:灰色文字"请读取NFC卡",卡片背景浅灰色
  - 已读卡:黑色文字显示点位信息,卡片背景白色
  - 强制拍照标签:红色背景,白色文字"必须拍照",圆角4dp
  - 卡ID显示:使用等宽字体(Monospace),灰色,字号12sp
- **匹配失败对话框**:
  - 宽度:300dp,圆角8dp
  - 标题图标:红色警告三角形(24dp)
  - 标题文字:16sp,加粗
  - 内容文字:14sp,灰色
  - 卡ID高亮:使用`<code>`标签,灰色背景,等宽字体
  - 按钮高度:40dp,圆角20dp
- **手动输入对话框**:
  - 宽度:280dp,圆角8dp
  - 输入框:高度48dp,灰色边框,提示文字浅灰色
  - 输入字符实时转大写
  - 确定按钮:蓝色,禁用状态灰色(输入为空时禁用)
- **顺序巡检提醒对话框**:
  - 标题图标:黄色警告图标(24dp)
  - 按钮:继续巡检(蓝色)、返回巡检(灰色)

**用户引导**(首次使用):
- [ ] 首次进入巡检页面时,显示引导遮罩层:
  - 高亮"读取NFC卡"按钮
  - 显示说明文字:"点击此按钮,然后将手机背面靠近NFC卡"
  - 显示手机示意图,标注NFC天线位置
  - 底部按钮:"我知道了"(蓝色),点击后关闭引导
  - 引导仅显示一次,使用SharedPreferences记录

---

### Story 4.3.1: 二维码扫描替代方案

**作为** 巡检员
**我想要** 使用相机扫描点位二维码进行点位验证
**以便** 在设备不支持NFC或NFC故障时,仍能完成巡检任务

**验收标准**:

**二维码扫描功能**:
- [ ] 在巡检执行页面,当处于"二维码模式"时:
  - 显示"扫描二维码"按钮(绿色大按钮,全宽)
  - 按钮图标:二维码图标
  - 按钮文字:"扫描点位二维码"
- [ ] 点击"扫描二维码"按钮:
  - 启动相机扫描界面(全屏)
  - 使用ZXing库进行二维码识别:`IntentIntegrator`
  - 扫描界面UI:
    - 中央显示扫描框(正方形,边长200dp)
    - 扫描框四个角显示绿色装饰线(长度20dp,宽度3dp)
    - 扫描框内显示扫描线动画(上下移动,绿色,2秒循环)
    - 顶部显示提示文字:"请将二维码对准扫描框"(白色文字,半透明黑色背景)
    - 底部显示"取消"按钮(白色文字,圆形背景)
  - 启动闪光灯开关按钮(右下角,月亮/太阳图标)
- [ ] 扫描到二维码时:
  - 播放扫描成功音效(短促的"嘀"声)
  - 手机震动反馈(100ms)
  - 关闭扫描界面,返回巡检执行页面
  - 解析二维码内容,获取点位ID

**二维码内容格式**:
- [ ] 二维码内容为JSON格式:
  ```json
  {
    "type": "inspection_point",
    "pointId": 1001,
    "pointCode": "P001",
    "checksum": "a1b2c3d4"
  }
  ```
- [ ] 字段说明:
  - `type`:固定值"inspection_point",用于识别二维码类型
  - `pointId`:点位ID(数字)
  - `pointCode`:点位编号(字符串,用于人工核对)
  - `checksum`:校验和(MD5,防止二维码伪造)
- [ ] 校验和计算规则:
  - 原始字符串:`{pointId}_{pointCode}_{SECRET_KEY}`
  - 示例:`1001_P001_INSPECTION_SECRET_2025`
  - MD5哈希后取前8位:`md5(原始字符串).substring(0, 8)`

**点位自动匹配**(二维码模式):
- [ ] 解析二维码内容后,进行以下验证:
  1. **格式验证**:
     - 检查JSON格式是否正确
     - 检查必需字段是否存在(type、pointId、pointCode、checksum)
     - 如果格式错误:提示"二维码格式错误,请扫描正确的点位二维码"
  2. **类型验证**:
     - 检查type字段是否为"inspection_point"
     - 如果类型错误:提示"这不是点位二维码,请扫描正确的二维码"
  3. **校验和验证**:
     - 根据pointId和pointCode计算校验和
     - 对比二维码中的checksum字段
     - 如果校验失败:提示"二维码校验失败,可能是伪造的二维码"
  4. **点位匹配**:
     - 在本地数据库中查询点位信息:
       ```sql
       SELECT p.* FROM inspection_point p
       JOIN inspection_route_point rp ON p.point_id = rp.point_id
       WHERE rp.route_id = ? AND p.point_id = ?
       ORDER BY rp.sequence_num
       ```
     - 如果查询结果为空:提示"该点位不在当前巡检路线中"
- [ ] 验证成功后:
  - 更新点位信息卡片(逻辑同NFC模式):
    - 点位名称:显示点位名称
    - 点位编号:显示pointCode
    - 验证方式:显示"二维码验证"标签(绿色)
    - 验证时间:显示扫码时间
  - 加载该点位的巡查项目列表
  - "添加备注"按钮激活
  - 继续后续巡检流程(与NFC模式相同)

**巡检记录保存**(二维码模式):
- [ ] 扫码成功并验证通过后,保存巡检记录到本地数据库:
  - 表:`inspection_record`
  - 字段:
    - `record_id`:UUID生成
    - `task_id`:当前任务ID
    - `point_id`:扫描到的点位ID
    - `verification_method`:验证方式,固定值"QRCODE"
    - `qrcode_content`:二维码原始内容(JSON字符串,用于追溯)
    - `check_time`:扫码时间(当前时间戳)
    - `longitude`:当前GPS经度(如果有GPS权限)
    - `latitude`:当前GPS纬度(如果有GPS权限)
    - `is_photo_required`:是否强制拍照
    - `photo_count`:拍照数量(初始为0)
    - `status`:巡检状态("PENDING"待完成/"COMPLETED"已完成)
  - 插入记录后,更新巡检进度

**顺序巡检提醒**(二维码模式):
- [ ] 与NFC模式逻辑相同:
  - 如果扫描到的点位不是当前应该巡检的点位:
    - 弹出"点位顺序提醒"对话框
    - 提供"继续巡检"和"返回巡检"选项

**异常处理**:
- [ ] 相机权限未授予:
  - 提示:"需要相机权限才能扫描二维码,请在设置中授予权限"
  - 提供"去设置"按钮(跳转到应用权限设置页面)
- [ ] 扫描超时(60秒内未扫描到二维码):
  - 自动关闭扫描界面
  - 显示Toast提示:"扫描超时,请重新点击扫码按钮"
- [ ] 二维码损坏或无法识别:
  - 提示:"无法识别二维码,请确保二维码清晰可见"
  - 提供"重新扫描"按钮
- [ ] 光线不足:
  - 扫描界面自动显示提示:"光线不足,建议打开闪光灯"
  - 高亮闪光灯开关按钮(闪烁3次)
- [ ] 连续扫描失败3次:
  - 弹出帮助对话框:
    - 标题:"扫码帮助"
    - 内容:
      - "1. 确保二维码在扫描框内且清晰可见"
      - "2. 调整手机与二维码的距离(建议10-20cm)"
      - "3. 如果光线不足,请打开闪光灯"
      - "4. 如果二维码损坏,请联系管理员重新生成"
    - 按钮:"知道了"(蓝色)

**技术说明**:
- **二维码扫描库**:
  - 使用ZXing库(com.journeyapps:zxing-android-embedded:4.3.0)
  - 扫描类型:QR_CODE(二维码)
  - 扫描模式:`IntentIntegrator.QR_CODE_MODE`
- **相机权限**:
  - 必需权限:`android.permission.CAMERA`
  - 运行时动态申请权限(Android 6.0+)
- **性能优化**:
  - 二维码解析使用异步线程(避免UI卡顿)
  - 扫描成功后立即停止相机预览(节省电量)
  - 扫描界面使用SurfaceView(低延迟)
- **安全机制**:
  - 校验和验证(防伪造)
  - SECRET_KEY存储在应用代码中(混淆处理)
  - 二维码内容记录到数据库(可追溯)

**REST API接口**(无,本功能完全离线):
- 无需调用后端API,所有数据从本地SQLite读取

**UI交互说明**:
- **扫描二维码按钮**:
  - 正常状态:绿色背景,白色文字"扫描点位二维码",二维码图标,高度56dp
  - 点击后:直接打开相机扫描界面(无loading动画)
- **扫描界面**:
  - 全屏显示,状态栏透明
  - 背景:相机实时预览画面
  - 扫描框:白色半透明遮罩,中央透明区域(200dp正方形)
  - 扫描线:绿色,高度2dp,上下移动动画(2秒周期)
  - 提示文字:白色,字号16sp,半透明黑色背景(圆角4dp,padding 8dp)
  - 闪光灯按钮:右下角,距离底部80dp,白色圆形背景(48dp),图标24dp
  - 取消按钮:底部居中,白色文字,半透明黑色背景(圆角24dp,宽度100dp,高度48dp)
- **验证方式标签**:
  - 二维码验证:绿色背景,白色文字"二维码验证",圆角4dp
  - NFC验证:蓝色背景,白色文字"NFC验证",圆角4dp
- **点位信息卡片**(二维码模式):
  - 显示"验证方式:二维码扫描"
  - 显示"验证时间:2025-01-15 08:30:15"
  - 不显示卡ID字段(二维码模式无卡ID)

**用户引导**(首次使用二维码模式):
- [ ] 首次进入二维码模式时,显示引导遮罩层:
  - 高亮"扫描二维码"按钮
  - 显示说明文字:"点击此按钮,使用相机扫描点位上的二维码"
  - 显示二维码示意图
  - 底部按钮:"我知道了"(绿色),点击后关闭引导
  - 引导仅显示一次,使用SharedPreferences记录:`qrcode_guide_shown = true`

---

### Story 4.4: 强制拍照与巡查项目填写

**作为** 巡检员
**我想要** 为巡检点拍照并填写巡查项目
**以便** 记录设备状态和发现的问题,完成规范化的巡检流程

**验收标准**:

**强制拍照功能**:
- [ ] 读取NFC卡并匹配到点位后,如果该点位设置了`is_photo_required = true`:
  - 自动弹出拍照界面
  - 拍照界面顶部显示提示:\"该点位必须拍照,请拍摄设备全景照片\"
  - 底部显示操作按钮:\"拍摄照片\"(蓝色大按钮)、\"取消\"(灰色)
- [ ] 点击\"拍摄照片\"按钮:
  - 调用Android相机API:`Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE)`
  - 设置照片保存路径:`Uri photoUri = FileProvider.getUriForFile(...)`
  - 启动相机Activity:`startActivityForResult(intent, REQUEST_CODE_CAMERA)`
- [ ] 拍照完成回调:`onActivityResult()`
  - 读取拍摄的照片文件
  - 显示照片预览(可重新拍摄)
  - 照片预览界面包含:
    - 顶部:照片预览图(全屏显示)
    - 底部操作按钮:\"重新拍摄\"(灰色)、\"确认使用\"(蓝色)
- [ ] 点击\"确认使用\"后:
  - 压缩照片:使用Bitmap压缩,目标大小≤1MB,分辨率≤1920×1080
  - 保存到本地存储:
    - 保存路径:`/storage/emulated/0/Android/data/{package}/files/inspection_photos/{record_id}_{timestamp}.jpg`
    - 文件名格式:`{record_id}_{timestamp}.jpg`
  - 更新巡检记录表:
    - `photo_count`:照片数量+1
    - 如果有多张照片,拼接文件路径:`photo1.jpg,photo2.jpg,photo3.jpg`
  - 关闭拍照界面,返回巡检执行页面

**非强制拍照功能**:
- [ ] 如果点位未设置强制拍照(`is_photo_required = false`):
  - 巡检执行页面显示\"添加照片\"按钮(可选,灰色)
  - 点击后弹出选择对话框:
    - \"拍摄照片\":调用相机拍照
    - \"从相册选择\":调用系统相册选择已有照片
    - \"取消\"
- [ ] 从相册选择照片:
  - 调用相册选择器:`Intent intent = new Intent(Intent.ACTION_PICK, MediaStore.Images.Media.EXTERNAL_CONTENT_URI)`
  - 支持多选(最多选择9张照片)
  - 选择完成后,压缩并保存到本地存储(逻辑同拍照)
- [ ] 照片列表显示:
  - 在巡检执行页面的\"照片\"区域,显示已添加的照片缩略图(3列网格布局)
  - 每张照片缩略图包含:
    - 照片预览图(100dp×100dp)
    - 右上角删除按钮(红色×图标)
  - 点击缩略图:全屏预览照片,支持左右滑动切换
  - 点击删除按钮:
    - 弹出确认对话框:\"确定要删除该照片吗?\"
    - 确认后删除照片文件,更新photo_count

**照片压缩算法**:
- [ ] 压缩参数:
  - 目标文件大小:≤1MB
  - 目标分辨率:≤1920×1080(长边1920,短边等比缩放)
  - 压缩质量:JPEG质量85%(Bitmap.compress第二参数)
- [ ] 压缩逻辑:
  ```java
  // 读取原图
  BitmapFactory.Options options = new BitmapFactory.Options();
  options.inJustDecodeBounds = true;
  BitmapFactory.decodeFile(photoPath, options);

  // 计算缩放比例
  int scale = 1;
  int maxDimension = 1920;
  while (options.outWidth / scale > maxDimension || options.outHeight / scale > maxDimension) {
      scale *= 2;
  }

  // 解码并压缩
  options.inJustDecodeBounds = false;
  options.inSampleSize = scale;
  Bitmap bitmap = BitmapFactory.decodeFile(photoPath, options);

  // 保存压缩后的照片
  FileOutputStream fos = new FileOutputStream(compressedPath);
  bitmap.compress(Bitmap.CompressFormat.JPEG, 85, fos);
  fos.close();
  ```
- [ ] 性能要求:单张照片压缩时间≤1秒

**巡查项目加载**:
- [ ] 读卡成功并匹配到点位后,从本地数据库加载该点位的巡查项目列表:
  - 查询条件:`SELECT * FROM inspection_item WHERE point_id = ? ORDER BY sequence_num`
  - 显示在巡检执行页面的\"巡查项目\"区域
- [ ] 巡查项目列表展示:
  - 使用RecyclerView显示项目卡片列表
  - 每个项目卡片包含:
    - **项目名称**(大号粗体):如\"设备运行状态\"
    - **项目类型标签**(Chip):状态型/数值型/文本型
    - **填写状态图标**:
      - 未填写:灰色○图标,文字\"待填写\"
      - 已填写:绿色✅图标,文字\"已填写\"
    - **填写内容预览**(已填写时显示):如\"正常\"、\"温度:45.2℃\"、\"设备运行正常,无异常\"
    - **点击整个卡片**:弹出填写对话框

**状态型项目填写**:
- [ ] 点击状态型项目卡片,弹出填写对话框:
  - 对话框标题:项目名称(如\"设备运行状态\")
  - 对话框内容:
    - 说明文字:\"请选择设备当前状态\"
    - 状态选项列表(单选):从项目配置`allowed_values`字段解析
      - 示例配置:`{\"allowed_values\": [\"正常\", \"异常\", \"停机\"]}`
      - 显示为Radio Button列表,每个选项占一行
    - 备注输入框(选填):TEXTAREA,提示文字\"如有异常,请详细描述\"
  - 操作按钮:\"取消\"(灰色)、\"确定\"(蓝色)
- [ ] 点击\"确定\"后:
  - 验证是否选择了状态(必填)
  - 如果未选择,提示\"请选择设备状态\"
  - 如果已选择:
    - 保存到本地数据库:`inspection_record_item`表
    - 字段:`record_item_id`(UUID)、`record_id`、`item_id`、`item_value`(如\"正常\")、`item_remark`(备注)、`fill_time`(填写时间)
    - 更新项目卡片状态为\"已填写\",显示填写内容

**数值型项目填写**:
- [ ] 点击数值型项目卡片,弹出填写对话框:
  - 对话框标题:项目名称(如\"设备温度\")
  - 对话框内容:
    - 说明文字:\"请填写设备当前温度(单位:℃)\"
    - 数值输入框:
      - 输入类型:number(仅允许输入数字和小数点)
      - 提示文字:\"请输入数值\"
      - 单位显示:输入框右侧显示单位(从项目配置`unit`字段读取)
    - 范围提示(如果配置了范围):
      - 显示\"正常范围:0-100℃\"(从项目配置`value_range`字段解析)
      - 示例配置:`{\"unit\": \"℃\", \"value_range\": {\"min\": 0, \"max\": 100}}`
    - 备注输入框(选填):TEXTAREA,提示文字\"如有异常,请详细描述\"
  - 操作按钮:\"取消\"(灰色)、\"确定\"(蓝色)
- [ ] 点击\"确定\"后:
  - 验证数值是否填写(必填)
  - 验证数值格式:使用正则表达式`^-?\\d+(\\.\\d+)?$`
  - 验证数值范围(如果配置了范围):
    - 如果数值<min或数值>max:
      - 弹出警告对话框:\"输入值超出正常范围(0-100℃),是否确认提交?\"
      - 按钮:\"重新输入\"(灰色)、\"确认提交\"(橙色)
    - 如果在范围内:直接保存
  - 保存到本地数据库:`inspection_record_item`表
  - 字段:`item_value`保存为字符串(如\"45.2\")
  - 更新项目卡片状态为\"已填写\",显示填写内容:\"温度:45.2℃\"

**文本型项目填写**:
- [ ] 点击文本型项目卡片,弹出填写对话框:
  - 对话框标题:项目名称(如\"设备巡检备注\")
  - 对话框内容:
    - 说明文字:\"请描述设备当前状况\"
    - 文本输入框:
      - 输入类型:TEXTAREA,多行输入
      - 提示文字:\"请输入详细描述\"
      - 最大长度:500字符(输入框下方显示字符计数:\"0/500\")
  - 操作按钮:\"取消\"(灰色)、\"确定\"(蓝色)
- [ ] 点击\"确定\"后:
  - 验证文本是否填写(必填)
  - 验证文本长度≤500字符
  - 如果超出长度,提示\"输入内容不能超过500字符\"
  - 保存到本地数据库:`inspection_record_item`表
  - 字段:`item_value`保存输入的文本
  - 更新项目卡片状态为\"已填写\",显示填写内容摘要(最多显示前50字符)

**完成当前点位功能**:
- [ ] \"完成当前点位\"按钮激活条件:
  - 如果点位设置了强制拍照:必须拍摄至少1张照片
  - 所有巡查项目必须填写完成(状态为\"已填写\")
  - 如果未满足条件,按钮显示为禁用状态(灰色)
  - 鼠标悬停显示提示:\"请先完成拍照和填写所有巡查项目\"
- [ ] 点击\"完成当前点位\"按钮:
  - 更新巡检记录状态:`UPDATE inspection_record SET status = 'COMPLETED' WHERE record_id = ?`
  - 更新巡检进度:已检点位数+1
  - 自动跳转到下一个点位:
    - 查询当前路线的下一个点位(sequence_num+1)
    - 如果存在下一个点位:
      - 清空当前页面数据
      - 显示下一个点位的序号和名称(初始状态:\"请读取NFC卡\")
      - 底部\"读取NFC卡\"按钮恢复正常状态
    - 如果已是最后一个点位:
      - 弹出完成提示对话框:\"恭喜!您已完成本次巡检任务的所有点位\"
      - 显示巡检汇总信息:
        - 总点位数:10个
        - 已检点位数:10个
        - 拍照总数:15张
        - 耗时:45分钟
      - 操作按钮:\"查看巡检记录\"(蓝色)、\"返回任务列表\"(灰色)

**巡查项目数据表结构**:
- [ ] 本地SQLite表:`inspection_record_item`
  - **字段**:
    - record_item_id(TEXT,主键,UUID):巡检记录项ID
    - record_id(TEXT,外键→inspection_record.record_id):巡检记录ID
    - item_id(BIGINT,外键→inspection_item.item_id):巡查项目ID
    - item_name(TEXT):项目名称(冗余存储,方便离线查看)
    - item_type(TEXT):项目类型(STATUS/NUMBER/TEXT)
    - item_value(TEXT):填写值(状态型存\"正常\",数值型存\"45.2\",文本型存描述文字)
    - item_unit(TEXT,可空):单位(数值型项目,如\"℃\")
    - item_remark(TEXT,可空):备注
    - fill_time(INTEGER):填写时间(Unix时间戳)
  - **索引**:
    - idx_record(record_id):加速查询某条巡检记录的所有项目
    - idx_item(item_id):加速统计项目填写情况

**离线数据存储**:
- [ ] 照片文件存储:
  - 路径:`/storage/emulated/0/Android/data/{package}/files/inspection_photos/`
  - 文件名格式:`{record_id}_{timestamp}.jpg`
  - 压缩后的照片保存到该目录
  - APP卸载时自动删除(使用Android私有目录)
- [ ] 巡检记录项存储:
  - 实时保存到本地SQLite:`inspection_record_item`表
  - 填写完成后立即INSERT,无需等待提交
- [ ] 数据同步策略(后续Story 4.6实现):
  - 巡检完成后,上传照片到服务器
  - 上传巡检记录项到服务器
  - 服务器保存照片到OSS或本地存储
  - 服务器保存巡检记录项到MySQL

**异常处理**:
- [ ] 相机调用失败:
  - 捕获异常:`ActivityNotFoundException`
  - 提示:\"无法启动相机,请检查相机权限或设备相机是否正常\"
  - 提供\"重试\"和\"取消\"按钮
- [ ] 存储空间不足:
  - 拍照前检查剩余空间:使用`StatFs`类获取可用空间
  - 如果可用空间<100MB,提示:\"存储空间不足,请清理后重试\"
  - 禁用拍照和添加照片功能
- [ ] 照片压缩失败:
  - 捕获异常:`OutOfMemoryError`
  - 提示:\"照片压缩失败,请重新拍摄\"
  - 提供\"重新拍摄\"按钮
- [ ] 照片文件丢失:
  - 读取照片时捕获`FileNotFoundException`
  - 显示占位图,提示\"照片文件丢失\"
  - 允许重新拍摄或从相册选择
- [ ] 巡查项目配置异常:
  - 如果`allowed_values`或`value_range`字段为空或格式错误:
    - 状态型项目:显示\"配置错误,无法填写\"
    - 数值型项目:不显示范围提示,仅验证数值格式
    - 记录警告日志

**权限要求**:
- [ ] 相机权限:`android.permission.CAMERA`
  - 首次使用时请求权限
  - 如果用户拒绝:提示\"需要相机权限才能拍照,请在系统设置中开启\"
- [ ] 存储权限(Android 10以下):
  - `android.permission.WRITE_EXTERNAL_STORAGE`
  - `android.permission.READ_EXTERNAL_STORAGE`
  - Android 10及以上使用Scoped Storage,无需该权限
- [ ] 相册权限:`android.permission.READ_MEDIA_IMAGES`(Android 13+)

**技术说明**:
- **拍照实现**:
  - 使用Intent调用系统相机:`Intent(MediaStore.ACTION_IMAGE_CAPTURE)`
  - 使用FileProvider共享文件URI,避免FileUriExposedException
  - AndroidManifest.xml配置:
    ```xml
    <provider
        android:name="androidx.core.content.FileProvider"
        android:authorities="${applicationId}.fileprovider"
        android:exported="false"
        android:grantUriPermissions="true">
        <meta-data
            android:name="android.support.FILE_PROVIDER_PATHS"
            android:resource="@xml/file_paths" />
    </provider>
    ```
- **照片压缩**:
  - 使用BitmapFactory.Options的inSampleSize参数缩放
  - 使用Bitmap.compress压缩质量
  - 压缩算法时间复杂度:O(width×height)
- **照片显示**:
  - 缩略图使用Glide库加载,支持缓存和内存优化
  - 全屏预览使用PhotoView库,支持缩放和滑动
- **数据库操作**:
  - 使用Room或原生SQLite
  - 填写项目时使用事务,确保数据一致性
- **UI组件**:
  - RecyclerView:巡查项目列表、照片网格
  - Dialog:填写对话框、照片预览
  - RadioButton:状态型项目选择
  - EditText:数值型和文本型项目输入
  - ImageView:照片显示

**REST API接口**(后续Story 4.6实现,用于数据上传):
- `POST /api/mobile/inspection-records/upload`:上传巡检记录(包含照片和项目数据)

**UI交互说明**:
- **拍照界面**:
  - 全屏相机预览
  - 底部拍摄按钮:圆形,蓝色,直径64dp
  - 顶部提示条:黄色背景,显示\"该点位必须拍照\"
- **照片预览界面**:
  - 全屏照片显示
  - 底部操作栏:白色背景,高度56dp
  - 重新拍摄按钮:灰色,高度40dp
  - 确认使用按钮:蓝色,高度40dp
- **照片列表**:
  - 3列网格布局,间距8dp
  - 照片缩略图:正方形,100dp×100dp,圆角4dp
  - 删除按钮:右上角,红色圆形,直径24dp
- **巡查项目卡片**:
  - 白色背景,圆角8dp,阴影elevation=2dp
  - 卡片高度:72dp
  - 项目名称:16sp,加粗
  - 项目类型标签:12sp,圆角12dp,高度24dp
  - 填写状态图标:24dp
- **填写对话框**:
  - 宽度:300dp,圆角8dp
  - 标题:16sp,加粗,黑色
  - 说明文字:14sp,灰色
  - 输入框:高度48dp,灰色边框
  - 按钮高度:40dp,圆角20dp
  - 状态选项:Radio Button,每项高度48dp
  - 备注输入框:TEXTAREA,高度120dp
- **完成点位按钮**:
  - 正常状态:绿色背景,白色文字\"完成当前点位\"
  - 禁用状态:灰色背景,白色文字,不可点击
  - 高度:56dp,圆角28dp,全宽
- **完成提示对话框**:
  - 宽度:300dp,圆角8dp
  - 顶部图标:绿色✅(48dp)
  - 标题:\"恭喜!巡检任务已完成\"(18sp,加粗)
  - 汇总信息:14sp,灰色,每项一行
  - 操作按钮:高度40dp,圆角20dp

---

### Story 4.5: 备注功能与跳检处理

**作为** 巡检员
**我想要** 为巡检点添加备注和处理跳检情况
**以便** 记录特殊情况和无法巡检的点位,确保巡检流程的完整性和灵活性

**验收标准**:

**点位备注功能**:
- [ ] 读卡成功并匹配到点位后,\"添加备注\"按钮激活(从灰色变为蓝色可点击)
- [ ] 点击\"添加备注\"按钮,弹出备注输入对话框:
  - 对话框标题:\"添加巡检备注\"
  - 对话框内容:
    - 说明文字:\"请输入本次巡检的备注信息(选填)\"
    - 文本输入框:
      - 输入类型:TEXTAREA,多行输入
      - 提示文字:\"如设备有异常、特殊情况或其他需要说明的内容,请在此描述\"
      - 最大长度:1000字符(输入框下方显示字符计数:\"0/1000\")
    - 已有备注显示(如果之前添加过备注):
      - 显示为可编辑文本框,预填充之前的备注内容
  - 操作按钮:\"取消\"(灰色)、\"确定\"(蓝色)
- [ ] 点击\"确定\"后:
  - 验证文本长度≤1000字符
  - 如果超出长度,提示\"备注内容不能超过1000字符\"
  - 保存到巡检记录表:
    - `UPDATE inspection_record SET remark = ?, update_time = ? WHERE record_id = ?`
  - 更新巡检执行页面备注显示区域:
    - 显示备注内容摘要(最多显示前100字符,超出显示\"...\")
    - 提供\"查看全部\"按钮(点击后展开显示完整备注)
    - 提供\"编辑\"按钮(点击后重新打开备注输入对话框)

**备注显示**:
- [ ] 巡检执行页面的\"备注\"区域(位于巡查项目列表下方):
  - 未添加备注时:
    - 显示灰色提示文字:\"暂无备注\"
    - 显示\"添加备注\"按钮(蓝色虚线边框)
  - 已添加备注时:
    - 显示备注内容卡片:
      - 卡片背景色:浅黄色(#FFFBEA)
      - 左侧图标:备注图标(黄色)
      - 中间文字:备注内容摘要(最多100字符)
      - 右侧操作按钮:\"查看全部\"、\"编辑\"(灰色文字链接)
    - 点击\"查看全部\":弹出对话框,显示完整备注内容(只读模式)
    - 点击\"编辑\":重新打开备注输入对话框,可修改备注

**跳检功能入口**:
- [ ] 巡检执行页面顶部菜单(三个点图标)提供\"跳检\"选项
- [ ] 点击\"跳检\"后,弹出跳检确认对话框:
  - 对话框标题:\"跳过当前点位\"(橙色警告图标)
  - 对话框内容:
    - 警告文字:\"确定要跳过当前点位吗?跳检需要填写原因\"
    - 跳检原因选择(单选):
      - Radio Button列表,预设跳检原因选项:
        - \"设备不可达\"(如设备位置封闭、无法进入)
        - \"设备停机检修\"
        - \"设备已拆除\"
        - \"NFC卡损坏或丢失\"
        - \"其他原因\"(选择后显示文本输入框,必须输入详细原因)
    - 备注输入框(选填):TEXTAREA,提示文字\"请详细描述跳检原因\"
  - 操作按钮:\"取消\"(灰色)、\"确认跳检\"(橙色)

**跳检原因验证**:
- [ ] 点击\"确认跳检\"后:
  - 验证是否选择了跳检原因(必填)
  - 如果未选择,提示\"请选择跳检原因\"
  - 如果选择\"其他原因\":
    - 验证是否输入了详细原因(必填)
    - 如果未输入,提示\"请输入详细的跳检原因\"
    - 验证文本长度≤500字符
  - 如果验证通过,执行跳检操作

**跳检记录保存**:
- [ ] 跳检确认后,保存跳检记录到本地数据库:
  - 表:`inspection_record`
  - 字段更新:
    - `status`:设置为\"SKIPPED\"(跳检状态)
    - `skip_reason`:保存跳检原因(如\"设备不可达\")
    - `skip_remark`:保存跳检备注(如果填写了)
    - `check_time`:保存跳检时间(当前时间戳)
    - `point_id`:保存跳过的点位ID(如果已读卡)
    - `card_id`:保存为NULL(因为未读卡或无法读卡)
- [ ] 跳检后的处理流程:
  - 更新巡检进度:已检点位数+1(跳检也算作已处理)
  - 自动跳转到下一个点位:
    - 清空当前页面数据
    - 显示下一个点位的序号和名称(初始状态:\"请读取NFC卡\")
    - 底部\"读取NFC卡\"按钮恢复正常状态
  - 如果已是最后一个点位:
    - 弹出完成提示对话框(逻辑同Story 4.4)
    - 显示巡检汇总信息,包含跳检点位数:
      - 总点位数:10个
      - 已检点位数:8个
      - 跳检点位数:2个
      - 拍照总数:12张
      - 耗时:40分钟

**跳检标记显示**:
- [ ] 路线点位列表对话框中,跳检的点位显示特殊标记:
  - 跳检点位:橙色⚠️图标,文字\"已跳检\"
  - 已检点位:绿色✅图标,文字\"已巡检\"
  - 未检点位:灰色○图标,文字\"未巡检\"
- [ ] 巡检进度卡片显示跳检统计:
  - 进度文字:\"已检8/10(跳检2)\"
  - 进度条颜色:
    - 已检部分:绿色
    - 跳检部分:橙色
    - 未检部分:灰色

**跳检后的重新巡检**:
- [ ] 在路线点位列表对话框中,点击已跳检的点位:
  - 弹出确认对话框:\"该点位已跳检,是否重新巡检?\"
  - 按钮:\"取消\"(灰色)、\"重新巡检\"(蓝色)
- [ ] 点击\"重新巡检\"后:
  - 跳转到该点位的巡检页面
  - 清空之前的跳检记录(删除skip_reason和skip_remark)
  - 允许重新读卡、拍照、填写项目
  - 完成后更新status为\"COMPLETED\"

**未读卡直接跳检**:
- [ ] 如果巡检员未读取NFC卡,直接点击\"跳检\":
  - 弹出跳检确认对话框(逻辑同上)
  - 保存跳检记录时:
    - `point_id`:根据sequence_num推测当前应该巡检的点位ID
    - `card_id`:保存为NULL
    - `status`:设置为\"SKIPPED\"
  - 跳检后自动跳转到下一个点位

**批量跳检功能(可选)**:
- [ ] 在路线点位列表对话框中,提供\"批量跳检\"按钮(可选功能):
  - 点击后进入批量选择模式:
    - 显示复选框,允许多选未检点位
    - 底部显示已选数量:\"已选择X个点位\"
  - 点击\"确定\"后,弹出批量跳检原因对话框:
    - 跳检原因选择(单选,所有选中点位使用同一原因)
    - 备注输入框(选填,所有选中点位使用同一备注)
  - 确认后,批量保存跳检记录到本地数据库
  - 更新巡检进度和点位列表状态

**跳检数据表结构**:
- [ ] 本地SQLite表:`inspection_record`
  - **跳检相关字段**:
    - status(TEXT):巡检状态(\"PENDING\"/\"COMPLETED\"/\"SKIPPED\")
    - skip_reason(TEXT,可空):跳检原因(如\"设备不可达\")
    - skip_remark(TEXT,可空):跳检备注(详细描述)
  - **字段约束**:
    - 如果status=\"SKIPPED\",skip_reason必须非空
    - 如果status=\"COMPLETED\",skip_reason必须为NULL

**数据同步策略(后续Story 4.6实现)**:
- [ ] 跳检记录上传到服务器:
  - 上传字段:record_id、task_id、point_id、status、skip_reason、skip_remark、check_time
  - 服务器端保存到inspection_record表
  - 服务器端统计跳检率,如果跳检率>20%,发送告警通知给管理员

**异常处理**:
- [ ] 跳检原因未选择:
  - 点击\"确认跳检\"时,提示\"请选择跳检原因\"
  - 禁止提交
- [ ] 跳检备注超长:
  - 输入超过500字符时,提示\"备注内容不能超过500字符\"
  - 禁止提交
- [ ] 点位备注超长:
  - 输入超过1000字符时,提示\"备注内容不能超过1000字符\"
  - 禁止提交
- [ ] 重复跳检:
  - 如果点位已跳检,再次点击\"跳检\":
    - 提示\"该点位已跳检,是否修改跳检原因?\"
    - 允许修改跳检原因和备注

**技术说明**:
- **跳检状态管理**:
  - 使用ENUM或VARCHAR存储状态:\"PENDING\"、\"COMPLETED\"、\"SKIPPED\"
  - 状态转换规则:
    - PENDING → COMPLETED:完成巡检
    - PENDING → SKIPPED:跳检
    - SKIPPED → COMPLETED:重新巡检
    - COMPLETED → 不可逆(已完成的不能跳检)
- **跳检原因预设值**:
  - 存储在APP本地配置或从服务器同步
  - 支持动态扩展(管理员可在Web端配置新的跳检原因)
- **数据库操作**:
  - 跳检记录使用事务,确保status、skip_reason同时更新
  - 批量跳检使用批量插入,提高性能
- **UI组件**:
  - Dialog:跳检确认对话框、批量跳检对话框
  - RadioButton:跳检原因选择
  - EditText:跳检备注输入、点位备注输入
  - Chip:跳检统计显示

**REST API接口**(后续Story 4.6实现,用于数据上传):
- `POST /api/mobile/inspection-records/upload`:上传巡检记录(包含跳检记录)
- `GET /api/mobile/skip-reasons`:获取跳检原因预设值列表

**UI交互说明**:
- **跳检确认对话框**:
  - 宽度:320dp,圆角8dp
  - 标题图标:橙色警告三角形(24dp)
  - 标题文字:16sp,加粗
  - 警告文字:14sp,橙色
  - 跳检原因选项:Radio Button,每项高度48dp
  - \"其他原因\"输入框:高度120dp,TEXTAREA
  - 备注输入框:高度120dp,TEXTAREA
  - 按钮高度:40dp,圆角20dp
  - 取消按钮:灰色
  - 确认跳检按钮:橙色
- **备注输入对话框**:
  - 宽度:300dp,圆角8dp
  - 标题:16sp,加粗,黑色
  - 说明文字:14sp,灰色
  - 文本输入框:TEXTAREA,高度180dp,灰色边框
  - 字符计数:右下角,12sp,灰色
  - 按钮高度:40dp,圆角20dp
- **备注显示卡片**:
  - 背景色:浅黄色(#FFFBEA)
  - 圆角:8dp
  - 内边距:12dp
  - 左侧图标:备注图标(黄色,24dp)
  - 中间文字:14sp,灰色,最多3行
  - 右侧按钮:\"查看全部\"、\"编辑\"(蓝色文字链接,14sp)
- **跳检标记**:
  - 路线点位列表中:
    - 已巡检:绿色✅图标(24dp)+\"已巡检\"(绿色文字)
    - 已跳检:橙色⚠️图标(24dp)+\"已跳检\"(橙色文字)
    - 未巡检:灰色○图标(24dp)+\"未巡检\"(灰色文字)
- **进度条颜色**:
  - 已检部分:绿色(#4CAF50)
  - 跳检部分:橙色(#FF9800)
  - 未检部分:灰色(#E0E0E0)
- **批量跳检界面**(可选):
  - 顶部提示条:\"已选择X个点位,点击确定进行批量跳检\"
  - 复选框:每个点位行左侧显示复选框
  - 全选按钮:列表顶部\"全选\"按钮
  - 底部操作栏:\"取消\"(灰色)、\"确定\"(橙色)

---

### Story 4.6: 离线数据存储与同步

**作为** 巡检员
**我想要** 在离线环境下完成巡检并在联网后上传数据
**以便** 在无网络环境(如地下室、偏远区域)仍能正常工作,提高巡检效率和数据完整性

**验收标准**:

**离线数据存储完整性**:
- [ ] 所有巡检操作数据实时保存到本地SQLite数据库,包括:
  - 巡检记录(`inspection_record`表):record_id、task_id、point_id、card_id、check_time、longitude、latitude、status、skip_reason、skip_remark、remark
  - 巡检记录项(`inspection_record_item`表):record_item_id、record_id、item_id、item_name、item_type、item_value、item_unit、item_remark、fill_time
  - 照片文件:保存到APP私有目录`/storage/emulated/0/Android/data/{package}/files/inspection_photos/`
- [ ] 数据保存时机:
  - 读卡成功:立即保存巡检记录(status=PENDING)
  - 填写巡查项目:立即保存巡检记录项
  - 拍照完成:立即保存照片文件,更新photo_count
  - 添加备注:立即更新巡检记录的remark字段
  - 跳检:立即更新巡检记录的status、skip_reason、skip_remark
  - 完成点位:更新巡检记录的status=COMPLETED
- [ ] 数据存储使用事务,确保原子性:
  ```java
  database.beginTransaction();
  try {
      // 插入巡检记录
      insertInspectionRecord(record);
      // 插入巡检记录项
      insertInspectionRecordItems(items);
      // 更新photo_count
      updatePhotoCount(recordId, photoCount);
      database.setTransactionSuccessful();
  } finally {
      database.endTransaction();
  }
  ```

**离线状态指示**:
- [ ] APP顶部导航栏显示网络状态指示器:
  - 在线状态:
    - 显示绿色WiFi图标
    - 文字:\"在线\"
    - 点击后显示网络信息:\"已连接到服务器 {server_url}\"
  - 离线状态:
    - 显示灰色断开图标
    - 文字:\"离线\"
    - 点击后显示离线数据统计:\"待上传X条巡检记录、Y张照片\"
- [ ] 网络状态自动检测:
  - 使用Android ConnectivityManager监听网络状态变化
  - 网络状态改变时自动更新指示器
  - 定期(每30秒)ping服务器健康检查API:`GET /api/health`
  - 如果ping失败,显示为离线状态

**待上传数据统计**:
- [ ] 在\"我的\"页面显示\"离线数据管理\"入口
- [ ] 点击\"离线数据管理\",进入离线数据管理页面,包含:
  - 顶部统计卡片:
    - 待上传巡检记录数:X条
    - 待上传照片数:Y张
    - 待上传数据大小:Z MB
    - 最早数据时间:YYYY-MM-DD HH:mm
  - 待上传记录列表:
    - 表格显示:任务日期、路线名称、点位数、照片数、数据状态(待上传/上传中/上传失败)
    - 支持单条记录删除(如果数据错误)
    - 支持批量选择上传
  - 底部操作按钮:
    - \"全部上传\"(蓝色大按钮)
    - \"清空失败记录\"(灰色)

**数据上传功能**:
- [ ] 点击\"全部上传\"按钮或任务列表页面的\"上传离线数据\"按钮:
  - 检查网络连接:
    - 如果离线,提示\"当前无网络连接,请连接网络后再上传\"
    - 如果在线,执行上传流程
  - 显示上传进度对话框:
    - 对话框标题:\"正在上传离线数据\"
    - 进度条:显示百分比(0-100%)
    - 当前上传项:\"正在上传: 2025-11-02 一号车间日常巡检\"
    - 已上传/总数:\"3/10\"
    - 详细日志:显示每条记录的上传状态(成功/失败)
  - 操作按钮:\"在后台运行\"(关闭对话框但不停止上传)、\"取消上传\"(红色)

**数据上传逻辑**:
- [ ] 上传顺序:按巡检记录的check_time升序上传(先上传早期数据)
- [ ] 单条记录上传流程:
  1. 查询巡检记录及其关联的巡检记录项
  2. 查询巡检记录的照片文件列表
  3. 构建上传数据包:
     ```json
     {
       \"record\": {
         \"record_id\": \"uuid-xxx\",
         \"task_id\": 5001,
         \"point_id\": 2001,
         \"card_id\": \"04A2B3C4D5E6F7\",
         \"check_time\": 1699000000,
         \"longitude\": 120.123456,
         \"latitude\": 30.123456,
         \"status\": \"COMPLETED\",
         \"skip_reason\": null,
         \"skip_remark\": null,
         \"remark\": \"设备运行正常\"
       },
       \"items\": [
         {
           \"record_item_id\": \"uuid-yyy\",
           \"item_id\": 3001,
           \"item_name\": \"设备运行状态\",
           \"item_type\": \"STATUS\",
           \"item_value\": \"正常\",
           \"item_remark\": null,
           \"fill_time\": 1699000100
         }
       ],
       \"photos\": [
         {
           \"photo_index\": 0,
           \"photo_name\": \"uuid-xxx_1699000200.jpg\",
           \"photo_base64\": \"data:image/jpeg;base64,...\"
         }
       ]
     }
     ```
  4. 上传照片(Base64编码或Multipart上传):
     - 如果照片总大小≤5MB:使用JSON格式,照片Base64编码
     - 如果照片总大小>5MB:使用Multipart/form-data格式,分批上传
  5. 调用后端API:`POST /api/mobile/inspection-records/upload`
  6. 等待服务器响应:
     - 成功(200):标记记录为\"已上传\",删除本地数据(可选)
     - 失败(4xx/5xx):标记记录为\"上传失败\",记录错误原因

**上传成功后的处理**:
- [ ] 标记本地记录为\"已上传\":
  - 在inspection_record表添加字段:`upload_status`(\"PENDING\"/\"UPLOADED\"/\"FAILED\")
  - 更新:`UPDATE inspection_record SET upload_status = 'UPLOADED', upload_time = ? WHERE record_id = ?`
- [ ] 删除本地数据(可选策略):
  - **保守策略**(推荐):保留已上传的记录7天,超过7天自动清理
  - **激进策略**:上传成功后立即删除本地记录和照片文件
  - 清理逻辑:定期任务(每天凌晨3点)执行清理,删除upload_status='UPLOADED' AND upload_time < (当前时间-7天)的记录
- [ ] 更新待上传数据统计:
  - 刷新离线数据管理页面的统计卡片
  - 刷新任务列表页面的\"待上传X条巡检记录\"提示

**上传失败处理**:
- [ ] 记录上传失败原因:
  - 添加字段:`upload_error`(TEXT,可空):存储失败原因
  - 更新:`UPDATE inspection_record SET upload_status = 'FAILED', upload_error = ? WHERE record_id = ?`
- [ ] 失败原因分类:
  - 网络超时:\"网络超时,请稍后重试\"
  - 服务器错误:\"服务器错误(500),请联系管理员\"
  - 数据校验失败:\"数据格式错误,请检查本地数据\"
  - Token过期:\"登录已过期,请重新登录\"
- [ ] 失败重试机制:
  - 自动重试:失败后等待5秒,自动重试3次
  - 手动重试:用户点击\"重新上传\"按钮,立即重试
- [ ] 失败记录管理:
  - 离线数据管理页面显示失败记录,标记为红色
  - 显示失败原因,点击查看详情
  - 提供\"重新上传\"和\"删除\"按钮

**批量上传优化**:
- [ ] 使用队列机制:
  - 创建上传任务队列,按check_time升序排序
  - 使用Android WorkManager管理上传任务,支持后台执行
  - 允许并发上传(最多3个线程同时上传)
- [ ] 大文件分片上传:
  - 如果单条记录的照片总大小>10MB:
    - 将照片分片,每片≤5MB
    - 先上传巡检记录和巡检记录项(不含照片)
    - 再逐个上传照片,调用`POST /api/mobile/photos/upload`
    - 所有照片上传完成后,调用`POST /api/mobile/inspection-records/complete`通知服务器
- [ ] 断点续传(可选):
  - 上传中断时,记录已上传的照片索引
  - 下次上传时,跳过已上传的照片,继续上传剩余照片

**数据完整性校验**:
- [ ] 上传前本地校验:
  - 检查巡检记录是否完整(必填字段非空)
  - 检查巡检记录项是否完整(每个点位的项目是否全部填写)
  - 检查照片文件是否存在(photo_count与实际文件数量一致)
  - 如果校验失败,标记记录为\"数据异常\",不允许上传,提示用户修复
- [ ] 服务器端校验:
  - 验证record_id唯一性(避免重复上传)
  - 验证task_id、point_id、item_id的有效性(引用完整性)
  - 验证照片文件格式(仅允许jpg、png)
  - 如果校验失败,返回400错误,附带详细错误信息

**后台上传通知**:
- [ ] 使用Android Notification显示上传进度:
  - 通知标题:\"正在上传巡检数据\"
  - 通知内容:\"已上传3/10条记录\"
  - 通知进度条:显示百分比
  - 通知操作按钮:\"查看详情\"、\"取消上传\"
- [ ] 上传完成通知:
  - 成功:\"巡检数据上传成功,共上传10条记录、15张照片\"
  - 失败:\"巡检数据上传失败,3条记录上传失败,点击查看详情\"

**上传策略配置**:
- [ ] 在\"我的\"页面提供\"上传设置\"入口
- [ ] 上传设置包含:
  - **仅WiFi上传**:开关按钮,默认开启
    - 开启时:仅在WiFi网络下自动上传,移动网络不上传(避免流量消耗)
    - 关闭时:WiFi和移动网络均可上传
  - **自动上传**:开关按钮,默认关闭
    - 开启时:检测到网络连接后,自动上传待上传数据
    - 关闭时:需要手动点击\"上传\"按钮
  - **上传完成后删除本地数据**:开关按钮,默认关闭
    - 开启时:上传成功后立即删除本地记录和照片
    - 关闭时:保留本地记录7天后自动清理
  - **上传失败自动重试次数**:下拉选择,选项:\"不重试\"、\"重试1次\"、\"重试3次\"(默认)、\"重试5次\"

**离线数据管理**:
- [ ] 离线数据管理页面提供以下功能:
  - **查看待上传记录**:列表显示所有upload_status='PENDING'的记录
  - **查看已上传记录**:列表显示所有upload_status='UPLOADED'的记录(仅显示最近7天)
  - **查看失败记录**:列表显示所有upload_status='FAILED'的记录
  - **单条记录操作**:
    - 查看详情:弹出对话框,显示记录的完整信息(点位、项目、照片、备注)
    - 重新上传:立即上传该记录
    - 删除:删除本地记录和照片文件(需二次确认)
  - **批量操作**:
    - 全选:选中所有待上传记录
    - 批量上传:上传选中的记录
    - 批量删除:删除选中的记录(需二次确认)
  - **数据清理**:
    - 清空已上传记录:删除所有upload_status='UPLOADED'的记录
    - 清空失败记录:删除所有upload_status='FAILED'的记录
    - 清空所有离线数据:删除所有本地记录和照片文件(需二次确认)

**数据库表结构扩展**:
- [ ] `inspection_record`表新增字段:
  - upload_status(TEXT,默认'PENDING'):上传状态(\"PENDING\"/\"UPLOADED\"/\"FAILED\")
  - upload_time(INTEGER,可空):上传成功时间(Unix时间戳)
  - upload_error(TEXT,可空):上传失败原因
  - retry_count(INTEGER,默认0):重试次数
- [ ] 添加索引:`idx_upload_status(upload_status, upload_time)`

**技术说明**:
- **上传实现**:
  - 使用Retrofit + OkHttp实现HTTP上传
  - 使用Multipart/form-data格式上传照片
  - 使用GZIP压缩JSON数据,减少流量消耗
- **后台任务管理**:
  - 使用Android WorkManager调度上传任务,支持:
    - 网络约束(仅WiFi或任意网络)
    - 设备空闲约束(可选)
    - 电量约束(可选,电量>15%时上传)
  - 使用Foreground Service保证上传过程不被系统杀死
- **数据压缩**:
  - 照片使用JPEG压缩,质量85%
  - JSON数据使用GZIP压缩,压缩率约70%
- **数据库清理**:
  - 使用Android AlarmManager定时执行清理任务(每天凌晨3点)
  - 清理逻辑:删除upload_status='UPLOADED' AND upload_time < (当前时间-7天)的记录
  - 同时删除关联的照片文件

**性能要求**:
- [ ] 单条记录上传时间:
  - 无照片:≤2秒(WiFi网络)
  - 1-3张照片:≤10秒(WiFi网络)
  - 4-9张照片:≤30秒(WiFi网络)
- [ ] 批量上传性能:
  - 10条记录(20张照片):≤5分钟(WiFi网络)
  - 并发上传:最多3个线程
- [ ] 照片上传优化:
  - 压缩后单张照片大小≤1MB
  - 使用异步上传,不阻塞UI线程

**REST API接口**:
- `POST /api/mobile/inspection-records/upload`:上传巡检记录(包含照片Base64或分片索引)
- `POST /api/mobile/photos/upload`:上传单张照片(Multipart,用于大文件分片上传)
- `POST /api/mobile/inspection-records/complete`:通知服务器所有照片上传完成
- `GET /api/health`:健康检查(用于检测网络连接)

**UI交互说明**:
- **离线数据管理页面**:
  - 顶部统计卡片:白色背景,圆角8dp,阴影elevation=2dp
  - 统计数字:24sp,加粗,蓝色
  - 统计标签:14sp,灰色
  - 待上传记录列表:RecyclerView,每项高度64dp
  - 记录状态Tag:圆角12dp,高度24dp
    - 待上传:灰色
    - 上传中:蓝色
    - 上传失败:红色
    - 已上传:绿色
  - 全部上传按钮:高度56dp,圆角28dp,全宽,蓝色背景
- **上传进度对话框**:
  - 宽度:320dp,圆角8dp
  - 进度条:Material Design LinearProgressIndicator,蓝色
  - 当前上传项:14sp,灰色
  - 已上传/总数:16sp,加粗,黑色
  - 详细日志:12sp,灰色,最多显示20行,可滚动
  - 在后台运行按钮:灰色虚线边框
  - 取消上传按钮:红色
- **上传设置页面**:
  - 仅WiFi上传开关:Switch组件,蓝色
  - 自动上传开关:Switch组件,蓝色
  - 删除本地数据开关:Switch组件,蓝色
  - 重试次数选择:下拉框,默认\"重试3次\"
- **后台上传通知**:
  - 通知图标:上传图标(蓝色)
  - 进度条:显示百分比
  - 点击通知:跳转到离线数据管理页面
  - 取消上传:点击\"取消上传\"操作按钮

---

### Story 4.7: 离线数据冲突解决机制

**作为** 系统架构师
**我想要** 在数据上传时检测和解决冲突
**以便** 确保离线巡检数据与服务器配置变更不冲突,保证数据一致性和完整性

**验收标准**:

**冲突场景识别**:
- [ ] 冲突场景1:任务被删除
  - 巡检员离线巡检时,管理员在Web端删除了该任务
  - 上传时检测:调用`GET /api/inspection-task/{taskId}`验证任务是否存在
  - 如果任务不存在(404):标记为\"任务冲突\"
- [ ] 冲突场景2:路线配置变更
  - 巡检员离线巡检时,管理员修改了路线的巡检点(添加、删除、调整顺序)
  - 上传时检测:对比本地路线快照与服务器路线配置的version字段
  - 如果version不一致:标记为\"路线冲突\"
- [ ] 冲突场景3:点位被删除
  - 巡检员离线巡检时,管理员删除了某个巡检点
  - 上传时检测:调用`GET /api/inspection-point/{pointId}`验证点位是否存在
  - 如果点位不存在(404):标记为\"点位冲突\"
- [ ] 冲突场景4:项目配置变更
  - 巡检员离线巡检时,管理员修改了巡查项目配置(如修改allowed_values、value_range)
  - 上传时检测:对比本地项目快照与服务器项目配置
  - 如果配置不一致:标记为\"项目冲突\"(可能导致填写值超出范围)

**冲突检测流程**:
- [ ] 数据上传前,执行冲突检测:
  1. 调用后端API:`POST /api/mobile/inspection-records/validate`
  2. 请求参数:
     ```json
     {
       \"record_id\": \"uuid-xxx\",
       \"task_id\": 5001,
       \"point_id\": 2001,
       \"route_version\": 3,
       \"items\": [
         {\"item_id\": 3001, \"item_type\": \"STATUS\", \"item_value\": \"正常\"}
       ]
     }
     ```
  3. 服务器检测逻辑:
     - 检查任务是否存在:查询`inspection_task`表,条件`task_id = ? AND is_deleted = 0`
     - 检查点位是否存在:查询`inspection_point`表,条件`point_id = ? AND is_deleted = 0`
     - 检查路线版本:查询`inspection_route`表,对比`version`字段
     - 检查项目配置:查询`inspection_item`表,验证填写值是否符合最新配置
  4. 服务器响应:
     ```json
     {
       \"is_valid\": false,
       \"conflicts\": [
         {
           \"type\": \"TASK_DELETED\",
           \"message\": \"任务已被删除\",
           \"severity\": \"HIGH\"
         },
         {
           \"type\": \"ROUTE_VERSION_MISMATCH\",
           \"message\": \"路线配置已变更(版本3→5)\",
           \"severity\": \"MEDIUM\",
           \"server_version\": 5
         }
       ]
     }
     ```

**冲突处理策略**:
- [ ] 策略1:自动忽略(LOW严重度)
  - 适用场景:项目配置的非关键字段变更(如描述文字修改)
  - 处理方式:直接上传,服务器接受数据但记录Warning日志
- [ ] 策略2:提示用户确认(MEDIUM严重度)
  - 适用场景:路线版本不一致、项目填写值超出新范围
  - 处理方式:弹出确认对话框,用户选择\"强制上传\"或\"放弃上传\"
  - 对话框内容:
    - 标题:\"检测到数据冲突\"(橙色警告图标)
    - 冲突详情:\"路线配置已变更(版本3→5),您的巡检数据基于旧版本,是否仍要上传?\"
    - 影响说明:\"上传后,数据将被标记为基于旧版本配置,可能与当前路线配置不一致\"
    - 按钮:\"放弃上传\"(灰色)、\"强制上传\"(橙色)
- [ ] 策略3:禁止上传(HIGH严重度)
  - 适用场景:任务已删除、点位已删除
  - 处理方式:禁止上传,提示用户联系管理员处理
  - 对话框内容:
    - 标题:\"数据冲突,无法上传\"(红色错误图标)
    - 冲突详情:\"该巡检任务已被管理员删除,无法上传数据\"
    - 建议:\"请联系管理员确认是否需要恢复任务,或删除本地数据\"
    - 按钮:\"联系管理员\"(蓝色,跳转到联系方式页面)、\"删除本地数据\"(红色)

**强制上传机制**:
- [ ] 用户选择\"强制上传\"后:
  - 在上传数据中添加标记:`{\"force_upload\": true, \"conflict_acknowledged\": true}`
  - 服务器接受数据,但标记该记录为\"存在冲突\"
  - 在inspection_record表添加字段:`has_conflict`(BOOLEAN,默认false)、`conflict_info`(JSON,存储冲突详情)
  - 示例:
    ```json
    {
      \"has_conflict\": true,
      \"conflict_info\": {
        \"conflicts\": [
          {
            \"type\": \"ROUTE_VERSION_MISMATCH\",
            \"local_version\": 3,
            \"server_version\": 5,
            \"acknowledged_by_user\": true
          }
        ]
      }
    }
    ```
  - Web管理端查看巡检记录时,显示冲突标记和详情

**冲突通知管理员**:
- [ ] 强制上传后,服务器发送告警通知给管理员:
  - 通知渠道:站内消息、邮件(可选)
  - 通知内容:\"巡检员【张三】强制上传了存在冲突的巡检数据(任务ID:5001,路线:一号车间日常巡检),请尽快核实\"
  - 通知操作按钮:\"查看详情\"(跳转到巡检记录详情页面)
- [ ] Web管理端巡检记录列表显示冲突标记:
  - 存在冲突的记录显示橙色警告图标
  - 鼠标悬停显示冲突详情
  - 提供\"忽略冲突\"按钮(管理员确认数据无误后,清除冲突标记)

**冲突数据修复**:
- [ ] 管理员在Web端查看冲突记录:
  - 显示本地数据版本和服务器数据版本的对比
  - 显示具体冲突内容(如旧版本包含10个点位,新版本包含12个点位)
  - 提供操作选项:
    - \"接受数据\":清除冲突标记,数据保留
    - \"修正数据\":人工编辑巡检记录,修正冲突后保存
    - \"删除数据\":删除该巡检记录(软删除)

**冲突避免机制**:
- [ ] 登录时强制数据同步(已在Story 4.1实现):
  - 检测到服务器数据更新,必须完成同步才能继续使用
  - 以服务器数据为准,强制覆盖本地数据
  - 避免巡检员使用旧配置开始巡检
- [ ] 巡检任务开始前再次检查:
  - 点击\"开始巡检\"按钮时,如果有网络连接:
    - 调用`GET /api/inspection-task/{taskId}`验证任务是否仍然有效
    - 如果任务已删除或状态异常,提示:\"该任务已失效,请刷新任务列表\"
  - 如果离线:跳过检查,允许继续巡检(依赖上次同步的数据)

**数据版本快照**:
- [ ] 开始巡检时,保存配置快照到本地:
  - 任务快照:task_id、task_date、route_id、cycle_id、period_id
  - 路线快照:route_id、route_name、route_version、point_list(包含点位ID和序号)
  - 点位快照:point_id、point_name、point_no、card_id
  - 项目快照:item_id、item_name、item_type、allowed_values、value_range
- [ ] 上传时附带快照信息:
  - 服务器对比快照与当前配置,检测冲突
  - 即使本地SQLite数据被覆盖,快照仍能用于冲突检测

**冲突日志记录**:
- [ ] 所有冲突检测和处理记录到本地日志:
  - 日志文件:`/storage/emulated/0/Android/data/{package}/files/conflict_logs/conflict_{yyyyMMdd}.log`
  - 日志内容:
    ```
    2025-11-02 14:30:15 [CONFLICT] record_id=uuid-xxx, type=ROUTE_VERSION_MISMATCH, local_version=3, server_version=5
    2025-11-02 14:30:30 [RESOLVED] record_id=uuid-xxx, action=FORCE_UPLOAD, user_acknowledged=true
    ```
  - 日志保留7天,超过7天自动删除
- [ ] 冲突日志上传到服务器(可选):
  - 在离线数据上传完成后,上传冲突日志到服务器
  - 服务器存储到`conflict_log`表,用于分析冲突原因和频率

**技术说明**:
- **冲突检测算法**:
  - 使用version字段(乐观锁)检测配置变更
  - 使用is_deleted字段检测实体删除
  - 使用JSON快照对比检测详细变更
- **冲突严重度分级**:
  - LOW:可自动忽略,不影响数据正确性
  - MEDIUM:需要用户确认,可能影响数据正确性
  - HIGH:禁止上传,必须人工处理
- **冲突处理性能**:
  - 冲突检测API响应时间≤500ms
  - 批量上传时,每条记录单独检测冲突(并发执行)
- **数据库字段扩展**:
  - inspection_record表新增:has_conflict(BOOLEAN)、conflict_info(JSON)
  - 添加索引:`idx_conflict(has_conflict)`

**异常处理**:
- [ ] 冲突检测API调用失败:
  - 如果网络超时或服务器错误:
    - 提示:\"冲突检测失败,是否跳过检测直接上传?\"
    - 按钮:\"取消上传\"(灰色)、\"跳过检测并上传\"(橙色)
  - 跳过检测上传后,服务器端仍会执行冲突检测,发现冲突时拒绝入库
- [ ] 强制上传失败:
  - 如果服务器拒绝强制上传(如严重度为HIGH):
    - 提示:\"服务器拒绝上传,该数据冲突严重,请联系管理员\"
    - 标记该记录为\"上传失败\",记录失败原因
- [ ] 快照数据缺失:
  - 如果本地快照数据缺失(如APP升级导致):
    - 提示:\"数据快照缺失,无法检测冲突,建议删除本地数据并重新同步\"
    - 提供\"删除本地数据\"按钮

**REST API接口**:
- `POST /api/mobile/inspection-records/validate`:冲突检测(上传前调用)
- `POST /api/mobile/inspection-records/upload`:上传巡检记录(支持force_upload参数)
- `POST /api/mobile/conflict-logs/upload`:上传冲突日志(可选)

**UI交互说明**:
- **冲突提示对话框**(MEDIUM严重度):
  - 宽度:320dp,圆角8dp
  - 标题图标:橙色警告三角形(24dp)
  - 标题文字:16sp,加粗,\"检测到数据冲突\"
  - 冲突详情:14sp,灰色,显示具体冲突内容
  - 影响说明:14sp,橙色,显示可能的影响
  - 按钮高度:40dp,圆角20dp
  - 放弃上传按钮:灰色
  - 强制上传按钮:橙色,警告图标
- **冲突错误对话框**(HIGH严重度):
  - 宽度:320dp,圆角8dp
  - 标题图标:红色错误图标(24dp)
  - 标题文字:16sp,加粗,红色,\"数据冲突,无法上传\"
  - 冲突详情:14sp,灰色
  - 建议文字:14sp,蓝色
  - 按钮高度:40dp,圆角20dp
  - 联系管理员按钮:蓝色
  - 删除本地数据按钮:红色
- **冲突标记**(离线数据管理页面):
  - 记录列表中,冲突记录显示橙色警告图标(24dp)
  - 点击查看详情,弹出对话框显示冲突信息
  - 提供\"重新上传\"按钮(重新执行冲突检测和上传)

---

**Epic 4 用户故事总结**:
- 9个用户故事,涵盖FR30-FR42、FR44的所有功能需求
- 建立完整的移动端离线巡检能力:通信配置、登录同步、任务列表、NFC读卡、拍照填写、备注跳检、离线存储、数据上传、冲突解决
- 为Epic 5(巡检记录与数据分析)和Epic 6(推送通知与运维管理)提供数据基础

---

### Story 4.8: 推送通知接收

**作为** 巡检员
**我想要** 在移动端接收推送通知
**以便** 及时了解任务提醒、配置变更和系统消息,提高工作效率

**验收标准**:

**推送服务初始化**:
- [ ] APP启动时初始化推送服务:
  - **标准模式**:集成个推SDK或极光推送SDK
    - 初始化代码示例(个推):
      ```java
      PushManager.getInstance().initialize(this.getApplicationContext());
      // 注册推送服务
      PushManager.getInstance().registerPushIntentService(this.getApplicationContext(), DemoPushService.class);
      ```
  - **信创模式**:连接自建MQTT服务器(Mosquitto)
    - 初始化代码示例(MQTT):
      ```java
      MqttAndroidClient mqttClient = new MqttAndroidClient(
          context,
          "mqtt://192.168.1.100:1883",
          clientId
      );
      mqttClient.connect();
      mqttClient.subscribe("inspection/user/{userId}/notifications", 1);
      ```
- [ ] 获取设备唯一标识(ClientID或DeviceToken):
  - 标准模式:调用推送SDK获取DeviceToken
  - 信创模式:生成UUID作为ClientID
- [ ] 上传设备标识到服务器:
  - 调用后端API:`POST /api/mobile/devices/register`
  - 请求参数:
    ```json
    {
      \"user_id\": 1001,
      \"device_token\": \"xxx\",
      \"platform\": \"ANDROID\",
      \"push_mode\": \"STANDARD\",
      \"app_version\": \"1.0.0\",
      \"os_version\": \"Android 13\"
    }
    ```
  - 服务器保存设备信息到`user_device`表,用于后续推送

**推送消息接收**:
- [ ] 接收推送消息:
  - 标准模式:实现推送SDK的消息接收回调
    - 个推:`onReceiveMessageData()`
    - 极光推送:`onMessage()`
  - 信创模式:监听MQTT消息
    - `mqttClient.setCallback(new MqttCallbackExtended() {...})`
- [ ] 解析推送消息:
  - 消息格式(JSON):
    ```json
    {
      \"notification_id\": 10001,
      \"type\": \"TASK_REMINDER\",
      \"title\": \"巡检任务提醒\",
      \"content\": \"路线名称:[一号车间日常巡检]、计划开始时间:[08:00]、任务日期:[2025-11-02]\",
      \"extra_data\": {
        \"task_id\": 5001,
        \"route_id\": 2001,
        \"route_name\": \"一号车间日常巡检\",
        \"task_date\": \"2025-11-02\",
        \"start_time\": \"08:00\"
      },
      \"send_time\": 1699000000
    }
    ```
  - 消息类型:
    - `TASK_REMINDER`:任务提醒(Story 3.7实现的推送)
    - `TASK_CHANGE`:任务变更通知(如任务被删除、路线被修改)
    - `SYSTEM_MESSAGE`:系统消息(如APP版本更新、维护通知)
    - `CONFIG_UPDATE`:配置更新通知(如路线、点位、项目配置变更)

**推送通知显示**:
- [ ] APP在前台时:
  - 显示应用内通知(Snackbar或Dialog):
    - 显示标题和内容摘要
    - 提供\"查看详情\"按钮,点击跳转到相关页面
    - 提供\"忽略\"按钮,关闭通知
- [ ] APP在后台或未运行时:
  - 显示系统通知栏通知(Notification):
    - 通知标题:消息标题
    - 通知内容:消息内容摘要(最多100字符)
    - 通知图标:APP图标
    - 点击通知:启动APP并跳转到相关页面
    - 通知声音:使用系统默认通知声音
    - 通知震动:震动100ms(可在设置中关闭)

**消息跳转逻辑**:
- [ ] 点击通知后的跳转规则:
  - `TASK_REMINDER`:跳转到任务详情页面,显示任务信息和\"开始巡检\"按钮
  - `TASK_CHANGE`:
    - 如果任务被删除:跳转到任务列表,显示提示\"该任务已被删除\"
    - 如果路线被修改:跳转到数据同步页面,提示\"配置已变更,请同步最新数据\"
  - `CONFIG_UPDATE`:跳转到数据同步页面,提示\"配置已更新,请同步最新数据\"
  - `SYSTEM_MESSAGE`:跳转到消息中心页面,显示系统消息详情

**消息中心**:
- [ ] 在\"我的\"页面提供\"消息中心\"入口,显示未读消息数量徽章
- [ ] 点击\"消息中心\",进入消息列表页面,包含:
  - 消息列表(RecyclerView):
    - 显示字段:消息标题、消息内容摘要(最多50字符)、发送时间、已读/未读状态
    - 未读消息:标题加粗,左侧显示红色圆点
    - 已读消息:标题正常,灰色文字
  - 消息筛选(顶部Tab):
    - 全部消息
    - 未读消息
    - 任务提醒
    - 系统消息
  - 消息操作:
    - 点击消息:标记为已读,显示完整内容,提供跳转按钮
    - 长按消息:显示操作菜单(标记为已读/未读、删除)
    - 全部标记为已读:顶部操作按钮
    - 清空已读消息:顶部操作按钮

**推送消息存储**:
- [ ] 接收到推送消息后,保存到本地SQLite数据库:
  - 表:`push_notification`
  - 字段:
    - notification_id(INTEGER,主键):通知ID
    - type(TEXT):消息类型
    - title(TEXT):标题
    - content(TEXT):内容
    - extra_data(TEXT,JSON格式):扩展数据
    - is_read(INTEGER,0=未读,1=已读):已读状态
    - send_time(INTEGER):发送时间(Unix时间戳)
    - receive_time(INTEGER):接收时间(Unix时间戳)
  - 索引:`idx_type(type)`、`idx_is_read(is_read)`、`idx_send_time(send_time)`
- [ ] 消息过期清理:
  - 定期清理30天前的已读消息
  - 未读消息不清理(用户未读取可能重要)

**推送权限请求**:
- [ ] 首次启动APP时,请求通知权限:
  - 权限:`android.permission.POST_NOTIFICATIONS`(Android 13+)
  - 如果用户拒绝:
    - 显示说明对话框:\"为了及时接收巡检任务提醒,请开启通知权限\"
    - 提供\"去设置\"按钮,跳转到系统设置页面
  - 如果用户允许:初始化推送服务
- [ ] 推送权限关闭时的提示:
  - 在\"我的\"页面显示黄色提示条:\"通知权限未开启,无法接收任务提醒,点击开启\"
  - 点击提示条:跳转到系统设置页面

**推送设置**:
- [ ] 在\"我的\"页面提供\"推送设置\"入口
- [ ] 推送设置包含:
  - **允许推送通知**:开关按钮,默认开启
    - 关闭时:不显示推送通知,但仍接收并存储到消息中心
  - **任务提醒通知**:开关按钮,默认开启
    - 控制是否接收任务提醒推送
  - **系统消息通知**:开关按钮,默认开启
    - 控制是否接收系统消息推送
  - **通知声音**:开关按钮,默认开启
    - 控制推送通知是否播放声音
  - **通知震动**:开关按钮,默认开启
    - 控制推送通知是否震动
  - **免打扰时段**:时间范围选择器,默认关闭
    - 设置免打扰时段(如22:00-07:00),期间不显示推送通知,但存储到消息中心

**推送统计**:
- [ ] 统计推送接收情况:
  - 记录接收时间、显示时间、点击时间
  - 上传统计数据到服务器(可选):
    - API:`POST /api/mobile/push-stats`
    - 数据:notification_id、receive_time、click_time、is_clicked

**推送失败处理**:
- [ ] 推送服务连接失败:
  - 标准模式:重试连接推送服务器,最多重试3次
  - 信创模式:重连MQTT服务器,使用指数退避策略(1s、2s、4s、8s...)
- [ ] 推送服务未初始化:
  - 在\"我的\"页面显示警告:\"推送服务未初始化,无法接收通知,请重启APP\"
- [ ] DeviceToken获取失败:
  - 记录错误日志,提示用户:\"推送服务初始化失败,请检查网络连接或重启APP\"

**技术说明**:
- **标准模式推送流程**:
  1. APP启动→初始化个推/极光SDK→获取DeviceToken
  2. 上传DeviceToken到服务器→服务器保存到user_device表
  3. 服务器发送推送→个推/极光推送服务器→APP接收推送→显示通知
- **信创模式推送流程**:
  1. APP启动→连接MQTT服务器→订阅主题`inspection/user/{userId}/notifications`
  2. 服务器发布消息到MQTT→APP接收消息→解析JSON→显示通知
- **推送SDK选择**:
  - 个推(GeTui):支持Android/iOS,免费额度较高
  - 极光推送(JPush):支持Android/iOS,文档完善
  - MQTT(信创模式):自建Mosquitto服务器,完全自主可控
- **数据库表结构**:
  - `push_notification`表:存储推送消息
  - `user_device`表(服务器端):存储用户设备信息和DeviceToken

**性能要求**:
- [ ] 推送接收延迟:≤5秒(网络正常情况下)
- [ ] 推送显示延迟:≤500ms(接收到消息后)
- [ ] 消息存储性能:单条消息存储时间≤100ms

**REST API接口**:
- `POST /api/mobile/devices/register`:注册设备,上传DeviceToken
- `POST /api/mobile/push-stats`:上传推送统计数据(可选)
- `GET /api/mobile/notifications`:获取消息列表(用于消息中心,可选,也可直接读本地数据库)

**UI交互说明**:
- **应用内通知**(Snackbar):
  - 背景色:蓝色(#2196F3)
  - 高度:56dp,圆角4dp
  - 文字:14sp,白色
  - 按钮:\"查看详情\"(白色文字)、\"忽略\"(白色文字)
  - 显示时长:5秒,自动消失
  - 位置:屏幕底部,距离底部边缘80dp(避免被底部导航栏遮挡)
- **系统通知栏通知**(Notification):
  - 通知图标:APP图标
  - 标题:16sp,加粗,黑色
  - 内容:14sp,灰色
  - 时间:右上角,12sp,灰色
  - 点击:启动APP并跳转到相关页面
  - 滑动删除:支持
- **消息中心页面**:
  - 顶部Tab:全部/未读/任务提醒/系统消息
  - 消息列表:RecyclerView,每项高度72dp
  - 未读消息:左侧红色圆点(8dp),标题加粗
  - 已读消息:灰色文字
  - 时间显示:相对时间(如\"5分钟前\"、\"今天14:30\"、\"昨天\"、\"2025-11-01\")
  - 长按菜单:Material Design Menu,选项:\"标记为已读\"、\"删除\"
- **推送设置页面**:
  - 开关组件:Switch,蓝色
  - 免打扰时段:显示为\"22:00 - 07:00\",点击弹出时间范围选择器

---

### Story 4.9: 规范化巡检工作流程

**作为** 系统管理员
**我想要** 强制执行规范化的巡检工作流程
**以便** 确保巡检质量和数据完整性,防止巡检员跳过必要步骤或作弊

**验收标准**:

**工作流程规范**:
- [ ] 巡检必须按照以下顺序执行,不可跳跃:
  1. **开始任务**:点击\"开始巡检\"按钮,任务状态变更为IN_PROGRESS
  2. **读取NFC卡**:必须先读取NFC卡,验证到达现场
  3. **强制拍照**(如果点位设置了is_photo_required=true):必须拍摄至少1张照片
  4. **填写巡查项目**:必须填写所有巡查项目(状态型、数值型、文本型)
  5. **添加备注**(可选):可选填写点位备注
  6. **完成点位**:点击\"完成当前点位\"按钮,自动跳转到下一个点位
  7. **完成任务**:所有点位巡检完成或跳检后,任务状态变更为COMPLETED

**流程强制约束**:
- [ ] 约束1:未开始任务不可读卡
  - 如果任务状态为NOT_STARTED,\"读取NFC卡\"按钮禁用
  - 必须先点击\"开始巡检\"按钮
- [ ] 约束2:未读卡不可填写项目
  - 如果未读取NFC卡(point_id为空),\"巡查项目\"列表显示为灰色禁用状态
  - 点击项目卡片时提示:\"请先读取NFC卡\"
- [ ] 约束3:强制拍照点位必须拍照
  - 如果点位设置了is_photo_required=true,\"完成当前点位\"按钮禁用
  - 必须拍摄至少1张照片后,按钮才激活
  - 鼠标悬停显示提示:\"该点位必须拍照,请先完成拍照\"
- [ ] 约束4:所有项目必须填写
  - 如果有巡查项目未填写,\"完成当前点位\"按钮禁用
  - 鼠标悬停显示提示:\"还有X个巡查项目未填写\"
- [ ] 约束5:不可随意跳转点位
  - 在路线点位列表中,不允许直接跳转到未巡检的点位
  - 只能按顺序巡检,或使用\"跳检\"功能跳过点位
  - 点击未巡检点位时提示:\"请按顺序巡检,或使用跳检功能\"

**跳检流程规范**:
- [ ] 跳检必须填写原因:
  - 点击\"跳检\"按钮后,弹出跳检确认对话框
  - 必须选择跳检原因(预设选项或\"其他原因\"+详细描述)
  - 未选择原因时,\"确认跳检\"按钮禁用
- [ ] 跳检记录可追溯:
  - 跳检记录包含:点位ID、跳检原因、跳检备注、跳检时间、操作人
  - 上传到服务器后,Web管理端可查看跳检统计和详情
- [ ] 跳检率告警:
  - 如果单个任务跳检率>20%,提示巡检员:\"跳检率较高,请确认是否正常\"
  - 服务器端统计跳检率,如果某巡检员跳检率>30%(月度统计),发送告警通知给管理员

**数据完整性校验**:
- [ ] 完成点位前校验:
  - 校验1:是否已读卡(card_id非空)
  - 校验2:如果强制拍照,是否已拍照(photo_count>0)
  - 校验3:所有巡查项目是否已填写(查询inspection_record_item表,COUNT(*) = 巡查项目总数)
  - 如果任一校验失败,禁止完成点位,显示错误提示
- [ ] 完成任务前校验:
  - 校验1:所有点位是否已巡检或跳检(状态为COMPLETED或SKIPPED)
  - 校验2:是否有异常数据(如photo_count与实际文件数量不一致)
  - 如果校验失败,禁止完成任务,提示:\"数据异常,请检查后重试\"

**时间记录规范**:
- [ ] 记录关键时间点:
  - task_start_time:任务开始时间(点击\"开始巡检\"时记录)
  - point_check_time:点位巡检时间(读卡时记录)
  - point_complete_time:点位完成时间(点击\"完成当前点位\"时记录)
  - task_complete_time:任务完成时间(所有点位完成时记录)
- [ ] 时间合理性校验:
  - 校验1:点位巡检时长≥10秒(防止作弊,读卡后立即完成)
  - 校验2:任务总时长≥(点位数×10秒)(防止批量作弊)
  - 如果时长异常,标记该记录为\"可疑\",上传时附带标记,服务器端告警

**GPS定位规范**:
- [ ] 如果APP有定位权限:
  - 读卡时记录GPS坐标(longitude、latitude)
  - 上传时附带GPS坐标,服务器端验证GPS与点位位置的距离
  - 如果距离>100米,标记为\"位置异常\",发送告警
- [ ] 如果无定位权限:
  - 不影响巡检流程,但Web管理端查看时显示\"未记录位置\"

**离线模式限制**:
- [ ] 离线模式下的流程约束:
  - 仍然执行所有流程约束(必须读卡、拍照、填写项目)
  - 时间合理性校验在本地执行,异常时提示但允许继续
  - GPS定位如果失败,不影响巡检流程
- [ ] 离线数据上传后的服务器端校验:
  - 服务器端重新执行所有校验(时间合理性、GPS位置、数据完整性)
  - 如果校验失败,标记记录为\"异常\",发送告警通知给管理员

**防作弊机制**:
- [ ] 机制1:NFC卡ID唯一性
  - 每个点位的NFC卡ID在系统中唯一
  - 读卡时验证卡ID与点位的匹配关系
  - 如果卡ID不匹配,禁止继续巡检
- [ ] 机制2:照片EXIF信息校验
  - 拍照时记录照片的EXIF信息(拍摄时间、GPS坐标)
  - 上传时附带EXIF信息,服务器端验证拍摄时间与巡检时间的差异
  - 如果时间差>5分钟,标记为\"照片时间异常\"
- [ ] 机制3:路线版本锁定
  - 开始巡检时,记录路线配置版本(version)
  - 完成巡检时,验证路线版本是否仍一致
  - 如果版本变更,标记为\"配置冲突\",执行冲突解决流程(Story 4.7)

**异常情况处理**:
- [ ] 情况1:巡检中途退出APP
  - 任务状态保持为IN_PROGRESS
  - 下次进入APP时,提示:\"您有一个进行中的任务,是否继续巡检?\"
  - 点击\"继续巡检\"后,恢复到上次巡检的点位
- [ ] 情况2:巡检中途网络恢复
  - 检测到网络连接后,提示:\"检测到网络连接,是否立即同步最新配置?\"
  - 如果用户选择同步:
    - 检查配置是否有变更(调用data-version API)
    - 如果有变更:执行增量同步,可能触发冲突检测
- [ ] 情况3:巡检中途收到任务变更通知
  - 如果收到推送通知\"任务已被删除\"或\"路线配置已变更\":
    - 立即显示警告对话框:\"该任务已失效,无法继续巡检,请联系管理员\"
    - 禁止继续巡检,提供\"保存草稿\"按钮(将已巡检数据标记为草稿,不上传)

**巡检质量评分**:
- [ ] 评分维度:
  - 完成率:已巡检点位数/总点位数×100%(权重30%)
  - 准时率:按时完成的任务数/总任务数×100%(权重20%)
  - 数据完整性:包含照片和备注的点位数/总点位数×100%(权重20%)
  - 跳检率:跳检点位数/总点位数×100%(负向指标,权重15%)
  - 时长合理性:任务实际时长在标准时长±30%范围内(权重15%)
- [ ] 评分计算:
  - 总分=完成率×0.3+准时率×0.2+数据完整性×0.2+(100%-跳检率)×0.15+时长合理性×0.15
  - 评分等级:优秀(≥90)、良好(80-89)、合格(60-79)、不合格(<60)
- [ ] 评分展示:
  - 在任务完成后,显示评分结果和建议
  - 在Web管理端查看巡检记录时,显示评分和各维度得分
  - 在\"我的\"页面显示个人巡检质量统计(本月平均分、评分趋势)

**技术说明**:
- **流程状态机**:
  - 使用状态机模式管理巡检流程
  - 状态:TASK_NOT_STARTED → TASK_IN_PROGRESS → POINT_CARD_READ → POINT_PHOTO_TAKEN → POINT_ITEMS_FILLED → POINT_COMPLETED → TASK_COMPLETED
  - 状态转换:每个操作触发状态转换,不允许跳跃
- **数据完整性校验**:
  - 使用SQL聚合查询校验数据完整性
  - 使用事务保证操作原子性
- **防作弊算法**:
  - 使用时间戳比对检测时间异常
  - 使用GPS距离计算检测位置异常
  - 使用EXIF信息检测照片来源

**REST API接口**:
- `POST /api/mobile/inspection-records/validate-workflow`:校验工作流程(可选,服务器端校验)
- `POST /api/mobile/inspection-records/quality-score`:上传质量评分数据

**UI交互说明**:
- **流程约束提示**:
  - 禁用按钮:灰色背景,鼠标光标not-allowed
  - 悬停提示:Tooltip,显示禁用原因
- **时间异常提示**:
  - 如果点位巡检时长<10秒:
    - 弹出警告对话框:\"巡检时长过短(X秒),请仔细巡检后再完成\"
    - 按钮:\"重新巡检\"(蓝色)、\"仍要完成\"(橙色)
- **质量评分对话框**:
  - 宽度:320dp,圆角8dp
  - 顶部图标:评分等级图标(优秀=绿色✅、良好=蓝色👍、合格=黄色⚠️、不合格=红色❌)
  - 总分:48sp,加粗,居中显示
  - 评分维度:每项一行,显示得分和满分(如\"完成率:28/30\")
  - 建议文字:14sp,灰色,显示改进建议
  - 按钮:\"查看详情\"(蓝色)、\"关闭\"(灰色)

---

**Epic 4 用户故事总结**(最终版):
- 9个用户故事,涵盖FR30-FR42、FR44的所有功能需求
- 建立完整的移动端离线巡检能力:通信配置、登录同步、任务列表、NFC读卡、拍照填写、备注跳检、离线存储、数据上传、冲突解决、推送通知、规范化流程
- 为Epic 5(巡检记录与数据分析)和Epic 6(推送通知与运维管理)提供数据基础


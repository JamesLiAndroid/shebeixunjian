# Story 5.2: 巡检记录明细查看

**作为** 部门管理员
**我想要** 查看巡检记录的详细信息,包括每个点位的巡检明细
**以便** 了解巡检的具体执行情况,包括巡检图片、巡查项目填写值、跳检原因等细节

**验收标准**:

**巡检记录详情页面入口**:
- [ ] 在巡检记录列表的操作列,点击"查看详情"按钮,进入巡检记录详情页面
- [ ] 详情页面可独立访问,URL格式:`/inspection-record/{record_id}`
- [ ] 详情页面顶部显示面包屑导航:"巡检记录管理 > 巡检记录详情"
- [ ] 详情页面顶部显示返回按钮,点击返回到记录列表

**巡检记录基本信息卡片**:
- [ ] 详情页面顶部显示巡检记录基本信息卡片,包含以下字段:
  - **巡检路线**(VARCHAR(100)):显示路线名称
  - **所属部门**(VARCHAR(100)):显示部门名称
  - **巡检人员**(VARCHAR(100)):显示巡检员工号+姓名,格式:"EMP001 - 张三"
  - **任务日期**(DATE):显示任务计划日期,格式:YYYY-MM-DD
  - **实际开始时间**(TIMESTAMP):显示实际开始时间,格式:YYYY-MM-DD HH:mm:ss
  - **实际结束时间**(TIMESTAMP):显示实际结束时间,格式:YYYY-MM-DD HH:mm:ss
  - **巡检耗时**(计算字段):结束时间-开始时间,格式:X小时Y分钟
  - **任务状态**(VARCHAR(20)):显示状态标签(颜色与列表一致)
  - **质量评分**(DECIMAL(5,2)):显示评分值+评分等级+图标
  - **总点位数**(INT):显示路线包含的总点位数
  - **已完成点位数**(INT):显示实际完成的点位数
  - **跳检点位数**(INT):显示跳检的点位数
  - **完成率**(计算字段):已完成点位数/总点位数×100%
- [ ] 基本信息卡片样式:
  - 卡片背景白色,边框圆角8px,阴影效果
  - 字段分为3列显示,每列4个字段
  - 字段标签使用灰色,字段值使用黑色加粗
  - 任务状态、质量评分、完成率使用突出显示(大字号+颜色)

**质量评分详细信息**:
- [ ] 质量评分字段可展开显示评分详情:
  - 点击质量评分值旁的"详情"按钮,弹出评分详情对话框
  - 对话框显示以下内容:
    - 总分:XX分(评分等级+图标)
    - 评分维度明细:
      - 完成率:XX/30分(已完成X个/总X个点位)
      - 准时率:XX/20分(开始时间XX,计划时间XX,误差XX分钟)
      - 数据完整性:XX/20分(填写项目XX个/应填XX个)
      - 跳检率:(100%-跳检率)×0.15×100分=XX/15分(跳检X个/总X个点位)
      - 时长合理性:XX/15分(实际耗时XX分钟,预计耗时XX分钟)
    - 评分建议:根据评分结果给出改进建议
  - 对话框底部显示"关闭"按钮

**巡检点位明细列表**:
- [ ] 详情页面中部显示点位明细列表,采用可展开表格形式:
  - 主行显示:序号、巡检点编号、巡检点名称、巡检时间、是否跳检、是否要求拍照、巡检图片数量、备注、操作按钮
  - 展开行显示:巡查项目详情、巡检图片预览、备注详情
- [ ] 主行字段说明:
  - **序号**(INT):按巡检顺序(sequence_num)排序,从1开始
  - **巡检点编号**(VARCHAR(50)):显示点位编号
  - **巡检点名称**(VARCHAR(100)):显示点位名称
  - **巡检时间**(TIMESTAMP):显示该点位的巡检完成时间,格式:HH:mm:ss
  - **是否跳检**(BOOLEAN):
    - 是:显示红色标签"跳检",点击查看跳检原因
    - 否:显示绿色标签"已完成"
  - **是否要求拍照**(BOOLEAN):
    - 是:显示蓝色图标📷
    - 否:显示灰色图标-
  - **巡检图片数量**(INT):
    - 显示格式:"X张"
    - 如果该点位要求拍照但图片数量为0,显示红色警告图标⚠️
  - **备注**(TEXT):
    - 如果有备注,显示备注文本的前20个字符+"...",点击展开查看全部
    - 如果无备注,显示"-"
  - **操作按钮**:展开/收起按钮(查看详情)

**展开行-巡查项目详情**:
- [ ] 点击主行的"展开"按钮,在下方显示该点位的巡查项目详情:
  - 巡查项目详情以表格形式显示,包含以下字段:
    - 序号、项目名称、项目类型、填写值、单位、异常标记、项目备注
  - **项目名称**(VARCHAR(100)):显示巡查项目名称
  - **项目类型**(VARCHAR(20)):显示项目类型(状态型/数值型/文本型)
  - **填写值**:
    - 状态型:显示选择的状态值(如"正常"、"异常")
    - 数值型:显示填写的数值+单位(如"75.5℃")
    - 文本型:显示填写的文本内容(多行文本显示前50个字符+"...",可点击查看全部)
  - **单位**(VARCHAR(20)):仅数值型项目显示单位
  - **异常标记**(BOOLEAN):
    - 如果数值型项目超出正常范围,显示红色警告图标⚠️+异常原因
    - 如果状态型项目选择了异常值(如"异常"、"待修"),显示橙色图标⚠️
  - **项目备注**(TEXT):显示该项目的备注(如超范围的原因说明)
- [ ] 如果该点位未填写任何巡查项目,展开行显示:"该点位未填写巡查项目"

**展开行-巡检图片预览**:
- [ ] 展开行的图片区域显示该点位的巡检图片缩略图:
  - 图片缩略图水平排列,每个缩略图大小:120px×120px
  - 缩略图上方显示拍摄时间(HH:mm:ss)
  - 点击缩略图,弹出图片预览对话框:
    - 对话框显示大图(原图)
    - 支持左右翻页查看该点位的所有图片
    - 支持放大/缩小/旋转/下载操作
    - 图片底部显示EXIF信息:拍摄时间、GPS坐标(如果有)
  - 如果图片数量>5张,显示"查看全部(X张)"按钮,点击打开图片画廊
- [ ] 如果该点位无图片:
  - 如果该点位要求拍照,显示红色警告:"该点位要求拍照,但未上传图片⚠️"
  - 如果该点位不要求拍照,显示:"-"

**展开行-备注详情**:
- [ ] 展开行的备注区域显示该点位的备注信息:
  - 备注文本:显示完整备注文本,支持换行
  - 备注图片:显示备注中上传的图片缩略图(样式与巡检图片一致)
  - 备注视频:显示备注中上传的视频(显示视频封面+播放按钮)
    - 点击播放按钮,弹出视频播放对话框
    - 支持播放/暂停/进度调节/音量调节
- [ ] 如果备注中标记了异常:
  - 显示红色标签"异常",异常原因显示在备注文本上方

**跳检点位特殊显示**:
- [ ] 如果某个点位是跳检状态:
  - 主行的"是否跳检"列显示红色标签"跳检"
  - 展开行不显示巡查项目详情和巡检图片
  - 展开行显示跳检信息:
    - **跳检理由**(VARCHAR(50)):显示选择的跳检理由(如"下雨"、"设备检修"、"卡坏")
    - **跳检备注**(TEXT):显示跳检的详细备注
    - **跳检时间**(TIMESTAMP):显示跳检操作的时间
  - 跳检点位行背景色显示为浅红色,提示异常

**点位明细列表排序与筛选**:
- [ ] 点位明细列表默认按巡检顺序(sequence_num)升序排列
- [ ] 支持按巡检时间排序(升序/降序)
- [ ] 支持筛选:
  - 仅显示已完成点位
  - 仅显示跳检点位
  - 仅显示有异常的点位(巡查项目超范围或备注标记异常)

**操作按钮**:
- [ ] 详情页面顶部右侧显示操作按钮:
  - **导出当前记录**:导出该巡检记录的详细信息为Excel(包含点位明细、巡查项目值)
  - **打印**:打印该巡检记录(可选功能,MVP阶段可不实现)
  - **返回列表**:返回巡检记录列表页面

**权限控制**:
- [ ] 部门管理员只能查看本部门及下属部门的巡检记录详情
- [ ] 超级管理员可以查看所有部门的巡检记录详情
- [ ] 如果访问无权限的记录,显示403错误提示

**性能优化**:
- [ ] 详情页面数据分批加载:
  - 基本信息和点位列表主行先加载显示
  - 展开行数据按需加载(点击展开时才查询巡查项目和图片数据)
- [ ] 图片懒加载:
  - 缩略图优先加载,大图点击时才加载
  - 图片使用CDN加速(如果部署时配置了OSS/CDN)

**技术说明**:
- **点位记录表结构**:`inspection_record_point`
  - **业务字段**:
    - record_point_id(BIGINT,主键,自增):点位记录ID
    - record_id(BIGINT,外键→inspection_record.record_id):关联的巡检记录ID
    - point_id(BIGINT,外键→inspection_point.point_id):巡检点ID
    - point_no(VARCHAR(50)):巡检点编号(冗余字段)
    - point_name(VARCHAR(100)):巡检点名称(冗余字段)
    - sequence_num(INT):巡检顺序
    - card_id(VARCHAR(100)):NFC卡ID
    - check_time(TIMESTAMP):巡检时间
    - status(VARCHAR(20)):点位状态(COMPLETED/SKIPPED)
    - is_photo_required(BOOLEAN):是否要求拍照(配置快照)
    - photo_count(INT):上传的图片数量
    - longitude(DECIMAL(10,6)):经度(可空)
    - latitude(DECIMAL(10,6)):纬度(可空)
    - remark(TEXT):备注文本
    - is_abnormal(BOOLEAN):是否标记异常
    - skip_reason(VARCHAR(50)):跳检理由(跳检时填写)
    - skip_remark(TEXT):跳检备注(跳检时填写)
  - **通用字段**:tenant_id(BIGINT)、create_time(TIMESTAMP)、update_time(TIMESTAMP)
  - **索引**:
    - 普通索引:`idx_tenant(tenant_id)`、`idx_record(record_id)`、`idx_point(point_id)`
    - 组合索引:`idx_record_sequence(record_id, sequence_num)`(优化列表查询)
  - **外键约束**:
    - `record_id → inspection_record.record_id`(ON DELETE CASCADE,记录删除时级联删除点位记录)
    - `point_id → inspection_point.point_id`(ON DELETE RESTRICT,禁止删除已有记录的点位)

- **巡查项目记录表结构**:`inspection_record_item`
  - **业务字段**:
    - record_item_id(BIGINT,主键,自增):项目记录ID
    - record_point_id(BIGINT,外键→inspection_record_point.record_point_id):关联的点位记录ID
    - item_id(BIGINT,外键→inspection_item.item_id):巡查项目ID
    - item_name(VARCHAR(100)):项目名称(冗余字段)
    - item_type(VARCHAR(20)):项目类型(STATUS/NUMBER/TEXT)
    - item_value(VARCHAR(500)):填写值
    - item_unit(VARCHAR(20)):单位(数值型项目)
    - value_min(DECIMAL(10,2)):正常范围下限(数值型项目,配置快照)
    - value_max(DECIMAL(10,2)):正常范围上限(数值型项目,配置快照)
    - is_out_of_range(BOOLEAN):是否超范围(数值型项目)
    - item_remark(TEXT):项目备注(如超范围原因)
  - **通用字段**:tenant_id(BIGINT)、create_time(TIMESTAMP)
  - **索引**:
    - 普通索引:`idx_tenant(tenant_id)`、`idx_record_point(record_point_id)`、`idx_item(item_id)`
  - **外键约束**:
    - `record_point_id → inspection_record_point.record_point_id`(ON DELETE CASCADE,点位记录删除时级联删除项目记录)

- **巡检图片表结构**:`inspection_photo`
  - **业务字段**:
    - photo_id(BIGINT,主键,自增):图片ID
    - record_point_id(BIGINT,外键→inspection_record_point.record_point_id):关联的点位记录ID
    - photo_type(VARCHAR(20)):图片类型(INSPECTION/REMARK)
    - photo_url(VARCHAR(500)):图片URL(OSS/本地存储路径)
    - photo_size(BIGINT):图片大小(字节)
    - photo_width(INT):图片宽度(像素)
    - photo_height(INT):图片高度(像素)
    - capture_time(TIMESTAMP):拍摄时间(EXIF信息)
    - longitude(DECIMAL(10,6)):拍摄GPS经度(EXIF信息,可空)
    - latitude(DECIMAL(10,6)):拍摄GPS纬度(EXIF信息,可空)
    - thumbnail_url(VARCHAR(500)):缩略图URL(可空,用于列表展示)
  - **通用字段**:tenant_id(BIGINT)、create_time(TIMESTAMP)
  - **索引**:
    - 普通索引:`idx_tenant(tenant_id)`、`idx_record_point(record_point_id)`
  - **外键约束**:
    - `record_point_id → inspection_record_point.record_point_id`(ON DELETE CASCADE,点位记录删除时级联删除图片记录)

**REST API接口**:
- `GET /api/inspection-record/{id}`:获取巡检记录详情(基本信息)
  - 响应结果:
    ```json
    {
      "record_id": 10001,
      "task_id": 5001,
      "route_name": "一号车间日常巡检",
      "dept_name": "一号车间",
      "inspector_no": "EMP001",
      "inspector_name": "张三",
      "task_date": "2025-11-07",
      "start_time": "2025-11-07 08:05:23",
      "end_time": "2025-11-07 10:32:15",
      "duration_minutes": 146,
      "status": "COMPLETED",
      "quality_score": 92.5,
      "quality_level": "优秀",
      "score_details": {
        "completion_score": 30,
        "punctuality_score": 18,
        "data_integrity_score": 19,
        "skip_rate_score": 15,
        "duration_score": 10.5
      },
      "total_points": 15,
      "completed_points": 15,
      "skipped_points": 0,
      "completion_rate": 100.0
    }
    ```

- `GET /api/inspection-record/{id}/points`:获取巡检记录的点位列表
  - 响应结果:
    ```json
    {
      "points": [
        {
          "record_point_id": 20001,
          "point_no": "P001",
          "point_name": "1号变压器",
          "sequence_num": 1,
          "check_time": "2025-11-07 08:10:15",
          "status": "COMPLETED",
          "is_photo_required": true,
          "photo_count": 2,
          "remark": "设备运行正常",
          "is_abnormal": false,
          "skip_reason": null,
          "skip_remark": null
        },
        ...
      ]
    }
    ```

- `GET /api/inspection-record/point/{pointRecordId}/items`:获取点位的巡查项目列表
  - 响应结果:
    ```json
    {
      "items": [
        {
          "record_item_id": 30001,
          "item_name": "变压器温度",
          "item_type": "NUMBER",
          "item_value": "75.5",
          "item_unit": "℃",
          "value_min": 60.0,
          "value_max": 80.0,
          "is_out_of_range": false,
          "item_remark": null
        },
        ...
      ]
    }
    ```

- `GET /api/inspection-record/point/{pointRecordId}/photos`:获取点位的图片列表
  - 响应结果:
    ```json
    {
      "photos": [
        {
          "photo_id": 40001,
          "photo_type": "INSPECTION",
          "photo_url": "https://cdn.example.com/photos/xxx.jpg",
          "thumbnail_url": "https://cdn.example.com/photos/xxx_thumb.jpg",
          "capture_time": "2025-11-07 08:10:05",
          "longitude": 120.123456,
          "latitude": 30.123456
        },
        ...
      ]
    }
    ```

**UI交互说明**:
- **详情页面布局**:
  - 页面宽度:100%,最大宽度:1400px,居中显示
  - 顶部:面包屑导航+返回按钮+操作按钮
  - 基本信息卡片:高度自适应,上下间距:16px
  - 点位明细列表:占据页面剩余高度,支持滚动
- **可展开表格**:
  - 使用Element Plus的Table组件,设置`expandable=true`
  - 展开按钮位于每行最左侧
  - 展开行背景色:浅灰色,与主行区分
  - 展开行内容缩进:16px
- **图片预览对话框**:
  - 对话框宽度:80%,最大宽度:1000px
  - 图片居中显示,支持鼠标滚轮缩放
  - 左右翻页按钮位于图片两侧
  - 底部显示图片索引:"1/5"
  - 操作按钮:放大、缩小、旋转、下载、关闭
- **视频播放对话框**:
  - 对话框宽度:800px,高度:600px
  - 使用HTML5 video标签播放
  - 支持播放/暂停/进度调节/音量调节/全屏
- **跳检点位样式**:
  - 行背景色:#FFF5F5(浅红色)
  - "跳检"标签:红色背景,白色文字
  - 跳检原因显示在展开行,使用警告图标⚠️

---
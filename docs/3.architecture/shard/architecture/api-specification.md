# API Specification

本节定义了**设备巡检管理系统**的 REST API 规范，遵循 RESTful 设计原则，使用 JSON 格式进行数据交换。

### API 设计原则

1. **RESTful 风格**: 使用标准 HTTP 方法（GET/POST/PUT/DELETE）
2. **统一响应格式**: 所有 API 返回统一的 AjaxResult 格式
3. **版本控制**: API 路径包含版本号（如：/api/v1）
4. **认证授权**: 使用 Sa-Token 进行认证，Token 放在 HTTP Header 中
5. **分页查询**: 统一使用 PageQuery/PageResult 格式
6. **错误处理**: 统一的错误码和错误信息

---

### API 基础信息

#### Base URL

```
生产环境: https://api.example.com/api/v1
开发环境: http://localhost:8080/api/v1
```

#### 认证方式

**Sa-Token 认证**：
- 登录后返回 Token
- 后续请求在 HTTP Header 中携带 Token：`Authorization: Bearer {token}`
- Token 有效期：7天（可配置）
- Token 自动续期：每次请求自动延长有效期

**示例**：
```http
GET /api/v1/inspection/points HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
```

---

### 通用数据结构

#### 统一响应格式（AjaxResult）

**成功响应**：
```json
{
  "code": 200,
  "msg": "操作成功",
  "data": {
    // 业务数据
  }
}
```

**失败响应**：
```json
{
  "code": 500,
  "msg": "操作失败：具体错误信息",
  "data": null
}
```

---

#### 分页查询格式（PageQuery/PageResult）

**请求参数**：
```json
{
  "pageNum": 1,
  "pageSize": 10,
  "orderByColumn": "createTime",
  "isAsc": "desc"
}
```

**响应格式**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "total": 100,
    "rows": []
  }
}
```

---

### HTTP 状态码与业务错误码

#### HTTP 状态码

| 状态码 | 说明 | 使用场景 |
|--------|------|----------|
| 200 | OK | 请求成功 |
| 201 | Created | 创建成功 |
| 400 | Bad Request | 请求参数错误 |
| 401 | Unauthorized | 未认证（Token 无效或过期） |
| 403 | Forbidden | 无权限访问 |
| 404 | Not Found | 资源不存在 |
| 500 | Internal Server Error | 服务器内部错误 |

#### 业务错误码（AjaxResult.code）

| 错误码 | 说明 | 处理建议 |
|--------|------|----------|
| 200 | 操作成功 | - |
| 400 | 请求参数错误 | 检查请求参数格式 |
| 401 | 未登录或 Token 失效 | 跳转登录页 |
| 403 | 无权限访问 | 提示权限不足 |
| 404 | 资源不存在 | 提示资源不存在 |
| 500 | 服务器内部错误 | 提示系统异常，联系管理员 |
| 1001 | 用户名或密码错误 | 提示用户名或密码错误 |
| 1002 | 用户已被停用 | 提示账号已停用，联系管理员 |
| 2001 | 配置已被锁定 | 提示配置已被锁定，无法修改 |
| 2002 | NFC 卡片 UID 已存在 | 提示卡片已绑定其他点位 |
| 3001 | 任务已过期 | 提示任务已过期，无法执行 |
| 3002 | 任务已完成 | 提示任务已完成，无法重复提交 |
| 4001 | 存储配额不足 ⭐️ | 提示存储空间不足，请清理文件或联系管理员扩容 |
| 4002 | 文件大小超出限制 ⭐️ | 提示文件过大（图片最大5MB，视频最大50MB） |
| 4003 | 文件类型不支持 ⭐️ | 提示仅支持指定格式的文件 |

---

### API 端点总览

系统共包含 **9 大模块，40+ API 端点**：

1. **认证授权** (3个端点): 登录、登出、获取用户信息
2. **巡检点位管理** (7个端点): CRUD、批量导入导出
3. **巡查项目管理** (4个端点): CRUD
4. **时段定义管理** (4个端点): CRUD、批量生成
5. **巡检周期管理** (3个端点): CRUD、预览
6. **巡检任务管理** (4个端点): 查询、生成、分配、跳检
7. **巡检记录管理** (3个端点): 查询、新增、批量上传
8. **文件上传** (2个端点): 图片上传、视频上传
9. **通知管理** (3个端点): 查询、标记已读、批量已读

---

### 核心 API 详细定义

由于篇幅限制，以下仅展示**核心业务流程的关键 API**。完整 API 文档参见：`docs/api/openapi.yaml`（OpenAPI 3.0 格式）

#### 1. 认证授权 API

**1.1 用户登录**

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "admin123"
}
```

**响应**：
```json
{
  "code": 200,
  "msg": "登录成功",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "userId": 1,
      "username": "admin",
      "realName": "系统管理员",
      "deptId": 1,
      "roleIds": [1]
    }
  }
}
```

---

#### 2. 巡检点位管理 API

**2.1 查询巡检点位列表**

```http
GET /api/v1/inspection/points?pageNum=1&pageSize=10&deptId=2
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "total": 50,
    "rows": [
      {
        "pointId": 1,
        "pointName": "一楼东侧配电室",
        "pointCode": "DL-001",
        "nfcUid": "04:5A:6B:C2:D3:E4:80",
        "location": "一楼东侧",
        "status": 0,
        "lockCount": 0
      }
    ]
  }
}
```

**2.2 新增巡检点位**

```http
POST /api/v1/inspection/points
Authorization: Bearer {token}
Content-Type: application/json

{
  "pointName": "一楼东侧配电室",
  "pointCode": "DL-001",
  "deptId": 2,
  "nfcUid": "04:5A:6B:C2:D3:E4:80",
  "location": "一楼东侧"
}
```

**2.3 获取点位二维码** ⭐ 新增

```http
GET /api/v1/inspection/points/{id}/qrcode
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 200,
  "msg": "获取成功",
  "data": {
    "pointId": 1,
    "pointCode": "DL-001",
    "qrcodeBase64": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..."
  }
}
```

**2.4 下载点位二维码图片** ⭐ 新增

```http
GET /api/v1/inspection/points/{id}/qrcode/download
Authorization: Bearer {token}
```

**响应**：PNG 图片文件流（400x450px，包含点位信息和二维码）

**2.5 批量生成点位二维码** ⭐ 新增

```http
POST /api/v1/inspection/points/qrcode/batch
Authorization: Bearer {token}
Content-Type: application/json

{
  "pointIds": [1, 2, 3, 4, 5],
  "format": "zip"  // zip(图片打包) 或 pdf(打印模板)
}
```

**响应**：
```json
{
  "code": 200,
  "msg": "任务已创建",
  "data": {
    "taskId": "task_12345",
    "status": "processing"  // processing(处理中) / completed(完成) / failed(失败)
  }
}
```

**2.6 查询批量生成进度** ⭐ 新增

```http
GET /api/v1/inspection/points/qrcode/batch/{taskId}
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "taskId": "task_12345",
    "status": "completed",
    "total": 10,
    "completed": 10,
    "downloadUrl": "/api/files/download/qrcode_batch_20250115.zip"
  }
}
```

---

#### 2.7 巡检路线管理 API

**说明**：巡检路线是时段定义和周期规则的载体，通过 periodId 绑定时段，通过 cycleId 引用周期规则

**2.5.1 新增巡检路线（绑定时段和周期）**

```http
POST /api/v1/inspection/routes
Authorization: Bearer {token}
Content-Type: application/json

{
  "routeName": "生产车间巡检路线",
  "routeCode": "ROUTE-001",
  "deptId": 2,
  "periodId": 1,
  "cycleId": 1,
  "points": [
    { "pointId": 1, "orderNum": 1 },
    { "pointId": 2, "orderNum": 2 },
    { "pointId": 3, "orderNum": 3 }
  ]
}
```

**响应**：
```json
{
  "code": 200,
  "msg": "新增成功",
  "data": {
    "routeId": 1
  }
}
```

**2.5.2 查询巡检路线详情**

```http
GET /api/v1/inspection/routes/1
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "routeId": 1,
    "routeName": "生产车间巡检路线",
    "routeCode": "ROUTE-001",
    "deptId": 2,
    "deptName": "生产部",
    "periodId": 1,
    "period": {
      "periodId": 1,
      "periodName": "早中晚三班",
      "periodCategory": "THREE_SHIFT",
      "timeSlots": [
        {
          "slotId": 1,
          "startTime": "08:00",
          "endTime": "16:00",
          "orderNum": 1,
          "isCrossDay": 0
        },
        {
          "slotId": 2,
          "startTime": "16:00",
          "endTime": "00:00",
          "orderNum": 2,
          "isCrossDay": 0
        },
        {
          "slotId": 3,
          "startTime": "00:00",
          "endTime": "08:00",
          "orderNum": 3,
          "isCrossDay": 0
        }
      ]
    },
    "cycleId": 1,
    "cycle": {
      "cycleId": 1,
      "cycleName": "每3天一次",
      "cycleType": "daily",
      "interval": 3,
      "effectiveStartDate": "2025-01-01",
      "status": 0
    },
    "points": [
      {
        "pointId": 1,
        "pointName": "一楼东侧配电室",
        "orderNum": 1
      },
      {
        "pointId": 2,
        "pointName": "二楼设备间",
        "orderNum": 2
      }
    ],
    "status": 0,
    "lockCount": 0
  }
}
```

---

#### 3. 时段定义管理 API

**3.1 新增时段定义**

```http
POST /api/v1/inspection/time-periods
Authorization: Bearer {token}
Content-Type: application/json

{
  "periodName": "早中晚三班",
  "periodCategory": "THREE_SHIFT"
}
```

**3.2 批量生成时段信息**

```http
POST /api/v1/inspection/time-slots/batch
Authorization: Bearer {token}
Content-Type: application/json

{
  "periodId": 1,
  "startDate": "2025-01-01",
  "startTime": "08:00",
  "intervalMinutes": 120,
  "count": 12
}
```

**响应**（包含跨天时段）：
```json
{
  "code": 200,
  "msg": "批量生成成功",
  "data": {
    "generatedCount": 12,
    "preview": [
      {
        "startTime": "08:00",
        "endTime": "10:00",
        "orderNum": 1,
        "isCrossDay": 0,
        "displayDate": "2025-01-01 08:00 - 2025-01-01 10:00"
      },
      {
        "startTime": "22:00",
        "endTime": "00:00",
        "orderNum": 8,
        "isCrossDay": 1,
        "displayDate": "2025-01-01 22:00 - 2025-01-02 00:00"
      }
    ]
  }
}
```

---

#### 4. 巡检周期管理 API

**说明**：巡检周期是独立的可复用配置，一个周期可以被多条路线引用

**4.1 新增巡检周期**

```http
POST /api/v1/inspection/cycles
Authorization: Bearer {token}
Content-Type: application/json

{
  "cycleName": "每3天一次",
  "cycleType": "daily",
  "interval": 3,
  "effectiveStartDate": "2025-01-01",
  "assignedInspectorId": 5
}
```

**说明**：
- 周期规则不绑定路线（routeId），是独立的可复用配置
- 周期规则不绑定时段（periodId），时段绑定在路线上
- 周期规则只定义巡检频率（每几天、每周等）
- 多条路线可以引用同一个周期规则（通过 InspectionRoute.cycleId）

**4.2 预览巡检周期**

```http
POST /api/v1/inspection/cycles/preview
Authorization: Bearer {token}
Content-Type: application/json

{
  "routeId": 1,
  "cycleType": "daily",
  "interval": 3,
  "effectiveStartDate": "2025-01-01"
}
```

**说明**：
- 需要传入 `routeId`，从路线获取时段定义
- 预览结果显示未来10次巡检日期及对应时段

**响应**（显示未来10次巡检日期及时段）：
```json
{
  "code": 200,
  "msg": "预览成功",
  "data": {
    "route": {
      "routeId": 1,
      "routeName": "生产车间巡检路线",
      "periodId": 1,
      "periodName": "早中晚三班"
    },
    "previewList": [
      {
        "taskDate": "2025-01-01",
        "timeSlots": [
          { "slotId": 1, "displayTime": "2025-01-01 08:00-16:00" },
          { "slotId": 2, "displayTime": "2025-01-01 16:00-00:00" },
          { "slotId": 3, "displayTime": "2025-01-02 00:00-08:00（跨天）" }
        ]
      },
      {
        "taskDate": "2025-01-04",
        "timeSlots": [
          { "slotId": 1, "displayTime": "2025-01-04 08:00-16:00" },
          { "slotId": 2, "displayTime": "2025-01-04 16:00-00:00" },
          { "slotId": 3, "displayTime": "2025-01-05 00:00-08:00（跨天）" }
        ]
      }
    ]
  }
}
```

---

#### 4.5 暂停管理 API ⭐️ 新增

**说明**：点位或路线暂停功能,用于维护期间临时停止巡检任务生成

**4.5.1 创建暂停申请**

```http
POST /api/v1/inspection/suspensions
Authorization: Bearer {token}
Content-Type: application/json

{
  "suspensionType": "point",
  "pointId": 1,
  "suspensionReason": "设备维护中",
  "startTime": "2025-01-15T08:00:00Z",
  "estimatedEndTime": "2025-01-16T18:00:00Z"
}
```

**响应**：
```json
{
  "code": 200,
  "msg": "暂停创建成功",
  "data": {
    "suspensionId": 1,
    "status": 0
  }
}
```

**说明**：
- `suspensionType`: "point" 表示点位暂停, "route" 表示路线暂停
- 点位暂停时传入 `pointId`, 路线暂停时传入 `routeId`
- 任务生成引擎会在生成任务前检查是否存在 `status=0`(暂停中)的记录,存在则跳过该点位/路线

**4.5.2 恢复暂停**

```http
PUT /api/v1/inspection/suspensions/{id}/recover
Authorization: Bearer {token}
Content-Type: application/json

{
  "recoveryNote": "设备维护完成,恢复正常巡检"
}
```

**响应**：
```json
{
  "code": 200,
  "msg": "恢复成功",
  "data": {
    "suspensionId": 1,
    "status": 1,
    "actualEndTime": "2025-01-16T16:30:00Z"
  }
}
```

**说明**：
- 手动恢复时设置 `actualEndTime` 为当前时间, `status` 更新为 1(已恢复)
- 系统会在定时任务中检查 `estimatedEndTime` 已过期的记录,自动恢复

**4.5.3 查询暂停列表**

```http
GET /api/v1/inspection/suspensions?pageNum=1&pageSize=10&status=0
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "total": 5,
    "rows": [
      {
        "suspensionId": 1,
        "suspensionType": "point",
        "pointId": 1,
        "pointName": "一楼东侧配电室",
        "suspensionReason": "设备维护中",
        "startTime": "2025-01-15T08:00:00Z",
        "estimatedEndTime": "2025-01-16T18:00:00Z",
        "status": 0,
        "createTime": "2025-01-15T07:00:00Z",
        "createBy": 1,
        "createByName": "张三"
      }
    ]
  }
}
```

---

#### 5. 巡检任务管理 API

**5.1 查询巡检任务列表**

```http
GET /api/v1/inspection/tasks?pageNum=1&pageSize=10&taskStatus=0&taskDate=2025-01-15
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "total": 20,
    "rows": [
      {
        "taskId": 1,
        "routeId": 1,
        "routeName": "生产车间巡检路线",
        "taskDate": "2025-01-15",
        "slotId": 1,
        "slotDisplayTime": "08:00-16:00",
        "assignedInspectorId": 5,
        "assignedInspectorName": "李四",
        "taskStatus": 0,
        "completedPointCount": 0,
        "totalPointCount": 5,
        "createTime": "2025-01-15T00:05:00Z"
      }
    ]
  }
}
```

**说明**：
- `taskStatus`: 0=待执行, 1=执行中, 2=已完成, 3=已跳检, 4=已过期

**5.2 手动生成任务** ⭐️ 新增

```http
POST /api/v1/inspection/tasks/manual
Authorization: Bearer {token}
Content-Type: application/json

{
  "routeId": 1,
  "taskDate": "2025-01-15",
  "assignedInspectorId": 5,
  "remark": "临时增加的巡检任务"
}
```

**响应**：
```json
{
  "code": 200,
  "msg": "任务生成成功",
  "data": {
    "generatedTaskIds": [101, 102, 103],
    "taskCount": 3,
    "message": "已为路线【生产车间巡检路线】生成3个时段任务"
  }
}
```

**说明**：
- 手动生成任务,不受周期规则限制
- 如果路线绑定了时段定义,会为每个时段生成一个任务
- 生成任务时会创建配置快照,锁定路线和点位配置

**5.3 任务分配**

```http
PUT /api/v1/inspection/tasks/{id}/assign
Authorization: Bearer {token}
Content-Type: application/json

{
  "assignedInspectorId": 5
}
```

**响应**：
```json
{
  "code": 200,
  "msg": "分配成功",
  "data": {
    "taskId": 1,
    "assignedInspectorId": 5,
    "assignedInspectorName": "李四"
  }
}
```

**5.4 批量分配任务**

```http
POST /api/v1/inspection/tasks/batch-assign
Authorization: Bearer {token}
Content-Type: application/json

{
  "taskIds": [1, 2, 3],
  "assignedInspectorId": 5
}
```

**响应**：
```json
{
  "code": 200,
  "msg": "批量分配成功",
  "data": {
    "successCount": 3,
    "failedCount": 0
  }
}
```

**5.5 任务跳检** ⭐️ 新增

```http
PUT /api/v1/inspection/tasks/{id}/skip
Authorization: Bearer {token}
Content-Type: application/json

{
  "skipReason": "设备故障无法巡检"
}
```

**响应**：
```json
{
  "code": 200,
  "msg": "跳检成功",
  "data": {
    "taskId": 1,
    "taskStatus": 3,
    "skipTime": "2025-01-15T10:30:00Z"
  }
}
```

**说明**：
- 跳检后任务状态变为 3(已跳检)
- 跳检原因会记录在任务中
- 跳检后会解锁路线和点位配置

**5.6 获取任务配置快照**

```http
GET /api/v1/inspection/tasks/{id}/snapshot
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "snapshotId": 1,
    "taskId": 1,
    "routeSnapshot": {
      "routeId": 1,
      "routeName": "生产车间巡检路线",
      "routeCode": "ROUTE-001"
    },
    "pointsSnapshot": [
      {
        "pointId": 1,
        "pointName": "一楼东侧配电室",
        "pointCode": "DL-001",
        "nfcUid": "04:5A:6B:C2:D3:E4:80",
        "orderNum": 1,
        "inspectionItems": [
          {
            "itemId": 1,
            "itemName": "设备温度",
            "itemType": "numeric",
            "minValue": 60,
            "maxValue": 80,
            "unit": "℃",
            "required": 1,
            "orderNum": 1
          }
        ]
      }
    ],
    "timePeriodSnapshot": {
      "periodId": 1,
      "periodName": "早中晚三班",
      "slotId": 1,
      "startTime": "08:00",
      "endTime": "16:00"
    },
    "cycleSnapshot": {
      "cycleId": 1,
      "cycleName": "每3天一次",
      "cycleType": "daily",
      "interval": 3
    }
  }
}
```

**说明**：
- 移动端离线巡检时,应使用快照中的配置,而不是实时查询最新配置
- 快照保证了配置一致性,即使管理员修改了配置,已生成的任务不受影响

---

#### 6. 巡检记录管理 API

**6.1 新增巡检记录**

```http
POST /api/v1/inspection/records
Authorization: Bearer {token}
Content-Type: application/json

{
  "taskId": 1,
  "pointId": 1,
  "inspectorId": 5,
  "nfcUid": "04:5A:6B:C2:D3:E4:80",
  "inspectionTime": "2025-01-15T08:30:00Z",
  "itemResults": [
    {
      "itemId": 1,
      "itemName": "设备温度",
      "itemType": "numeric",
      "actualValue": "72.5",
      "isAbnormal": 0
    },
    {
      "itemId": 2,
      "itemName": "设备状态",
      "itemType": "status",
      "actualValue": "异常",
      "isAbnormal": 1,
      "abnormalRemark": "发现异响"
    }
  ],
  "imageUrls": "https://example.com/images/1.jpg",
  "longitude": 120.123456,
  "latitude": 30.123456,
  "syncStatus": 1
}
```

**6.2 批量上传巡检记录（离线同步）**

```http
POST /api/v1/inspection/records/batch
Authorization: Bearer {token}
Content-Type: application/json

{
  "records": [
    { "taskId": 1, "pointId": 1, "itemResults": [...] },
    { "taskId": 1, "pointId": 2, "itemResults": [...] }
  ]
}
```

**响应**：
```json
{
  "code": 200,
  "msg": "批量上传成功",
  "data": {
    "totalCount": 2,
    "successCount": 2,
    "failedCount": 0,
    "failedRecords": []
  }
}
```

**6.3 查询巡检记录列表**

```http
GET /api/v1/inspection/records?pageNum=1&pageSize=10&pointId=1&startDate=2025-01-01&endDate=2025-01-31
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "total": 50,
    "rows": [
      {
        "recordId": 1,
        "taskId": 1,
        "pointId": 1,
        "pointName": "一楼东侧配电室",
        "inspectorId": 5,
        "inspectorName": "李四",
        "inspectionTime": "2025-01-15T08:30:00Z",
        "hasAbnormal": 1,
        "abnormalCount": 1,
        "imageUrls": "https://example.com/images/1.jpg",
        "syncStatus": 1
      }
    ]
  }
}
```

**6.4 导出巡检记录（Excel）** ⭐️ 新增

```http
GET /api/v1/inspection/records/export?startDate=2025-01-01&endDate=2025-01-31&deptId=2
Authorization: Bearer {token}
```

**响应**：文件下载（Excel 格式）

**说明**：
- 导出 Excel 文件包含记录详情和巡查项目结果
- 支持按日期范围、部门、点位、巡检员筛选
- 文件名格式：`巡检记录_20250101-20250131.xlsx`

---

#### 7. 存储配额管理 API ⭐️ 新增

**7.1 查询存储配额信息**

```http
GET /api/v1/tenant/storage-quota
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "tenantId": 1,
    "tenantName": "默认租户",
    "storageQuota": 10737418240,
    "storageUsed": 5368709120,
    "storageAvailable": 5368709120,
    "usagePercentage": 50.0,
    "quotaFormatted": "10 GB",
    "usedFormatted": "5 GB",
    "availableFormatted": "5 GB"
  }
}
```

**说明**：
- MVP 阶段默认配额 10GB
- 前端显示存储使用进度条
- 接近配额时（>90%）显示警告提示

**7.2 查询文件存储统计**

```http
GET /api/v1/tenant/storage-stats
Authorization: Bearer {token}
```

**响应**：
```json
{
  "code": 200,
  "msg": "查询成功",
  "data": {
    "totalFiles": 1250,
    "imageCount": 1000,
    "videoCount": 250,
    "imageSize": 4294967296,
    "videoSize": 1073741824,
    "imageSizeFormatted": "4 GB",
    "videoSizeFormatted": "1 GB"
  }
}
```

---

#### 8. 文件上传 API

**8.1 图片上传**

```http
POST /api/v1/files/upload/image
Authorization: Bearer {token}
Content-Type: multipart/form-data

file: (binary)
```

**响应**：
```json
{
  "code": 200,
  "msg": "上传成功",
  "data": {
    "fileUrl": "https://example.com/files/2025/01/15/abc123.jpg",
    "fileName": "abc123.jpg",
    "fileSize": 2097152,
    "fileSizeFormatted": "2 MB"
  }
}
```

**限制说明** ⭐️ 更新：
- **单文件大小限制**: 5MB
- **支持格式**: JPG、JPEG、PNG、WebP
- **移动端自动压缩**: 上传前压缩到 1920x1080 以内
- **存储配额检查**: 上传前检查租户存储配额，超出则拒绝上传（返回错误码 4001）

**8.2 视频上传**

```http
POST /api/v1/files/upload/video
Authorization: Bearer {token}
Content-Type: multipart/form-data

file: (binary)
```

**响应**：
```json
{
  "code": 200,
  "msg": "上传成功",
  "data": {
    "fileUrl": "https://example.com/files/2025/01/15/video123.mp4",
    "fileName": "video123.mp4",
    "fileSize": 31457280,
    "fileSizeFormatted": "30 MB"
  }
}
```

**限制说明** ⭐️ 更新：
- **单文件大小限制**: 50MB
- **支持格式**: MP4、MOV
- **移动端自动压缩**: 上传前压缩到 720p，码率 2Mbps
- **存储配额检查**: 上传前检查租户存储配额，超出则拒绝上传（返回错误码 4001）

---

#### 9. 数据导出 API ⭐️ 新增

**9.1 导出巡检点位（Excel）**

```http
GET /api/v1/inspection/points/export?deptId=2
Authorization: Bearer {token}
```

**响应**：文件下载（Excel 格式）

**说明**：
- 导出点位基本信息和巡查项目配置
- 支持按部门筛选
- 文件名格式：`巡检点位_20250115.xlsx`
- 可用于备份或批量导入模板

**9.2 导出巡检路线（Excel）**

```http
GET /api/v1/inspection/routes/export?deptId=2
Authorization: Bearer {token}
```

**响应**：文件下载（Excel 格式）

**说明**：
- 导出路线配置（包含点位列表、时段、周期信息）
- 支持按部门筛选
- 文件名格式：`巡检路线_20250115.xlsx`

**9.3 导出统计报表（Excel）**

```http
GET /api/v1/inspection/statistics/export?startDate=2025-01-01&endDate=2025-01-31&type=summary
Authorization: Bearer {token}
```

**响应**：文件下载（Excel 格式）

**说明**：
- `type` 参数：
  - `summary`: 综合统计报表（任务完成率、异常统计）
  - `abnormal`: 异常趋势报表
  - `inspector`: 巡检员工作量统计
- 文件名格式：`统计报表_综合统计_20250101-20250131.xlsx`

---

### NFC 兼容性说明 ⭐️ 更新

**双模式验证方案**：

系统支持 **NFC** 和 **二维码** 两种点位验证方式，确保在各种设备和场景下都能正常进行巡检：

#### 1. 验证方式自动选择

**APP 启动时检测**：
- **设备不支持 NFC**：自动切换到二维码模式，保存到 SharedPreferences (`scan_mode = "qrcode"`)
- **设备支持 NFC 但未开启**：提示用户开启 NFC 或使用二维码模式
- **NFC 已开启**：默认使用 NFC 模式 (`scan_mode = "nfc"`)

**用户手动切换**：
- 巡检执行页面右上角提供模式切换按钮
- 可在 NFC 和二维码模式之间自由切换
- 切换后需重新验证当前点位

#### 2. 二维码内容格式

**JSON 结构**：
```json
{
  "type": "inspection_point",
  "pointId": 1001,
  "pointCode": "P001",
  "checksum": "a1b2c3d4"
}
```

**字段说明**：
- `type`: 固定值 "inspection_point"，用于识别二维码类型
- `pointId`: 点位 ID（数字）
- `pointCode`: 点位编号（字符串）
- `checksum`: 校验和（MD5 哈希前 8 位，防伪造）

**校验和生成规则**：
```
原始字符串: {pointId}_{pointCode}_{SECRET_KEY}
示例: 1001_P001_INSPECTION_SECRET_2025
校验和: MD5(原始字符串).substring(0, 8)
```

#### 3. 移动端实现

**扫描模式**：
- **NFC 模式**：
  - 显示"读取 NFC 卡"按钮（蓝色）
  - 启动 NFC 前台调度模式（Foreground Dispatch）
  - 读取卡片 UID 进行点位匹配

- **二维码模式**：
  - 显示"扫描二维码"按钮（绿色）
  - 启动相机全屏扫描界面（ZXing 库）
  - 扫描框动画 + 闪光灯开关
  - 解析 JSON 内容并验证校验和

**验证流程**：
1. **格式验证**：检查 JSON 格式和必需字段
2. **类型验证**：检查 type 字段为 "inspection_point"
3. **校验和验证**：计算本地校验和并对比
4. **点位匹配**：在本地数据库中查询点位是否属于当前路线

**数据记录**：
- `verification_method`: "NFC" 或 "QRCODE"
- `nfc_uid`: NFC 模式时记录卡片 UID
- `qrcode_content`: 二维码模式时记录原始 JSON 内容

#### 4. 管理端支持

**二维码生成功能**：
- **单个生成**：点位详情页"生成二维码"按钮，下载 PNG 图片（400x450px）
- **批量生成**：
  - 筛选点位（部门、状态）
  - 异步任务处理（防止超时）
  - 输出格式：ZIP 压缩包 或 PDF 打印模板（A4 纸，8 个/页）

**打印模板布局**：
- 纸张：A4（210x297mm），纵向
- 每页：2 列 x 4 行 = 8 个二维码
- 单个区域：90mm x 65mm
- 包含：点位信息 + 二维码（60x60mm）+ 系统标识

**技术栈**：
- 二维码生成：ZXing (com.google.zxing:core:3.5.0)
- 图片合成：Java BufferedImage + Graphics2D
- PDF 生成：PDFBox (org.apache.pdfbox:pdfbox:2.0.27)
- 批量处理：Spring @Async 异步任务

#### 5. 安全机制

**防伪造**：
- 校验和使用 MD5(pointId + pointCode + SECRET_KEY)
- SECRET_KEY 配置在 application.yml (`inspection.qrcode.secret-key`)
- 移动端验证时重新计算并对比

**追溯性**：
- 二维码原始内容记录到 `inspection_record.qrcode_content` 字段
- 可追溯验证历史和异常情况

#### 6. MVP 实施范围

✅ **已实现**（MVP 阶段）：
- NFC 和二维码双模式验证
- 自动检测设备能力并切换模式
- 手动模式切换功能
- 二维码生成（单个 + 批量）
- 二维码打印模板（PDF）
- 校验和防伪机制

⚠️ **待优化**（Phase 2）：
- 动态二维码（带时效性）
- 二维码批量生成优化（分布式任务）
- 二维码样式自定义（颜色、Logo）

---

### API 端点总览更新 ⭐️

系统共包含 **12 大模块，65+ API 端点**：

1. **认证授权** (3个端点): 登录、登出、获取用户信息
2. **巡检点位管理** (12个端点) ⭐ 更新: CRUD、批量导入导出、配置锁定、二维码生成（单个/批量）、批量进度查询
3. **巡查项目管理** (4个端点): CRUD
4. **时段定义管理** (5个端点): CRUD、批量生成、引用查询
5. **巡检周期管理** (4个端点): CRUD、预览、引用查询
6. **暂停管理** ⭐️ (3个端点): 创建、恢复、查询
7. **巡检任务管理** (7个端点): 查询、手动生成、分配、跳检、快照查询
8. **巡检记录管理** (5个端点): 查询、新增、批量上传、导出、统计
9. **文件上传** (2个端点): 图片上传、视频上传（含大小限制和配额检查）
10. **存储配额管理** ⭐️ (2个端点): 查询配额、查询统计
11. **数据导出** ⭐️ (4个端点): 导出点位、路线、记录、统计
12. **通知管理** (3个端点): 查询、标记已读、批量已读

---

### API 性能要求

| API 类型 | 响应时间要求 | 并发要求 |
|----------|--------------|----------|
| 查询接口 | < 500ms | 50 QPS |
| 创建/修改接口 | < 1000ms | 20 QPS |
| 批量导入接口 | < 30s（1000条） | 5 QPS |
| 文件上传接口 | < 5s（5MB图片） | 10 QPS |

---

### API 安全设计

1. **HTTPS 强制**: 生产环境强制使用 HTTPS
2. **Token 验证**: 所有接口（除登录）均需 Token 验证
3. **权限控制**: 基于 RBAC 和数据权限（部门隔离）
4. **参数校验**: 服务端进行严格的参数类型和范围校验
5. **SQL 注入防护**: 使用 MyBatis 参数化查询
6. **XSS 防护**: 对用户输入进行 HTML 转义
7. **请求频率限制**: ⭐️ MVP 阶段暂不实现接口限流，仅对文件上传大小做限制
8. **日志审计**: 记录所有 API 调用日志（用户、时间、IP、参数）

**文件上传安全** ⭐️ 新增：

9. **文件大小限制**:
   - 图片上传：单文件最大 5MB
   - 视频上传：单文件最大 50MB
   - 超出限制返回错误码 4002

10. **文件类型白名单**:
    - 图片：JPG、JPEG、PNG、WebP
    - 视频：MP4、MOV
    - 通过文件扩展名和 MIME Type 双重验证
    - 非白名单文件返回错误码 4003

11. **存储配额检查**:
    - 上传前检查租户存储配额（storageQuota）
    - 当前已用空间（storageUsed）+ 文件大小 > 配额，拒绝上传
    - 超出配额返回错误码 4001

12. **文件名安全**:
    - 上传文件重命名为 UUID，避免路径穿越攻击
    - 存储路径格式：`/files/{year}/{month}/{day}/{uuid}.{ext}`

13. **病毒扫描** (可选):
    - 生产环境可集成 ClamAV 进行病毒扫描
    - MVP 阶段暂不实现

---

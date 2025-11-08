# 前端项目结构（ruoyiflex-elementplus-ts）

### 总体结构

```
ruoyiflex-elementplus-ts/
├── public/                             # 静态资源（不会被 Webpack 处理）
│   ├── favicon.ico                     # 网站图标
│   └── index.html                      # HTML 模板
│
├── src/
│   ├── api/                            # API 接口封装
│   │   ├── system/                     # 系统管理 API
│   │   │   ├── user.ts                 # 用户 API
│   │   │   ├── dept.ts                 # 部门 API
│   │   │   ├── role.ts                 # 角色 API
│   │   │   └── auth.ts                 # 认证 API
│   │   └── inspection/                 # 巡检业务 API ⭐️
│   │       ├── point.ts                # 点位 API
│   │       ├── route.ts                # 路线 API
│   │       ├── cycle.ts                # 周期 API
│   │       ├── time-period.ts          # 时段 API
│   │       ├── task.ts                 # 任务 API
│   │       └── record.ts               # 记录 API
│   │
│   ├── assets/                         # 静态资源（会被 Webpack 处理）
│   │   ├── images/                     # 图片
│   │   ├── styles/                     # 样式
│   │   │   ├── index.scss              # 全局样式
│   │   │   └── variables.scss          # 样式变量
│   │   └── icons/                      # 图标
│   │
│   ├── components/                     # 通用组件
│   │   ├── DeptTreeSelect/             # 部门树选择器
│   │   │   └── index.vue
│   │   ├── UserSelect/                 # 用户选择器
│   │   │   └── index.vue
│   │   ├── RouteSelect/                # 路线选择器
│   │   │   └── index.vue
│   │   ├── CycleSelect/                # 周期选择器
│   │   │   └── index.vue
│   │   ├── TimePeriodSelect/           # 时段选择器
│   │   │   └── index.vue
│   │   ├── FileUpload/                 # 文件上传组件
│   │   │   └── index.vue
│   │   ├── ExcelImport/                # Excel 导入组件
│   │   │   └── index.vue
│   │   └── Pagination/                 # 分页组件
│   │       └── index.vue
│   │
│   ├── views/                          # 页面组件
│   │   ├── login/                      # 登录页
│   │   │   └── index.vue
│   │   ├── system/                     # 系统管理页面
│   │   │   ├── user/                   # 用户管理
│   │   │   │   └── index.vue
│   │   │   ├── dept/                   # 部门管理
│   │   │   │   └── index.vue
│   │   │   └── role/                   # 角色管理
│   │   │       └── index.vue
│   │   └── inspection/                 # 巡检业务页面 ⭐️
│   │       ├── config/                 # 巡检配置
│   │       │   ├── point/              # 点位管理
│   │       │   │   └── index.vue
│   │       │   ├── route/              # 路线管理
│   │       │   │   └── index.vue
│   │       │   ├── cycle/              # 周期管理
│   │       │   │   └── index.vue
│   │       │   └── time-period/        # 时段管理
│   │       │       └── index.vue
│   │       ├── task/                   # 任务管理
│   │       │   ├── list/               # 任务列表
│   │       │   │   └── index.vue
│   │       │   └── detail/             # 任务详情
│   │       │       └── index.vue
│   │       └── record/                 # 记录查询
│   │           ├── list/               # 记录列表
│   │           │   └── index.vue
│   │           ├── detail/             # 记录详情
│   │           │   └── index.vue
│   │           └── statistics/         # 统计分析
│   │               └── index.vue
│   │
│   ├── router/                         # 路由配置
│   │   ├── index.ts                    # 路由主文件
│   │   ├── routes.ts                   # 路由定义
│   │   └── permission.ts               # 路由权限守卫
│   │
│   ├── store/                          # Pinia 状态管理
│   │   ├── index.ts                    # Store 主文件
│   │   └── modules/                    # Store 模块
│   │       ├── user.ts                 # 用户状态
│   │       ├── permission.ts           # 权限状态
│   │       ├── app.ts                  # 应用状态
│   │       └── inspection.ts           # 巡检状态 ⭐️
│   │
│   ├── types/                          # TypeScript 类型定义
│   │   ├── models.d.ts                 # 数据模型类型
│   │   ├── api.d.ts                    # API 接口类型
│   │   └── global.d.ts                 # 全局类型
│   │
│   ├── utils/                          # 工具函数
│   │   ├── request.ts                  # HTTP 请求封装（Axios）
│   │   ├── auth.ts                     # 认证工具
│   │   ├── date.ts                     # 日期工具
│   │   └── validate.ts                 # 表单验证工具
│   │
│   ├── App.vue                         # 根组件
│   ├── main.ts                         # 入口文件
│   └── env.d.ts                        # 环境变量类型声明
│
├── .env.development                    # 开发环境变量
├── .env.production                     # 生产环境变量
├── package.json                        # npm 配置
├── tsconfig.json                       # TypeScript 配置
├── vite.config.ts                      # Vite 配置
└── README.md                           # 项目说明
```

### 关键目录说明

#### api（API 接口封装）
- **职责**: 封装所有后端 API 接口
- **命名规范**:
  - 文件名使用 kebab-case（如：`time-period.ts`）
  - 导出对象使用 camelCase + `Api` 后缀（如：`timePeriodApi`）
- **示例**:
```typescript
// api/inspection/route.ts
export const routeApi = {
  list: (query: PageQuery) => request.get('/api/v1/inspection/routes', { params: query }),
  detail: (id: number) => request.get(`/api/v1/inspection/routes/${id}`),
  create: (data: RouteCreateVO) => request.post('/api/v1/inspection/routes', data),
  update: (id: number, data: RouteUpdateVO) => request.put(`/api/v1/inspection/routes/${id}`, data),
  delete: (id: number) => request.delete(`/api/v1/inspection/routes/${id}`),
  preview: (id: number) => request.get(`/api/v1/inspection/routes/${id}/preview`)
};
```

#### components（通用组件）
- **职责**: 可复用的 UI 组件
- **组织方式**: 每个组件一个文件夹，包含 `index.vue`
- **常用组件**:
  - `DeptTreeSelect`：部门树选择器（支持 v-model）
  - `UserSelect`：用户选择器（支持远程搜索、角色过滤）
  - `RouteSelect`：路线选择器
  - `CycleSelect`：周期选择器
  - `TimePeriodSelect`：时段选择器
  - `FileUpload`：文件上传组件（支持图片/视频上传、压缩）
  - `ExcelImport`：Excel 导入组件（支持模板下载）
  - `Pagination`：分页组件

#### views（页面组件）
- **职责**: 页面级组件
- **组织方式**: 按照业务模块划分目录
- **命名规范**:
  - 文件夹名使用 kebab-case（如：`time-period/`）
  - 组件文件名统一为 `index.vue`
- **路由映射**:
  - `/system/user` → `views/system/user/index.vue`
  - `/inspection/config/point` → `views/inspection/config/point/index.vue`

#### store（Pinia 状态管理）
- **职责**: 全局状态管理
- **模块划分**:
  - `user.ts`：用户状态（token、用户信息、权限）
  - `permission.ts`：权限状态（动态路由）
  - `app.ts`：应用状态（侧边栏、设备类型）
  - `inspection.ts`：巡检状态（当前任务、离线数据等）

#### types（TypeScript 类型定义）
- **职责**: TypeScript 类型定义
- **models.d.ts**：数据模型类型（与后端实体类对应）
- **api.d.ts**：API 接口类型（请求/响应类型）
- **global.d.ts**：全局类型（如：Window 扩展）

#### utils（工具函数）
- **request.ts**：HTTP 请求封装（Axios 实例、请求/响应拦截器）
- **auth.ts**：认证工具（Token 管理）
- **date.ts**：日期工具（格式化、解析）
- **validate.ts**：表单验证工具（手机号、邮箱等）

---

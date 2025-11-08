# 移动端项目结构（inspection-mobile）

### 总体结构

```
inspection-mobile/
├── src/
│   ├── pages/                          # 页面
│   │   ├── index/                      # 首页
│   │   │   └── index.vue
│   │   ├── login/                      # 登录页
│   │   │   └── index.vue
│   │   ├── task/                       # 任务相关页面
│   │   │   ├── list/                   # 任务列表
│   │   │   │   └── index.vue
│   │   │   └── execute/                # 执行巡检
│   │   │       └── index.vue
│   │   ├── record/                     # 记录相关页面
│   │   │   ├── list/                   # 记录列表
│   │   │   │   └── index.vue
│   │   │   └── detail/                 # 记录详情
│   │   │       └── index.vue
│   │   └── user/                       # 个人中心
│   │       └── index.vue
│   │
│   ├── components/                     # 组件
│   │   ├── NfcScanner/                 # NFC 扫描组件
│   │   │   └── index.vue
│   │   ├── OfflineSync/                # 离线同步组件
│   │   │   └── index.vue
│   │   └── TaskCard/                   # 任务卡片组件
│   │       └── index.vue
│   │
│   ├── api/                            # API 接口
│   │   ├── auth.ts                     # 认证 API
│   │   ├── task.ts                     # 任务 API
│   │   └── record.ts                   # 记录 API
│   │
│   ├── store/                          # 状态管理
│   │   ├── index.ts                    # Store 主文件
│   │   └── modules/                    # Store 模块
│   │       ├── user.ts                 # 用户状态
│   │       ├── task.ts                 # 任务状态
│   │       └── sync.ts                 # 同步状态
│   │
│   ├── utils/                          # 工具函数
│   │   ├── request.ts                  # HTTP 请求封装
│   │   ├── storage.ts                  # 本地存储封装
│   │   ├── nfc-helper.ts               # NFC 辅助类
│   │   ├── sqlite-helper.ts            # SQLite 辅助类
│   │   ├── sync-helper.ts              # 同步辅助类
│   │   └── file-helper.ts              # 文件辅助类
│   │
│   ├── native/                         # 原生模块（NFC 等）
│   │   ├── nfc/                        # NFC 原生模块
│   │   │   ├── android/                # Android NFC 实现
│   │   │   │   └── NfcModule.java
│   │   │   └── ios/                    # iOS NFC 实现
│   │   │       └── NfcModule.m
│   │   └── sqlite/                     # SQLite 原生模块
│   │       ├── android/                # Android SQLite 实现
│   │       └── ios/                    # iOS SQLite 实现
│   │
│   ├── static/                         # 静态资源
│   │   ├── images/                     # 图片
│   │   └── icons/                      # 图标
│   │
│   ├── App.vue                         # 根组件
│   ├── main.ts                         # 入口文件
│   ├── manifest.json                   # 应用配置
│   ├── pages.json                      # 页面配置
│   └── uni.scss                        # 全局样式变量
│
├── package.json                        # npm 配置
├── tsconfig.json                       # TypeScript 配置
└── README.md                           # 项目说明
```

### 关键目录说明

#### pages（页面）
- **职责**: uni-app 页面组件
- **配置**: 所有页面需在 `pages.json` 中注册
- **命名规范**: 使用 kebab-case（如：`task/execute/index.vue`）

#### native（原生模块）
- **职责**: 原生功能封装（NFC、SQLite）
- **NFC 模块**: 封装 Android NFC API 和 iOS Core NFC API
- **SQLite 模块**: 封装 Android SQLite API 和 iOS SQLite.swift

#### utils（工具函数）
- **nfc-helper.ts**: NFC 辅助类（扫描、写入）
- **sqlite-helper.ts**: SQLite 辅助类（查询、插入、更新、删除）
- **sync-helper.ts**: 同步辅助类（上传记录、下载任务）
- **file-helper.ts**: 文件辅助类（压缩图片/视频）

---

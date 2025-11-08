# Monorepo 总览

```
shebeixunjian/                          # 项目根目录
├── docs/                               # 文档目录（集中管理）
│   ├── 1.requirements/                 # 需求文档
│   ├── 2.design/                       # 设计文档
│   ├── 3.architecture/                 # 架构文档 ⭐️
│   │   ├── architecture.md             # 主架构文档
│   │   ├── backend-components.md       # 后端组件文档
│   │   ├── frontend-components.md      # 前端组件文档
│   │   ├── mobile-components.md        # 移动端组件文档
│   │   └── database-schema.md          # 数据库架构文档
│   ├── 4.implementation/               # 实施文档
│   └── 5.operations/                   # 运维文档
│
├── ruoyi-flex/                         # 后端项目（Spring Boot 3.2）⭐️
│   ├── ruoyi-admin/                    # 主应用模块
│   ├── ruoyi-common/                   # 公共模块
│   ├── ruoyi-framework/                # 框架模块
│   ├── ruoyi-system/                   # 系统管理模块
│   ├── ruoyi-inspection/               # 巡检业务模块 ⭐️ 新增
│   ├── sql/                            # SQL 脚本
│   └── pom.xml                         # Maven 父 POM
│
├── ruoyiflex-elementplus-ts/           # 前端项目（Vue 3 + TypeScript）⭐️
│   ├── src/
│   │   ├── api/                        # API 接口封装
│   │   ├── components/                 # 通用组件
│   │   ├── views/                      # 页面组件
│   │   ├── store/                      # Pinia 状态管理
│   │   ├── router/                     # 路由配置
│   │   ├── types/                      # TypeScript 类型定义
│   │   └── utils/                      # 工具函数
│   ├── public/                         # 静态资源
│   └── package.json                    # npm 配置
│
├── inspection-mobile/                  # 移动端项目（uni-app Vue 3）⭐️
│   ├── src/
│   │   ├── pages/                      # 页面
│   │   ├── components/                 # 组件
│   │   ├── api/                        # API 接口
│   │   ├── store/                      # 状态管理
│   │   ├── utils/                      # 工具函数
│   │   └── native/                     # 原生模块（NFC 等）
│   ├── static/                         # 静态资源
│   ├── manifest.json                   # 应用配置
│   └── pages.json                      # 页面配置
│
└── README.md                           # 项目说明文档
```

---

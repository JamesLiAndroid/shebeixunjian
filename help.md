#bmad-orchestrator *help

● Claude Code 帮助

  基本命令

  - /help - 显示帮助信息
  - /exit - 退出 Claude Code
  - /clear - 清屏

  工作流程

  1. 任务规划：使用 TodoWrite 工具创建和管理任务列表
  2. 代码操作：使用 Read/Write/Edit 等工具处理文件
  3. 验证检查：使用 Bash 运行测试、lint 等命令
  4. 版本控制：使用 git 命令管理代码版本

  常用工具

  - 文件操作：Read, Write, Edit, MultiEdit
  - 搜索查找：Glob, Grep, Task
  - 系统命令：Bash, LS
  - 项目管理：TodoWrite

  最佳实践

  - 始终使用 TodoWrite 跟踪复杂任务
  - 先搜索现有代码再创建新文件
  - 运行测试验证代码更改
  - 避免提交敏感信息到git

  需要关于特定功能的详细帮助吗？

> #analyst *help

● Claude Code Analyst Agent 帮助

  分析师功能

  分析师代理专门处理：
  - 需求分析与市场前景评估
  - 代码质量审查与改进建议
  - 架构设计评估
  - 技术选型分析
  - 风险评估与应对策略

  使用方法

  调用分析师时，使用以下格式：
  *analyst [分析任务描述]

  示例分析任务

  - *analyst 评估这个微服务架构的优缺点
  - *analyst 分析这个需求的市场前景
  - *analyst 审查这段代码的安全性
  - *analyst 评估技术选型的合理性

  输出格式

  分析师会提供：
  1. 结构化分析：分点列出关键发现
  2. 风险评估：识别潜在问题
  3. 改进建议：具体可行的优化方案
  4. 量化指标：可测量的评估标准

  当前上下文

  已分析设备巡检管理系统，创建了完整的需求规格说明书。

> #bmad-master *help

● BMAD Orchestrator 帮助

  BMAD 功能

  BMAD orchestrator 专门处理：
  - Business Analysis - 业务需求分析
  - Market Assessment - 市场前景评估
  - Architecture Design - 架构设计审查
  - Development Planning - 开发规划制定

  使用格式

  #bmad-orchestrator [具体任务]

  已完成的分析

  - ✅ 设备巡检管理系统需求分析
  - ✅ 市场前景评估
  - ✅ 需求合理性分析
  - ✅ 改进建议制定
  - ✅ 完整需求规格说明书

  可继续分析的内容

  - 技术架构设计
  - 数据库设计方案
  - 系统安全架构
  - 性能优化策略
  - 项目开发路线图

  需要我分析哪个方面？

> #dev *help

● Developer Agent 帮助

  Developer Agent 功能

  专门处理：
  - 代码实现与架构设计
  - 技术选型与开发规范
  - 数据库设计与API接口
  - 测试策略与部署方案
  - 性能优化与代码审查

  使用格式

  *dev [具体开发任务]

  示例任务

  - *dev 设计这个系统的技术架构
  - *dev 创建数据库表结构
  - *dev 设计RESTful API接口
  - *dev 制定测试策略
  - *dev 优化查询性能

  当前项目状态

  已具备完整需求规格说明书，可开始：
  - 技术架构设计
  - 数据库设计
  - 开发环境搭建
  - 项目初始化

  需要我帮您处理哪个开发任务？

> #pm *help

● Project Manager Agent 帮助

  PM Agent 功能

  项目经理代理专门处理：
  - Project Planning - 项目计划制定
  - Milestone Management - 里程碑管理
  - Risk Assessment - 风险评估
  - Delivery Planning - 交付计划
  - Team Coordination - 团队协作

  使用格式

  *pm [项目管理任务]

  可处理的任务类型

  - 项目时间线规划
  - 资源分配计划
  - 里程碑设定
  - 风险识别与应对
  - 成本估算
  - 质量管控计划
  - 沟通管理策略

  当前项目适合分析

  - 设备巡检管理系统开发计划
  - 团队人员配置建议
  - 项目风险评估
  - 交付里程碑设定
  - 预算成本估算

  需要我帮您制定哪个方面的项目管理计划？

> #po *help

● Product Owner Agent 帮助

  PO Agent 功能

  产品负责人代理专门处理：
  - Product Strategy - 产品战略制定
  - Owner Prioritization - 需求优先级排序
  - Market Positioning - 市场定位分析
  - User Story Creation - 用户故事编写
  - Value Proposition - 价值主张设计

  使用格式

  *po [产品管理任务]

  核心能力

  - 需求优先级：MoSCoW方法、Kano模型、价值vs复杂度矩阵
  - 产品定位：目标市场、竞争分析、差异化策略
  - 用户故事：基于真实场景的用户故事编写
  - 产品路线图：功能发布计划、版本规划
  - 商业模式：定价策略、收益模型、市场进入策略

  当前项目适用

  - 设备巡检管理系统产品定位
  - 功能优先级排序（MVP确定）
  - 用户故事详细化
  - 产品路线图制定
  - 商业模式设计

  需要我帮您处理哪个产品管理任务？

> #qa *help

● QA Agent 帮助

  QA Agent 功能

  质量保证代理专门处理：
  - Quality Assurance - 质量保障策略
  - Automated Testing - 自动化测试设计
  - Test Planning - 测试计划制定
  - Error Prevention - 缺陷预防策略
  - Security Testing - 安全测试

  使用格式

  *qa [质量保证任务]

  核心测试类型

  - 功能测试：需求验证、边界测试、异常测试
  - 性能测试：负载测试、压力测试、并发测试
  - 安全测试：认证授权、数据加密、漏洞扫描
  - 兼容性测试：多端适配、浏览器兼容
  - 用户体验测试：可用性、易用性测试

  当前项目适合分析

  - 设备巡检管理系统测试策略
  - 测试用例设计（基于需求规格）
  - 自动化测试方案
  - 性能测试计划
  - 安全测试清单

  需要我帮您制定哪个质量保证方案？

> #sm *help

● Scrum Master Agent 帮助

  Scrum Master Agent 功能

  敏捷教练代理专门处理：
  - Sprint Planning - 冲刺计划制定
  - Ceremony Facilitation - 敏捷仪式引导
  - Remove Impediments - 障碍清除
  - Unified Process - 流程统一
  - Metrics Tracking - 敏捷度量

  使用格式

  *sm [敏捷管理任务]

  核心敏捷实践

  - Sprint规划：故事点估算、任务分解
  - 每日站会：进度同步、障碍识别
  - 迭代评审：功能演示、反馈收集
  - 回顾会议：持续改进、团队建设
  - 敏捷度量：燃尽图、速度图、质量指标

  当前项目适合

  - Sprint计划制定（基于需求规格说明书）
  - 用户故事拆分
  - 故事点估算
  - 迭代周期规划
  - 团队角色定义

  需要我帮您设计哪个敏捷管理方案？

> ux-expect
  ⎿  Interrupted by user

> #ux-expert *help

● UX Expert Agent 帮助

  UX Expert Agent 功能

  用户体验专家代理专门处理：
  - User Journey Mapping - 用户旅程设计
  - Xperience Design - 交互体验优化
  - Prototype Creation - 原型设计方案
  - Ease-of-use Testing - 易用性测试
  - Responsive Design - 响应式设计
  - Task Flow Optimization - 任务流程优化

  使用格式

  *ux-expert [用户体验任务]

  核心UX能力

  - 用户研究：用户画像、使用场景分析
  - 信息架构：导航设计、信息组织
  - 交互设计：流程设计、界面布局
  - 原型设计：低保真到高保真原型
  - 可用性测试：测试方案、问题识别

  当前项目适用

  - 设备巡检系统用户旅程图
  - 移动端交互设计
  - Web管理端界面设计
  - 用户角色分析
  - 任务流程优化

  需要我帮您设计哪个用户体验方案？


  部署步骤

  1. 数据库初始化

  # 执行SQL脚本
  psql -d ruoyi-flex -f ruoyi-flex/script/sql/postgresql/inspection-mvp.sql
  psql -d ruoyi-flex -f ruoyi-flex/script/sql/postgresql/inspection-dict.sql

  2. 后端部署

  # 编译后端
  cd ruoyi-flex
  mvn clean package -DskipTests

  # 启动服务
  java -jar ruoyi-modules/ruoyi-inspection/target/ruoyi-inspection.jar

  3. 前端部署

  # 管理端
  cd ruoyiflex-elementplus-ts
  npm install
  npm run build

  # 移动端
  cd RuoYi-App
  # 使用HBuilderX打开项目并运行

  状态型支持自定义配置多个

  巡检员只能操作自己对应的路线、点位、任务、记录，只能查看，不能进行管理

  查看本人历史巡检记录时，仅支持联网从后台查看






  经纬度可以不是必填项目，数值型可以是小数，
  
  巡检周期支持生成可读的巡检日期使用，生成10条巡检日期的记录，配置后可预览最终结果

  单个巡检任务开始前五分钟支持任务推送，提醒人员开始巡检

信创部分的推送需要单独搭建推送服务器，支持完全离线运行


风险3，如果生成了巡检任务，是不允许路线或者点位进行变更的，可以变更和点位挂接的任务，但是点位不能变更。

生成预览计算逻辑要显示日期和时间组合的信息，日期从当前天的日期开始计算

如何根据数据字典判断其包含几个时间字段？

路线是一等公民，而不是周期，周期不需要关联路线，而应该是路线关联周期和时段，这一点很重要，需要仔细考虑并修改

巡检周期和巡检时段，只需要登陆即可以看到，对部门管理员透明，不需要每个部门都维护一套信息，只需要每个租户维护一套即可。

2.6路线删除，需要注意路线中不能绑定任何巡检点，

巡检路线需要对巡检点位进行绑定操作，这个绑定操作

app进行任务同步时，需要由后端主动告知app进行任务更新，app再进行更新




定时任务框架使用的是EasyRetry，不是xxl-job，需要进行二者的对比再选择。

可选择定时任务生成或者手动进行生成，默认使用手动生成的方式，选择日期范围、选择部门、选择路径，点击生成即可，不是在定时任务框架中操作，这样会生成一大堆巡检任务，可能存在长时间计算的情况，需要优化前端的等待，同时优化算法执行。定时任务更新作为补充，是因为如果定时任务执行时，有人在进行巡检，可能会产生未知的冲突。应当允许人员配置定时任务时间，自动添加到定时任务框架中。这个位置可能产生新的需求。

登陆后需要进行数据同步操作，先检查数据是否有更新。



5.5移动端巡检记录，只在联网状态下查看


前端框架使用ruoyiflex-elementplus-ts，数据库选择postgresql，这个版本不使用mysql


2025-11-05 完成架构文档编写，需要仔细审核文档信息，通读全部文档内容！



问题1，巡检项目配置不使用jsonb，而是正常使用表结构来完成

问题2，数据库设计上，不使用物理外键，而是使用逻辑外键，由程序控制关联性

问题3，数据库设计上，删除数据使用逻辑删除方式，不是物理删除

问题4，支持多数据源配置

问题5，定时任务选择xxl-job，暂时不考虑quartz。


多租户按照方案B来解决

NFC兼容性方案，待prd实现，使用相机扫描二维码的操作实现，这个只进行提及，不要设计，待prd补充偶设计

api限流暂时不做，只对文件上传大小做限制，按照框架中的要求来执行

针对目前已有的功能，只进行功能的测试，不进行功能开发，对比功能差异。

租户隔离问题，需要考虑的是，登陆后选择租户，而不是登陆前选择租户，这样租户就











 完成用户故事1.2基于角色二的权限控制。注意，针对我给出的脚手架项目，分析用户故事1.2的功能覆盖情况，并给出需要修改的位置。先进
  行规划，不要进行编码 

第一，api路径不调整，如果一定要调整，需要将调用该api的部分进行扫描，批量修改；第二，如果有sql变更，请放置再后端项目目录ruoyi-flex/script/sql/postgresql/change目录，再按照epic和story进行目录分组，放置变更的sql文档。第四，修改时先后端再前端，最后是移动端，重要的是移动端要尽量和后端对齐接口。

调整1、调整2进行修改，但是修改后进行注释，暂时不启用，调整3进行api路径不要调整，和脚手架一致

1.3 未完成，1.4完成了部分
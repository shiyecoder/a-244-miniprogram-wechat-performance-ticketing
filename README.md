# 基于SpringBoot+微信小程序的综合演出票务服务平台

**项目编号** `A-244`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-244，基于SpringBoot+微信小程序的综合演出票务服务平台」。具体材料以回复为准。

## 项目简介

管理后台（Vue3 + Element Plus）：面向管理员和演出主办方。

后端服务（SpringBoot + MyBatis + MySQL）：提供统一API服务。

**微信小程序（原生语法）**　面向普通购票用户。

后端由 TicketOrderController、TicketTypeController 承载，对应前端页面 1 个。

#### 适用角色

- **超级管理员**　拥有系统全部权限，可管理用户、角色、菜单等。
- **活动管理员**　可管理活动、场次、票档、订单等。
- **普通用户**　小程序端用户，可浏览、购票、评价等。
- 分配菜单时隐藏菜单管理选项。

#### 核心功能

今日/本周/本月销售额统计图表。

隐藏菜单管理选项（不在菜单列表中显示菜单管理自身）。

**活动管理**

- **活动状态**　草稿、已上架、已下架、已结束。
- 活动海报图片上传（使用上传组件）。

为场次设定票档（VIP票、普通票等）。

**订单管理**

订单列表查询（支持多条件筛选）。订单状态管理（待支付、已支付、已核销、已退款、已取消）。

上传头像（上传后右上角同步显示）。

活动分类导航（演唱会、音乐节、戏剧、展览、体育赛事）。

关键词搜索（活动名称、艺人、地点）。

座位实时状态（可选/已售/锁定）。

未登录可浏览，核心功能需登录。

菜单根据角色权限动态获取。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　订单编号 / 用户ID / 活动ID / 场次ID / 票档ID / 购票数量 / 单价 / 订单总额。

- **展示列**　用户名 / 密码 / 真实姓名 / 头像路径 / 邮箱 / 手机号 / 角色ID / 状态：0-禁用 1-启用。

- **展示列**　用户名 / 密码（MD5加密） / 微信openid / 昵称 / 头像 / 手机号 / 真实姓名 / 身份证号。

**界面设计原则**

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。
- **适配**　管理端最小宽度 1280px。小程序适配 iPhone 与主流安卓机型安全区。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

**安全设计**

- **认证机制**　登录成功后签发 Token，后续请求在请求头携带。服务端拦截器统一校验。
- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **索引**　主键与常用查询字段（如 sys_menu、sys_role、sys_role_menu）建立索引，18 张表带显式索引定义。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/01.jpg)
[![系统界面3](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/02.jpg)

[![菜单管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/03.jpg)
[![角色管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/04.jpg)

[![用户管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/05.jpg)
[![活动管理](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/06.jpg)

[![列表页](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/07.jpg)
[![演示视频 00:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/08.jpg)

[![演示视频 00:19](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/09.jpg)
[![演示视频 00:53](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-244/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-244」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)

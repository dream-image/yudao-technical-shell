# 芋道单体应用技术底座

基于芋道单体版整理的应用开发底座，包含 M 端管理后台、C 端用户应用和两端共用的 Java 后端。保留前端请求封装、身份认证、角色权限、数据访问、消息、定时任务和监控，以及原项目的示例订单与支付流程。

## 整体架构

```mermaid
flowchart LR
    M["M 端 · Vue 3 管理后台"] --> MN["Nginx · 8082"]
    C["C 端 · uni-app H5"] --> CN["Nginx · 8083"]
    MN -->|"/admin-api"| S["yudao-server · Spring Boot 单体"]
    CN -->|"/app-api"| S
    S --> DB[("MySQL 8.4")]
    S --> R[("Redis 7.4")]
```

两个前端分别构建，由各自的 Nginx 托管静态资源并同源转发 API。管理端和用户端使用独立的账号体系与 API 前缀，共用一个单体后端。订单演示使用 Docker Compose 部署五个容器，MySQL、Redis 和 Spring Boot 服务通过容器内网通信，宿主机通过两个 Nginx 入口访问。

## 代码仓库

### 单体后端

Java 17、Spring Boot 和 Maven 多模块。`yudao-server` 将以下模块打包成一个应用，`yudao-framework` 提供共用的框架组件。

| 模块 | 基础能力 |
| --- | --- |
| `yudao-module-system` | 管理员账号、角色与菜单权限、租户、登录日志 |
| `yudao-module-member` | 用户端会员账号、登录、令牌刷新和用户资料 |
| `yudao-module-infra` | 文件管理、API 日志、定时任务和监控 |
| `yudao-module-pay` | 示例订单、支付应用和渠道、支付、退款、通知 |

[查看后端代码](https://github.com/dream-image/ruoyi-vue-pro/tree/technical-shell) · [查看后端装配](https://github.com/dream-image/ruoyi-vue-pro/blob/technical-shell/yudao-server/pom.xml)

### M 端管理后台

- Vue 3、TypeScript、Element Plus、Pinia。保留后台布局、菜单和按权限加载的路由。
- Axios 请求层统一携带访问令牌和租户信息，处理令牌过期后的刷新。
- 保留租户下的账号密码登录、退出登录，以及原有的注册、短信、扫码和第三方登录入口。短信、扫码和第三方流程需要对应渠道或确认端。
- 保留支付中心、示例订单、收银台、退款和支付通知管理页面。

[查看 M 端代码](https://github.com/dream-image/yudao-ui-admin-vue3/tree/technical-shell) · [查看请求封装](https://github.com/dream-image/yudao-ui-admin-vue3/blob/technical-shell/src/config/axios/service.ts)

### C 端用户应用

- uni-app、Vue 3、Pinia。保留首页、登录、个人中心和订单页面。
- 请求层统一处理租户信息、令牌保存和自动刷新。登录后可查看个人资料、退出登录，或返回原来的订单页。
- 登录页支持手机号加密码、短信注册、短信登录和找回密码。微信小程序构建提供手机号授权一键登录。
- 支持创建示例订单、提交模拟支付、查询订单状态。源码提供 H5、微信小程序和 App 构建入口，Compose 运行 H5。

短信验证码默认使用随机六位。已在隔离环境通过浏览器验证短信注册、短信登录和重置密码后重新登录。实际短信投递需要配置短信渠道，微信小程序一键登录需要配置小程序并完成真机验证。

[查看 C 端代码](https://github.com/dream-image/yudao-mall-uniapp/tree/technical-shell) · [查看登录页](https://github.com/dream-image/yudao-mall-uniapp/blob/technical-shell/pages/index/login.vue) · [查看请求封装](https://github.com/dream-image/yudao-mall-uniapp/blob/technical-shell/sheep/request/index.js)

## 部署与基础设施

| 基础设施 | 当前用途 |
| --- | --- |
| Nginx | 托管 M 端与 C 端 H5，转发 HTTP API、SSE 和 WebSocket |
| MySQL 8.4 | 通过 MyBatis-Plus 保存系统、会员和支付数据，持久化 Quartz 任务。首次启动自动初始化表结构与演示数据 |
| Redis 7.4 | 提供缓存，并供框架复用 Redis Pub/Sub 和 Streams 消息能力 |
| Quartz | 在单体内调度任务，演示环境启用支付通知、订单同步与过期、退款同步 |
| Actuator、Spring Boot Admin | 提供单体运行状态和监控能力 |

当前 Compose 按单体单实例部署。独立 API 网关、外部消息代理和多实例部署未包含在一键演示里。

## 订单支付演示

C 端创建示例订单并发起模拟支付，支付中心通知订单模块更新状态。M 端可以查看同一笔订单、打开收银台或发起退款。默认模拟渠道用于本地体验，无实际扣款。

启动后从 M 端 `http://127.0.0.1:8082/pay-demo/orders` 或 C 端 `http://127.0.0.1:8083/pages/order/index` 进入。

[一键启动脚本](https://github.com/dream-image/ruoyi-vue-pro/blob/technical-shell/script/docker-compose/start-order-demo.sh) · [基础 Compose 配置](https://github.com/dream-image/ruoyi-vue-pro/blob/technical-shell/script/docker-compose/docker-compose.yml) · [订单演示 Compose 配置](https://github.com/dream-image/ruoyi-vue-pro/blob/technical-shell/script/docker-compose/docker-compose.order-demo.yml)

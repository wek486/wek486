<div align="center">

## 👋 你好，我是 486

**Java 后端方向，正在找实习**　·　关注高并发下的正确性、分布式一致性和故障恢复
<br/>也写 Vue 3 前端和 Tauri / Rust 桌面应用

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-6DB33F?logo=spring&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?logo=elasticsearch&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Vue](https://img.shields.io/badge/Vue%203-42b883?logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri%202-24C8DB?logo=tauri&logoColor=white)
![uni-app](https://img.shields.io/badge/uni--app-2B9939)

</div>

这里收录我做的后端项目、桌面应用、Web 项目、游戏和创作工具。可以直接下载应用、在线体验，或进入仓库查看源码与运行说明。

[代表项目](#-代表项目星集-starhub) · [精选作品](#精选作品) · [桌面工具](#桌面工具) · [网页与创作](#网页与创作) · [游戏与练习](#游戏与练习)

## ⭐ 代表项目：星集 StarHub

**校园全栈微服务项目**：二手交易、限量抢券、即时聊天、跑腿抢单、社区活动、商家工作台、扫码登录；网页、小程序、Windows 桌面、管理后台多端。Spring Cloud Gateway · Nacos · MySQL · Redis Lua · RabbitMQ · Elasticsearch · Vue 3 · uni-app · Tauri 2。

- **1000 个账号抢 100 张券零超卖**：Redis Lua 原子预占 → Stream → RabbitMQ → MySQL 事务发券，三方对账，系统错误 0
- **outbox + 幂等键 + epoch 栅栏**：消息不丢、重试不重复、旧实例复活也写不进数据
- **IM 多实例**：消息先落库再推送，序号连续，断线按序补齐
- **工程化**：每个版本一份隔离环境验收报告；CI、自动发布、备份还原、部署失败自动回滚、全链路请求号

[在线体验](https://wek486.github.io/starhub/) · [查看源码](https://github.com/wek486/starhub) · [下载 Release](https://github.com/wek486/starhub/releases/latest) · [架构说明](https://github.com/wek486/starhub/blob/main/docs/16-architecture.md) · [压测原始数据](https://github.com/wek486/starhub/tree/main/docs/loadtest)

## 精选作品

### Logseq First

受 Logseq 启发的本地桌面笔记应用。在日志里用可嵌套的块写笔记，用 `[[页面名]]` 建立双向链接，也可以管理任务和复习记忆卡片。右侧帮助栏内置中文操作指南。使用 Tauri 2、Vue 3、Rust 和 SQLite。

[下载 Windows 安装包](https://github.com/wek486/logseq-first/releases/latest) · [查看源码](https://github.com/wek486/logseq-first)

### Hx 图片分享社区

支持按关键词搜索图片、分类浏览，以及关注、点赞和评论。前端用 Vue 3，后端用 Spring Boot 和 MyBatis。

[打开网页](https://wek486.github.io/Hx/#/find) · [前端源码](https://github.com/wek486/Hx) · [后端源码](https://github.com/wek486/hx.h)

### 星际交易所 · Astral Exchange

虚构交易模拟游戏。可以直接试玩单人挑战，选择做多或做空、调整杠杆，再对比不同决策带来的结局。

[在线试玩](https://wek486.github.io/astral-exchange/) · [查看源码](https://github.com/wek486/astral-exchange)

## 桌面工具

- **原神启动器** · 使用 Tauri 2、Vue 3 和 Rust 开发的 Windows 桌面启动器。 [下载 Windows 版](https://github.com/wek486/genshin-launcher/releases/latest) · [查看源码](https://github.com/wek486/genshin-launcher)
- **拾光 Studio** · Windows 本地图片编辑工作台。 [下载 ZIP](https://github.com/wek486/studio/releases/latest) · [查看源码](https://github.com/wek486/studio)

## 网页与创作

- **Hx H5** · Hx 面向手机浏览的 H5 前端。 [打开 H5 页面](https://wek486.github.io/Hxh5/) · [查看源码](https://github.com/wek486/Hxh5)
- **Exix** · 画师图片互动社区的前端演示，使用 Vue 3 和 Pinia。 [查看源码](https://github.com/wek486/test)
- **鸣潮角色设定图技能** · 将参考图转为半写实角色设定图，提供面部特写和正、侧、背三视图，仓库含中文使用说明和生成示例。 [查看示例与说明](https://github.com/wek486/role_image)

## 游戏与练习

- [植物大战双人版](https://github.com/wek486/plant_war_duo) · 双人平台对战与游戏框架练习。
- [提瓦特大冒险](https://github.com/wek486/Adventure-in-Teyvat) · 角色移动、敌人追踪与动画练习。
- [Battle with AI](https://github.com/wek486/Battle-with-AI) · 带敌人 AI 状态机与子弹时间的动作游戏练习。
- [哈基米打字竞速](https://github.com/wek486/hajimi666) · 双客户端打字进度竞赛。
- [井字棋](https://github.com/wek486/Tic-Tac-Toe) · EasyX 图形交互入门。

**C/C++ 学习记录** · [小游戏合集（2048、推箱子、贪吃蛇）](https://github.com/wek486/486-c-) · [模板、递归与二叉树](https://github.com/wek486/-------) · [小游戏练习入口](https://github.com/wek486/-)

部分游戏的完整代码在 `master` 分支，具体运行方式见各项目 README。

## 📊 GitHub 统计

<p>
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=wek486&show_icons=true&hide_border=true" alt="GitHub stats"/>
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=wek486&layout=compact&hide_border=true" alt="Top languages"/>
</p>

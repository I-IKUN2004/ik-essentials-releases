# IKEssentials（IK基础核心）v1.3.0 官方文档

![IKEssentials v1.3.0 总览与运行环境规格](images/IKEssentials-v1.3.0-Card-Overview.png)

IKEssentials 是面向高版本 Minecraft Java 服务端的一体化基础核心插件（作者：`I IKUN2004`）。单个 JAR 内置 **50** 个可独立热开关模块与 **65** 条统一 `ik*` 指令，覆盖基础传送、经济银行与商店、区块领地、好友系统、无损经验银行、120 题每日随机任务、免 Redis 跨服聊天与背包同步、双层快照回档以及内置 WebUI 网页控制台。

- **支持版本**：Minecraft Java `1.20.4 – 1.21.11 / 26.x`（需 Java 21 及以上）
- **支持服务端**：Spigot · Paper · Purpur · PufferFish · Leaves · Folia
- **前置依赖**：无强制前置；已安装 Vault、PlaceholderAPI、Floodgate 时自动软兼容
- **语言与主题**：简体中文；附带古韵（`guyun`）、黑曜（`obsidian`）、极简（`minimal`）三套 89 枚 32×32 图标资源包及无包原版模式

---

## 模块热开关与核心功能

![游戏内表单与 WebUI 双端模块热开关](images/IKEssentials-v1.3.0-Card-ModulesWebUI.png)

### 基础传送与生存工具

![全能传送中心与高频生存工具](images/IKEssentials-v1.3.0-Card-TeleportTools.png)

- 支持 `/ikspawn`、`/ikhome`、`/ikwarp`、`/iktpa`、`/ikback`、`/ikrtp` 与管理员直传 `/iktp`
- 默认蹲下 + 空手右键坐下（三层防卡墙与安全起身回退）、8 款炫彩渐变物品改名、历史死亡日志一键回溯

### 经济、银行、商店与区块领地

![官方系统商店、分级存息银行与可视化区块领地](images/IKEssentials-v1.3.0-Card-EconomyLand.png)

- 独立轻量经济核心（软兼容 Vault）、官方系统商店一键出售、5 档存息个人银行与可视化区块领地 `/ikland`
- MySQL 环境下自动启用 `ik_cdkey_claims` 跨服防重领

### 好友、无损经验银行与 120 题每日任务

![好友互传、无损经验银行与 120 题每日任务](images/IKEssentials-v1.3.0-Card-SocialQuestExp.png)

- 双向好友申请与 30 秒冷却互传 `/ikfriend`、原版公式 100% 无损经验瓶与经验银行 `/ikexp`
- 内置 120 道独立任务题库与 120 枚不重复原版材质图标 `/ikquest`，每日 5 题与满勤宝箱

### 双界面引擎与 89 枚主题图标

![Paper 原生 Dialog 表单与传统箱子双界面对比](images/IKEssentials-v1.3.0-Card-DualUI.png)

![89 枚 32×32 独立自定义图标](images/IKEssentials-v1.3.0-Icons-Showcase.png)

- 同时支持传统箱子菜单与 Paper 1.21.6+ 原生 Dialog 表单，玩家可在界面内一键切换
- 自定义菜单管理中心完整适配箱子与 Dialog 双端，无包原版模式自动回退原版材质，无紫黑缺失贴图

### 免 Redis 跨服与双层快照回档

![双层快照回档与免 Redis 跨服中心](images/IKEssentials-v1.3.0-Card-BackupCluster.png)

- 基于 MySQL 的跨服背包/末影箱/经验/经济同步、跨服传送中心与跨服聊天 `/ikmsg` `/ikr`
- 定时快照、死亡前/跨服前自动留档、回档前强制保护快照与 54 格箱子可视化预览回档 `/ikrollback`

### 内置 WebUI 网页控制台

![零依赖内置 WebUI 网页控制台](images/IKEssentials-v1.3.0-Card-WebUI.png)

- 内置轻量 HTTP 服务，游戏内 `/ikwebui` 一键打开或复制免密直达链接
- 支持浏览器查在线背包、离线快照一键回档、发送全服补偿邮件、调整扫地白名单、经济税率、侧边栏渐变与 `menus.yml` 自定义菜单

---

## PlaceholderAPI 新增变量（v1.3.0，共 24 项）

- `%ik_friends%` · `%ik_friends_online%` · `%ik_exp_bank%` · `%ik_quest_done%` · `%ik_quest_total%` · `%ik_server%`

## 版本校验与获取方式

- **当前版本**：`v1.3.0`（作者：`I IKUN2004`）
- **商业版 JAR SHA-256**：`669087ddfe663f0884f6274dd38159ccb996cde63fb95575b8ff714e66b9f0c7`
- **授权与更新**：正版卡密联网激活，支持游戏内 `/ikupdate download` 免费在线校验更新
- **联系作者**：QQ `2895552468` / 交流群 `【IK插件交流群】`

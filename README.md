<p align="center">
  <a href="https://github.com/qingfengOfficial?tab=repositories">
    <img src="assets/pr-banner.svg" width="100%" alt="清风南辞 · QINGFENG 的个人主页横幅"/>
  </a>
</p>

<h3 align="center">清风南辞 · Android 内核安全 / App 开发 / 自托管工具</h3>

<p align="center">做底层研究，也把底层能力做成能直接用的产品。</p>

<p align="center">
  <a href="https://github.com/qingfengOfficial/qingfeng-kit/releases"><img src="https://img.shields.io/github/v/release/qingfengOfficial/qingfeng-kit?style=flat-square&label=qingfeng-kit&color=00bcd4" alt="qingfeng-kit release"/></a>
  <a href="https://github.com/qingfengOfficial/qingfeng-kit/releases"><img src="https://img.shields.io/github/downloads/qingfengOfficial/qingfeng-kit/total?style=flat-square&label=downloads&color=4dd0e1" alt="downloads"/></a>
  <a href="https://github.com/qingfengOfficial/yunshu-drive/releases/tag/v2.0.0"><img src="https://img.shields.io/github/v/release/qingfengOfficial/yunshu-drive?style=flat-square&label=yunshu-drive&color=00bcd4" alt="yunshu-drive release"/></a>
  <img src="https://img.shields.io/badge/Android-Kotlin%20%C2%B7%20Compose-3ddc84?style=flat-square&logo=android&logoColor=white" alt="Android Kotlin Compose"/>
  <img src="https://img.shields.io/badge/yunshu-Apache%202.0-00bcd4?style=flat-square" alt="Apache-2.0"/>
</p>

---

## 👋 关于我

专注 **Android 内核安全研究**、**Kotlin / Jetpack Compose 原生应用** 与 **零依赖自托管工具**。  
习惯把底层能力做成可安装、可验证、可自托管的产品：一个装机即用的 Android 工具箱，一套 Node.js 单机可跑的私有云盘。

| 方向 | 内容 |
|------|------|
| 🔐 内核与系统 | KernelSU / GhostLock 提权链路研究（iQOO Z10 Turbo Pro · PD2322） |
| 📱 Android 应用 | Kotlin + Jetpack Compose + Material 3，原生实现、无 WebView 套壳 |
| ☁️ 自托管工具 | Node.js 零依赖、单文件前端、无数据库 / Redis / 构建步骤 |
| 🧭 工程原则 | 先跑通再抽象，先可复现再谈优雅；工具优先离线与数据自主 |

---

## 📦 项目总览

| 项目 | 定位 | 当前版本 | 技术栈 | 协议 |
|------|------|----------|--------|------|
| [🧰 清风工具箱](https://github.com/qingfengOfficial/qingfeng-kit) | 多合一 Android 原生工具箱，同时作为 App 内更新源 | `v2.5` | Kotlin · Compose · Material 3 · QuickJS · Room · Glance | 自定义开源许可 |
| [☁️ 云枢网盘](https://github.com/qingfengOfficial/yunshu-drive) | 双版本开源私有云盘 / 家庭 NAS / WebDAV 文件服务器 | `v2.0.0 最终版` | Node.js ≥ 18 · 单文件前端 · WebDAV 2.0 · PWA | Apache-2.0 |

---

## 🧰 清风工具箱 · qingfeng-kit

> **一个 App 装下日常工具**：音乐、阅读、漫画、看图、加密、网盘、影视、云枢、红外、桌面组件。  
> Kotlin + Jetpack Compose 原生实现，不依赖任何自有服务器。  
> 🔗 [仓库](https://github.com/qingfengOfficial/qingfeng-kit) · [最新 Release v2.5](https://github.com/qingfengOfficial/qingfeng-kit/releases/tag/v2.5) · [全部版本](https://github.com/qingfengOfficial/qingfeng-kit/releases)

| 模块 | 能力亮点 |
|------|----------|
| 🎵 音乐 | 多平台音源竞速取链、自动换源续播、来源记忆与熔断调度、高品质下载（内嵌封面+歌词）、歌词缓存 + LrcLib 歌词库、均衡器、通知栏/锁屏/蓝牙线控、取链 Trace ID 与日志脱敏 |
| 📖 阅读 | Legado 规则引擎全源码移植（94 文件）、QuickJS 隔离书源引擎、JS/CSS/JSONPath/XPath/正则书源、Cookie 桥、书源分组与探索页 |
| 🖼 看图 | 全屏看图器：双指缩放、双击放大、拖动平移、旋转 90°、同目录翻页、图片信息、存到相册；SVG / GIF / 动态 WebP / HEIC / AVIF 按设备能力解码 |
| 🔐 加密与哈希 | MD5 / SHA-1 / SHA-256 / SHA-512、文件哈希、Base64 / URL 编解码、AES 加解密、TOTP 二次验证码（离线计算） |
| 📁 局域网快传 | LocalSend v2.2 兼容、独立 mTLS 加密入口（证书指纹固定）、清风断点续传 V1（4 MiB 分块 / SHA-256 校验）、连接限流与传输提速 |
| ☁️ 网盘与云枢 | 10 家主流网盘分享链接解析（直链 / 提取码）、云枢私有网盘模块（独立登录、断点续传、局域网与直连）、DLNA 投屏 |
| 🎬 视频 | 在线影视聚合、IPTV 直播源、DLNA 投屏、视频工具箱（抽音频 / 转码 / 剪辑）、媒体服务器连接、TMDB API |
| 🛠 工具集 | 红外遥控（真实 NEC 帧）、OCR 文字识别、PDF 工具、API 调试器、计算器、单位换算、二维码、指南针、垃圾清理、白噪音、八字排盘、备份恢复、全局搜索 |
| 📱 桌面组件 | Glance 桌面小组件（天气 / 步骤 / 音乐 / 工具）、原生组件预览、组件固定（Pin）、动态取色主题 |
| ⚙️ 体验 | 120Hz 高刷、全局转场动画开关、启动闪屏动画、设计规范预览、App 内更新检查 |

**下载**：Android 10+ · 按架构选择 `arm64-v8a` / `universal` / `x86_64` APK，见 [v2.5 Release](https://github.com/qingfengOfficial/qingfeng-kit/releases/tag/v2.5)。  
**版本节奏**：v1.0 → v2.0 → v2.1 → v2.2 → v2.5，当前最新为 v2.5（2026-12-14）。

---

## ☁️ 云枢网盘 · yunshu-drive

> **开源、零依赖、可自托管的私有云盘**：只需 Node.js ≥ 18，不需要数据库、Redis 或 `npm install`，不需要前端构建。  
> 🔗 [仓库](https://github.com/qingfengOfficial/yunshu-drive) · [v2.0.0 最终版 Release](https://github.com/qingfengOfficial/yunshu-drive/releases/tag/v2.0.0) · [官方宣传页](https://github.com/qingfengOfficial/yunshu-drive/blob/main/landing.html)

| 维度 | 能力亮点 |
|------|----------|
| 🏛 双版本 | **账户空间版**：必须登录，管理员/成员空间、配额、角色权限、回收站、分享、WebDAV 2.0、审批、通知、审计与安全中心；**公共投递版**：匿名上传/下载的公共空间，不开放后台、导出、WebDAV、账户与远程下载 |
| 🚀 传输中心 3.0 | 统一聚合上传队列、下载任务与远程任务；实时吞吐数字 + SVG 折线、近 7 日统计与历史；账户级策略（上传并发 1–6、限速、下载并发 1–4、远程并发 1/2/4）；断点续传、Range、同名冲突处理、暂停/继续/取消/重试 |
| ⬇️ 远程下载 2.0 | 后台队列、1–4 路并发 Range 分段、暂停恢复、限速、定时启动、失败重试、归档子文件夹；内置 SSRF 防护与内容变化重下 |
| 🔎 搜索与调阅台 2.0 | 名称/路径/正文统一检索、持久化全文索引、`⌘/Ctrl+K` 聚合文件/分享/留言/审批/通知/回收站；作用域胶囊、正文摘要高亮、最近使用与模块指令；本地 TF-IDF 摘要与原文问答 |
| 📤 访客分享与投递 | 文件分享、投递收集 2.0、访问上限、提取码、有效期、访客留言回复、整包 ZIP 流式下载；分享管理中心支持暂停/恢复、续期、改提取码、事件统计与撤销 |
| 🛡 协作与治理 | 通知中心 2.0（筛选/搜索/批量已读/删除/深链）、文件审批中心（1–5 人顺序审批、催办、撤销、过期）、团队空间（用户组、共享库、文件锁）、流转账本、审计中心（筛选/分页/CSV 导出）、回收站 2.0（到期倒计时、冲突恢复、彻底清理） |
| 📝 在线文档与版本 | 在线 Markdown/文本编辑、模板、大纲、查找替换、导出 HTML/打印；协同房间显示在线成员与远端更新提醒；版本时光机支持备注、标签、锁定与任意版本对比 |
| 🔌 WebDAV 2.0 与数据守护 | 应用专用密码 / API 令牌（`ys_` 一次性展示、SHA-256 存储、作用域读写与撤销）、WebDAV 配额与并发分片上传、Range 下载、秒传去重、数据守护（verify / backup / restore） |
| 🔐 安全与可靠性 | Passkey 无密码登录、TOTP 双因素与恢复码、AES-256-GCM 私人保险箱、设备会话与安全通知、管理员诊断中心、空间完整性检查、原子落盘、共享数据库写锁、上传提交恢复 |
| 📱 体验与适配 | 桌面与手机 390×844 布局、列表/网格/暗色夜读主题、中英文切换、离线 PWA 静态外壳、`prefers-reduced-motion` 与 `data-anim=off` 降级、纸本档案美学官网宣传页 |

**快速运行**：`bash start-account.sh`（账户版，默认 8088）· `bash start-public.sh`（公共版，默认 8089）· `bash start-both.sh`（双版本）。  
**发布基线**：v2.0.0 最终版（E88，代号「档案馆」，累计 E20–E88；E89 发布 GitHub，E90–E91 增强搜索曝光与关键词）。  
**边界说明**：不含原生桌面/手机同步客户端、S3/OSS/COS/OneDrive 多云存储适配、BT/FTP/S3 下载或视频转码。

---

## 🚀 正在做 / 维护状态

- **Android 内核安全研究**：KernelSU / GhostLock 相关提权链路（iQOO Z10 Turbo Pro · PD2322），持续记录可复现结论。
- **清风工具箱 v2.5**：全屏看图器、Legado 书源引擎、音乐音源生态、局域网快传与桌面组件已完成大版本整合，继续打磨细节。
- **云枢网盘 v2.0.0 最终版**：核心功能、文档与官网、GitHub Release 均已收尾，进入维护与问题修复阶段。

## 🛠 技术栈

| 领域 | 技术 |
|------|------|
| Android | `Kotlin` · `Jetpack Compose` · `Material 3` · `Room` · `Glance` · `QuickJS` · `OkHttp` · `ffmpeg-kit` · `PDFBox` · `Tesseract OCR` |
| 阅读与媒体 | `Legado 书源引擎` · `LrcLib` · `DLNA` · `IPTV` · `TMDB API` · `ExoPlayer` |
| 云端与自托管 | `Node.js ≥ 18` · `Vanilla JS` · `WebDAV 2.0` · `Range / 分片上传` · `PWA` · `AES-256-GCM` · `scrypt` · `Passkey` · `TOTP` |
| 工程 | `GitHub Actions` · `GitHub Releases` · `Apache-2.0` · 零依赖单文件架构 |

## 🧭 工作方式

- 先跑通，再抽象；先可复现，再谈优雅。
- 底层研究要落到能安装、能验证的产物，而不止停留在结论。
- 工具优先离线、零依赖、可自托管，尽量把控制权留在用户手里。
- 对外描述只写已实现能力与明确边界，不夸大、不编造。

---

<h6 align="center">Debug 于昼 · Reverse 于夜 · 风起内核深处</h6>

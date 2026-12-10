<div align="center">

<img src="docs/assets/icon.png" width="96" alt="Coday" />

# Coday

### 不换编辑器，用你自己的模型。

**优先适配 Devin，也支持 Cursor、Windsurf、Kiro、Antigravity 和 VS Code。**
接入你常用的 OpenAI 或 Claude 兼容接口，不必逐个修改编辑器设置；聊天、补全、Agent 和工具调用照常使用。

[![Release](https://img.shields.io/github/v/release/HyperClockUp/Coday?style=flat-square&color=2f6bff)](https://github.com/HyperClockUp/Coday/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/HyperClockUp/Coday/total?style=flat-square&color=22c55e)](https://github.com/HyperClockUp/Coday/releases)
[![Stars](https://img.shields.io/github/stars/HyperClockUp/Coday?style=flat-square&color=f59e0b)](https://github.com/HyperClockUp/Coday/stargazers)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2B-0078d4?style=flat-square)
![BYOK](https://img.shields.io/badge/BYOK-OpenAI%20%7C%20Claude-8b5cf6?style=flat-square)

**[下载最新版](https://github.com/HyperClockUp/Coday/releases/latest)** · [快速开始](#快速开始) · [核心能力](#核心能力) · [常见问题](#常见问题) · [产品主页](https://coday.tokenflow.run/) · [English](./README.en.md)

<br />

<img src="docs/assets/home.png" alt="Coday 控制台：连接状态、IDE 管理、用量统计与常用功能" width="360" />

</div>

---

## 你是不是也遇到过

- 正在 Devin 里跑任务，额度提示先到了
- 想换个更顺手的模型，编辑器却把模型写死了
- 明明自己有 API Key、有中转站、有公司网关，编辑器偏偏只认它自家的地址
- 三四个编辑器轮着用，每个都要重新配一遍提示词和规则

**Coday 把这些步骤放到一处处理。** 它会在你的电脑上运行一个本地转接服务，接住编辑器发出的 AI 请求，转换成所选接口支持的格式，再转发到你指定的 API。
编辑器不用逐个修改地址，原有的聊天、代码补全、Agent 和工具调用照常工作。

```
Devin    ┐
Cursor   ├──>  Coday (本机透明代理)  ──>  OpenAI 兼容 / Claude / 自建服务
Windsurf │      协议转换 / 模型注入 / 多源路由
Kiro     ┘
```

## 为什么用 Coday

| | 编辑器自带模型 | 手动改 base_url | **Coday** |
|---|---|---|---|
| 编辑器要改配置 | 不用 | 要 | **不用** |
| 协议转换 | 无 | 自己解决 | **本地自动** |
| 多个源自动切换 | 无 | 无 | **有** |
| 每个编辑器独立人设 | 无 | 无 | **有** |
| 跨编辑器共用项目规则 | 无 | 无 | **有** |
| Remote-SSH 场景 | 受限 | 受限 | **支持 Linux 远端** |
| 请求可见可查 | 无 | 靠抓包 | **内置控制台** |

## 核心能力

### Devin 常用功能
不只是接管流量，Devin 相关的能力集中在一个面板里：

| 功能 | 做什么 |
|---|---|
| 快速上下文 | 使用本机已有的 Devin 登录信息搜索代码库，不用重复配置 |
| Devin Tab 补全 | 使用 Devin 官方 Tab 补全服务和你自己的账号 |
| CLI 提示词调整 | 管理本机 Devin CLI、Devin Local 和 ACP 使用的系统提示词，可加入 AGENTS.md，并支持一键还原 |
| Devin 汉化 | 将 Devin 界面切换为简体中文，需要时可以还原 |

其余编辑器同样支持接管，见下方。

### 一键接管
点亮开关就能接管 Devin、Cursor、Windsurf、Kiro，以及 VS Code（GitHub Copilot）。自动识别各家协议的差异并转换，聊天、补全、Agent、工具调用全部照常，不用手填 `base_url`。

<p align="center">
  <img src="docs/assets/demo-takeover.gif" alt="一键接管各编辑器" width="700" />
</p>

### 使用自己的模型和 API
填入接口地址和 API Key，即可同步可用模型。你可以修改模型名称、添加价格标签或创建自定义模型，也可以随时切换 API 源。

支持 OpenAI 兼容接口和 Anthropic（Claude）协议接口。

<p align="center">
  <img src="docs/assets/models.webp" alt="中继配置：模型列表、模型测试、多源故障转移与提示缓存" width="440" />
</p>

### 多源故障转移
当前源限流、报错或不可达时，自动切到下一个可用源，对话不被打断。默认关闭，按需开启。

### 项目规则不用重复配置
Coday 可以读取各编辑器常用的项目规则文件。切换编辑器时，不用重新复制项目约定：

`.windsurfrules` · `.cursor/rules/` · `.kiro/steering/` · `CLAUDE.md` · `.devin/`

### 每个编辑器单独设置提示词
每个编辑器单独设置系统提示词，两种方式：

- **替换**：用你的提示词替换编辑器自带的（工具调用、工作目录等必要内容仍会保留）
- **追加**：在编辑器原有提示词之后追加你的内容

随时可恢复默认。

### 远程 SSH 开发
使用 Remote-SSH 时，编辑器和 AI 请求可能在远端运行，普通本地代理无法直接接管。Coday 会通过 SSH 隧道把请求带回本机处理。目前支持 Linux 远端主机。

### 看得见，算得清
内置请求记录、用量统计，以及证书和连接诊断。你可以查看请求是否经过 Coday、用了多少 Token，也能在连接异常时找到排查入口。

### 还有这些细节
- 图像生成可单独指定出图源
- 全局调节模型思考强度（reasoning effort）
- 按编辑器分别自定义状态栏的账号与额度展示
- 内置 MCP 服务器管理、编码宠物、随手记
- 中英双语界面、深色主题、系统托盘、开机自启、自动检查更新

## 快速开始

1. 从 [Releases](https://github.com/HyperClockUp/Coday/releases/latest) 下载并安装最新版
2. 打开 Coday，选一个内置源，或填入你自己的接口地址与 Key
3. 点击连接，首次运行会自动安装本地 CA 证书并设置拦截
4. 打开 Devin（或 Cursor / Windsurf / Kiro / VS Code），照常使用

装完这一步就结束了，之后编辑器的 AI 请求会自动走你选定的源。

## 常见问题

**我的请求会发到哪里？**
请求先经过你电脑上的 Coday，再转发到界面中选定的 API 源。你可以使用内置源，也可以填写自己的接口地址；如果对数据流向有要求，请确认所选 API 源符合你的需要。

**为什么要安装 CA 证书？**
编辑器的 AI 请求使用 HTTPS 加密。Coday 需要本机 CA 证书，才能在本机处理请求、转换接口格式并转发。证书安装在你的电脑上，可在系统证书管理中查看或移除。

**支持哪些模型和接口？**
支持 OpenAI 兼容接口（Chat Completions 或 Responses）和 Claude（Anthropic）协议接口。具体模型是否可用，也取决于你选择的 API 服务。

**支持 macOS / Linux 吗？**
客户端目前只支持 Windows 10 x64 及以上；远程开发场景支持 Linux 远端主机。

**安装后编辑器连不上网怎么办？**
先打开 Coday 的诊断页面，检查证书和连接状态；也可以断开 Coday 接管，恢复编辑器原来的网络路径。仍未解决的话，请提交 [Issue](https://github.com/HyperClockUp/Coday/issues)。

## 最近更新

### v0.8.7
- Antigravity 正式开放使用（GA）：现在可以直接登录，也可以自定义账号身份。
- 可设置模型思考强度和对话模式，查看套餐名称，并管理 Model Quota（模型额度）。
- 修复请求路由问题，并减少界面动效。

### v0.8.2
- **Devin 一键登录**：内置 OAuth 授权流程，不用再手工复制 session token
- **Devin 官方联网搜索**：直接用账号池里的 Devin 账号，免第三方 Key
- **Fusion 预设**：把两个已有模型配成 Lead + Sidekick，在模型选择器里作为一行 Fusion 出现，两侧可分别设投入与思考等级
- **上游源卡片**：新增「启用/取消启用」「同步」两个按钮，不用再进中栏菜单
- **Devin Local 路径修复**：ACP agent 现在把 Git Bash 放到 `acp.agentEnv.Path` 首位，不再落到 Windows 的 WSL bash launcher（此前 agent 写出的 `E:\` 绝对路径在 WSL 里变成 `/mnt/e/` 而失效），断开连接会一并清掉注入的 Path；诊断面板新增 exec 面 bash 解析结果
- 汉化面板、Stash 云端同步、宠物揭字与液态玻璃规范回归
- Devin 汉化注入、Devin Local 远端与 IDE 安装链路
- 远端拦截多 IDE 统一方案 + IP 漂移校正

修复：
- 中转站模型拉取兼容、分页吸底、模型前缀保存失效
- 发版 changelog 不再复用硬编码旧文案

### v0.8.1
- 窗口圆角与系统实际半径对齐，消除四角缝隙
- 修复加载弧线动画失效
- 界面统一为液态玻璃质感，色彩收敛为品牌蓝加语义色
- 安装包加固，更新 minisign 签名与自动更新清单

### v0.7.18
- 桌宠显示进行中的步骤与计划进度
- 修复 Devin Fast Context Unleash 开关

### v0.7.17
- Fast Context 接入 Devin CLI prompt 改写

### v0.7.16
- 修复 Kiro 文本轮被当成截断而反复重试
- grok-4.x 按模型协议走 OpenAI Chat Completions
- 上游错误在对话中可见

<details>
<summary>更早的版本</summary>

### v0.7.5
- **跨协议 Prompt 缓存**：修复 Devin / Windsurf 多轮对话缓存命中率低的问题，Anthropic、OpenAI Chat Completions、OpenAI Responses 三种协议全部对齐
- **CA 证书序列号匹配**：避免过期同名证书导致 IDE 断连
- 改善中文 Web 搜索结果相关性

完整记录见 [Releases](https://github.com/HyperClockUp/Coday/releases)。

</details>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=HyperClockUp/Coday&type=Date)](https://star-history.com/#HyperClockUp/Coday&Date)

如果 Coday 帮你省下了折腾配置的时间，点一个 **Star** 就是最好的支持，也能让下一个遇到同样问题的人更容易找到它。

## 反馈与交流

使用问题、功能建议或闲聊，欢迎扫码加入 QQ 交流群，也可以直接提 [Issue](https://github.com/HyperClockUp/Coday/issues)。

<img src="docs/assets/qq-group.jpg" alt="交流群" width="200" />

## 许可

Proprietary. 保留所有权利。

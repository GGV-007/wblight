# WB小灯（V2.7）

macOS 菜单栏状态灯：**WorkBuddy 干活时，你不用盯着屏幕也知道它在不在忙。**

**WB Light** — a macOS menu-bar status light for WorkBuddy: green blinking W while it works, red when idle, with your points balance in the menu bar. Single-file Objective-C, zero dependencies, MIT licensed.

## 灯语

- **忙**：菜单栏绿色加粗 `W`，闪烁；面板显示「当前任务：xxx · 工作中 · 已忙 X 分 X 秒」
- **闲**：红色加粗 `W`，常亮，显示「闲置中」
- 忙闲判定读本机会话日志（transcript），含深度思考（reasoning）阶段——思考时也算忙
- 15 分钟无动静自动判定停止，杜绝"活干完了灯还闪"

## 积分余额

菜单栏显示为 `W 5508` —— 绿色数字是 WorkBuddy 积分余额，60 秒刷新：

- 数据源：`codebuddy.cn` 账单接口（复用本机积分助手的登录态，灯本身不碰 token）
- 失败时保留上次真实值（宁旧勿假）；从未成功就只显示 `W`

## 面板

```
当前任务：xxx            ← 第一行，绿字
工作中 · 已忙 3 分 12 秒  ← 第二行（闲 =「闲置中」）
────────────────
今日消耗：xxx 积分
────────────────
测试网速
更换提示音 ▸             ← 16 个音源，点音名即试听并设为当前
关于 WB小灯 ▸            ← 版本 / 项目主页 / 问题反馈
────────────────
重启 WB小灯 🔄
退出 WB小灯 ⊠
```

## 安装

1. 用仓库 `发布版/` 里的 `WB小灯.app`，或按下面「编译」一节自己编译打包；把 app 拖进「应用程序」
2. **首次打开**：未做 Apple 公证，先右键 → 打开（详见包内 `首次打开必读.txt`）
3. 运行依赖：本机已使用 WorkBuddy（有 `~/.workbuddy/` 目录）；查积分余额需能访问 codebuddy.cn

## 运行依赖

- 读取本机 WorkBuddy 会话事件日志（transcript）判断忙闲：`~/.workbuddy/projects/<项目>/<会话id>.jsonl`
- 读取 WorkBuddy 侧栏快照取「当前任务」标题
- 查积分余额/今日消耗：调 `codebuddy.cn` 账单接口，复用本机「积分助手」技能的登录态（灯本身不碰 token）
- 需要能访问 `codebuddy.cn` 的网络环境
- macOS 11+（菜单图标用 SF Symbols）

> **「今日消耗」的口径**（易混淆，写在这里）：按**自然日**（本机时区 0 点）算，
> 但基线锚定在「当天灯第一次成功取到数据的时刻」——灯全程开着跨天 = 准的自然日；
> 灯半夜才启动 = 0 点到启动那一段不计入，数值偏小不偏大。
> 「今日调用」数的是 WorkBuddy 审计事件行数，不是模型调用次数（一次工具调用约 2~3 条事件）。

## 编译

```bash
clang -fobjc-arc -framework Cocoa -o WBLight 源码/WBLight.m
```

macOS 自带 clang 即可，零第三方依赖。通用二进制（arm64 + x86_64）。

> 版本号唯一来源：源码顶部 `static NSString * const kAppVersion`，菜单「关于 WB小灯 → 版本 x.y」从这里读。
> 升版时改这一处，同时用 `plutil` 同步 `Info.plist` 的 `CFBundleShortVersionString` / `CFBundleVersion`；
> 以 `WBLIGHT_DEBUG=1` 启动时会自动比对，不一致打印 `⚠️ 版本不一致，请同步！`。

## 版本历史

| 版本 | 日期 | 改动 |
|---|---|---|
| V2.7 | 2026-11-01 | 菜单加「关于 WB小灯」区块（版本 / 项目主页 / 问题反馈）|
| V2.6 | 2026-10-28 | 真修「换完提示音重启会丢」（suite 名与 Bundle ID 同名 → 偏好不落盘）|
| V2.5 | 2026-10-28 | 修「没活儿了灯还一直绿闪不灭」（快照判定加 15 分钟时效）|
| V2.3 | 2026-10-27 | 面板删掉「最近动作」整行；修两个提示音偏好的真问题 |
| V2.0 | 2026-10-26 | 面板改版：任务行第一行、整行绿字加大 |
| V1.9 | 2026-10-26 | 修「今日消耗恒显示 0」（改用已用累计差值法，避开签到发分）|
| V1.8 | 2026-10-26 | 新增「更换提示音」子菜单（移植自 Codex小灯）|
| V1.5 | 2026-10-25 | 面板显示「今日消耗 X 积分」|
| V1.4 | 2026-10-25 | 面板新增「当前任务」一行 |

## 姊妹项目

- [codex-lamp](https://github.com/GGV-007/codex-lamp)：同款菜单栏状态灯，盯 Codex

## 项目链接

- 项目主页：<https://github.com/GGV-007/wblight>
- 问题反馈：<https://github.com/GGV-007/wblight/issues>

## 目录

- `源码/WBLight.m`：单文件 Cocoa 源码
- `开发文档-WB小灯.md`：完整开发文档（判定原理、踩坑记录、65 项自测、内嵌源码）
- `首次打开必读.txt`：给非技术用户的安装说明
- `发布版/`：打包产物（`WB小灯.app` + `_历史版本归档/`）

## 隐私

- 忙闲判定只读本机 WorkBuddy 会话日志，不上传任何数据
- 积分余额通过 `codebuddy.cn` 官方账单接口查询，复用本机已有登录态，灯本身不保存 token
- 本仓库不含任何账号、token 或个人数据；提 Issue 时也请勿贴这些内容

## 贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

[MIT](LICENSE)

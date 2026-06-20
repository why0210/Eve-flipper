<div align="center">
  <img src="assets/logo.svg" width="96" alt="EVE Flipper logo" />

  <h1>EVE Flipper</h1>

  <p>
    面向 EVE Online 交易员的本地优先市场情报、执行规划与投资组合工具。
  </p>

  <p>
    <a href="https://app.eveflipper.com"><strong>打开 Web 应用</strong></a>
    ·
    <a href="https://github.com/ilyaux/Eve-flipper/releases/latest">下载桌面版</a>
    ·
    <a href="README.md">English</a>
  </p>

 <p>
    <a href="https://github.com/ilyaux/Eve-flipper/releases/latest"><img alt="Latest release" src="assets/badges/release.svg"></a>
    <a href="https://github.com/ilyaux/Eve-flipper/releases"><img alt="Downloads" src="assets/badges/downloads.svg"></a>
    <a href="https://github.com/ilyaux/Eve-flipper/graphs/traffic"><img alt="Clones last 14 days" src="assets/badges/clones.svg"></a>
    <a href="https://go.dev/"><img alt="Go" src="https://img.shields.io/badge/Go-1.25+-00ADD8?logo=go&logoColor=white"></a>
    <a href="https://react.dev/"><img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black"></a>
    <a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white"></a>
    <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-MIT-green"></a>
    <a href="https://discord.gg/rnR2bw6XXX"><img alt="Discord" src="https://img.shields.io/badge/Discord-Join%20Server-5865F2?logo=discord&logoColor=white"></a>
  </p>

   <p>
    <a href="https://ko-fi.com/eveflipper">
      <img alt="Support EVE Flipper on Ko-fi" src="https://ko-fi.com/img/githubbutton_sm.svg">
    </a>
  </p>
</div>

## 概览

EVE Flipper 帮助交易员判断一个机会是否**真正可执行**，而不仅仅是在盘口最优价上看起来有利润。它将 ESI 市场数据、本地历史、订单簿深度、流动性评分、航线风险、角色数据，以及模拟/实盘交易工作流整合在同一款本地应用中。

本应用面向真实的 EVE 交易场景：

- 站内交易与同枢纽倒卖。
- 跨区运输与航线机会扫描。
- 合同套利与清算核查。
- 工业造买对比、反应、发明与项目跟踪。
- 投资组合、钱包、盈亏、现金流、活跃订单、资产与风险视图。
- 模拟回测、订单簿快照录制与交易日志。

可使用托管 Web 版 [app.eveflipper.com](https://app.eveflipper.com)，或在本地运行桌面版/服务端构建以获得完整的本地优先工作流。桌面版不依赖共享用户数据库。

## 截图

| 站内交易 | 航线交易 | 半径扫描 |
|---|---|---|
| ![Station Trading](assets/screenshot-station.png) | ![Route Trading](assets/screenshot-routes.png) | ![Radius Scan](assets/screenshot-radius.png) |

## 当前公开版本

当前公开版本为 `v1.6.11`。

下载地址：

- [托管 Web 应用](https://app.eveflipper.com)
- [GitHub Releases](https://github.com/ilyaux/Eve-flipper/releases/latest)

发布包分为两类运行时：

| 运行时 | 资源文件 | 适用场景 |
|---|---|---|
| 桌面应用 | `eve-flipper-desktop-windows-amd64.exe`、`eve-flipper-desktop-linux-*`、`eve-flipper-desktop-darwin-*` | 需要常规应用窗口并内嵌后端。推荐给大多数用户。 |
| Web/服务端二进制 | `eve-flipper-web-windows-amd64.exe`、`eve-flipper-web-linux-*`、`eve-flipper-web-darwin-*` | 在本地运行后端，并在浏览器中打开 UI。 |
| 校验和 | `SHA256SUMS.txt` | 供自动更新器与手动校验发布包使用。 |

## 主要模块

| 模块 | 功能说明 |
|---|---|
| Flipper（半径扫描） | 围绕源星系查找本地买卖机会，结合深度感知利润、滑点、流动性与可成交性计算。 |
| 站内交易 | 同站市场扫描器，用于枢纽交易，支持高级筛选、活跃订单上下文、历史与模拟交易操作。 |
| 跨区交易 | 跨区域扫描器，用于运输与市场价差发现。 |
| 航线 | 构建航线机会，含执行估算、货运趟次、航行时间、ISK/小时、流动性与被劫风险信号。 |
| 合同套利 | 评估合同、快递风险、抵押问题、清算假设与可疑定价。 |
| 模拟回测 | 模拟持仓与即时倒卖策略，可配置入场节奏、成交量限制、价格假设、ROI 筛选、手续费与权益曲线。 |
| 交易日志 | 跟踪手动与扫描器创建的模拟/实盘记录、ESI 实盘草稿、对账与建议状态更新。 |
| 投资组合与风险 | 计算钱包、资产、活跃订单、敞口、盈亏、优化器诊断与库存感知的资金占用。 |
| 工业 | 造买对比、材料深度检查、出售模式对比、反应、发明、项目规划、蓝图、作业与账本覆盖。 |
| 钱包/现金流 | 提供类 EveLedger 的收入、支出、库存市值、分类视图与资金跟踪基础能力。 |
| PLEX+ | 跟踪 PLEX 相关市场分析与盈利仪表盘。 |
| 战争/需求追踪 | 展示区域活动、需求热区与机会背景信息。 |

## 执行感知交易

本项目刻意避免市场工具最常见的陷阱：把第一档买卖单当成整笔仓位都能在那里成交。

当前执行逻辑包括：

- 市场扫描与航线计算中的 VWAP 式深度遍历。
- 滑点与安全数量计算。
- 考虑深度与手续费后的真实利润字段。
- 流动性、成交率、成交时间、周转率与置信度信号。
- 基于日成交量与历史的筛选。
- 在可用时结合角色活跃订单/资产上下文。
- 航线货运趟次、执行分钟数、安全延迟与 ISK/小时。
- 运输相关的被劫风险与热区指标。
- 快递与抵押风险信号。

## 回测与订单簿回放

模拟回测模块支持两种实用模式：

- **持仓模式**：买入后按配置持有一定周期，再按历史假设退出。
- **即时倒卖模式**：在冷却结束后机会再次出现时，模拟重复的买-运-卖循环。

应用也可在本地录制订单簿快照并回放已录制数据。ESI 无法追溯提供历史订单簿深度，因此真实的订单簿历史回放只有在你积累了自己的快照之后才变得有用。

## 角色感知工作流

EVE SSO 为可选项，但登录后可解锁更深的工作流：

- 角色钱包、交易、日志、订单、资产、位置、技能与蓝图。
- 在角色有权限时访问建筑市场。
- 实盘交易日志草稿与对账。
- 结合钱包、库存与活跃订单的投资组合优化器。
- 对照自有材料与 BPO/BPC 的工业覆盖。
- 活跃工业作业同步。
- EVE 客户端操作，如打开市场、设置航点。

## 快速开始

### 桌面版发布包

1. 从[最新发布页](https://github.com/ilyaux/Eve-flipper/releases/latest)下载对应操作系统的桌面版资源。
2. 运行二进制文件。
3. 如需 SSO 相关功能可添加角色；不登录也可使用公开市场扫描器。

### Web/服务端发布包

Windows：

```powershell
.\eve-flipper-web-windows-amd64.exe
```

Linux/macOS：

```bash
chmod +x ./eve-flipper-web-linux-amd64
./eve-flipper-web-linux-amd64
```

然后在浏览器打开：

```text
http://127.0.0.1:13370
```

### 从源码构建

前置条件：

- Go `1.25+`
- Node.js `24+`
- 通过 Corepack 使用 pnpm `11+`

```bash
git clone https://github.com/ilyaux/Eve-flipper.git
cd Eve-flipper
corepack pnpm -C frontend install --frozen-lockfile
corepack pnpm -C frontend run build
go run .
```

## 开发者命令

后端：

```bash
go run .
```

前端开发服务器：

```bash
corepack pnpm -C frontend install --frozen-lockfile
corepack pnpm -C frontend run dev
```

生产 Web 构建：

```bash
corepack pnpm -C frontend run build
go build -o build/eve-flipper .
```

Wails 桌面构建：

```bash
corepack pnpm -C frontend run build:wails
go build -tags "wails,production" -ldflags "-s -w -X main.version=dev" -o build/eve-flipper-desktop .
```

PowerShell 辅助脚本：

```powershell
.\make.ps1 build
.\make.ps1 run
.\make.ps1 test
.\make.ps1 wails
.\make.ps1 wails-run
```

Unix Make 目标：

```bash
make build
make run
make test
make wails
```

## 运行时配置

Web/服务端二进制默认监听 localhost：

```bash
./eve-flipper-web-linux-amd64 --host 127.0.0.1 --port 13370
```

| 参数 | 默认值 | 说明 |
|---|---:|---|
| `--host` | `127.0.0.1` | 绑定地址。仅在清楚如何加固主机时才使用 `0.0.0.0`。 |
| `--port` | `13370` | 本地 Web UI 与 API 的 HTTP 端口。 |

桌面版会在内部启动本地后端。若 `13370` 已被占用，桌面应用可选用空闲本地端口，并通过 Wails 资源服务器转发 API 请求。

## 源码构建的 EVE SSO 配置

官方发布包通过 GitHub Release secrets 配置。本地源码构建时，在仓库根目录创建 `.env`：

```env
ESI_CLIENT_ID=your-client-id
ESI_CLIENT_SECRET=your-client-secret
ESI_CALLBACK_URL=http://localhost:13370/api/auth/callback
```

请勿提交 `.env`。

常用 scope 包括市场订单、钱包、资产、技能、蓝图、工业作业、建筑、军团数据与 EVE UI 操作。应用会按角色感知模块所需请求相应 scope。

## 数据与隐私

- SQLite 存储本地配置、历史、快照、日志记录、项目与缓存状态。
- ESI 令牌保存在本地。
- 公开市场扫描无需 EVE 登录。
- 项目方不运营会接收你交易数据的云端后端。

## 发布安全

- 发布二进制由 GitHub Actions 根据 tag 构建。
- 发布资源包含 `SHA256SUMS.txt`。
- 自动更新器在替换本地二进制前会校验下载资源的校验和。
- Windows 发布包包含版本元数据与应用图标资源。

## 已知限制

- ESI 不提供历史订单簿深度。订单簿历史回放需要本地录制的快照。
- 市场数据可能在扫描与执行之间发生变化。投入大额 ISK 前务必核对成交量、手续费、税率、声望、技能与订单深度。
- 被劫风险与航线评分仅供决策参考，不构成安全保证。
- 工业与投资组合工具是模型，有助于规范操作，但不能替代对作业、订单、资产与市场状况的人工复核。

## 测试

```bash
go test ./...
go test -tags wails ./...
corepack pnpm -C frontend run build
corepack pnpm -C frontend run build:wails
```

## 文档与社区

- [项目 Wiki](https://github.com/ilyaux/Eve-flipper/wiki)
- [入门指南](https://github.com/ilyaux/Eve-flipper/wiki/Getting-Started)
- [API 参考](https://github.com/ilyaux/Eve-flipper/wiki/API-Reference)
- [Discord](https://discord.gg/rnR2bw6XXX)

## 贡献

欢迎提交 Issue、Pull Request、缺陷报告、截图与交易工作流反馈。对于较大改动，请清楚描述交易场景与期望行为，以便对照真实 EVE 市场条件测试。

## 许可证

MIT License。详见 [LICENSE](LICENSE)。

## 免责声明

EVE Flipper 是独立的第三方项目，与 CCP Games 无关联。EVE Online 及相关商标归 CCP hf 所有。

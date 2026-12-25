<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Twitch Miner 标志">
</p>

<h1 align="center">适用于 Home Assistant 的 Twitch Miner</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>每个 Twitch Miner 账号在 Home Assistant 中都是一个设备：正在观看的内容、Drops 和频道点数，并提供用于自动化的事件和操作。</strong><br>
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> 的集成。它可以刷取 Twitch Drops、徽章和频道点数，想用多少账号都行。
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="最新版本"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Twitch Miner 下载量"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 或更高版本"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="MIT 许可证"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="将此仓库添加到你的 Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>安装</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">文档</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Home Assistant 应用</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">报告错误</a>
</p>

<p align="center"><sub>
  <a href="../../README.md">English</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español&nbsp;(España)</a> ·
  <a href="README.es-419.md">Español&nbsp;(Latinoamérica)</a> ·
  <a href="README.pt.md">Português&nbsp;(Portugal)</a> ·
  <a href="README.pt-BR.md">Português&nbsp;(Brasil)</a> ·
  <a href="README.it.md">Italiano</a> ·
  <a href="README.nl.md">Nederlands</a> ·
  <a href="README.pl.md">Polski</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.uk.md">Українська</a> ·
  <a href="README.cs.md">Čeština</a> ·
  <a href="README.hu.md">Magyar</a> ·
  <a href="README.ro.md">Română</a> ·
  <a href="README.bg.md">Български</a> ·
  <a href="README.el.md">Ελληνικά</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.sv.md">Svenska</a> ·
  <a href="README.da.md">Dansk</a> ·
  <a href="README.nb.md">Norsk&nbsp;bokmål</a> ·
  <a href="README.fi.md">Suomi</a> ·
  <strong>简体中文</strong> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <a href="README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="用 Home Assistant 自带卡片制作的仪表盘，显示两个账号"><br>
  <sub>用 Home Assistant 自带卡片制作的仪表盘，显示两个账号</sub>
</p>

## 我需要哪一个？

| 应用 | 集成 |
|---|---|
| 在运行 Home Assistant 的设备上运行 Twitch Miner。需要 Home Assistant OS。 | 在 Home Assistant 中显示和控制 Twitch Miner，无论它在哪里运行：应用、Docker、NAS 或其他电脑。 |
| [![应用 Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![集成 Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

两者可以一起使用：应用负责运行 Twitch Miner，集成则把它的账号带到您的仪表盘和自动化中。

## 功能一览

| 功能 | 在 Home Assistant 中 |
|---|---|
| **每个账号一个设备** | 状态、正在观看的频道及其分类、频道点数、Drops 活动及进度、下一个活动 |
| **Drops** | 今天已领取多少、有多少待领取、有多少在等待关联账号 |
| **频道和连续观看** | 每个账号点数最多的频道的点数（默认 5 个），以及最长的连续观看纪录 |
| **开关和按钮** | 暂停、继续和刷新账号 |
| **事件** | 已领取掉宝、获得徽章、奖励宝箱、出团、预测获胜或失败、账号已退出等：以事件实体和设备触发器的形式提供 |
| **操作** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **问题** | 每个账号都有一个显示原因的传感器；账号需要重新登录时还会出现修复提示 |
| **Twitch Miner** | 正在刷取的账号数量，以及带有发行说明的更新实体。Twitch Miner 应用本身由 Home Assistant 更新 |
| **侧边栏** | 设置集成后，侧边栏会显示 Twitch Miner 自己的图标 |

每个实体、事件和操作的说明都在 [Twitch Miner 的文档](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md)中（英文）。

### 示例

每领取一个掉宝就发送一条通知。请将 `notify.mobile_app_phone` 换成您自己手机的操作。

```yaml
alias: 已领取掉宝
triggers:
  - trigger: event
    event_type: twitch_miner_event
    event_data:
      type: drop_claimed
actions:
  - action: notify.mobile_app_phone
    data:
      message: "{{ trigger.event.data.account_login }}: {{ trigger.event.data.drop_name }}"
```

## 要求

Home Assistant 2026.10 或更高版本，以及 Home Assistant 能够访问到的 Twitch Miner 2.0.0 或更高版本：Home Assistant 应用、Docker、服务器，或将 **应用设置 › 安全和代理 › 本地 API › 可访问范围** 设为 **局域网** 的桌面应用。

集成自身的界面提供英文和法文。

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>安装

1. 在 **设置 › Marketplace** 中选择 **从链接添加**，然后输入 `https://github.com/SunkwiBOT/home-assistant-twitch-miner`。在 Home Assistant 2026.11 之前，请使用 **HACS › ⋮ › 自定义存储库**，类型为 **集成**。
2. 打开 **Twitch Miner** 并安装。如果使用 HACS，之后请重启 Home Assistant。
3. 在 Twitch Miner 中打开 **应用设置 › 安全和代理 › 本地 API** 并创建令牌：**只读** 用于传感器和事件，**控制** 还可用于开关、按钮和操作。
4. 在 Home Assistant 中打开的窗口里，输入 Twitch Miner 的地址和此令牌。如果没有打开窗口，请前往 **设置 › 设备与服务**，选择 **添加集成**，然后选择 **Twitch Miner**。

不使用 Marketplace 时，请将[最新版本](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest)中的 `custom_components/twitch_miner` 复制到 Home Assistant 配置的 `custom_components` 文件夹，然后重启 Home Assistant。
<!-- ha-marketplace:exclude-end -->

## 从 Twitch Miner 的仓库切换

从 `SunkwiBOT/twitch-miner` 安装的集成可以继续使用，但每次 Twitch Miner 发布新版本时，Home Assistant 都会提示更新它并要求重启。从这里安装后，只有集成本身发生变化时才会这样。

只会替换集成的文件。只要您**不从“设备与服务”中删除 Twitch Miner**，也不接受 **删除并卸载**，您的设备、实体、名称、自动化、仪表盘和历史记录都会保留。

<details>
<summary><strong>Home Assistant 2026.11 或更高版本</strong></summary>

1. 删除 Home Assistant 配置中的 `custom_components/twitch_miner` 文件夹，例如使用 Samba share、Studio Code Server 或 Terminal & SSH 应用（File editor 应用只能删除空文件夹）。
2. 重启 Home Assistant。在第 5 步之前，Twitch Miner 会显示为未加载，其实体不可用，Home Assistant 也可能会报告使用它的自动化：请全部保持原样。
3. 在 **设置 › Marketplace › ⋮ › 自定义存储库** 中移除 `SunkwiBOT/twitch-miner`。
4. 选择 **从链接添加**，输入 `https://github.com/SunkwiBOT/home-assistant-twitch-miner`，然后在 Marketplace 中打开 **Twitch Miner** 并安装。关闭随后打开的“Add a Twitch Miner”窗口：您原有的配置仍然在。
5. 再次重启 Home Assistant。

</details>

<details>
<summary><strong>使用 HACS，Home Assistant 2026.11 之前</strong></summary>

1. 在 **HACS** 中打开 **Twitch Miner**，选择 **⋮ › 移除**。HACS 会提示该集成已配置：选择 **忽略**，然后选择 **移除**。
2. 在 **HACS › ⋮ › 自定义存储库** 中移除 `SunkwiBOT/twitch-miner`，并添加 `https://github.com/SunkwiBOT/home-assistant-twitch-miner`，类型为 **集成**。
3. 打开 **Twitch Miner** 并选择 **下载**。
4. 重启 Home Assistant。

</details>

## 版本

版本由年、月和编号组成，例如 `2026.12.0`。它不跟随 Twitch Miner 的版本：您可以随时分别更新。只有集成发生变化时才会发布新版本。

## 报告问题

该集成与 Twitch Miner 一起开发：请在[它的 issues](https://github.com/SunkwiBOT/twitch-miner/issues)中报告问题或提出修改建议。

## 许可证

[MIT](../../LICENSE)

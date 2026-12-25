<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Twitch Miner logo">
</p>

<h1 align="center">Twitch Miner for Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Each Twitch Miner account as a device in Home Assistant: what it watches, its Drops and its channel points, with events and actions for your automations.</strong><br>
  The integration of <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, which farms Twitch Drops, badges and channel points on as many accounts as you want.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Latest release"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Twitch Miner downloads"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 or later"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Add the repository to your Home Assistant instance"></a>
</p>

<p align="center">
  <a href="#install"><strong>Install</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Documentation</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Home Assistant app</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Report a bug</a>
</p>

<p align="center"><sub>
  <strong>English</strong> ·
  <a href="docs/readme/README.fr.md">Français</a> ·
  <a href="docs/readme/README.de.md">Deutsch</a> ·
  <a href="docs/readme/README.es.md">Español&nbsp;(España)</a> ·
  <a href="docs/readme/README.es-419.md">Español&nbsp;(Latinoamérica)</a> ·
  <a href="docs/readme/README.pt.md">Português&nbsp;(Portugal)</a> ·
  <a href="docs/readme/README.pt-BR.md">Português&nbsp;(Brasil)</a> ·
  <a href="docs/readme/README.it.md">Italiano</a> ·
  <a href="docs/readme/README.nl.md">Nederlands</a> ·
  <a href="docs/readme/README.pl.md">Polski</a> ·
  <a href="docs/readme/README.ru.md">Русский</a> ·
  <a href="docs/readme/README.uk.md">Українська</a> ·
  <a href="docs/readme/README.cs.md">Čeština</a> ·
  <a href="docs/readme/README.hu.md">Magyar</a> ·
  <a href="docs/readme/README.ro.md">Română</a> ·
  <a href="docs/readme/README.bg.md">Български</a> ·
  <a href="docs/readme/README.el.md">Ελληνικά</a> ·
  <a href="docs/readme/README.tr.md">Türkçe</a> ·
  <a href="docs/readme/README.sv.md">Svenska</a> ·
  <a href="docs/readme/README.da.md">Dansk</a> ·
  <a href="docs/readme/README.nb.md">Norsk&nbsp;bokmål</a> ·
  <a href="docs/readme/README.fi.md">Suomi</a> ·
  <a href="docs/readme/README.zh-Hans.md">简体中文</a> ·
  <a href="docs/readme/README.zh-Hant.md">繁體中文</a> ·
  <a href="docs/readme/README.ja.md">日本語</a> ·
  <a href="docs/readme/README.ko.md">한국어</a> ·
  <a href="docs/readme/README.th.md">ไทย</a> ·
  <a href="docs/readme/README.vi.md">Tiếng&nbsp;Việt</a> ·
  <a href="docs/readme/README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="docs/media/dashboard.avif" alt="Two accounts on a dashboard made with Home Assistant's own cards"><br>
  <sub>Two accounts on a dashboard made with Home Assistant's own cards</sub>
</p>

## Which one do I need?

| App | Integration |
|---|---|
| Runs Twitch Miner on your Home Assistant machine. Needs Home Assistant OS. | Shows and controls Twitch Miner in Home Assistant, wherever it runs: the app, Docker, a NAS or another computer. |
| [![App Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integration Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

They work together: the app runs Twitch Miner, and the integration brings its accounts to your dashboards and automations.

## What you get

| Feature | In Home Assistant |
|---|---|
| **A device per account** | Status, channel watched and its category, channel points, Drop campaign with its progress, next campaign |
| **Drops** | How many were claimed today, wait for a claim, or wait for a linked account |
| **Channels and streaks** | The points of each account's richest channels, 5 by default, and its longest watch streak |
| **Switch and buttons** | Pause or resume an account, and refresh it |
| **Events** | Drop claimed, badge earned, bonus chest, raid, prediction won or lost, account signed out…: as an event entity and as device triggers |
| **Actions** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Problems** | A sensor per account with the cause, and a repair when an account has to sign in again |
| **Twitch Miner** | How many accounts farm, and an update entity with the release notes. Home Assistant updates the Twitch Miner app itself |
| **Sidebar** | With the integration, the sidebar shows Twitch Miner's own icon |

Every entity, event and action is described in [Twitch Miner's documentation](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md).

### Example

A notification for each Drop claimed. Replace `notify.mobile_app_phone` with your phone's own action.

```yaml
alias: Drop claimed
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

## Requirements

Home Assistant 2026.10 or later, and Twitch Miner 2.0.0 or later running where Home Assistant can reach it: its Home Assistant app, Docker, a server, or the desktop app with **App settings › Security & proxy › Local API › Reachable from** on **The local network**.

The integration's own screens are in English and French.

<!-- ha-marketplace:exclude-start -->
## Install

1. In **Settings › Marketplace**, select **Add from link** and enter `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. Before Home Assistant 2026.11, this is **HACS › ⋮ › Custom repositories**, with the type **Integration**.
2. Open **Twitch Miner** and install it. With HACS, restart Home Assistant afterwards.
3. In Twitch Miner, open **App settings › Security & proxy › Local API** and create a token: **Read only** for the sensors and the events, **Control** for the switch, the buttons and the actions too.
4. In the window that opens in Home Assistant, enter Twitch Miner's address and this token. If none opens, go to **Settings › Devices & services**, select **Add integration**, then **Twitch Miner**.

Without the Marketplace, copy `custom_components/twitch_miner` from the [latest release](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) into the `custom_components` folder of your Home Assistant configuration, then restart Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Change from Twitch Miner's repository

An integration installed from `SunkwiBOT/twitch-miner` keeps working, but Home Assistant offers an update of it, and asks for a restart, at every release of Twitch Miner. Installed from here, it does so only when the integration itself changes.

Only the files of the integration are replaced. Your devices, entities, names, automations, dashboards and history stay, as long as you **do not delete Twitch Miner from Devices & services**, nor accept **Delete and uninstall**.

<details>
<summary><strong>With Home Assistant 2026.11 or later</strong></summary>

1. Delete the folder `custom_components/twitch_miner` of your Home Assistant configuration, with the Samba share, Studio Code Server or Terminal & SSH app for example (the File editor app only deletes empty folders).
2. Restart Home Assistant. Until step 5, Twitch Miner shows as not loaded, its entities are unavailable, and Home Assistant may report the automations that use it: leave them all in place.
3. In **Settings › Marketplace › ⋮ › Custom repositories**, remove `SunkwiBOT/twitch-miner`.
4. Select **Add from link**, enter `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, then open **Twitch Miner** in the Marketplace and install it. Close the “Add a Twitch Miner” window that opens: the one you had is still there.
5. Restart Home Assistant again.

</details>

<details>
<summary><strong>With HACS, before Home Assistant 2026.11</strong></summary>

1. In **HACS**, open **Twitch Miner** and select **⋮ › Remove**. HACS says that the integration is configured: select **Ignore**, then **Remove**.
2. In **HACS › ⋮ › Custom repositories**, remove `SunkwiBOT/twitch-miner` and add `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, type **Integration**.
3. Open **Twitch Miner** and select **Download**.
4. Restart Home Assistant.

</details>

## Versions

A version is a year, a month and a number, like `2026.12.0`. It does not follow Twitch Miner's: update each one when you like. A new version comes out only when the integration changes.

## Report a problem

The integration is developed with Twitch Miner: report a problem or suggest a change in [its issues](https://github.com/SunkwiBOT/twitch-miner/issues).

## License

[MIT](LICENSE)

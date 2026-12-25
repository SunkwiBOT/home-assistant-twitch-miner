<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Twitch Miner のロゴ">
</p>

<h1 align="center">Home Assistant 用 Twitch Miner</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Twitch Miner の各アカウントが Home Assistant のデバイスになります：視聴中のチャンネル、Drops、チャンネルポイントに加え、オートメーションに使えるイベントとアクションも利用できます。</strong><br>
  Twitch の Drops、バッジ、チャンネルポイントを好きな数のアカウントで獲得する <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> の統合です。
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="最新リリース"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Twitch Miner のダウンロード数"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 以降"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="MIT ライセンス"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="このリポジトリを Home Assistant に追加"></a>
</p>

<p align="center">
  <a href="#install"><strong>インストール</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">ドキュメント</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Home Assistant アプリ</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">バグを報告</a>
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
  <a href="README.zh-Hans.md">简体中文</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <strong>日本語</strong> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <a href="README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="Home Assistant 標準のカードで作ったダッシュボードに表示した 2 つのアカウント"><br>
  <sub>Home Assistant 標準のカードで作ったダッシュボードに表示した 2 つのアカウント</sub>
</p>

## どちらが必要ですか？

| アプリ | 統合 |
|---|---|
| Home Assistant が動いているマシンで Twitch Miner を実行します。Home Assistant OS が必要です。 | Twitch Miner がどこで動いていても（アプリ、Docker、NAS、別のコンピューター）、Home Assistant に表示して操作できます。 |
| [![アプリ Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![統合 Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

両方を一緒に使えます。アプリが Twitch Miner を実行し、統合がそのアカウントをダッシュボードとオートメーションに取り込みます。

## できること

| 機能 | Home Assistant では |
|---|---|
| **アカウントごとに 1 つのデバイス** | 状態、視聴中のチャンネルとそのカテゴリー、チャンネルポイント、Drops キャンペーンと進行状況、次のキャンペーン |
| **Drops** | 今日受け取った数、受け取り待ちの数、アカウント連携待ちの数 |
| **チャンネルと連続視聴** | 各アカウントでポイントの多いチャンネル（初期設定では 5 つ）のポイントと、最長の連続視聴記録 |
| **スイッチとボタン** | アカウントの一時停止、再開、更新 |
| **イベント** | Drops の受け取り、バッジの獲得、ボーナスチェスト、Raid、予想の的中と外れ、アカウントのサインアウトなど：イベントエンティティとデバイストリガーとして利用できます |
| **アクション** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **問題** | アカウントごとに原因を示すセンサーがあり、再サインインが必要なときは修復項目が表示されます |
| **Twitch Miner** | 獲得中のアカウント数と、リリースノート付きの更新エンティティ。Twitch Miner アプリ自体は Home Assistant が更新します |
| **サイドバー** | 統合を設定すると、サイドバーに Twitch Miner 独自のアイコンが表示されます |

すべてのエンティティ、イベント、アクションは [Twitch Miner のドキュメント](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md)（英語）で説明しています。

### 例

Drops を受け取るたびに通知します。`notify.mobile_app_phone` はお使いのスマートフォンのアクションに置き換えてください。

```yaml
alias: Drops 受け取り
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

## 必要なもの

Home Assistant 2026.10 以降と、Home Assistant からアクセスできる Twitch Miner 2.0.0 以降：Home Assistant 用のアプリ、Docker、サーバー、または **アプリの設定 › セキュリティとプロキシ › ローカル API › アクセス元** を **ローカルネットワーク** にしたデスクトップアプリ。

統合自体の画面は英語とフランス語です。

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>インストール

1. **設定 › Marketplace** で **リンクから追加** を選び、`https://github.com/SunkwiBOT/home-assistant-twitch-miner` を入力します。Home Assistant 2026.11 より前では **HACS › ⋮ › Custom repositories** で、タイプは **Integration** です。
2. **Twitch Miner** を開いてインストールします。HACS の場合は、その後 Home Assistant を再起動します。
3. Twitch Miner で **アプリの設定 › セキュリティとプロキシ › ローカル API** を開き、トークンを作成します。センサーとイベントには **読み取り専用**、スイッチ、ボタン、アクションも使うには **操作** を選びます。
4. Home Assistant で開いたウィンドウに、Twitch Miner のアドレスとこのトークンを入力します。ウィンドウが開かない場合は、**設定 › デバイスとサービス** で **統合を追加** を選び、次に **Twitch Miner** を選びます。

Marketplace を使わない場合は、[最新リリース](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest)の `custom_components/twitch_miner` を Home Assistant の設定フォルダーにある `custom_components` フォルダーにコピーし、Home Assistant を再起動します。
<!-- ha-marketplace:exclude-end -->

## Twitch Miner のリポジトリからの切り替え

`SunkwiBOT/twitch-miner` からインストールした統合も引き続き動作しますが、Twitch Miner のリリースごとに Home Assistant が更新を提示し、再起動を求めます。ここからインストールすると、統合自体が変わったときだけになります。

置き換わるのは統合のファイルだけです。**「デバイスとサービス」から Twitch Miner を削除せず**、**削除およびアンインストール** に同意しない限り、デバイス、エンティティ、名前、オートメーション、ダッシュボード、履歴はそのまま残ります。

<details>
<summary><strong>Home Assistant 2026.11 以降の場合</strong></summary>

1. Home Assistant の設定フォルダーにある `custom_components/twitch_miner` フォルダーを削除します。たとえば Samba share、Studio Code Server、Terminal & SSH アプリを使います（File editor アプリで削除できるのは空のフォルダーだけです）。
2. Home Assistant を再起動します。手順 5 までは Twitch Miner が読み込まれていないと表示され、エンティティは利用できず、Home Assistant が Twitch Miner を使うオートメーションについて警告することがあります。すべてそのままにしておいてください。
3. **設定 › Marketplace › ⋮ › カスタムリポジトリ** で `SunkwiBOT/twitch-miner` を削除します。
4. **リンクから追加** を選んで `https://github.com/SunkwiBOT/home-assistant-twitch-miner` を入力し、Marketplace で **Twitch Miner** を開いてインストールします。開いた「Add a Twitch Miner」ウィンドウは閉じてください。元の設定は残っています。
5. もう一度 Home Assistant を再起動します。

</details>

<details>
<summary><strong>HACS を使う場合（Home Assistant 2026.11 より前）</strong></summary>

1. **HACS** で **Twitch Miner** を開き、**⋮ › Remove** を選びます。統合が設定済みだと表示されたら、**Ignore**、次に **Remove** を選びます。
2. **HACS › ⋮ › Custom repositories** で `SunkwiBOT/twitch-miner` を削除し、`https://github.com/SunkwiBOT/home-assistant-twitch-miner` をタイプ **Integration** で追加します。
3. **Twitch Miner** を開き、**Download** を選びます。
4. Home Assistant を再起動します。

</details>

## バージョン

バージョンは `2026.12.0` のように年、月、番号で表します。Twitch Miner のバージョンとは連動しないので、それぞれ好きなときに更新できます。新しいバージョンは統合が変わったときにだけ公開されます。

## 問題を報告

この統合は Twitch Miner と一緒に開発しています。問題の報告や変更の提案は [Twitch Miner の issue](https://github.com/SunkwiBOT/twitch-miner/issues) へお願いします。

## ライセンス

[MIT](../../LICENSE)

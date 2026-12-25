<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Twitch Miner 로고">
</p>

<h1 align="center">Home Assistant용 Twitch Miner</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Twitch Miner 계정마다 Home Assistant에 기기가 하나씩 생겨요. 시청 중인 채널, 드롭스, 채널 포인트는 물론 자동화에 쓸 이벤트와 동작도 제공해요.</strong><br>
  Twitch Drops, 배지, 채널 포인트를 원하는 만큼의 계정으로 파밍하는 <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>의 통합 구성요소예요.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="최신 릴리스"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Twitch Miner 다운로드 수"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 이상"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="MIT 라이선스"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="이 저장소를 내 Home Assistant에 추가"></a>
</p>

<p align="center">
  <a href="#install"><strong>설치</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">문서</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Home Assistant 앱</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">버그 신고</a>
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
  <a href="README.ja.md">日本語</a> ·
  <strong>한국어</strong> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <a href="README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="Home Assistant 기본 카드로 만든 대시보드에 표시한 계정 두 개"><br>
  <sub>Home Assistant 기본 카드로 만든 대시보드에 표시한 계정 두 개</sub>
</p>

## 어느 것이 필요한가요?

| 앱 | 통합 구성요소 |
|---|---|
| Home Assistant가 실행되는 기기에서 Twitch Miner 프로그램을 실행해요. Home Assistant OS가 필요해요. | Twitch Miner 프로그램이 앱, Docker, NAS, 다른 컴퓨터 중 어디에서 실행되든 Home Assistant에서 보여 주고 제어해요. |
| [![앱 Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![통합 구성요소 Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

함께 쓸 수 있어요. 앱은 Twitch Miner 프로그램을 실행하고, 통합 구성요소는 그 계정을 대시보드와 자동화로 가져와요.

## 제공하는 기능

| 기능 | Home Assistant에서 |
|---|---|
| **계정마다 기기 하나** | 상태, 시청 중인 채널과 카테고리, 채널 포인트, 드롭스 캠페인과 진행률, 다음 캠페인 |
| **드롭스** | 오늘 받은 개수, 받을 수 있는 개수, 계정 연결을 기다리는 개수 |
| **채널과 연속 시청** | 계정마다 포인트가 가장 많은 채널(기본 5개)의 포인트와 가장 긴 연속 시청 기록 |
| **스위치와 버튼** | 계정 일시정지, 재개, 새로고침 |
| **이벤트** | 드롭스 받음, 배지 획득, 보너스 상자, 레이드, 예측 승리나 패배, 계정 로그아웃 등: 이벤트 구성요소와 기기 트리거로 제공해요 |
| **동작** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **문제** | 계정마다 원인을 알려 주는 센서가 있고, 계정이 다시 로그인해야 하면 수리 알림이 표시돼요 |
| **Twitch Miner** | 파밍 중인 계정 수, 그리고 릴리스 노트가 담긴 업데이트 구성요소. Twitch Miner 앱 자체는 Home Assistant가 업데이트해요 |
| **사이드바** | 통합을 설정하면 사이드바에 Twitch Miner 고유 아이콘이 표시돼요 |

모든 구성요소, 이벤트, 동작은 [Twitch Miner 문서](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md)(영어)에 설명되어 있어요.

### 예시

드롭스를 받을 때마다 알림을 보내요. `notify.mobile_app_phone`을 내 휴대전화의 동작으로 바꾸세요.

```yaml
alias: 드롭스 받음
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

## 필요한 것

Home Assistant 2026.10 이상, 그리고 Home Assistant가 접근할 수 있는 Twitch Miner 2.0.0 이상이 필요해요. Home Assistant 앱, Docker, 서버, 또는 **앱 설정 › 보안 및 프록시 › 로컬 API › 접근 가능 위치** 항목을 **로컬 네트워크**로 설정한 데스크톱 앱이면 돼요.

통합 구성요소 자체 화면은 영어와 프랑스어로 제공돼요.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>설치

1. **설정 › Marketplace**에서 **링크로 추가** 항목을 선택하고 `https://github.com/SunkwiBOT/home-assistant-twitch-miner` 주소를 입력하세요. Home Assistant 2026.11 이전에는 **HACS › ⋮ › Custom repositories**이며, 유형은 **Integration**이에요.
2. **Twitch Miner** 페이지를 열어 설치하세요. HACS를 쓴다면 그다음 Home Assistant를 다시 시작하세요.
3. Twitch Miner에서 **앱 설정 › 보안 및 프록시 › 로컬 API** 화면을 열고 토큰을 만드세요. 센서와 이벤트에는 **읽기 전용**, 스위치와 버튼, 동작까지 쓰려면 **제어** 권한을 선택하세요.
4. Home Assistant에서 열리는 창에 Twitch Miner 주소와 이 토큰을 입력하세요. 창이 열리지 않으면 **설정 › 기기 및 서비스**에서 **통합 구성 요소 추가** 버튼을 누른 다음 **Twitch Miner** 항목을 선택하세요.

Marketplace 없이 설치하려면 [최신 릴리스](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest)의 `custom_components/twitch_miner` 폴더를 Home Assistant 설정의 `custom_components` 폴더에 복사한 다음 Home Assistant를 다시 시작하세요.
<!-- ha-marketplace:exclude-end -->

## Twitch Miner 저장소에서 전환하기

`SunkwiBOT/twitch-miner` 저장소에서 설치한 통합 구성요소도 계속 작동하지만, Twitch Miner 릴리스마다 Home Assistant가 업데이트를 제안하고 다시 시작을 요청해요. 여기서 설치하면 통합 구성요소 자체가 바뀔 때만 그래요.

통합 구성요소의 파일만 바뀌어요. **기기 및 서비스에서 Twitch Miner를 삭제하지 않고** **설정 삭제 및 제거** 항목을 수락하지 않는 한 기기, 구성요소, 이름, 자동화, 대시보드, 기록은 그대로 남아요.

<details>
<summary><strong>Home Assistant 2026.11 이상</strong></summary>

1. Home Assistant 설정 폴더에서 `custom_components/twitch_miner` 폴더를 삭제하세요. 예를 들어 Samba share, Studio Code Server, Terminal & SSH 앱을 쓰면 돼요(File editor 앱은 빈 폴더만 삭제해요).
2. Home Assistant를 다시 시작하세요. 5단계까지는 Twitch Miner가 로드되지 않은 것으로 표시되고, 구성요소를 사용할 수 없으며, Home Assistant가 이를 사용하는 자동화에 문제가 있다고 알릴 수 있어요. 모두 그대로 두세요.
3. **설정 › Marketplace › ⋮ › 사용자 지정 저장소**에서 `SunkwiBOT/twitch-miner` 저장소를 제거하세요.
4. **링크로 추가** 항목을 선택하고 `https://github.com/SunkwiBOT/home-assistant-twitch-miner` 주소를 입력한 다음, Marketplace에서 **Twitch Miner** 페이지를 열어 설치하세요. 열리는 “Add a Twitch Miner” 창은 닫으세요. 기존 설정은 그대로 있어요.
5. Home Assistant를 한 번 더 다시 시작하세요.

</details>

<details>
<summary><strong>HACS, Home Assistant 2026.11 이전</strong></summary>

1. **HACS**에서 **Twitch Miner** 페이지를 열고 **⋮ › Remove** 항목을 선택하세요. HACS가 통합 구성요소가 설정되어 있다고 알리면 **Ignore**, 이어서 **Remove** 버튼을 선택하세요.
2. **HACS › ⋮ › Custom repositories**에서 `SunkwiBOT/twitch-miner` 저장소를 제거하고 `https://github.com/SunkwiBOT/home-assistant-twitch-miner` 주소를 **Integration** 유형으로 추가하세요.
3. **Twitch Miner** 페이지를 열고 **Download** 버튼을 선택하세요.
4. Home Assistant를 다시 시작하세요.

</details>

## 버전

버전은 `2026.12.0`처럼 연도, 월, 번호로 이루어져요. Twitch Miner 버전을 따르지 않으니 각각 원할 때 업데이트하세요. 새 버전은 통합 구성요소가 바뀔 때만 나와요.

## 문제 신고

이 통합 구성요소는 Twitch Miner와 함께 개발돼요. [Twitch Miner 이슈](https://github.com/SunkwiBOT/twitch-miner/issues)에서 문제를 신고하거나 변경을 제안하세요.

## 라이선스

[MIT](../../LICENSE)

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Лого на Twitch Miner">
</p>

<h1 align="center">Twitch Miner за Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Всеки акаунт в Twitch Miner като устройство в Home Assistant: какво гледа, неговите Drops и точки на канала, със събития и действия за вашите автоматизации.</strong><br>
  Интеграцията за <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, който събира Twitch Drops, значки и точки на канала с колкото акаунта искате.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Последна версия"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Изтегляния на Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 или по-нова версия"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="Лиценз MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Добавете хранилището към вашия Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>Инсталиране</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Документация</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Приложение за Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Докладвайте грешка</a>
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
  <strong>Български</strong> ·
  <a href="README.el.md">Ελληνικά</a> ·
  <a href="README.tr.md">Türkçe</a> ·
  <a href="README.sv.md">Svenska</a> ·
  <a href="README.da.md">Dansk</a> ·
  <a href="README.nb.md">Norsk&nbsp;bokmål</a> ·
  <a href="README.fi.md">Suomi</a> ·
  <a href="README.zh-Hans.md">简体中文</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <a href="README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="Два акаунта на табло от собствените карти на Home Assistant"><br>
  <sub>Два акаунта на табло от собствените карти на Home Assistant</sub>
</p>

## Кое ми трябва?

| Приложение | Интеграция |
|---|---|
| Изпълнява Twitch Miner на устройството с Home Assistant. Изисква Home Assistant OS. | Показва и управлява Twitch Miner в Home Assistant, където и да работи: в приложението, в Docker, на NAS или на друг компютър. |
| [![Приложение Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Интеграция Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Работят заедно: приложението изпълнява Twitch Miner, а интеграцията добавя акаунтите му към вашите табла и автоматизации.

## Какво получавате

| Функция | В Home Assistant |
|---|---|
| **Устройство за всеки акаунт** | Състояние, гледан канал и неговата категория, точки на канала, кампания за Drops с напредъка ѝ, следваща кампания |
| **Drops** | Колко са взети днес, колко чакат да бъдат взети и колко чакат свързан акаунт |
| **Канали и серии** | Точките в най-богатите канали на всеки акаунт, по подразбиране 5, и най-дългата му серия гледания |
| **Превключвател и бутони** | Поставяне на акаунт на пауза, продължаване и обновяване |
| **Събития** | Взет Drop, получена значка, бонус сандък, рейд, спечелена или загубена прогноза, излязъл акаунт…: като обект за събитие и като тригери на устройството |
| **Действия** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Проблеми** | Сензор за всеки акаунт с причината и известие за поправка, когато акаунт трябва да влезе отново |
| **Twitch Miner** | Колко акаунта събират и обект за актуализация с бележките към версията. Приложението Twitch Miner се актуализира от самия Home Assistant |
| **Странична лента** | С интеграцията страничната лента показва собствената икона на Twitch Miner |

Всички обекти, събития и действия са описани в [документацията на Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (на английски).

### Пример

Известие за всеки взет Drop. Заменете `notify.mobile_app_phone` с действието на вашия телефон.

```yaml
alias: Взет Drop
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

## Изисквания

Home Assistant 2026.10 или по-нова версия и Twitch Miner 2.0.0 или по-нова версия, работеща там, където Home Assistant може да я достигне: приложението за Home Assistant, Docker, сървър или настолното приложение с **Настройки на приложението › Сигурност & прокси › Локален API › Достъпен от** на **Локалната мрежа**.

Екраните на самата интеграция са на английски и френски.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Инсталиране

1. В **Настройки › Marketplace** изберете **Добавяне от линк** и въведете `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. Преди Home Assistant 2026.11 това е **HACS › ⋮ › Потребителски хранилища** с тип **Интеграция**.
2. Отворете **Twitch Miner** и го инсталирайте. С HACS след това рестартирайте Home Assistant.
3. В Twitch Miner отворете **Настройки на приложението › Сигурност & прокси › Локален API** и създайте токен: **Само за четене** за сензорите и събитията, **Контрол** и за превключвателя, бутоните и действията.
4. В прозореца, който се отваря в Home Assistant, въведете адреса на Twitch Miner и този токен. Ако не се отвори прозорец, отидете в **Настройки › Устройства & услуги**, изберете **Добавяне на интеграция**, а след това **Twitch Miner**.

Без Marketplace копирайте `custom_components/twitch_miner` от [последната версия](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) в папката `custom_components` на вашата конфигурация на Home Assistant и рестартирайте Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Преминаване от хранилището на Twitch Miner

Интеграция, инсталирана от `SunkwiBOT/twitch-miner`, продължава да работи, но Home Assistant предлага актуализация за нея и иска рестартиране при всяка версия на Twitch Miner. Ако е инсталирана оттук, това става само когато се промени самата интеграция.

Заменят се само файловете на интеграцията. Вашите устройства, обекти, имена, автоматизации, табла и история остават, стига да **не изтриете Twitch Miner от Устройства & услуги** и да не приемете **Изтриване и деинсталиране**.

<details>
<summary><strong>С Home Assistant 2026.11 или по-нова версия</strong></summary>

1. Изтрийте папката `custom_components/twitch_miner` от вашата конфигурация на Home Assistant, например с приложението Samba share, Studio Code Server или Terminal & SSH (приложението File editor изтрива само празни папки).
2. Рестартирайте Home Assistant. До стъпка 5 Twitch Miner се показва като незареден, обектите му са недостъпни и Home Assistant може да съобщи за автоматизациите, които го използват: оставете всичко както е.
3. В **Настройки › Marketplace › ⋮ › Персонализирани хранилища** премахнете `SunkwiBOT/twitch-miner`.
4. Изберете **Добавяне от линк**, въведете `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, след това отворете **Twitch Miner** в Marketplace и го инсталирайте. Затворете прозореца „Add a Twitch Miner“, който се отваря: вашата интеграция все още е там.
5. Рестартирайте Home Assistant още веднъж.

</details>

<details>
<summary><strong>С HACS, преди Home Assistant 2026.11</strong></summary>

1. В **HACS** отворете **Twitch Miner** и изберете **⋮ › Премахване**. HACS съобщава, че интеграцията е конфигурирана: изберете **Игнорирайте**, а след това **Премахване**.
2. В **HACS › ⋮ › Потребителски хранилища** премахнете `SunkwiBOT/twitch-miner` и добавете `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, тип **Интеграция**.
3. Отворете **Twitch Miner** и изберете **Свали**.
4. Рестартирайте Home Assistant.

</details>

## Версии

Версията е година, месец и номер, например `2026.12.0`. Тя не следва версията на Twitch Miner: актуализирайте всяка, когато искате. Нова версия излиза само когато интеграцията се промени.

## Докладване на проблем

Интеграцията се разработва заедно с Twitch Miner: докладвайте проблем или предложете промяна в [неговите заявки](https://github.com/SunkwiBOT/twitch-miner/issues).

## Лиценз

[MIT](../../LICENSE)

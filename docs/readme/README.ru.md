<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Логотип Twitch Miner">
</p>

<h1 align="center">Twitch Miner для Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Каждый аккаунт Twitch Miner становится устройством в Home Assistant: что он смотрит, его Drops и баллы канала, а также события и действия для ваших автоматизаций.</strong><br>
  Интеграция для <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, который фармит Twitch Drops, значки и баллы канала на скольких угодно аккаунтах.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Последний релиз"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Загрузки Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 или новее"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="Лицензия MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Добавить репозиторий в ваш Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>Установка</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Документация</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Приложение для Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Сообщить об ошибке</a>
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
  <strong>Русский</strong> ·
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
  <a href="README.ko.md">한국어</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <a href="README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="Два аккаунта на панели из собственных карточек Home Assistant"><br>
  <sub>Два аккаунта на панели из собственных карточек Home Assistant</sub>
</p>

## Что мне нужно?

| Приложение | Интеграция |
|---|---|
| Запускает Twitch Miner на устройстве с Home Assistant. Требуется Home Assistant OS. | Показывает Twitch Miner в Home Assistant и управляет им, где бы он ни работал: в приложении, в Docker, на NAS или на другом компьютере. |
| [![Приложение Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Интеграция Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Они работают вместе: приложение запускает Twitch Miner, а интеграция добавляет его аккаунты в ваши панели и автоматизации.

## Что вы получаете

| Возможность | В Home Assistant |
|---|---|
| **Устройство для каждого аккаунта** | Статус, просматриваемый канал и его категория, баллы канала, кампания Drops с прогрессом, следующая кампания |
| **Drops** | Сколько получено сегодня, сколько ждёт получения и сколько ждёт привязки аккаунта |
| **Каналы и серии** | Баллы самых богатых каналов каждого аккаунта, по умолчанию 5, и его самая длинная серия просмотров |
| **Переключатель и кнопки** | Приостановить, возобновить и обновить аккаунт |
| **События** | Drop получен, значок получен, бонусный сундук, рейд, прогноз выигран или проигран, аккаунт вышел из системы…: как объект события и как триггеры устройства |
| **Действия** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Проблемы** | Датчик для каждого аккаунта с причиной и запрос на исправление, когда аккаунту нужно войти снова |
| **Twitch Miner** | Сколько аккаунтов фармит, и объект обновления с примечаниями к выпуску. Само приложение Twitch Miner обновляется через Home Assistant |
| **Боковая панель** | С интеграцией боковая панель показывает собственный значок Twitch Miner |

Каждый объект, событие и действие описаны в [документации Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (на английском).

### Пример

Уведомление о каждом полученном Drop. Замените `notify.mobile_app_phone` действием своего телефона.

```yaml
alias: Drop получен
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

## Требования

Home Assistant 2026.10 или новее и Twitch Miner 2.0.0 или новее, запущенный там, где Home Assistant может к нему подключиться: приложение для Home Assistant, Docker, сервер или настольное приложение, в котором для **Настройки приложения › Безопасность & прокси › Локальный API › Доступен с** выбрано **Локальной сети**.

Экраны самой интеграции доступны на английском и французском.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Установка

1. В **Настройки › Marketplace** выберите **Добавить по ссылке** и введите `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. До Home Assistant 2026.11 это **HACS › ⋮ › Пользовательские репозитории** с типом **Интеграция**.
2. Откройте **Twitch Miner** и установите его. С HACS затем перезапустите Home Assistant.
3. В Twitch Miner откройте **Настройки приложения › Безопасность & прокси › Локальный API** и создайте токен: **Только чтение** для датчиков и событий, **Управление** ещё и для переключателя, кнопок и действий.
4. В окне, которое откроется в Home Assistant, введите адрес Twitch Miner и этот токен. Если окно не открылось, перейдите в **Настройки › Устройства и службы**, выберите **Добавить интеграцию**, затем **Twitch Miner**.

Без Marketplace скопируйте `custom_components/twitch_miner` из [последнего выпуска](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) в папку `custom_components` вашей конфигурации Home Assistant и перезапустите Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Переход с репозитория Twitch Miner

Интеграция, установленная из `SunkwiBOT/twitch-miner`, продолжает работать, но Home Assistant предлагает её обновить и просит перезапуск при каждом выпуске Twitch Miner. Если она установлена отсюда, это происходит, только когда меняется сама интеграция.

Заменяются только файлы интеграции. Ваши устройства, объекты, имена, автоматизации, панели и история остаются, если вы **не удалите Twitch Miner из раздела Устройства и службы** и не согласитесь на **Удалить и деинсталлировать**.

<details>
<summary><strong>С Home Assistant 2026.11 или новее</strong></summary>

1. Удалите папку `custom_components/twitch_miner` из вашей конфигурации Home Assistant, например с помощью приложения Samba share, Studio Code Server или Terminal & SSH (приложение File editor удаляет только пустые папки).
2. Перезапустите Home Assistant. До шага 5 Twitch Miner отображается как незагруженный, его объекты недоступны, а Home Assistant может сообщать об автоматизациях, которые его используют: оставьте всё как есть.
3. В **Настройки › Marketplace › ⋮ › Пользовательские репозитории** удалите `SunkwiBOT/twitch-miner`.
4. Выберите **Добавить по ссылке**, введите `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, затем откройте **Twitch Miner** в Marketplace и установите его. Закройте открывшееся окно «Add a Twitch Miner»: ваша интеграция всё ещё на месте.
5. Ещё раз перезапустите Home Assistant.

</details>

<details>
<summary><strong>С HACS, до Home Assistant 2026.11</strong></summary>

1. В **HACS** откройте **Twitch Miner** и выберите **⋮ › Удалить**. HACS сообщит, что интеграция настроена: выберите **Игнорировать**, затем **Удалить**.
2. В **HACS › ⋮ › Пользовательские репозитории** удалите `SunkwiBOT/twitch-miner` и добавьте `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, тип **Интеграция**.
3. Откройте **Twitch Miner** и выберите **Скачать**.
4. Перезапустите Home Assistant.

</details>

## Версии

Версия состоит из года, месяца и номера, например `2026.12.0`. Она не зависит от версии Twitch Miner: обновляйте каждую, когда захотите. Новая версия выходит, только когда меняется интеграция.

## Сообщить о проблеме

Интеграция разрабатывается вместе с Twitch Miner: сообщите о проблеме или предложите изменение в [его разделе Issues](https://github.com/SunkwiBOT/twitch-miner/issues).

## Лицензия

[MIT](../../LICENSE)

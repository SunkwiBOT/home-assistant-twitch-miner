<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Logo aplikacji Twitch Miner">
</p>

<h1 align="center">Twitch Miner dla Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Każde konto Twitch Miner jako urządzenie w Home Assistant: co ogląda, jego Drops i punkty kanału, ze zdarzeniami i akcjami do Twoich automatyzacji.</strong><br>
  Integracja <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, który farmi Twitch Drops, odznaki i punkty kanału na tylu kontach, ile chcesz.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Najnowsze wydanie"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Pobrania Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 lub nowszy"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="Licencja MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Dodaj repozytorium do swojej instancji Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>Instalacja</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Dokumentacja</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Aplikacja Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Zgłoś błąd</a>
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
  <strong>Polski</strong> ·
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
  <a href="README.ko.md">한국어</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <a href="README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="Dwa konta na panelu z kart Home Assistant"><br>
  <sub>Dwa konta na panelu z kart Home Assistant</sub>
</p>

## Czego potrzebuję?

| Aplikacja | Integracja |
|---|---|
| Uruchamia Twitch Miner na urządzeniu z Home Assistant. Wymaga Home Assistant OS. | Pokazuje Twitch Miner w Home Assistant i nim steruje, gdziekolwiek działa: w aplikacji, w Dockerze, na serwerze NAS lub na innym komputerze. |
| [![Aplikacja Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integracja Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Działają razem: aplikacja uruchamia Twitch Miner, a integracja dodaje jego konta do Twoich paneli i automatyzacji.

## Co otrzymujesz

| Funkcja | W Home Assistant |
|---|---|
| **Urządzenie dla każdego konta** | Status, oglądany kanał i jego kategoria, punkty kanału, kampania Drops z postępem, następna kampania |
| **Drops** | Ile odebrano dzisiaj, ile czeka na odbiór, a ile na połączenie konta |
| **Kanały i serie** | Punkty najbogatszych kanałów każdego konta, domyślnie 5, i jego najdłuższa seria oglądania |
| **Przełącznik i przyciski** | Wstrzymywanie, wznawianie i odświeżanie konta |
| **Zdarzenia** | Drop odebrany, odznaka zdobyta, skrzynka bonusowa, najazd, prognoza wygrana lub przegrana, konto wylogowane…: jako encja zdarzenia i jako wyzwalacze urządzenia |
| **Akcje** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Problemy** | Czujnik dla każdego konta z przyczyną oraz naprawa, gdy konto musi zalogować się ponownie |
| **Twitch Miner** | Ile kont farmi oraz encja aktualizacji z informacjami o wydaniu. Aplikację Twitch Miner aktualizuje sam Home Assistant |
| **Pasek boczny** | Z integracją pasek boczny pokazuje własną ikonę Twitch Miner |

Wszystkie encje, zdarzenia i akcje są opisane w [dokumentacji Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (po angielsku).

### Przykład

Powiadomienie o każdym odebranym Dropie. Zastąp `notify.mobile_app_phone` akcją swojego telefonu.

```yaml
alias: Drop odebrany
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

## Wymagania

Home Assistant 2026.10 lub nowszy oraz Twitch Miner 2.0.0 lub nowszy, dostępny dla Home Assistant: jego aplikacja dla Home Assistant, Docker, serwer albo aplikacja komputerowa z ustawieniem **Ustawienia aplikacji › Bezpieczeństwo & proxy › Lokalne API › Dostępne z** na **Sieci lokalnej**.

Ekrany samej integracji są po angielsku i francusku.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Instalacja

1. W **Ustawienia › Marketplace** wybierz **Dodaj z linku** i wpisz `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. Przed Home Assistant 2026.11 jest to **HACS › ⋮ › Niestandardowe repozytoria** z typem **Integracja**.
2. Otwórz **Twitch Miner** i zainstaluj. W przypadku HACS uruchom potem ponownie Home Assistant.
3. W Twitch Miner otwórz **Ustawienia aplikacji › Bezpieczeństwo & proxy › Lokalne API** i utwórz token: **Tylko odczyt** dla czujników i zdarzeń, **Kontrola** także dla przełącznika, przycisków i akcji.
4. W oknie, które otworzy się w Home Assistant, wpisz adres Twitch Miner i ten token. Jeśli żadne się nie otworzy, przejdź do **Ustawienia › Urządzenia oraz usługi**, wybierz **Dodaj integrację**, a potem **Twitch Miner**.

Bez Marketplace skopiuj `custom_components/twitch_miner` z [najnowszego wydania](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) do folderu `custom_components` w konfiguracji Home Assistant, a potem uruchom ponownie Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Przejście z repozytorium Twitch Miner

Integracja zainstalowana z `SunkwiBOT/twitch-miner` nadal działa, ale Home Assistant proponuje jej aktualizację i prosi o ponowne uruchomienie przy każdym wydaniu Twitch Miner. W przypadku integracji zainstalowanej stąd Home Assistant robi to tylko wtedy, gdy zmienia się sama integracja.

Zastępowane są tylko pliki integracji. Twoje urządzenia, encje, nazwy, automatyzacje, panele i historia zostają, o ile **nie usuniesz Twitch Miner z sekcji Urządzenia oraz usługi** ani nie zaakceptujesz **Usuń i odinstaluj**.

<details>
<summary><strong>Z Home Assistant 2026.11 lub nowszym</strong></summary>

1. Usuń folder `custom_components/twitch_miner` z konfiguracji Home Assistant, na przykład aplikacją Samba share, Studio Code Server lub Terminal & SSH (aplikacja File editor usuwa tylko puste foldery).
2. Uruchom ponownie Home Assistant. Do kroku 5 Twitch Miner jest widoczny jako niezaładowany, jego encje są niedostępne, a Home Assistant może zgłaszać automatyzacje, które go używają: zostaw wszystko tak, jak jest.
3. W **Ustawienia › Marketplace › ⋮ › Niestandardowe repozytoria** usuń `SunkwiBOT/twitch-miner`.
4. Wybierz **Dodaj z linku**, wpisz `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, potem otwórz **Twitch Miner** w Marketplace i zainstaluj. Zamknij okno „Add a Twitch Miner”, które się otworzy: Twój Twitch Miner nadal tam jest.
5. Uruchom ponownie Home Assistant jeszcze raz.

</details>

<details>
<summary><strong>Z HACS, przed Home Assistant 2026.11</strong></summary>

1. W **HACS** otwórz **Twitch Miner** i wybierz **⋮ › Usuń**. HACS informuje, że integracja jest skonfigurowana: wybierz **Ignoruj**, a potem **Usuń**.
2. W **HACS › ⋮ › Niestandardowe repozytoria** usuń `SunkwiBOT/twitch-miner` i dodaj `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, typ **Integracja**.
3. Otwórz **Twitch Miner** i wybierz **Pobierz**.
4. Uruchom ponownie Home Assistant.

</details>

## Wersje

Wersja to rok, miesiąc i numer, na przykład `2026.12.0`. Nie jest powiązana z wersją Twitch Miner: aktualizuj każde z nich, kiedy chcesz. Nowa wersja wychodzi tylko wtedy, gdy zmienia się integracja.

## Zgłoś problem

Integracja jest rozwijana razem z Twitch Miner: zgłoś problem lub zaproponuj zmianę w [jego zgłoszeniach](https://github.com/SunkwiBOT/twitch-miner/issues).

## Licencja

[MIT](../../LICENSE)

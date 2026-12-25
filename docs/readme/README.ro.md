<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Logoul Twitch Miner">
</p>

<h1 align="center">Twitch Miner pentru Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Fiecare cont Twitch Miner ca dispozitiv în Home Assistant: ce vizionează, Drops și punctele de canal, cu evenimente și acțiuni pentru automatizările tale.</strong><br>
  Integrarea pentru <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, care colectează Twitch Drops, embleme și puncte de canal pe câte conturi vrei.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Cea mai recentă versiune"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Descărcări Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 sau mai nou"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="Licență MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Adaugă depozitul la instanța ta de Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>Instalare</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Documentație</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Aplicație Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Raportează o eroare</a>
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
  <strong>Română</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Două conturi pe un panou făcut cu cardurile Home Assistant"><br>
  <sub>Două conturi pe un panou făcut cu cardurile Home Assistant</sub>
</p>

## De care am nevoie?

| Aplicație | Integrare |
|---|---|
| Rulează Twitch Miner pe dispozitivul cu Home Assistant. Necesită Home Assistant OS. | Afișează și controlează Twitch Miner în Home Assistant, oriunde ar rula: în aplicație, în Docker, pe un NAS sau pe alt computer. |
| [![Aplicație Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integrare Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Funcționează împreună: aplicația rulează Twitch Miner, iar integrarea aduce conturile lui în panourile și automatizările tale.

## Ce primești

| Funcționalitate | În Home Assistant |
|---|---|
| **Un dispozitiv pentru fiecare cont** | Stare, canalul vizionat și categoria lui, puncte de canal, campania Drops cu progresul ei, campania următoare |
| **Drops** | Câte au fost revendicate azi, sunt de revendicat sau așteaptă conectarea unui cont |
| **Canale și serii** | Punctele celor mai bogate canale ale fiecărui cont, implicit 5, și cea mai lungă serie de vizionare |
| **Comutator și butoane** | Pune un cont pe pauză, reia-l și reîmprospătează-l |
| **Evenimente** | Drop revendicat, emblemă obținută, cufăr bonus, raid, predicție câștigată sau pierdută, cont deconectat…: ca entitate de eveniment și ca declanșatoare de dispozitiv |
| **Acțiuni** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Probleme** | Un senzor pentru fiecare cont, cu cauza, și o reparație atunci când un cont trebuie să se autentifice din nou |
| **Twitch Miner** | Câte conturi colectează și o entitate de actualizare cu notele versiunii. Aplicația Twitch Miner este actualizată chiar de Home Assistant |
| **Bara laterală** | Cu integrarea, bara laterală arată pictograma proprie a Twitch Miner |

Fiecare entitate, eveniment și acțiune este descrisă în [documentația Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (în engleză).

### Exemplu

O notificare pentru fiecare Drop revendicat. Înlocuiește `notify.mobile_app_phone` cu acțiunea telefonului tău.

```yaml
alias: Drop revendicat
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

## Cerințe

Home Assistant 2026.10 sau mai nou și Twitch Miner 2.0.0 sau mai nou, care rulează acolo unde Home Assistant îl poate accesa: aplicația lui pentru Home Assistant, Docker, un server sau aplicația desktop cu **Setările aplicației › Securitate & proxy › API local › Accesibil din** pe **Rețeaua locală**.

Ecranele integrării sunt în engleză și franceză.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Instalare

1. În **Configurare › Marketplace**, selectează **Adaugă prin link** și introdu `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. Înainte de Home Assistant 2026.11, este **HACS › ⋮ › Repozitorii non-standard**, cu tipul **Integrare**.
2. Deschide **Twitch Miner** și instalează-l. Cu HACS, repornește apoi Home Assistant.
3. În Twitch Miner, deschide **Setările aplicației › Securitate & proxy › API local** și creează un token: **Doar citire** pentru senzori și evenimente, **Control** pentru a avea și comutatorul, butoanele și acțiunile.
4. În fereastra care se deschide în Home Assistant, introdu adresa Twitch Miner și acest token. Dacă nu se deschide niciuna, mergi la **Configurare › Dispozitive și servicii**, selectează **Adaugă integrare**, apoi **Twitch Miner**.

Fără Marketplace, copiază `custom_components/twitch_miner` din [cea mai recentă versiune](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) în dosarul `custom_components` al configurației tale Home Assistant, apoi repornește Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Trecerea de la depozitul Twitch Miner

O integrare instalată din `SunkwiBOT/twitch-miner` continuă să funcționeze, dar Home Assistant îi propune o actualizare și cere o repornire la fiecare versiune Twitch Miner. Dacă este instalată de aici, acest lucru se întâmplă doar atunci când se schimbă integrarea însăși.

Se înlocuiesc doar fișierele integrării. Dispozitivele, entitățile, numele, automatizările, panourile și istoricul tău rămân, cât timp **nu ștergi Twitch Miner din Dispozitive și servicii** și nu accepți **Șterge și dezinstalează**.

<details>
<summary><strong>Cu Home Assistant 2026.11 sau mai nou</strong></summary>

1. Șterge dosarul `custom_components/twitch_miner` din configurația ta Home Assistant, de exemplu cu aplicația Samba share, Studio Code Server sau Terminal & SSH (aplicația File editor șterge doar dosarele goale).
2. Repornește Home Assistant. Până la pasul 5, Twitch Miner apare ca neîncărcat, entitățile lui sunt indisponibile, iar Home Assistant poate semnala automatizările care îl folosesc: lasă totul așa cum este.
3. În **Configurare › Marketplace › ⋮ › Depozite personalizate**, elimină `SunkwiBOT/twitch-miner`.
4. Selectează **Adaugă prin link**, introdu `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, apoi deschide **Twitch Miner** în Marketplace și instalează-l. Închide fereastra „Add a Twitch Miner” care se deschide: integrarea ta este în continuare acolo.
5. Repornește din nou Home Assistant.

</details>

<details>
<summary><strong>Cu HACS, înainte de Home Assistant 2026.11</strong></summary>

1. În **HACS**, deschide **Twitch Miner** și selectează **⋮ › Șterge**. HACS spune că integrarea este configurată: selectează **Ignoră**, apoi **Șterge**.
2. În **HACS › ⋮ › Repozitorii non-standard**, elimină `SunkwiBOT/twitch-miner` și adaugă `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, tipul **Integrare**.
3. Deschide **Twitch Miner** și selectează **Descarcă**.
4. Repornește Home Assistant.

</details>

## Versiuni

O versiune este un an, o lună și un număr, precum `2026.12.0`. Nu o urmează pe cea a Twitch Miner: actualizează-le separat, când vrei. O versiune nouă apare doar când se schimbă integrarea.

## Raportează o problemă

Integrarea este dezvoltată împreună cu Twitch Miner: raportează o problemă sau propune o schimbare în [tichetele lui](https://github.com/SunkwiBOT/twitch-miner/issues).

## Licență

[MIT](../../LICENSE)

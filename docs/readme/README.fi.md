<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Twitch Miner -logo">
</p>

<h1 align="center">Twitch Miner Home Assistantille</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Jokainen Twitch Miner -tili laitteena Home Assistantissa: mitä se katsoo, sen Dropsit ja kanavapisteet, sekä tapahtumat ja toiminnot automaatioillesi.</strong><br>
  Integraatio sovellukselle <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, joka kerää Twitch Dropseja, merkkejä ja kanavapisteitä niin monella tilillä kuin haluat.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Uusin julkaisu"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Twitch Miner -lataukset"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 tai uudempi"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="MIT-lisenssi"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Lisää tietovarasto Home Assistant -asennukseesi"></a>
</p>

<p align="center">
  <a href="#install"><strong>Asennus</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Dokumentaatio</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Home Assistant -sovellus</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Ilmoita bugista</a>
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
  <strong>Suomi</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Kaksi tiliä hallintapaneelissa, joka on tehty Home Assistantin omilla korteilla"><br>
  <sub>Kaksi tiliä hallintapaneelissa, joka on tehty Home Assistantin omilla korteilla</sub>
</p>

## Kumman tarvitsen?

| Sovellus | Integraatio |
|---|---|
| Ajaa ohjelmaa Twitch Miner Home Assistant -koneella. Vaatii Home Assistant OS:n. | Näyttää ohjelman Twitch Miner Home Assistantissa ja ohjaa sitä, missä tahansa se toimii: sovelluksessa, Dockerissa, NAS-palvelimella tai toisella tietokoneella. |
| [![Sovellus Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integraatio Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Ne toimivat yhdessä: sovellus ajaa ohjelmaa Twitch Miner, ja integraatio tuo sen tilit hallintapaneeleihisi ja automaatioihisi.

## Mitä saat

| Ominaisuus | Home Assistantissa |
|---|---|
| **Laite jokaiselle tilille** | Tila, katsottava kanava ja sen kategoria, kanavapisteet, Drops-kampanja edistymisineen, seuraava kampanja |
| **Dropsit** | Kuinka monta on lunastettu tänään, odottaa lunastusta tai odottaa linkitettyä tiliä |
| **Kanavat ja putket** | Kunkin tilin rikkaimpien kanavien pisteet, oletuksena 5, ja sen pisin katseluputki |
| **Kytkin ja painikkeet** | Keskeytä tili, jatka sitä ja päivitä se |
| **Tapahtumat** | Dropi lunastettu, merkki ansaittu, bonusarkku, raidi, ennustus voitettu tai hävitty, tili kirjautunut ulos…: tapahtumaentiteettinä ja laitelaukaisimina |
| **Toiminnot** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Ongelmat** | Anturi jokaiselle tilille syineen ja korjausilmoitus, kun tilin on kirjauduttava uudelleen |
| **Twitch Miner** | Kuinka moni tili kerää, ja päivitysentiteetti julkaisutietoineen. Home Assistant päivittää Twitch Miner -sovelluksen itse |
| **Sivupalkki** | Integraation kanssa sivupalkki näyttää Twitch Minerin oman kuvakkeen |

Jokainen entiteetti, tapahtuma ja toiminto on kuvattu [Twitch Minerin dokumentaatiossa](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (englanniksi).

### Esimerkki

Ilmoitus jokaisesta lunastetusta Dropista. Korvaa `notify.mobile_app_phone` oman puhelimesi toiminnolla.

```yaml
alias: Dropi lunastettu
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

## Vaatimukset

Home Assistant 2026.10 tai uudempi sekä Twitch Miner 2.0.0 tai uudempi käynnissä paikassa, josta Home Assistant tavoittaa sen: sen Home Assistant -sovellus, Docker, palvelin tai työpöytäsovellus, jossa **Sovelluksen asetukset › Tietoturva & välityspalvelin › Paikallinen API › Tavoitettavissa** on **Lähiverkosta**.

Integraation omat näkymät ovat englanniksi ja ranskaksi.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Asennus

1. Valitse kohdassa **Asetukset › Marketplace** **Lisää linkistä** ja kirjoita `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. Ennen Home Assistantin versiota 2026.11 tämä on **HACS › ⋮ › Mukautetut repot**, tyyppinä **Integraatio**.
2. Avaa **Twitch Miner** ja asenna se. Jos käytät HACSia, käynnistä Home Assistant sitten uudelleen.
3. Avaa Twitch Minerissa **Sovelluksen asetukset › Tietoturva & välityspalvelin › Paikallinen API** ja luo token: **Vain luku** antureita ja tapahtumia varten, **Hallinta** myös kytkintä, painikkeita ja toimintoja varten.
4. Kirjoita Home Assistantissa avautuvaan ikkunaan Twitch Minerin osoite ja tämä token. Jos ikkunaa ei avaudu, siirry kohtaan **Asetukset › Laitteet & palvelut**, valitse **Lisää integraatio** ja sitten **Twitch Miner**.

Ilman Marketplacea kopioi `custom_components/twitch_miner` [uusimmasta julkaisusta](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) Home Assistant -asetustesi kansioon `custom_components` ja käynnistä Home Assistant uudelleen.
<!-- ha-marketplace:exclude-end -->

## Vaihto Twitch Minerin tietovarastosta

Lähteestä `SunkwiBOT/twitch-miner` asennettu integraatio toimii edelleen, mutta Home Assistant tarjoaa siihen päivitystä ja pyytää uudelleenkäynnistystä jokaisen Twitch Minerin julkaisun yhteydessä. Täältä asennettuna näin käy vain, kun itse integraatio muuttuu.

Vain integraation tiedostot korvataan. Laitteesi, entiteettisi, niiden nimet, automaatiosi, hallintapaneelisi ja historiasi säilyvät, kunhan **et poista integraatiota Twitch Miner kohdasta Laitteet & palvelut** etkä hyväksy valintaa **Poista ja poista asennus**.

<details>
<summary><strong>Home Assistant 2026.11 tai uudempi</strong></summary>

1. Poista kansio `custom_components/twitch_miner` Home Assistant -asetuksistasi esimerkiksi sovelluksella Samba share, Studio Code Server tai Terminal & SSH (sovellus File editor poistaa vain tyhjiä kansioita).
2. Käynnistä Home Assistant uudelleen. Vaiheeseen 5 asti Twitch Miner näkyy lataamattomana, sen entiteetit eivät ole käytettävissä ja Home Assistant voi ilmoittaa sitä käyttävistä automaatioista: jätä kaikki paikalleen.
3. Poista `SunkwiBOT/twitch-miner` kohdassa **Asetukset › Marketplace › ⋮ › Mukautetut tietovarastot**.
4. Valitse **Lisää linkistä**, kirjoita `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, avaa sitten **Twitch Miner** Marketplacessa ja asenna se. Sulje avautuva ikkuna ”Add a Twitch Miner”: omasi on yhä tallessa.
5. Käynnistä Home Assistant vielä kerran uudelleen.

</details>

<details>
<summary><strong>HACS, ennen Home Assistantin versiota 2026.11</strong></summary>

1. Avaa **Twitch Miner** **HACSissa** ja valitse **⋮ › Poista**. HACS kertoo, että integraatio on määritetty: valitse **Ohita** ja sitten **Poista**.
2. Poista `SunkwiBOT/twitch-miner` kohdassa **HACS › ⋮ › Mukautetut repot** ja lisää `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, tyyppi **Integraatio**.
3. Avaa **Twitch Miner** ja valitse **Lataa**.
4. Käynnistä Home Assistant uudelleen.

</details>

## Versiot

Versio on vuosi, kuukausi ja numero, kuten `2026.12.0`. Se ei seuraa Twitch Minerin versiota: päivitä kumpikin silloin, kun haluat. Uusi versio julkaistaan vain, kun integraatio muuttuu.

## Ilmoita ongelmasta

Integraatiota kehitetään yhdessä Twitch Minerin kanssa: ilmoita ongelmasta tai ehdota muutosta [sen tiketeissä](https://github.com/SunkwiBOT/twitch-miner/issues).

## Lisenssi

[MIT](../../LICENSE)

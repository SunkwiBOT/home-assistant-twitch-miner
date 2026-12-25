<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Logo for Twitch Miner">
</p>

<h1 align="center">Twitch Miner til Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Hver Twitch Miner-konto som en enhed i Home Assistant: hvad den ser, dens Drops og dens kanalpoint, med hændelser og handlinger til dine automatiseringer.</strong><br>
  Integrationen til <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, som farmer Twitch Drops, badges og kanalpoint på så mange konti, du vil.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Seneste udgivelse"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Downloads af Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 eller nyere"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="MIT-licens"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Tilføj repositoryet til din Home Assistant-instans"></a>
</p>

<p align="center">
  <a href="#install"><strong>Installér</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Dokumentation</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Home Assistant-app</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Rapportér en fejl</a>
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
  <strong>Dansk</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="To konti på et dashboard lavet med Home Assistants egne kort"><br>
  <sub>To konti på et dashboard lavet med Home Assistants egne kort</sub>
</p>

## Hvilken har jeg brug for?

| App | Integration |
|---|---|
| Kører Twitch Miner på maskinen med Home Assistant. Kræver Home Assistant OS. | Viser og styrer Twitch Miner i Home Assistant, uanset hvor det kører: i appen, i Docker, på en NAS eller på en anden computer. |
| [![App Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integration Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

De fungerer sammen: appen kører Twitch Miner, og integrationen bringer dets konti ind i dine dashboards og automatiseringer.

## Det får du

| Funktion | I Home Assistant |
|---|---|
| **En enhed pr. konto** | Status, kanalen, der ses, og dens kategori, kanalpoint, Drop-kampagne med fremskridt, næste kampagne |
| **Drops** | Hvor mange der er hentet i dag, venter på at blive hentet eller venter på en tilknyttet konto |
| **Kanaler og seerstimer** | Pointene på hver kontos rigeste kanaler, 5 som standard, og dens længste seerstime |
| **Kontakt og knapper** | Sæt en konto på pause, genoptag den, og opdatér den |
| **Hændelser** | Drop hentet, badge opnået, bonuskiste, raid, forudsigelse vundet eller tabt, konto logget ud …: som hændelsesentitet og som enhedsudløsere |
| **Handlinger** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Problemer** | En sensor pr. konto med årsagen og en reparation, når en konto skal logge ind igen |
| **Twitch Miner** | Hvor mange konti der farmer, og en opdateringsentitet med udgivelsesnoterne. Appen Twitch Miner opdateres af Home Assistant selv |
| **Sidepanel** | Med integrationen viser sidepanelet Twitch Miners eget ikon |

Hver entitet, hændelse og handling er beskrevet i [dokumentationen til Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (på engelsk).

### Eksempel

En notifikation for hver hentet Drop. Erstat `notify.mobile_app_phone` med din egen telefons handling.

```yaml
alias: Drop hentet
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

## Krav

Home Assistant 2026.10 eller nyere og Twitch Miner 2.0.0 eller nyere, der kører et sted, hvor Home Assistant kan nå det: dets Home Assistant-app, Docker, en server eller skrivebordsappen med **Appindstillinger › Sikkerhed & proxy › Lokal API › Tilgængelig fra** sat til **Det lokale netværk**.

Integrationens egne skærme er på engelsk og fransk.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Installér

1. Vælg **Tilføj fra link** i **Indstillinger › Marketplace**, og indtast `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. Før Home Assistant 2026.11 er det **HACS › ⋮ › Brugerdefinerede repositories** med typen **Integration**.
2. Åbn **Twitch Miner**, og installér. Med HACS genstarter du derefter Home Assistant.
3. Åbn **Appindstillinger › Sikkerhed & proxy › Lokal API** i Twitch Miner, og opret et token: **Kun læsning** til sensorerne og hændelserne, **Kontrol** også til kontakten, knapperne og handlingerne.
4. Indtast adressen på Twitch Miner og dette token i det vindue, der åbner i Home Assistant. Åbner der ikke et vindue, så gå til **Indstillinger › Enheder & tjenester**, vælg **Tilføj integration** og derefter **Twitch Miner**.

Uden Marketplace kopierer du `custom_components/twitch_miner` fra den [seneste udgivelse](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) til mappen `custom_components` i din Home Assistant-konfiguration og genstarter derefter Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Skift fra Twitch Miners repository

En integration installeret fra `SunkwiBOT/twitch-miner` bliver ved med at virke, men Home Assistant tilbyder en opdatering af den og beder om en genstart ved hver udgivelse af Twitch Miner. Er den installeret herfra, sker det kun, når selve integrationen ændres.

Kun integrationens filer erstattes. Dine enheder, entiteter, navne, automatiseringer, dashboards og din historik bliver, så længe du **ikke sletter Twitch Miner fra Enheder & tjenester** og ikke accepterer **Slet og afinstallér**.

<details>
<summary><strong>Med Home Assistant 2026.11 eller nyere</strong></summary>

1. Slet mappen `custom_components/twitch_miner` i din Home Assistant-konfiguration, for eksempel med appen Samba share, Studio Code Server eller Terminal & SSH (appen File editor sletter kun tomme mapper).
2. Genstart Home Assistant. Indtil trin 5 vises Twitch Miner som ikke indlæst, dets entiteter er utilgængelige, og Home Assistant kan melde om de automatiseringer, der bruger det: lad det hele blive.
3. Fjern `SunkwiBOT/twitch-miner` i **Indstillinger › Marketplace › ⋮ › Brugerdefinerede repositorier**.
4. Vælg **Tilføj fra link**, indtast `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, åbn derefter **Twitch Miner** i Marketplace, og installér. Luk vinduet »Add a Twitch Miner«, der åbner: din integration er der stadig.
5. Genstart Home Assistant igen.

</details>

<details>
<summary><strong>Med HACS, før Home Assistant 2026.11</strong></summary>

1. Åbn **Twitch Miner** i **HACS**, og vælg **⋮ › Fjern**. HACS siger, at integrationen er konfigureret: vælg **Ignorér** og derefter **Fjern**.
2. Fjern `SunkwiBOT/twitch-miner` i **HACS › ⋮ › Brugerdefinerede repositories**, og tilføj `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, type **Integration**.
3. Åbn **Twitch Miner**, og vælg **Download**.
4. Genstart Home Assistant.

</details>

## Versioner

En version er et år, en måned og et nummer, som `2026.12.0`. Den følger ikke versionen af Twitch Miner: opdatér hver af dem, når du vil. En ny version kommer kun, når integrationen ændres.

## Rapporter et problem

Integrationen udvikles sammen med Twitch Miner: rapporter et problem eller foreslå en ændring under [dets issues](https://github.com/SunkwiBOT/twitch-miner/issues).

## Licens

[MIT](../../LICENSE)

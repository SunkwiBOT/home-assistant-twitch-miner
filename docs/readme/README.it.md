<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Logo di Twitch Miner">
</p>

<h1 align="center">Twitch Miner per Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Ogni account di Twitch Miner come dispositivo in Home Assistant: cosa guarda, i suoi Drops e i suoi punti canale, con eventi e azioni per le tue automazioni.</strong><br>
  L’integrazione di <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, che farma i Drops, i badge e i punti canale di Twitch su quanti account vuoi.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Ultima versione"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Download di Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 o successivo"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="Licenza MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Aggiungi il repository alla tua istanza di Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>Installare</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Documentazione</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">App per Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Segnala un bug</a>
</p>

<p align="center"><sub>
  <a href="../../README.md">English</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.es.md">Español&nbsp;(España)</a> ·
  <a href="README.es-419.md">Español&nbsp;(Latinoamérica)</a> ·
  <a href="README.pt.md">Português&nbsp;(Portugal)</a> ·
  <a href="README.pt-BR.md">Português&nbsp;(Brasil)</a> ·
  <strong>Italiano</strong> ·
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
  <a href="README.ko.md">한국어</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <a href="README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="Due account su una dashboard fatta con le schede di Home Assistant"><br>
  <sub>Due account su una dashboard fatta con le schede di Home Assistant</sub>
</p>

## Di quale ho bisogno?

| App | Integrazione |
|---|---|
| Esegue Twitch Miner sulla macchina di Home Assistant. Richiede Home Assistant OS. | Mostra e controlla Twitch Miner in Home Assistant, ovunque sia in esecuzione: nell’app, in Docker, su un NAS o su un altro computer. |
| [![App Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integrazione Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Funzionano insieme: l’app esegue Twitch Miner e l’integrazione porta i suoi account nelle tue dashboard e automazioni.

## Cosa ottieni

| Funzionalità | In Home Assistant |
|---|---|
| **Un dispositivo per account** | Stato, canale guardato e la sua categoria, punti canale, campagna di Drops con i progressi, campagna successiva |
| **Drops** | Quanti sono stati riscattati oggi, sono da riscattare o aspettano un account collegato |
| **Canali e serie** | I punti dei canali più ricchi di ogni account, 5 per impostazione predefinita, e la sua serie di visione più lunga |
| **Interruttore e pulsanti** | Mettere in pausa, riprendere e aggiornare un account |
| **Eventi** | Drop riscattato, badge ottenuto, forziere bonus, raid, pronostico vinto o perso, account disconnesso…: come entità evento e come attivatori del dispositivo |
| **Azioni** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Problemi** | Un sensore per account con la causa, e una riparazione quando un account deve accedere di nuovo |
| **Twitch Miner** | Quanti account farmano, e un’entità di aggiornamento con le note di versione. L’app Twitch Miner la aggiorna Home Assistant stesso |
| **Barra laterale** | Con l’integrazione, la barra laterale mostra l’icona di Twitch Miner |

Ogni entità, evento e azione è descritto nella [documentazione di Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (in inglese).

### Esempio

Una notifica per ogni Drop riscattato. Sostituisci `notify.mobile_app_phone` con l’azione del tuo telefono.

```yaml
alias: Drop riscattato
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

## Requisiti

Home Assistant 2026.10 o successivo, e Twitch Miner 2.0.0 o successivo in esecuzione dove Home Assistant può raggiungerlo: la sua app per Home Assistant, Docker, un server o l’app desktop con **Impostazioni dell'app › Sicurezza & proxy › API locale › Raggiungibile da** su **La rete locale**.

Le schermate dell’integrazione sono in inglese e francese.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Installare

1. In **Impostazioni › Marketplace**, seleziona **Aggiungi dal collegamento** e inserisci `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. Prima di Home Assistant 2026.11, è **HACS › ⋮ › Archivi digitali personalizzati**, con il tipo **Integrazione**.
2. Apri **Twitch Miner** e installalo. Con HACS, riavvia poi Home Assistant.
3. In Twitch Miner, apri **Impostazioni dell'app › Sicurezza & proxy › API locale** e crea un token: **Sola lettura** per i sensori e gli eventi, **Controllo** per avere anche l’interruttore, i pulsanti e le azioni.
4. Nella finestra che si apre in Home Assistant, inserisci l’indirizzo di Twitch Miner e questo token. Se non se ne apre nessuna, vai in **Impostazioni › Dispositivi e servizi**, seleziona **Aggiungi integrazione**, poi **Twitch Miner**.

Senza il Marketplace, copia `custom_components/twitch_miner` dall’[ultima versione](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) nella cartella `custom_components` della tua configurazione di Home Assistant, poi riavvia Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Passare dal repository di Twitch Miner a questo

Un’integrazione installata da `SunkwiBOT/twitch-miner` continua a funzionare, ma Home Assistant ne propone un aggiornamento, e chiede un riavvio, a ogni versione di Twitch Miner. Installata da qui, lo fa solo quando cambia l’integrazione stessa.

Vengono sostituiti solo i file dell’integrazione. I tuoi dispositivi, entità, nomi, automazioni, dashboard e la cronologia restano, purché tu **non elimini Twitch Miner da Dispositivi e servizi** e non accetti **Elimina e disinstalla**.

<details>
<summary><strong>Con Home Assistant 2026.11 o successivo</strong></summary>

1. Elimina la cartella `custom_components/twitch_miner` della tua configurazione di Home Assistant, per esempio con l’app Samba share, Studio Code Server o Terminal & SSH (l’app File editor elimina solo le cartelle vuote).
2. Riavvia Home Assistant. Fino al passaggio 5, Twitch Miner risulta non caricato, le sue entità non sono disponibili e Home Assistant può segnalare le automazioni che lo usano: lascia tutto com’è.
3. In **Impostazioni › Marketplace › ⋮ › Repository personalizzate**, rimuovi `SunkwiBOT/twitch-miner`.
4. Seleziona **Aggiungi dal collegamento**, inserisci `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, poi apri **Twitch Miner** nel Marketplace e installalo. Chiudi la finestra “Add a Twitch Miner” che si apre: il tuo è ancora lì.
5. Riavvia di nuovo Home Assistant.

</details>

<details>
<summary><strong>Con HACS, prima di Home Assistant 2026.11</strong></summary>

1. In **HACS**, apri **Twitch Miner** e seleziona **⋮ › Rimuovi**. HACS segnala che l’integrazione è configurata: seleziona **Ignora**, poi **Rimuovi**.
2. In **HACS › ⋮ › Archivi digitali personalizzati**, rimuovi `SunkwiBOT/twitch-miner` e aggiungi `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, tipo **Integrazione**.
3. Apri **Twitch Miner** e seleziona **Scarica**.
4. Riavvia Home Assistant.

</details>

## Versioni

Una versione è un anno, un mese e un numero, come `2026.12.0`. Non segue quella di Twitch Miner: aggiorna ciascuno quando vuoi. Una nuova versione esce solo quando cambia l’integrazione.

## Segnalare un problema

L’integrazione è sviluppata insieme a Twitch Miner: segnala un problema o proponi una modifica nelle [sue issue](https://github.com/SunkwiBOT/twitch-miner/issues).

## Licenza

[MIT](../../LICENSE)

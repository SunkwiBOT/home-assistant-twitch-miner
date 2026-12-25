<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Logo von Twitch Miner">
</p>

<h1 align="center">Twitch Miner für Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Jedes Konto von Twitch Miner als Gerät in Home Assistant: was es schaut, seine Drops und seine Kanalpunkte, mit Ereignissen und Aktionen für Ihre Automatisierungen.</strong><br>
  Die Integration von <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, das Twitch-Drops, Abzeichen und Kanalpunkte mit so vielen Konten sammelt, wie Sie möchten.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Neueste Version"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Downloads von Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 oder neuer"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="MIT-Lizenz"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Das Repository zu Ihrer Home-Assistant-Instanz hinzufügen"></a>
</p>

<p align="center">
  <a href="#install"><strong>Installieren</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Dokumentation</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Home-Assistant-App</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Fehler melden</a>
</p>

<p align="center"><sub>
  <a href="../../README.md">English</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Deutsch</strong> ·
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
  <a href="README.ko.md">한국어</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <a href="README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="Zwei Konten auf einem Dashboard aus den eigenen Karten von Home Assistant"><br>
  <sub>Zwei Konten auf einem Dashboard aus den eigenen Karten von Home Assistant</sub>
</p>

## Was brauche ich?

| App | Integration |
|---|---|
| Führt Twitch Miner auf dem Rechner aus, auf dem Home Assistant läuft. Benötigt Home Assistant OS. | Zeigt und steuert Twitch Miner in Home Assistant, egal wo es läuft: in der App, in Docker, auf einem NAS oder auf einem anderen Rechner. |
| [![App Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integration Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Beide arbeiten zusammen: Die App führt Twitch Miner aus, und die Integration bringt seine Konten in Ihre Dashboards und Automatisierungen.

## Was Sie bekommen

| Funktion | In Home Assistant |
|---|---|
| **Ein Gerät pro Konto** | Status, geschauter Kanal und seine Kategorie, Kanalpunkte, Drop-Kampagne mit Fortschritt, nächste Kampagne |
| **Drops** | Wie viele heute abgeholt wurden, auf die Abholung warten oder auf ein verknüpftes Konto warten |
| **Kanäle und Serien** | Die Punkte der reichsten Kanäle jedes Kontos, standardmäßig 5, und seine längste Zuschauerserie |
| **Schalter und Schaltflächen** | Ein Konto pausieren, fortsetzen und aktualisieren |
| **Ereignisse** | Drop abgeholt, Abzeichen erhalten, Bonus-Truhe, Raid, Vorhersage gewonnen oder verloren, Konto abgemeldet …: als Ereignis-Entität und als Geräteauslöser |
| **Aktionen** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Probleme** | Ein Sensor pro Konto mit der Ursache und eine Reparatur, wenn sich ein Konto neu anmelden muss |
| **Twitch Miner** | Wie viele Konten sammeln, und eine Update-Entität mit den Versionshinweisen. Die App Twitch Miner wird von Home Assistant selbst aktualisiert |
| **Seitenleiste** | Mit der Integration zeigt die Seitenleiste das eigene Symbol von Twitch Miner |

Jede Entität, jedes Ereignis und jede Aktion steht in [der Dokumentation von Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (auf Englisch).

### Beispiel

Eine Benachrichtigung für jeden abgeholten Drop. Ersetzen Sie `notify.mobile_app_phone` durch die Aktion Ihres Telefons.

```yaml
alias: Drop abgeholt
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

## Voraussetzungen

Home Assistant 2026.10 oder neuer und Twitch Miner 2.0.0 oder neuer, für Home Assistant erreichbar: seine Home-Assistant-App, Docker, ein Server oder die Desktop-App mit **App-Einstellungen › Sicherheit & Proxy › Lokale API › Erreichbar von** auf **Dem lokalen Netzwerk**.

Die Bildschirme der Integration selbst sind auf Englisch und Französisch.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Installieren

1. Wählen Sie unter **Einstellungen › Marketplace** die Option **Über Link hinzufügen** und geben Sie `https://github.com/SunkwiBOT/home-assistant-twitch-miner` ein. Vor Home Assistant 2026.11 ist das **HACS › ⋮ › Benutzerdefinierte Repositories** mit dem Typ **Integration**.
2. Öffnen Sie **Twitch Miner** und installieren Sie es. Mit HACS starten Sie danach Home Assistant neu.
3. Öffnen Sie in Twitch Miner **App-Einstellungen › Sicherheit & Proxy › Lokale API** und erstellen Sie ein Token: **Nur lesen** für die Sensoren und Ereignisse, **Steuerung** zusätzlich für den Schalter, die Schaltflächen und die Aktionen.
4. Geben Sie im Fenster, das sich in Home Assistant öffnet, die Adresse von Twitch Miner und dieses Token ein. Öffnet sich keines, gehen Sie zu **Einstellungen › Geräte & Dienste**, wählen Sie **Integration hinzufügen** und dann **Twitch Miner**.

Ohne den Marketplace kopieren Sie `custom_components/twitch_miner` aus der [neuesten Version](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) in den Ordner `custom_components` Ihrer Home-Assistant-Konfiguration und starten dann Home Assistant neu.
<!-- ha-marketplace:exclude-end -->

## Vom Repository von Twitch Miner wechseln

Eine aus `SunkwiBOT/twitch-miner` installierte Integration funktioniert weiter, aber Home Assistant bietet bei jeder Version von Twitch Miner ein Update dafür an und verlangt einen Neustart. Bei einer von hier installierten Integration geschieht das nur, wenn sich die Integration selbst ändert.

Nur die Dateien der Integration werden ersetzt. Ihre Geräte, Entitäten, Namen, Automatisierungen, Dashboards und der Verlauf bleiben, solange Sie **Twitch Miner nicht aus Geräte & Dienste löschen** und **Löschen und deinstallieren** nicht bestätigen.

<details>
<summary><strong>Mit Home Assistant 2026.11 oder neuer</strong></summary>

1. Löschen Sie den Ordner `custom_components/twitch_miner` Ihrer Home-Assistant-Konfiguration, zum Beispiel mit der App Samba share, Studio Code Server oder Terminal & SSH (die App File editor löscht nur leere Ordner).
2. Starten Sie Home Assistant neu. Bis Schritt 5 erscheint Twitch Miner als nicht geladen, seine Entitäten sind nicht verfügbar, und Home Assistant meldet möglicherweise die Automatisierungen, die es verwenden: Lassen Sie alles so, wie es ist.
3. Entfernen Sie unter **Einstellungen › Marketplace › ⋮ › Benutzerdefinierte Repositorys** `SunkwiBOT/twitch-miner`.
4. Wählen Sie **Über Link hinzufügen**, geben Sie `https://github.com/SunkwiBOT/home-assistant-twitch-miner` ein, öffnen Sie dann **Twitch Miner** im Marketplace und installieren Sie es. Schließen Sie das Fenster „Add a Twitch Miner“, das sich öffnet: Ihre Integration ist noch da.
5. Starten Sie Home Assistant noch einmal neu.

</details>

<details>
<summary><strong>Mit HACS, vor Home Assistant 2026.11</strong></summary>

1. Öffnen Sie in **HACS** **Twitch Miner** und wählen Sie **⋮ › Entfernen**. HACS meldet, dass die Integration konfiguriert ist: Wählen Sie **Ignorieren** und dann **Entfernen**.
2. Entfernen Sie unter **HACS › ⋮ › Benutzerdefinierte Repositories** `SunkwiBOT/twitch-miner` und fügen Sie `https://github.com/SunkwiBOT/home-assistant-twitch-miner` hinzu, Typ **Integration**.
3. Öffnen Sie **Twitch Miner** und wählen Sie **Herunterladen**.
4. Starten Sie Home Assistant neu.

</details>

## Versionen

Eine Version besteht aus Jahr, Monat und Nummer, wie `2026.12.0`. Sie folgt nicht der von Twitch Miner: Aktualisieren Sie beide, wann Sie möchten. Eine neue Version erscheint nur, wenn sich die Integration ändert.

## Ein Problem melden

Die Integration wird zusammen mit Twitch Miner entwickelt: Melden Sie ein Problem oder schlagen Sie eine Änderung in [seinen Issues](https://github.com/SunkwiBOT/twitch-miner/issues) vor.

## Lizenz

[MIT](../../LICENSE)

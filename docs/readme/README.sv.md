<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Logotyp för Twitch Miner">
</p>

<h1 align="center">Twitch Miner för Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Varje Twitch Miner-konto som en enhet i Home Assistant: vad det tittar på, dess Drops och dess kanalpoäng, med händelser och åtgärder för dina automatiseringar.</strong><br>
  Integrationen för <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, som farmar Twitch Drops, emblem och kanalpoäng på så många konton du vill.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Senaste versionen"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Nedladdningar av Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 eller senare"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="MIT-licens"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Lägg till repot i din Home Assistant-instans"></a>
</p>

<p align="center">
  <a href="#install"><strong>Installera</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Dokumentation</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Home Assistant-app</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Rapportera en bugg</a>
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
  <strong>Svenska</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Två konton på en instrumentpanel med Home Assistants egna kort"><br>
  <sub>Två konton på en instrumentpanel med Home Assistants egna kort</sub>
</p>

## Vilken behöver jag?

| App | Integration |
|---|---|
| Kör Twitch Miner på maskinen med Home Assistant. Kräver Home Assistant OS. | Visar och styr Twitch Miner i Home Assistant, var det än körs: i appen, i Docker, på en NAS eller på en annan dator. |
| [![App Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integration Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

De fungerar tillsammans: appen kör Twitch Miner och integrationen för in dess konton i dina instrumentpaneler och automatiseringar.

## Det här får du

| Funktion | I Home Assistant |
|---|---|
| **En enhet per konto** | Status, kanalen som tittas på och dess kategori, kanalpoäng, Drop-kampanj med förlopp, nästa kampanj |
| **Drops** | Hur många som hämtats i dag, väntar på att hämtas eller väntar på ett länkat konto |
| **Kanaler och sviter** | Poängen i varje kontos rikaste kanaler, 5 som standard, och dess längsta tittarsvit |
| **Brytare och knappar** | Pausa eller återuppta ett konto och uppdatera det |
| **Händelser** | Drop hämtad, emblem erhållet, bonuskista, raid, förutsägelse vunnen eller förlorad, konto utloggat …: som händelseentitet och som enhetsutlösare |
| **Åtgärder** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Problem** | En sensor per konto med orsaken, och en reparation när ett konto måste logga in igen |
| **Twitch Miner** | Hur många konton som farmar, och en uppdateringsentitet med versionsnyheterna. Appen Twitch Miner uppdateras av Home Assistant självt |
| **Sidofält** | Med integrationen visar sidofältet Twitch Miners egen ikon |

Varje entitet, händelse och åtgärd beskrivs i [dokumentationen för Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (på engelska).

### Exempel

En avisering för varje hämtad Drop. Byt ut `notify.mobile_app_phone` mot din egen telefons åtgärd.

```yaml
alias: Drop hämtad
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

Home Assistant 2026.10 eller senare, och Twitch Miner 2.0.0 eller senare som körs där Home Assistant kan nå det: dess Home Assistant-app, Docker, en server eller skrivbordsappen med **Appinställningar › Säkerhet & proxy › Lokalt API › Nåbar från** satt till **Det lokala nätverket**.

Integrationens egna skärmar är på engelska och franska.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Installera

1. Välj **Lägg till från länk** i **Inställningar › Marketplace** och ange `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. Före Home Assistant 2026.11 är det **HACS › ⋮ › Anpassade arkiv**, med typen **Integration**.
2. Öppna **Twitch Miner** och installera. Med HACS startar du sedan om Home Assistant.
3. Öppna **Appinställningar › Säkerhet & proxy › Lokalt API** i Twitch Miner och skapa en token: **Endast läsning** för sensorerna och händelserna, **Kontroll** även för brytaren, knapparna och åtgärderna.
4. Ange adressen till Twitch Miner och denna token i fönstret som öppnas i Home Assistant. Om inget öppnas går du till **Inställningar › Enheter och tjänster**, väljer **Lägg till integration** och sedan **Twitch Miner**.

Utan Marketplace kopierar du `custom_components/twitch_miner` från den [senaste versionen](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) till mappen `custom_components` i din Home Assistant-konfiguration och startar sedan om Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Byt från repot för Twitch Miner

En integration som installerats från `SunkwiBOT/twitch-miner` fortsätter att fungera, men Home Assistant erbjuder en uppdatering av den, och ber om en omstart, vid varje version av Twitch Miner. Om den installeras härifrån sker det bara när själva integrationen ändras.

Bara integrationens filer ersätts. Dina enheter, entiteter, namn, automatiseringar, instrumentpaneler och din historik finns kvar, så länge du **inte tar bort Twitch Miner från Enheter och tjänster** och inte godkänner **Ta bort och avinstallera**.

<details>
<summary><strong>Med Home Assistant 2026.11 eller senare</strong></summary>

1. Ta bort mappen `custom_components/twitch_miner` i din Home Assistant-konfiguration, till exempel med appen Samba share, Studio Code Server eller Terminal & SSH (appen File editor tar bara bort tomma mappar).
2. Starta om Home Assistant. Fram till steg 5 visas Twitch Miner som ej laddad, dess entiteter är otillgängliga och Home Assistant kan rapportera de automatiseringar som använder den: låt allt vara kvar.
3. Ta bort `SunkwiBOT/twitch-miner` i **Inställningar › Marketplace › ⋮ › Anpassade förråd**.
4. Välj **Lägg till från länk**, ange `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, öppna sedan **Twitch Miner** i Marketplace och installera. Stäng fönstret ”Add a Twitch Miner” som öppnas: din integration finns kvar.
5. Starta om Home Assistant igen.

</details>

<details>
<summary><strong>Med HACS, före Home Assistant 2026.11</strong></summary>

1. Öppna **Twitch Miner** i **HACS** och välj **⋮ › Ta bort**. HACS säger att integrationen är konfigurerad: välj **Ignorera** och sedan **Ta bort**.
2. Ta bort `SunkwiBOT/twitch-miner` i **HACS › ⋮ › Anpassade arkiv** och lägg till `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, typ **Integration**.
3. Öppna **Twitch Miner** och välj **Ladda ner**.
4. Starta om Home Assistant.

</details>

## Versioner

En version är ett år, en månad och ett nummer, som `2026.12.0`. Den följer inte versionen av Twitch Miner: uppdatera var och en när du vill. En ny version kommer bara när integrationen ändras.

## Rapportera ett problem

Integrationen utvecklas tillsammans med Twitch Miner: rapportera ett problem eller föreslå en ändring bland [dess ärenden](https://github.com/SunkwiBOT/twitch-miner/issues).

## Licens

[MIT](../../LICENSE)

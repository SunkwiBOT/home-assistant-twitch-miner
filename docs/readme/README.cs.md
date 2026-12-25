<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Logo aplikace Twitch Miner">
</p>

<h1 align="center">Twitch Miner pro Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Každý účet Twitch Miner jako zařízení v Home Assistant: co sleduje, jeho Drops a body kanálu, s událostmi a akcemi pro vaše automatizace.</strong><br>
  Integrace pro <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, který farmí Twitch Drops, odznaky a body kanálu na kolika účtech chcete.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Nejnovější vydání"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Stažení Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 nebo novější"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="Licence MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Přidat repozitář do vaší instance Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>Instalace</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Dokumentace</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Aplikace pro Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Nahlásit chybu</a>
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
  <strong>Čeština</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Dva účty na ovládacím panelu z vestavěných karet Home Assistant"><br>
  <sub>Dva účty na ovládacím panelu z vestavěných karet Home Assistant</sub>
</p>

## Potřebuji aplikaci, nebo integraci?

| Aplikace | Integrace |
|---|---|
| Spouští Twitch Miner na zařízení s Home Assistant. Vyžaduje Home Assistant OS. | Zobrazuje Twitch Miner v Home Assistant a ovládá ho, ať běží kdekoli: v aplikaci, v Dockeru, na NAS nebo na jiném počítači. |
| [![Aplikace Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integrace Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Fungují společně: aplikace spouští Twitch Miner a integrace přidává jeho účty do vašich ovládacích panelů a automatizací.

## Co získáte

| Funkce | V Home Assistant |
|---|---|
| **Zařízení pro každý účet** | Stav, sledovaný kanál a jeho kategorie, body kanálu, kampaň Drops s průběhem, další kampaň |
| **Drops** | Kolik jich bylo dnes vyzvednuto, čeká na vyzvednutí nebo čeká na propojený účet |
| **Kanály a série** | Body nejbohatších kanálů každého účtu, ve výchozím stavu 5, a jeho nejdelší série sledování |
| **Přepínač a tlačítka** | Pozastavit účet, znovu ho spustit a aktualizovat |
| **Události** | Drop vyzvednut, odznak získán, bonusová truhla, raid, vyhraná nebo prohraná předpověď, účet odhlášen…: jako entita události a jako spouštěče zařízení |
| **Akce** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Problémy** | Senzor pro každý účet s příčinou a oprava, když se účet musí znovu přihlásit |
| **Twitch Miner** | Kolik účtů farmí, a entita aktualizace s poznámkami k vydání. Aplikaci Twitch Miner aktualizuje sám Home Assistant |
| **Postranní panel** | S integrací ukazuje postranní panel vlastní ikonu Twitch Miner |

Každá entita, událost a akce je popsána v [dokumentaci Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (v angličtině).

### Příklad

Oznámení o každém vyzvednutém Dropu. Nahraďte `notify.mobile_app_phone` akcí svého telefonu.

```yaml
alias: Drop vyzvednut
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

## Požadavky

Home Assistant 2026.10 nebo novější a Twitch Miner 2.0.0 nebo novější spuštěný tam, kde na něj Home Assistant dosáhne: jeho aplikace pro Home Assistant, Docker, server nebo desktopová aplikace s nastavením **Nastavení aplikace › Zabezpečení & proxy › Lokální API › Dostupné z** na **Místní sítě**.

Obrazovky samotné integrace jsou v angličtině a francouzštině.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Instalace

1. V **Nastavení › Marketplace** vyberte **Přidat z odkazu** a zadejte `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. Před Home Assistant 2026.11 je to **HACS › ⋮ › Vlastní repozitáře** s typem **Integrace**.
2. Otevřete **Twitch Miner** a nainstalujte jej. S HACS potom restartujte Home Assistant.
3. V Twitch Miner otevřete **Nastavení aplikace › Zabezpečení & proxy › Lokální API** a vytvořte token: **Jen ke čtení** pro senzory a události, **Ovládání** i pro přepínač, tlačítka a akce.
4. V okně, které se otevře v Home Assistant, zadejte adresu Twitch Miner a tento token. Pokud se žádné neotevře, přejděte do **Nastavení › Zařízení a služby**, vyberte **Přidat integraci** a potom **Twitch Miner**.

Bez Marketplace zkopírujte `custom_components/twitch_miner` z [nejnovějšího vydání](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) do složky `custom_components` ve své konfiguraci Home Assistant a potom Home Assistant restartujte.
<!-- ha-marketplace:exclude-end -->

## Přechod z repozitáře Twitch Miner

Integrace nainstalovaná z `SunkwiBOT/twitch-miner` funguje dál, ale Home Assistant pro ni nabízí aktualizaci a žádá o restart při každém vydání Twitch Miner. Nainstalovaná odtud to dělá, jen když se změní samotná integrace.

Nahradí se jen soubory integrace. Vaše zařízení, entity, názvy, automatizace, ovládací panely a historie zůstanou, pokud **nesmažete Twitch Miner v Zařízení a služby** ani nepotvrdíte **Smazat a odinstalovat**.

<details>
<summary><strong>S Home Assistant 2026.11 nebo novějším</strong></summary>

1. Smažte složku `custom_components/twitch_miner` ve své konfiguraci Home Assistant, například aplikací Samba share, Studio Code Server nebo Terminal & SSH (aplikace File editor maže jen prázdné složky).
2. Restartujte Home Assistant. Do kroku 5 se Twitch Miner zobrazuje jako nenačtený, jeho entity jsou nedostupné a Home Assistant může hlásit automatizace, které ho používají: nechte vše tak, jak je.
3. V **Nastavení › Marketplace › ⋮ › Vlastní repozitáře** odeberte `SunkwiBOT/twitch-miner`.
4. Vyberte **Přidat z odkazu**, zadejte `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, potom v Marketplace otevřete **Twitch Miner** a nainstalujte jej. Zavřete okno „Add a Twitch Miner“, které se otevře: váš Twitch Miner tam stále je.
5. Restartujte Home Assistant ještě jednou.

</details>

<details>
<summary><strong>S HACS, před Home Assistant 2026.11</strong></summary>

1. V **HACS** otevřete **Twitch Miner** a vyberte **⋮ › Odebrat**. HACS oznámí, že je integrace nakonfigurovaná: vyberte **Ignorovat** a potom **Odebrat**.
2. V **HACS › ⋮ › Vlastní repozitáře** odeberte `SunkwiBOT/twitch-miner` a přidejte `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, typ **Integrace**.
3. Otevřete **Twitch Miner** a vyberte **Stáhnout**.
4. Restartujte Home Assistant.

</details>

## Verze

Verze je rok, měsíc a číslo, například `2026.12.0`. Neřídí se verzí Twitch Miner: integraci i Twitch Miner aktualizujte nezávisle na sobě, kdy chcete. Nová verze vyjde, jen když se integrace změní.

## Nahlásit problém

Integrace se vyvíjí společně s Twitch Miner: nahlaste problém nebo navrhněte změnu v [jeho hlášeních](https://github.com/SunkwiBOT/twitch-miner/issues).

## Licence

[MIT](../../LICENSE)

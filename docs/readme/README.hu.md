<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="A Twitch Miner logója">
</p>

<h1 align="center">Twitch Miner a Home Assistanthoz</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Minden Twitch Miner-fiók egy eszköz a Home Assistantban: mit néz, a Dropjai és a csatornapontjai, eseményekkel és műveletekkel az automatizálásaidhoz.</strong><br>
  Integráció a <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> alkalmazáshoz, amely Twitch Dropokat, jelvényeket és csatornapontokat gyűjt annyi fiókon, amennyit csak akarsz.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Legújabb kiadás"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Twitch Miner-letöltések"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 vagy újabb"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="MIT licenc"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Add hozzá a tárolót a Home Assistant példányodhoz"></a>
</p>

<p align="center">
  <a href="#install"><strong>Telepítés</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Dokumentáció</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Home Assistant-alkalmazás</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Hiba jelentése</a>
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
  <strong>Magyar</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Két fiók egy irányítópulton, a Home Assistant saját kártyáival"><br>
  <sub>Két fiók egy irányítópulton, a Home Assistant saját kártyáival</sub>
</p>

## Melyikre van szükségem?

| Alkalmazás | Integráció |
|---|---|
| A Twitch Miner futtatása a Home Assistant gépén. Home Assistant OS szükséges hozzá. | A Twitch Miner megjelenítése és vezérlése a Home Assistantban, bárhol is fut: az alkalmazásban, Dockerben, NAS-on vagy egy másik számítógépen. |
| [![Alkalmazás Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integráció Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Együtt működnek: az alkalmazás futtatja a Twitch Miner programot, az integráció pedig elérhetővé teszi a fiókjait az irányítópultjaidon és az automatizálásaidban.

## Amit kapsz

| Funkció | A Home Assistantban |
|---|---|
| **Fiókonként egy eszköz** | Állapot, a nézett csatorna és kategóriája, csatornapontok, Drops-kampány az előrehaladásával, következő kampány |
| **Drops** | Hányat gyűjtöttél be ma, hány vár begyűjtésre, és hány vár összekapcsolt fiókra |
| **Csatornák és sorozatok** | Az egyes fiókok leggazdagabb csatornáinak pontjai, alapból 5, és a leghosszabb nézési sorozat |
| **Kapcsoló és gombok** | Fiók szüneteltetése, folytatása és frissítése |
| **Események** | Drop begyűjtve, jelvény megszerezve, bónuszláda, raid, megnyert vagy elvesztett jóslat, kijelentkezett fiók…: eseményentitásként és eszköztriggerként |
| **Műveletek** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Problémák** | Fiókonként egy érzékelő az okkal, és egy javítási jelzés, ha egy fióknak újra be kell jelentkeznie |
| **Twitch Miner** | Hány fiók gyűjt, és egy frissítési entitás a kiadási megjegyzésekkel. A Twitch Miner alkalmazást maga a Home Assistant frissíti |
| **Oldalsáv** | Az integrációval az oldalsáv a Twitch Miner saját ikonját mutatja |

Minden entitás, esemény és művelet leírása megtalálható [a Twitch Miner dokumentációjában](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (angolul).

### Példa

Értesítés minden begyűjtött Dropról. Cseréld le a `notify.mobile_app_phone` műveletet a saját telefonodéra.

```yaml
alias: Drop begyűjtve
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

## Követelmények

Home Assistant 2026.10 vagy újabb, és Twitch Miner 2.0.0 vagy újabb ott, ahol a Home Assistant eléri: a Home Assistant-alkalmazása, Docker, egy szerver, vagy az asztali alkalmazás, ha az **Alkalmazásbeállítások › Biztonság & proxy › Helyi API › Elérhető innen** értéke **A helyi hálózatról**.

Az integráció saját képernyői angolul és franciául vannak.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Telepítés

1. A **Beállítások › Marketplace** oldalon válaszd ezt: **Hozzáadás hivatkozásból**, és írd be: `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. A Home Assistant 2026.11 előtt ez a **HACS › ⋮ › Egyedi repók**, a típus **Integráció**.
2. Nyisd meg a **Twitch Miner** oldalát, és telepítsd. HACS esetén ezután indítsd újra a Home Assistantot.
3. A Twitch Miner alkalmazásban nyisd meg ezt: **Alkalmazásbeállítások › Biztonság & proxy › Helyi API**, és hozz létre egy tokent: **Csak olvasás** az érzékelőkhöz és az eseményekhez, **Vezérlés** a kapcsolóhoz, a gombokhoz és a műveletekhez is.
4. A Home Assistantban megnyíló ablakban add meg a Twitch Miner címét és ezt a tokent. Ha nem nyílik meg ablak, menj ide: **Beállítások › Eszközök és szolgáltatások**, válaszd ezt: **Integráció hozzáadása**, majd ezt: **Twitch Miner**.

Marketplace nélkül másold a `custom_components/twitch_miner` mappát a [legújabb kiadásból](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) a Home Assistant-konfigurációd `custom_components` mappájába, majd indítsd újra a Home Assistantot.
<!-- ha-marketplace:exclude-end -->

## Váltás a Twitch Miner tárolójáról

A `SunkwiBOT/twitch-miner` tárolóból telepített integráció továbbra is működik, de a Home Assistant a Twitch Miner minden kiadásakor frissítést kínál hozzá, és újraindítást kér. Innen telepítve ez csak akkor történik, ha maga az integráció változik.

Csak az integráció fájljai cserélődnek. Az eszközeid, entitásaid, neveid, automatizálásaid, irányítópultjaid és az előzmények megmaradnak, amíg **nem törlöd a Twitch Miner elemet innen: Eszközök és szolgáltatások**, és nem fogadod el ezt: **Törlés és eltávolítás**.

<details>
<summary><strong>Home Assistant 2026.11 vagy újabb esetén</strong></summary>

1. Töröld a `custom_components/twitch_miner` mappát a Home Assistant-konfigurációdból, például a Samba share, a Studio Code Server vagy a Terminal & SSH alkalmazással (a File editor alkalmazás csak üres mappákat töröl).
2. Indítsd újra a Home Assistantot. Az 5. lépésig a Twitch Miner betöltetlenként jelenik meg, az entitásai nem érhetők el, és a Home Assistant jelezheti az őt használó automatizálásokat: hagyj mindent úgy, ahogy van.
3. A **Beállítások › Marketplace › ⋮ › Egyéni tárolók** oldalon távolítsd el ezt: `SunkwiBOT/twitch-miner`.
4. Válaszd ezt: **Hozzáadás hivatkozásból**, írd be: `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, majd nyisd meg a **Twitch Miner** oldalát a Marketplace-en, és telepítsd. Zárd be a megnyíló „Add a Twitch Miner” ablakot: a tiéd még megvan.
5. Indítsd újra még egyszer a Home Assistantot.

</details>

<details>
<summary><strong>HACS-szal, a Home Assistant 2026.11 előtt</strong></summary>

1. A **HACS**-ban nyisd meg a **Twitch Miner** oldalát, és válaszd ezt: **⋮ › Eltávolítás**. A HACS jelzi, hogy az integráció be van állítva: válaszd ezt: **Mellőzés**, majd ezt: **Eltávolítás**.
2. A **HACS › ⋮ › Egyedi repók** ablakban távolítsd el ezt: `SunkwiBOT/twitch-miner`, és add hozzá ezt: `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, típus: **Integráció**.
3. Nyisd meg a **Twitch Miner** oldalát, és válaszd ezt: **Letöltés**.
4. Indítsd újra a Home Assistantot.

</details>

## Verziók

Egy verzió egy év, egy hónap és egy szám, például `2026.12.0`. Nem követi a Twitch Miner verzióját: mindegyiket akkor frissíted, amikor akarod. Új verzió csak akkor jelenik meg, ha az integráció változik.

## Probléma jelentése

Az integráció a Twitch Miner alkalmazással együtt készül: jelents problémát vagy javasolj változtatást [a hibajegyei között](https://github.com/SunkwiBOT/twitch-miner/issues).

## Licenc

[MIT](../../LICENSE)

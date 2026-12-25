<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Logo de Twitch Miner">
</p>

<h1 align="center">Twitch Miner pour Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Chaque compte Twitch Miner devient un appareil dans Home Assistant : ce qu’il regarde, ses Drops et ses points de chaîne, avec des événements et des actions pour vos automatisations.</strong><br>
  L’intégration de <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, qui farme les Drops, badges et points de chaîne Twitch sur autant de comptes que vous voulez.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Dernière version"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Téléchargements de Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 ou version ultérieure"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="Licence MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Ajouter le dépôt à votre instance Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>Installer</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Documentation</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Application Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Signaler un bug</a>
</p>

<p align="center"><sub>
  <a href="../../README.md">English</a> ·
  <strong>Français</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Deux comptes sur un tableau de bord fait avec les cartes de Home Assistant"><br>
  <sub>Deux comptes sur un tableau de bord fait avec les cartes de Home Assistant</sub>
</p>

## De laquelle ai-je besoin ?

| Application | Intégration |
|---|---|
| Fait tourner Twitch Miner sur la machine de Home Assistant. Nécessite Home Assistant OS. | Affiche et pilote Twitch Miner dans Home Assistant, où qu’il tourne : l’application, Docker, un NAS ou un autre ordinateur. |
| [![Application Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Intégration Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Elles fonctionnent ensemble : l’application fait tourner Twitch Miner, et l’intégration apporte ses comptes à vos tableaux de bord et automatisations.

## Ce que vous obtenez

| Fonctionnalité | Dans Home Assistant |
|---|---|
| **Un appareil par compte** | Statut, chaîne regardée et sa catégorie, points de chaîne, campagne de Drops avec sa progression, campagne suivante |
| **Drops** | Combien ont été récupérés aujourd’hui, sont à récupérer ou attendent un compte lié |
| **Chaînes et séries** | Les points des chaînes les plus riches de chaque compte, 5 par défaut, et sa plus longue série de visionnage |
| **Interrupteur et boutons** | Mettre un compte en pause, le reprendre et l’actualiser |
| **Événements** | Drop récupéré, badge obtenu, coffre bonus, raid, prédiction gagnée ou perdue, compte déconnecté… : une entité événement et des déclencheurs d’appareil |
| **Actions** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Problèmes** | Un capteur par compte avec la cause, et une réparation lorsqu’un compte doit se reconnecter |
| **Twitch Miner** | Le nombre de comptes qui farment, et une entité de mise à jour avec les notes de version. L’application Twitch Miner, elle, est mise à jour par Home Assistant |
| **Barre latérale** | Avec l’intégration, la barre latérale affiche l’icône de Twitch Miner |

Chaque entité, événement et action est décrit dans [la documentation de Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (en anglais).

### Exemple

Une notification pour chaque Drop récupéré. Remplacez `notify.mobile_app_phone` par l’action de votre téléphone.

```yaml
alias: Drop récupéré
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

## Prérequis

Home Assistant 2026.10 ou version ultérieure, et Twitch Miner 2.0.0 ou version ultérieure, lancé là où Home Assistant peut le joindre : son application Home Assistant, Docker, un serveur, ou l’application de bureau avec **Paramètres de l’app › Sécurité & proxy › API locale › Joignable depuis** sur **Le réseau local**.

Les écrans de l’intégration sont en anglais et en français.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Installer

1. Dans **Paramètres › Marketplace**, sélectionnez **Ajouter grâce à un lien** et saisissez `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. Avant Home Assistant 2026.11, c’est **HACS › ⋮ › Dépôts personnalisés**, avec le type **Intégration**.
2. Ouvrez **Twitch Miner** et installez-le. Avec HACS, redémarrez ensuite Home Assistant.
3. Dans Twitch Miner, ouvrez **Paramètres de l’app › Sécurité & proxy › API locale** et créez un token : **Lecture seule** pour les capteurs et les événements, **Contrôle** pour avoir aussi l’interrupteur, les boutons et les actions.
4. Dans la fenêtre qui s’ouvre dans Home Assistant, saisissez l’adresse de Twitch Miner et ce token. Si aucune ne s’ouvre, allez dans **Paramètres › Appareils et services**, sélectionnez **Ajouter une intégration**, puis **Twitch Miner**.

Sans le Marketplace, copiez `custom_components/twitch_miner` depuis la [dernière version](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) dans le dossier `custom_components` de votre configuration Home Assistant, puis redémarrez Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Passer du dépôt de Twitch Miner à celui-ci

Une intégration installée depuis `SunkwiBOT/twitch-miner` continue de fonctionner, mais Home Assistant en propose une mise à jour, et demande un redémarrage, à chaque version de Twitch Miner. Si elle est installée depuis ce dépôt, il ne le fait que lorsque l’intégration elle-même change.

Seuls les fichiers de l’intégration sont remplacés. Vos appareils, entités, noms, automatisations, tableaux de bord et historique restent, tant que vous **ne supprimez pas Twitch Miner dans Appareils et services** et que vous n’acceptez pas **Supprimer et désinstaller**.

<details>
<summary><strong>Avec Home Assistant 2026.11 ou version ultérieure</strong></summary>

1. Supprimez le dossier `custom_components/twitch_miner` de votre configuration Home Assistant, par exemple avec l’application Samba share, Studio Code Server ou Terminal & SSH (l’application File editor ne supprime que les dossiers vides).
2. Redémarrez Home Assistant. Jusqu’à l’étape 5, Twitch Miner apparaît comme non chargé, ses entités sont indisponibles, et Home Assistant peut signaler les automatisations qui l’utilisent : laissez tout en place.
3. Dans **Paramètres › Marketplace › ⋮ › Dépôts personnalisés**, retirez `SunkwiBOT/twitch-miner`.
4. Sélectionnez **Ajouter grâce à un lien**, saisissez `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, puis ouvrez **Twitch Miner** dans le Marketplace et installez-le. Fermez la fenêtre « Ajouter un Twitch Miner » qui s’ouvre : le vôtre est toujours là.
5. Redémarrez encore Home Assistant.

</details>

<details>
<summary><strong>Avec HACS, avant Home Assistant 2026.11</strong></summary>

1. Dans **HACS**, ouvrez **Twitch Miner** et sélectionnez **⋮ › Désinstaller**. HACS signale que l’intégration est configurée : sélectionnez **Ignorer**, puis **Désinstaller**.
2. Dans **HACS › ⋮ › Dépôts personnalisés**, retirez `SunkwiBOT/twitch-miner` et ajoutez `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, type **Intégration**.
3. Ouvrez **Twitch Miner** et sélectionnez **Télécharger**.
4. Redémarrez Home Assistant.

</details>

## Versions

Une version est une année, un mois et un numéro, comme `2026.12.0`. Elle ne suit pas celle de Twitch Miner : mettez à jour chacun lorsque vous voulez. Une nouvelle version ne sort que lorsque l’intégration change.

## Signaler un problème

L’intégration est développée avec Twitch Miner : signalez un problème ou proposez une idée dans [ses tickets](https://github.com/SunkwiBOT/twitch-miner/issues).

## Licence

[MIT](../../LICENSE)

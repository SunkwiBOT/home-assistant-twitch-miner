<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Λογότυπο του Twitch Miner">
</p>

<h1 align="center">Twitch Miner για το Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Κάθε λογαριασμός του Twitch Miner ως συσκευή στο Home Assistant: τι παρακολουθεί, τα Drops και οι πόντοι καναλιού του, με συμβάντα και ενέργειες για τους αυτοματισμούς σας.</strong><br>
  Η ενσωμάτωση του <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, που μαζεύει Twitch Drops, σήματα και πόντους καναλιού σε όσους λογαριασμούς θέλετε.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Τελευταία έκδοση"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Λήψεις του Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 ή νεότερο"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="Άδεια MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Προσθήκη του αποθετηρίου στην εγκατάστασή σας Home Assistant"></a>
</p>

<p align="center">
  <a href="#install"><strong>Εγκατάσταση</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Τεκμηρίωση</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Εφαρμογή Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Αναφορά σφάλματος</a>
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
  <strong>Ελληνικά</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Δύο λογαριασμοί σε έναν πίνακα ελέγχου με τις κάρτες του Home Assistant"><br>
  <sub>Δύο λογαριασμοί σε έναν πίνακα ελέγχου με τις κάρτες του Home Assistant</sub>
</p>

## Ποιο χρειάζομαι;

| Εφαρμογή | Ενσωμάτωση |
|---|---|
| Εκτελεί το Twitch Miner στο μηχάνημα του Home Assistant. Απαιτεί Home Assistant OS. | Δείχνει και ελέγχει το Twitch Miner στο Home Assistant, όπου κι αν εκτελείται: στην εφαρμογή, στο Docker, σε NAS ή σε άλλον υπολογιστή. |
| [![Εφαρμογή Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Ενσωμάτωση Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Λειτουργούν μαζί: η εφαρμογή εκτελεί το Twitch Miner και η ενσωμάτωση φέρνει τους λογαριασμούς του στους πίνακες ελέγχου και στους αυτοματισμούς σας.

## Τι σας προσφέρει

| Λειτουργία | Στο Home Assistant |
|---|---|
| **Μία συσκευή ανά λογαριασμό** | Κατάσταση, κανάλι που παρακολουθείται και η κατηγορία του, πόντοι καναλιού, καμπάνια Drops με την πρόοδό της, επόμενη καμπάνια |
| **Drops** | Πόσα παραλήφθηκαν σήμερα, περιμένουν παραλαβή ή περιμένουν συνδεδεμένο λογαριασμό |
| **Κανάλια και σερί** | Οι πόντοι των πλουσιότερων καναλιών κάθε λογαριασμού, 5 από προεπιλογή, και το μεγαλύτερο σερί παρακολούθησής του |
| **Διακόπτης και κουμπιά** | Παύση, συνέχιση και ανανέωση ενός λογαριασμού |
| **Συμβάντα** | Παραλαβή Drop, απόκτηση σήματος, μπόνους σεντούκι, raid, κερδισμένη ή χαμένη πρόβλεψη, αποσύνδεση λογαριασμού…: ως οντότητα συμβάντος και ως εναύσματα συσκευής |
| **Ενέργειες** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Προβλήματα** | Ένας αισθητήρας ανά λογαριασμό με την αιτία, και μια επιδιόρθωση όταν ένας λογαριασμός πρέπει να συνδεθεί ξανά |
| **Twitch Miner** | Πόσοι λογαριασμοί μαζεύουν, και μια οντότητα ενημέρωσης με τις σημειώσεις έκδοσης. Την εφαρμογή Twitch Miner την ενημερώνει το ίδιο το Home Assistant |
| **Πλαϊνή στήλη** | Με την ενσωμάτωση, η πλαϊνή στήλη δείχνει το εικονίδιο του ίδιου του Twitch Miner |

Κάθε οντότητα, συμβάν και ενέργεια περιγράφεται στην [τεκμηρίωση του Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (στα αγγλικά).

### Παράδειγμα

Μια ειδοποίηση για κάθε Drop που παραλαμβάνεται. Αντικαταστήστε το `notify.mobile_app_phone` με την ενέργεια του δικού σας τηλεφώνου.

```yaml
alias: Παραλαβή Drop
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

## Απαιτήσεις

Home Assistant 2026.10 ή νεότερο, και Twitch Miner 2.0.0 ή νεότερο που εκτελείται εκεί όπου το Home Assistant μπορεί να το φτάσει: η εφαρμογή του για το Home Assistant, Docker, ένας διακομιστής ή η εφαρμογή υπολογιστή με την επιλογή **Το τοπικό δίκτυο** στο **Ρυθμίσεις εφαρμογής › Ασφάλεια & proxy › Τοπικό API › Προσβάσιμο από**.

Οι οθόνες της ίδιας της ενσωμάτωσης είναι στα αγγλικά και στα γαλλικά.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Εγκατάσταση

1. Στο **Ρυθμίσεις › Marketplace**, επιλέξτε **Προσθήκη από σύνδεσμο** και πληκτρολογήστε `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. Πριν από το Home Assistant 2026.11, αυτό είναι το **HACS › ⋮ › Προσαρμοσμένα αποθετήρια**, με τύπο **Ενσωμάτωση**.
2. Ανοίξτε το **Twitch Miner** και εγκαταστήστε το. Με το HACS, κάντε έπειτα επανεκκίνηση του Home Assistant.
3. Στο Twitch Miner, ανοίξτε **Ρυθμίσεις εφαρμογής › Ασφάλεια & proxy › Τοπικό API** και δημιουργήστε ένα token: **Μόνο ανάγνωση** για τους αισθητήρες και τα συμβάντα, **Έλεγχος** και για τον διακόπτη, τα κουμπιά και τις ενέργειες.
4. Στο παράθυρο που ανοίγει στο Home Assistant, πληκτρολογήστε τη διεύθυνση του Twitch Miner και αυτό το token. Αν δεν ανοίξει κανένα, πηγαίνετε στο **Ρυθμίσεις › Συσκευές & υπηρεσίες**, επιλέξτε **Προσθήκη ενσωμάτωσης** και μετά **Twitch Miner**.

Χωρίς το Marketplace, αντιγράψτε το `custom_components/twitch_miner` από την [τελευταία έκδοση](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) στον φάκελο `custom_components` της διαμόρφωσης του Home Assistant και κάντε επανεκκίνηση του Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Αλλαγή από το αποθετήριο του Twitch Miner

Μια ενσωμάτωση που εγκαταστάθηκε από το `SunkwiBOT/twitch-miner` συνεχίζει να λειτουργεί, αλλά το Home Assistant προτείνει ενημέρωσή της, και ζητά επανεκκίνηση, σε κάθε έκδοση του Twitch Miner. Αν εγκατασταθεί από εδώ, το κάνει μόνο όταν αλλάζει η ίδια η ενσωμάτωση.

Αντικαθίστανται μόνο τα αρχεία της ενσωμάτωσης. Οι συσκευές, οι οντότητες, τα ονόματα, οι αυτοματισμοί, οι πίνακες ελέγχου και το ιστορικό σας μένουν, αρκεί να **μη διαγράψετε το Twitch Miner από το Συσκευές & υπηρεσίες** και να μη δεχτείτε το **Διαγραφή και απεγκατάσταση**.

<details>
<summary><strong>Με το Home Assistant 2026.11 ή νεότερο</strong></summary>

1. Διαγράψτε τον φάκελο `custom_components/twitch_miner` από τη διαμόρφωση του Home Assistant, για παράδειγμα με την εφαρμογή Samba share, Studio Code Server ή Terminal & SSH (η εφαρμογή File editor διαγράφει μόνο άδειους φακέλους).
2. Κάντε επανεκκίνηση του Home Assistant. Μέχρι το βήμα 5, το Twitch Miner εμφανίζεται ως μη φορτωμένο, οι οντότητές του δεν είναι διαθέσιμες και το Home Assistant ίσως αναφέρει τους αυτοματισμούς που το χρησιμοποιούν: αφήστε τα όλα όπως είναι.
3. Στο **Ρυθμίσεις › Marketplace › ⋮ › Προσαρμοσμένα αποθετήρια**, αφαιρέστε το `SunkwiBOT/twitch-miner`.
4. Επιλέξτε **Προσθήκη από σύνδεσμο**, πληκτρολογήστε `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, μετά ανοίξτε το **Twitch Miner** στο Marketplace και εγκαταστήστε το. Κλείστε το παράθυρο «Add a Twitch Miner» που ανοίγει: το δικό σας είναι ακόμα εκεί.
5. Κάντε ξανά επανεκκίνηση του Home Assistant.

</details>

<details>
<summary><strong>Με το HACS, πριν από το Home Assistant 2026.11</strong></summary>

1. Στο **HACS**, ανοίξτε το **Twitch Miner** και επιλέξτε **⋮ › Αφαίρεση**. Το HACS λέει ότι η ενσωμάτωση έχει διαμορφωθεί: επιλέξτε **Παράβλεψη** και μετά **Αφαίρεση**.
2. Στο **HACS › ⋮ › Προσαρμοσμένα αποθετήρια**, αφαιρέστε το `SunkwiBOT/twitch-miner` και προσθέστε το `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, με τύπο **Ενσωμάτωση**.
3. Ανοίξτε το **Twitch Miner** και επιλέξτε **Λήψη**.
4. Κάντε επανεκκίνηση του Home Assistant.

</details>

## Εκδόσεις

Μια έκδοση είναι ένα έτος, ένας μήνας και ένας αριθμός, όπως `2026.12.0`. Δεν ακολουθεί την έκδοση του Twitch Miner: ενημερώστε το καθένα όποτε θέλετε. Νέα έκδοση βγαίνει μόνο όταν αλλάζει η ενσωμάτωση.

## Αναφορά προβλήματος

Η ενσωμάτωση αναπτύσσεται μαζί με το Twitch Miner: αναφέρετε ένα πρόβλημα ή προτείνετε μια αλλαγή στα [δικά του issues](https://github.com/SunkwiBOT/twitch-miner/issues).

## Άδεια χρήσης

[MIT](../../LICENSE)

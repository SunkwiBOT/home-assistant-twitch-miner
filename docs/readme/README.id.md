<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Logo Twitch Miner">
</p>

<h1 align="center">Twitch Miner untuk Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Setiap akun Twitch Miner menjadi perangkat di Home Assistant: apa yang ditontonnya, Drops dan poin channel-nya, dengan peristiwa dan aksi untuk otomasi Anda.</strong><br>
  Integrasi <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a>, yang mem-farm Twitch Drops, lencana, dan poin channel di sebanyak apa pun akun yang Anda mau.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Rilis terbaru"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Unduhan Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 atau yang lebih baru"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="Lisensi MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Tambahkan repositori ke instance Home Assistant Anda"></a>
</p>

<p align="center">
  <a href="#install"><strong>Pemasangan</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Dokumentasi</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Aplikasi Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Laporkan bug</a>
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
  <a href="README.fi.md">Suomi</a> ·
  <a href="README.zh-Hans.md">简体中文</a> ·
  <a href="README.zh-Hant.md">繁體中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.th.md">ไทย</a> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <strong>Bahasa&nbsp;Indonesia</strong>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="Dua akun di dasbor yang dibuat dengan kartu bawaan Home Assistant"><br>
  <sub>Dua akun di dasbor yang dibuat dengan kartu bawaan Home Assistant</sub>
</p>

## Mana yang saya perlukan?

| Aplikasi | Integrasi |
|---|---|
| Menjalankan Twitch Miner di mesin Home Assistant. Memerlukan Home Assistant OS. | Menampilkan dan mengontrol Twitch Miner di Home Assistant, di mana pun ia berjalan: di aplikasi, Docker, NAS, atau komputer lain. |
| [![Aplikasi Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Integrasi Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Keduanya bekerja bersama: aplikasi menjalankan Twitch Miner, dan integrasi membawa akun-akunnya ke dasbor dan otomasi Anda.

## Yang Anda dapatkan

| Fitur | Di Home Assistant |
|---|---|
| **Satu perangkat per akun** | Status, channel yang ditonton dan kategorinya, poin channel, kampanye Drops beserta progresnya, kampanye berikutnya |
| **Drops** | Berapa yang diklaim hari ini, menunggu diklaim, atau menunggu akun ditautkan |
| **Channel dan streak** | Poin dari channel terkaya setiap akun, 5 secara default, dan watch streak terpanjangnya |
| **Sakelar dan tombol** | Menjeda, melanjutkan, dan memuat ulang akun |
| **Peristiwa** | Drops diklaim, lencana diperoleh, peti bonus, raid, prediksi menang atau kalah, akun keluar…: sebagai entitas peristiwa dan sebagai pemicu perangkat |
| **Aksi** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Masalah** | Satu sensor per akun dengan penyebabnya, dan perbaikan saat akun harus masuk lagi |
| **Twitch Miner** | Berapa akun yang sedang farming, dan entitas pembaruan dengan catatan rilis. Aplikasi Twitch Miner diperbarui oleh Home Assistant sendiri |
| **Bilah samping** | Dengan integrasinya, bilah samping menampilkan ikon Twitch Miner sendiri |

Setiap entitas, peristiwa, dan aksi dijelaskan dalam [dokumentasi Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (dalam bahasa Inggris).

### Contoh

Notifikasi untuk setiap Drop yang diklaim. Ganti `notify.mobile_app_phone` dengan aksi ponsel Anda.

```yaml
alias: Drops diklaim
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

## Persyaratan

Home Assistant 2026.10 atau yang lebih baru, dan Twitch Miner 2.0.0 atau yang lebih baru yang berjalan di tempat yang dapat dijangkau Home Assistant: aplikasi Home Assistant-nya, Docker, server, atau aplikasi desktop dengan **Pengaturan aplikasi › Keamanan & proxy › API lokal › Dapat dijangkau dari** disetel ke **Jaringan lokal**.

Layar integrasinya sendiri tersedia dalam bahasa Inggris dan Prancis.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Pemasangan

1. Di **Pengaturan › Marketplace**, pilih **Tambahkan dari tautan** lalu masukkan `https://github.com/SunkwiBOT/home-assistant-twitch-miner`. Sebelum Home Assistant 2026.11, ini ada di **HACS › ⋮ › Repositori khusus**, dengan jenis **Integrasi**.
2. Buka **Twitch Miner** lalu pasang. Dengan HACS, setelah itu mulai ulang Home Assistant.
3. Di Twitch Miner, buka **Pengaturan aplikasi › Keamanan & proxy › API lokal** lalu buat token: **Hanya baca** untuk sensor dan peristiwa, **Kontrol** untuk sakelar, tombol, dan aksi juga.
4. Di jendela yang terbuka di Home Assistant, masukkan alamat Twitch Miner dan token ini. Jika tidak ada yang terbuka, buka **Pengaturan › Perangkat & layanan**, pilih **Tambahkan integrasi**, lalu **Twitch Miner**.

Tanpa Marketplace, salin `custom_components/twitch_miner` dari [rilis terbaru](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) ke folder `custom_components` di konfigurasi Home Assistant Anda, lalu mulai ulang Home Assistant.
<!-- ha-marketplace:exclude-end -->

## Beralih dari repositori Twitch Miner

Integrasi yang dipasang dari `SunkwiBOT/twitch-miner` tetap berfungsi, tetapi Home Assistant menawarkan pembaruannya, dan meminta mulai ulang, pada setiap rilis Twitch Miner. Jika dipasang dari sini, itu hanya terjadi saat integrasinya sendiri berubah.

Hanya berkas integrasi yang diganti. Perangkat, entitas, nama, otomasi, dasbor, dan riwayat Anda tetap ada, selama Anda **tidak menghapus Twitch Miner dari Perangkat & layanan** dan tidak menerima **Hapus dan copot instalasi**.

<details>
<summary><strong>Dengan Home Assistant 2026.11 atau yang lebih baru</strong></summary>

1. Hapus folder `custom_components/twitch_miner` di konfigurasi Home Assistant Anda, misalnya dengan aplikasi Samba share, Studio Code Server, atau Terminal & SSH (aplikasi File editor hanya menghapus folder kosong).
2. Mulai ulang Home Assistant. Sampai langkah 5, Twitch Miner ditampilkan sebagai belum dimuat, entitasnya tidak tersedia, dan Home Assistant mungkin melaporkan otomasi yang menggunakannya: biarkan semuanya apa adanya.
3. Di **Pengaturan › Marketplace › ⋮ › Repositori khusus**, hapus `SunkwiBOT/twitch-miner`.
4. Pilih **Tambahkan dari tautan**, masukkan `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, lalu buka **Twitch Miner** di Marketplace dan pasang. Tutup jendela “Add a Twitch Miner” yang terbuka: milik Anda masih ada.
5. Mulai ulang Home Assistant sekali lagi.

</details>

<details>
<summary><strong>Dengan HACS, sebelum Home Assistant 2026.11</strong></summary>

1. Di **HACS**, buka **Twitch Miner** lalu pilih **⋮ › Hapus**. HACS memberi tahu bahwa integrasi sudah dikonfigurasi: pilih **Abaikan**, lalu **Hapus**.
2. Di **HACS › ⋮ › Repositori khusus**, hapus `SunkwiBOT/twitch-miner` dan tambahkan `https://github.com/SunkwiBOT/home-assistant-twitch-miner`, jenis **Integrasi**.
3. Buka **Twitch Miner** lalu pilih **Unduh**.
4. Mulai ulang Home Assistant.

</details>

## Versi

Versi terdiri dari tahun, bulan, dan nomor, seperti `2026.12.0`. Versi ini tidak mengikuti versi Twitch Miner: perbarui masing-masing kapan pun Anda mau. Versi baru hanya terbit saat integrasinya berubah.

## Laporkan masalah

Integrasi ini dikembangkan bersama Twitch Miner: laporkan masalah atau usulkan perubahan di [issue-nya](https://github.com/SunkwiBOT/twitch-miner/issues).

## Lisensi

[MIT](../../LICENSE)

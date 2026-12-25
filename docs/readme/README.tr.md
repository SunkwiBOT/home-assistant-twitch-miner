<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="Twitch Miner logosu">
</p>

<h1 align="center">Home Assistant için Twitch Miner</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>Her Twitch Miner hesabı Home Assistant'ta bir cihaz olur: ne izlediği, Drops'ları ve kanal puanları, otomasyonlarınız için olaylar ve eylemlerle birlikte.</strong><br>
  Twitch Drops, rozet ve kanal puanlarını istediğiniz kadar hesapta toplayan <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> uygulamasının entegrasyonu.
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="Son sürüm"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="Twitch Miner indirmeleri"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 veya üzeri"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="MIT lisansı"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="Depoyu Home Assistant örneğinize ekleyin"></a>
</p>

<p align="center">
  <a href="#install"><strong>Kurulum</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">Belgeler</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">Home Assistant uygulaması</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">Hata bildir</a>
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
  <strong>Türkçe</strong> ·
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
  <img src="../../docs/media/dashboard.avif" alt="Home Assistant'ın kendi kartlarıyla yapılmış bir panelde iki hesap"><br>
  <sub>Home Assistant'ın kendi kartlarıyla yapılmış bir panelde iki hesap</sub>
</p>

## Hangisine ihtiyacım var?

| Uygulama | Entegrasyon |
|---|---|
| Twitch Miner programını Home Assistant'ın çalıştığı makinede çalıştırır. Home Assistant OS gerektirir. | Twitch Miner programını, nerede çalışırsa çalışsın (uygulama, Docker, NAS veya başka bir bilgisayar), Home Assistant'ta gösterir ve denetler. |
| [![Uygulama Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![Entegrasyon Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

Birlikte çalışırlar: uygulama Twitch Miner programını çalıştırır, entegrasyon da hesaplarını panellerinize ve otomasyonlarınıza getirir.

## Neler sunar

| Özellik | Home Assistant'ta |
|---|---|
| **Her hesap için bir cihaz** | Durum, izlenen kanal ve kategorisi, kanal puanları, ilerlemesiyle Drops kampanyası, sıradaki kampanya |
| **Drops** | Bugün kaç tanesinin alındığı, kaçının alınmayı veya bağlı bir hesabı beklediği |
| **Kanallar ve seriler** | Her hesabın en zengin kanallarının puanları, varsayılan olarak 5, ve en uzun izleme serisi |
| **Anahtar ve düğmeler** | Bir hesabı duraklatma, devam ettirme ve yenileme |
| **Olaylar** | Drop alındı, rozet kazanıldı, bonus sandığı, baskın, tahmin kazanıldı veya kaybedildi, hesaptan çıkış yapıldı…: olay varlığı ve cihaz tetikleyicileri olarak |
| **Eylemler** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **Sorunlar** | Her hesap için nedenini gösteren bir sensör ve bir hesabın yeniden giriş yapması gerektiğinde bir onarım |
| **Twitch Miner** | Kaç hesabın topladığı ve sürüm notlarıyla bir güncelleme varlığı. Twitch Miner uygulamasını Home Assistant'ın kendisi günceller |
| **Kenar çubuğu** | Entegrasyonla birlikte kenar çubuğu Twitch Miner'ın kendi simgesini gösterir |

Her varlık, olay ve eylem [Twitch Miner belgelerinde](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) açıklanır (İngilizce).

### Örnek

Alınan her Drop için bir bildirim. `notify.mobile_app_phone` yerine kendi telefonunuzun eylemini yazın.

```yaml
alias: Drop alındı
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

## Gereksinimler

Home Assistant 2026.10 veya üzeri ve Home Assistant'ın erişebildiği bir yerde Twitch Miner 2.0.0 veya üzeri: Home Assistant uygulaması, Docker, bir sunucu ya da **Uygulama ayarları › Güvenlik & proxy › Yerel API › Erişilebilir** ayarı **Yerel ağdan** olan masaüstü uygulaması.

Entegrasyonun kendi ekranları İngilizce ve Fransızcadır.

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>Kurulum

1. **Ayarlar › Marketplace** bölümünde **Bağlantıdan ekle** seçeneğini seçin ve `https://github.com/SunkwiBOT/home-assistant-twitch-miner` girin. Home Assistant 2026.11 öncesinde bu, **Integration** türüyle **HACS › ⋮ › Custom repositories** bölümüdür.
2. **Twitch Miner** sayfasını açıp kurun. HACS kullanıyorsanız ardından Home Assistant'ı yeniden başlatın.
3. Twitch Miner içinde **Uygulama ayarları › Güvenlik & proxy › Yerel API** bölümünü açın ve bir token oluşturun: sensörler ve olaylar için **Salt okunur**, anahtar, düğmeler ve eylemler için de **Kontrol**.
4. Home Assistant'ta açılan pencereye Twitch Miner adresini ve bu token'ı girin. Pencere açılmazsa **Ayarlar › Cihazlar ve hizmetler** bölümüne gidin, **Entegrasyon ekle** seçeneğini, ardından **Twitch Miner** öğesini seçin.

Marketplace olmadan, `custom_components/twitch_miner` klasörünü [en son sürümden](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) Home Assistant yapılandırmanızın `custom_components` klasörüne kopyalayın, ardından Home Assistant'ı yeniden başlatın.
<!-- ha-marketplace:exclude-end -->

## Twitch Miner deposundan geçiş

`SunkwiBOT/twitch-miner` deposundan kurulan bir entegrasyon çalışmaya devam eder, ancak Home Assistant her Twitch Miner sürümünde onun için bir güncelleme sunar ve yeniden başlatma ister. Buradan kurulduğunda bunu yalnızca entegrasyonun kendisi değiştiğinde yapar.

Yalnızca entegrasyonun dosyaları değiştirilir. **Twitch Miner öğesini Cihazlar ve hizmetler bölümünden silmediğiniz** ve **Sil ve kaldır** seçeneğini kabul etmediğiniz sürece cihazlarınız, varlıklarınız, adlarınız, otomasyonlarınız, panelleriniz ve geçmişiniz kalır.

<details>
<summary><strong>Home Assistant 2026.11 veya üzeri ile</strong></summary>

1. Home Assistant yapılandırmanızdaki `custom_components/twitch_miner` klasörünü silin, örneğin Samba share, Studio Code Server veya Terminal & SSH uygulamasıyla (File editor uygulaması yalnızca boş klasörleri siler).
2. Home Assistant'ı yeniden başlatın. 5. adıma kadar Twitch Miner yüklenmemiş görünür, varlıkları kullanılamaz ve Home Assistant onu kullanan otomasyonları bildirebilir: hepsini olduğu gibi bırakın.
3. **Ayarlar › Marketplace › ⋮ › Özel depolar** bölümünde `SunkwiBOT/twitch-miner` deposunu kaldırın.
4. **Bağlantıdan ekle** seçeneğini seçin, `https://github.com/SunkwiBOT/home-assistant-twitch-miner` girin, ardından Marketplace'te **Twitch Miner** sayfasını açıp kurun. Açılan “Add a Twitch Miner” penceresini kapatın: sizin entegrasyonunuz hâlâ yerinde.
5. Home Assistant'ı bir kez daha yeniden başlatın.

</details>

<details>
<summary><strong>Home Assistant 2026.11 öncesinde HACS ile</strong></summary>

1. **HACS** içinde **Twitch Miner** sayfasını açın ve **⋮ › Remove** seçeneğini seçin. HACS, entegrasyonun yapılandırılmış olduğunu söyler: **Ignore**, ardından **Remove** seçeneğini seçin.
2. **HACS › ⋮ › Custom repositories** bölümünde `SunkwiBOT/twitch-miner` deposunu kaldırın ve `https://github.com/SunkwiBOT/home-assistant-twitch-miner` adresini **Integration** türüyle ekleyin.
3. **Twitch Miner** sayfasını açın ve **Download** seçeneğini seçin.
4. Home Assistant'ı yeniden başlatın.

</details>

## Sürümler

Bir sürüm, `2026.12.0` gibi bir yıl, bir ay ve bir numaradır. Twitch Miner sürümünü izlemez: her birini istediğiniz zaman güncelleyin. Yeni sürüm yalnızca entegrasyon değiştiğinde çıkar.

## Sorun bildir

Entegrasyon Twitch Miner ile birlikte geliştirilir: [uygulamanın sorun kayıtlarında](https://github.com/SunkwiBOT/twitch-miner/issues) bir sorun bildirin veya bir değişiklik önerin.

## Lisans

[MIT](../../LICENSE)

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <img src="../../custom_components/twitch_miner/brand/icon@2x.png" width="112" height="112" alt="โลโก้ Twitch Miner">
</p>

<h1 align="center">Twitch Miner สำหรับ Home Assistant</h1>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <strong>แต่ละบัญชีของ Twitch Miner กลายเป็นอุปกรณ์หนึ่งเครื่องใน Home Assistant แสดงสิ่งที่กำลังรับชม Drops และแต้มช่อง พร้อมเหตุการณ์และแอ็กชันสำหรับระบบอัตโนมัติของคุณ</strong><br>
  การผสานรวมของ <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> ซึ่งฟาร์ม Twitch Drops ยศ และแต้มช่องได้กี่บัญชีก็ได้ตามต้องการ
</p>

<!-- ha-marketplace:exclude-start -->
<p align="center">
  <a href="https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest"><img src="https://img.shields.io/github/v/release/SunkwiBOT/home-assistant-twitch-miner?label=release&color=9146FF" alt="รุ่นล่าสุด"></a>
  <a href="https://github.com/SunkwiBOT/twitch-miner/releases"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fttv-alerts.com%2Fminer-downloads.json&label=Twitch%20Miner%20downloads" alt="ยอดดาวน์โหลด Twitch Miner"></a>
  <a href="https://www.home-assistant.io"><img src="https://img.shields.io/badge/Home%20Assistant-2026.10%2B-9146FF?logo=homeassistant&logoColor=white" alt="Home Assistant 2026.10 หรือใหม่กว่า"></a>
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/license-MIT-9146FF" alt="สัญญาอนุญาต MIT"></a>
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration"><img src="https://my.home-assistant.io/badges/marketplace_repository.svg" alt="เพิ่มที่เก็บโค้ดนี้เข้า Home Assistant ของคุณ"></a>
</p>

<p align="center">
  <a href="#install"><strong>ติดตั้ง</strong></a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/wiki/home-assistant.md">เอกสารประกอบ</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner">Twitch Miner</a> •
  <a href="https://github.com/SunkwiBOT/home-assistant-apps/tree/main/twitch-miner">แอป Home Assistant</a> •
  <a href="https://github.com/SunkwiBOT/twitch-miner/issues/new">รายงานบั๊ก</a>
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
  <strong>ไทย</strong> ·
  <a href="README.vi.md">Tiếng&nbsp;Việt</a> ·
  <a href="README.id.md">Bahasa&nbsp;Indonesia</a>
</sub></p>
<!-- ha-marketplace:exclude-end -->

<p align="center">
  <img src="../../docs/media/dashboard.avif" alt="สองบัญชีบนแดชบอร์ดที่สร้างด้วยการ์ดของ Home Assistant เอง"><br>
  <sub>สองบัญชีบนแดชบอร์ดที่สร้างด้วยการ์ดของ Home Assistant เอง</sub>
</p>

## ฉันต้องใช้อันไหน

| แอป | การผสานรวม |
|---|---|
| เรียกใช้ Twitch Miner บนเครื่องที่ติดตั้ง Home Assistant ต้องใช้ Home Assistant OS | แสดงและควบคุม Twitch Miner ใน Home Assistant ไม่ว่าจะทำงานอยู่ที่ใด ทั้งในแอป, Docker, NAS หรือคอมพิวเตอร์เครื่องอื่น |
| [![แอป Twitch Miner](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FSunkwiBOT%2Fhome-assistant-apps) | [![การผสานรวม Twitch Miner](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=SunkwiBOT&repository=home-assistant-twitch-miner&category=integration) |

ใช้ร่วมกันได้ แอปเรียกใช้ Twitch Miner ส่วนการผสานรวมนำบัญชีมาไว้ในแดชบอร์ดและระบบอัตโนมัติของคุณ

## สิ่งที่คุณจะได้

| ฟีเจอร์ | ใน Home Assistant |
|---|---|
| **อุปกรณ์หนึ่งเครื่องต่อบัญชี** | สถานะ ช่องที่รับชมและหมวดหมู่ แต้มช่อง แคมเปญ Drops พร้อมความคืบหน้า และแคมเปญถัดไป |
| **Drops** | จำนวนที่เคลมแล้ววันนี้ ที่รอเคลม และที่รอเชื่อมบัญชี |
| **ช่องและการรับชมต่อเนื่อง** | แต้มของช่องที่มีแต้มมากที่สุดในแต่ละบัญชี (ค่าเริ่มต้น 5 ช่อง) และการรับชมต่อเนื่องที่ยาวที่สุด |
| **สวิตช์และปุ่ม** | หยุดบัญชีชั่วคราว ทำต่อ และรีเฟรช |
| **เหตุการณ์** | เคลม Drops แล้ว ได้รับยศ หีบโบนัส บุกช่อง ทายผลชนะหรือแพ้ บัญชีออกจากระบบ และอื่น ๆ ในรูปแบบเอนทิตีเหตุการณ์และทริกเกอร์ของอุปกรณ์ |
| **แอ็กชัน** | `twitch_miner.pause_account`, `twitch_miner.resume_account`, `twitch_miner.refresh_account`, `twitch_miner.claim_drop` |
| **ปัญหา** | เซนเซอร์หนึ่งตัวต่อบัญชีพร้อมสาเหตุ และรายการซ่อมแซมเมื่อบัญชีต้องลงชื่อเข้าใช้ใหม่ |
| **Twitch Miner** | จำนวนบัญชีที่กำลังฟาร์ม และเอนทิตีอัปเดตพร้อมบันทึกประจำรุ่น ส่วนแอป Twitch Miner นั้น Home Assistant จะอัปเดตเอง |
| **แถบด้านข้าง** | เมื่อตั้งค่าการผสานรวมแล้ว แถบด้านข้างจะแสดงไอคอนของ Twitch Miner เอง |

เอนทิตี เหตุการณ์ และแอ็กชันทั้งหมดอธิบายไว้ใน[เอกสารของ Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/blob/main/docs/HOME-ASSISTANT.md) (ภาษาอังกฤษ)

### ตัวอย่าง

แจ้งเตือนทุกครั้งที่เคลม Drops ให้เปลี่ยน `notify.mobile_app_phone` เป็นแอ็กชันของโทรศัพท์คุณ

```yaml
alias: เคลม Drops แล้ว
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

## สิ่งที่ต้องมี

Home Assistant 2026.10 หรือใหม่กว่า และ Twitch Miner 2.0.0 หรือใหม่กว่าที่ทำงานอยู่ในที่ที่ Home Assistant เข้าถึงได้ ได้แก่ แอปของ Twitch Miner ใน Home Assistant, Docker, เซิร์ฟเวอร์ หรือแอปเดสก์ท็อปที่ตั้งค่า **การตั้งค่าแอป › ความปลอดภัยและพร็อกซี › API ภายใน › เข้าถึงได้จาก** เป็น **เครือข่ายภายใน**

หน้าจอของการผสานรวมเองมีภาษาอังกฤษและภาษาฝรั่งเศส

<!-- ha-marketplace:exclude-start -->
## <a name="install"></a>ติดตั้ง

1. ใน **การตั้งค่า › Marketplace** ให้เลือก **Add from link** แล้วป้อน `https://github.com/SunkwiBOT/home-assistant-twitch-miner` ส่วน Home Assistant รุ่นก่อน 2026.11 ให้ใช้ **HACS › ⋮ › Custom repositories** โดยเลือกประเภท **Integration**
2. เปิด **Twitch Miner** แล้วติดตั้ง หากใช้ HACS ให้รีสตาร์ต Home Assistant หลังจากนั้น
3. ใน Twitch Miner ให้เปิด **การตั้งค่าแอป › ความปลอดภัยและพร็อกซี › API ภายใน** แล้วสร้างโทเค็น เลือก **อ่านอย่างเดียว** สำหรับเซนเซอร์และเหตุการณ์ หรือ **ควบคุม** เพื่อใช้สวิตช์ ปุ่ม และแอ็กชันด้วย
4. ในหน้าต่างที่เปิดขึ้นใน Home Assistant ให้ป้อนที่อยู่ของ Twitch Miner และโทเค็นนี้ หากไม่มีหน้าต่างเปิดขึ้น ให้ไปที่ **การตั้งค่า › Devices & services** เลือก **Add integration** แล้วเลือก **Twitch Miner**

หากไม่ใช้ Marketplace ให้คัดลอก `custom_components/twitch_miner` จาก[รุ่นล่าสุด](https://github.com/SunkwiBOT/home-assistant-twitch-miner/releases/latest) ไปยังโฟลเดอร์ `custom_components` ในโฟลเดอร์การกำหนดค่า Home Assistant ของคุณ แล้วรีสตาร์ต Home Assistant
<!-- ha-marketplace:exclude-end -->

## เปลี่ยนจากที่เก็บของ Twitch Miner

การผสานรวมที่ติดตั้งจาก `SunkwiBOT/twitch-miner` ยังทำงานต่อได้ แต่ Home Assistant จะเสนอให้อัปเดตและขอให้รีสตาร์ตทุกครั้งที่ Twitch Miner ออกรุ่นใหม่ หากติดตั้งจากที่นี่ จะเกิดขึ้นเฉพาะเมื่อตัวการผสานรวมเปลี่ยนแปลงเท่านั้น

จะแทนที่เฉพาะไฟล์ของการผสานรวม อุปกรณ์ เอนทิตี ชื่อ ระบบอัตโนมัติ แดชบอร์ด และประวัติของคุณยังอยู่ ตราบใดที่คุณ**ไม่ลบ Twitch Miner ออกจาก Devices & services** และไม่ยอมรับ **Delete and uninstall**

<details>
<summary><strong>สำหรับ Home Assistant 2026.11 หรือใหม่กว่า</strong></summary>

1. ลบโฟลเดอร์ `custom_components/twitch_miner` ในโฟลเดอร์การกำหนดค่า Home Assistant ของคุณ เช่น ด้วยแอป Samba share, Studio Code Server หรือ Terminal & SSH (แอป File editor ลบได้เฉพาะโฟลเดอร์ว่าง)
2. รีสตาร์ต Home Assistant หลังจากนั้นไปจนถึงขั้นตอนที่ 5 Twitch Miner จะแสดงว่ายังไม่ได้โหลด เอนทิตีจะใช้งานไม่ได้ และ Home Assistant อาจแจ้งเกี่ยวกับระบบอัตโนมัติที่ใช้ Twitch Miner ให้ปล่อยทุกอย่างไว้ตามเดิม
3. ใน **การตั้งค่า › Marketplace › ⋮ › Custom repositories** ให้นำ `SunkwiBOT/twitch-miner` ออก
4. เลือก **Add from link** ป้อน `https://github.com/SunkwiBOT/home-assistant-twitch-miner` จากนั้นเปิด **Twitch Miner** ใน Marketplace แล้วติดตั้ง ปิดหน้าต่าง “Add a Twitch Miner” ที่เปิดขึ้น ของเดิมของคุณยังอยู่
5. รีสตาร์ต Home Assistant อีกครั้ง

</details>

<details>
<summary><strong>สำหรับ HACS ก่อน Home Assistant 2026.11</strong></summary>

1. ใน **HACS** ให้เปิด **Twitch Miner** แล้วเลือก **⋮ › Remove** HACS จะแจ้งว่าการผสานรวมถูกตั้งค่าไว้ ให้เลือก **Ignore** แล้วเลือก **Remove**
2. ใน **HACS › ⋮ › Custom repositories** ให้นำ `SunkwiBOT/twitch-miner` ออก แล้วเพิ่ม `https://github.com/SunkwiBOT/home-assistant-twitch-miner` ประเภท **Integration**
3. เปิด **Twitch Miner** แล้วเลือก **Download**
4. รีสตาร์ต Home Assistant

</details>

## เวอร์ชัน

เวอร์ชันประกอบด้วยปี เดือน และหมายเลข เช่น `2026.12.0` โดยไม่อิงตามเวอร์ชันของ Twitch Miner คุณจึงอัปเดตแต่ละอย่างเมื่อใดก็ได้ เวอร์ชันใหม่จะออกเฉพาะเมื่อการผสานรวมเปลี่ยนแปลงเท่านั้น

## รายงานปัญหา

การผสานรวมนี้พัฒนาไปพร้อมกับ Twitch Miner รายงานปัญหาหรือเสนอการเปลี่ยนแปลงได้ใน [issues ของ Twitch Miner](https://github.com/SunkwiBOT/twitch-miner/issues)

## สัญญาอนุญาต

[MIT](../../LICENSE)

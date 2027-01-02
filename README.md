# 📡 WSK — ساب تفکیک‌شده بر اساس کشور از روی WhiteDNS

سورس اصلی: https://github.com/iampedii/whitedns-sub (`mihomo.yaml` + `base64.txt`)
که ساب داخلی برنامه https://github.com/WhiteDNS/WhiteVPN هست.

این ریپو هر ۱ ساعت با گیت‌هاب اکشن ⏰ (`update.yml`) از ساب اصلی می‌خونه
و برای هر کشور یه ساب جدا می‌سازه، تا بشه تو برنامه‌های دیگه (v2rayNG، NekoBox، Clash، Streisand...)
هر کشور رو جدا وارد کرد — چیزی که WhiteVPN داخل خودش داره ولی بقیه برنامه‌ها ندارن.

## 🧭 فهرست

- [📂 فرمت‌ها](#formats)
- [🌐 سایت (کپی راحت لینک‌ها)](#site)
- [🔗 لینک مستقیم ساب‌ها](#direct)
- [🌍 لیست کشورها](#countries)
- [⚙️ اجرای دستی](#manual)
- [🙏 تشکر از سازنده اصلی](#thanks)

<a id="formats"></a>
## 📂 فرمت‌ها (برای هر کشور `CC`)

| فرمت | فایل | به چه دردی می‌خوره |
|---|---|---|
| 🟣 mihomo proxies-only | `subs/mihomo/mihomo-CC.yaml` | WhiteVPN، Mihomo، Clash (مثل فایل اصلی) |
| 🟠 clash کامل | `subs/clash/clash-CC.yaml` | Clash/Mihomo/Streisand — با proxy-group آماده |
| 🔵 base64 | `subs/base64/base64-CC.txt` | v2rayNG، NekoBox، FoXray (فرمت استاندارد ساب) |
| ⚪ raw | `subs/raw/raw-CC.txt` | لینک‌ها به صورت متنی، برای کپی دستی |

<a id="site"></a>
## 🌐 سایت (کپی راحت لینک‌ها)

به‌جای گشتن توی ریدمی، از سایت استفاده کن — جستجوی کشور، تب ۴ فرمت، دکمه کپی، فارسی/انگلیسی 👇

**https://chiakorh.github.io/WSK/**

<a id="direct"></a>
## 🔗 لینک مستقیم همه ساب‌ها

لینک mihomo کشور موردنظرت رو کپی کن و به‌عنوان Subscription توی برنامت اضافه کن 👇 بقیه فرمت‌ها (clash / base64 / raw) توی باکس‌های بازشونده پایین هستن 📦

<!-- DIRECT-LINKS-START -->
**🇦🇪 AE (`AE`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-AE.yaml
```

**🇦🇷 AR (`AR`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-AR.yaml
```

**🇦🇹 اتریش (`AT`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-AT.yaml
```

**🇦🇺 استرالیا (`AU`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-AU.yaml
```

**🇧🇩 BD (`BD`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-BD.yaml
```

**🇧🇪 BE (`BE`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-BE.yaml
```

**🇧🇬 BG (`BG`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-BG.yaml
```

**🇧🇷 برزیل (`BR`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-BR.yaml
```

**🇨🇦 کانادا (`CA`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-CA.yaml
```

**🇨🇭 CH (`CH`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-CH.yaml
```

**🇨🇱 CL (`CL`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-CL.yaml
```

**🇨🇴 CO (`CO`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-CO.yaml
```

**🇨🇿 CZ (`CZ`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-CZ.yaml
```

**🇩🇪 آلمان (`DE`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-DE.yaml
```

**🇩🇰 دانمارک (`DK`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-DK.yaml
```

**🇪🇪 EE (`EE`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-EE.yaml
```

**🇪🇬 EG (`EG`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-EG.yaml
```

**🇪🇸 اسپانیا (`ES`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-ES.yaml
```

**🇫🇮 فنلاند (`FI`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-FI.yaml
```

**🇫🇷 فرانسه (`FR`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-FR.yaml
```

**🇬🇧 انگلیس (`GB`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-GB.yaml
```

**🇬🇷 یونان (`GR`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-GR.yaml
```

**🇭🇷 HR (`HR`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-HR.yaml
```

**🇭🇺 HU (`HU`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-HU.yaml
```

**🇮🇩 ID (`ID`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-ID.yaml
```

**🇮🇪 ایرلند (`IE`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-IE.yaml
```

**🇮🇱 IL (`IL`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-IL.yaml
```

**🇮🇳 IN (`IN`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-IN.yaml
```

**🇮🇸 IS (`IS`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-IS.yaml
```

**🇮🇹 ایتالیا (`IT`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-IT.yaml
```

**🇯🇵 ژاپن (`JP`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-JP.yaml
```

**🇰🇭 KH (`KH`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-KH.yaml
```

**🇰🇷 کره جنوبی (`KR`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-KR.yaml
```

**🇰🇿 قزاقستان (`KZ`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-KZ.yaml
```

**🇱🇰 LK (`LK`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-LK.yaml
```

**🇱🇹 لیتوانی (`LT`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-LT.yaml
```

**🇱🇺 LU (`LU`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-LU.yaml
```

**🇱🇻 لتونی (`LV`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-LV.yaml
```

**🇲🇰 MK (`MK`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-MK.yaml
```

**🇲🇽 MX (`MX`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-MX.yaml
```

**🇲🇾 مالزی (`MY`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-MY.yaml
```

**🇳🇬 NG (`NG`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-NG.yaml
```

**🇳🇱 هلند (`NL`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-NL.yaml
```

**🇳🇴 NO (`NO`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-NO.yaml
```

**🇳🇵 NP (`NP`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-NP.yaml
```

**🇳🇿 NZ (`NZ`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-NZ.yaml
```

**❓ سایر (`OT`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-OT.yaml
```

**🇵🇪 PE (`PE`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-PE.yaml
```

**🇵🇭 PH (`PH`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-PH.yaml
```

**🇵🇱 لهستان (`PL`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-PL.yaml
```

**🇷🇴 رومانی (`RO`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-RO.yaml
```

**🇷🇸 RS (`RS`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-RS.yaml
```

**🇷🇺 روسیه (`RU`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-RU.yaml
```

**🇸🇪 سوئد (`SE`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-SE.yaml
```

**🇸🇬 سنگاپور (`SG`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-SG.yaml
```

**🇹🇭 TH (`TH`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-TH.yaml
```

**🇹🇯 TJ (`TJ`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-TJ.yaml
```

**🇹🇲 TM (`TM`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-TM.yaml
```

**🇹🇷 TR (`TR`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-TR.yaml
```

**🇹🇼 تایوان (`TW`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-TW.yaml
```

**🇺🇦 UA (`UA`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-UA.yaml
```

**🇺🇸 آمریکا (`US`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-US.yaml
```

**🇿🇦 آفریقای جنوبی (`ZA`)**

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/mihomo/mihomo-ZA.yaml
```

<details>
<summary>🟠 لینک‌های clash کامل (63 کشور)</summary>

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-AE.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-AR.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-AT.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-AU.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-BD.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-BE.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-BG.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-BR.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-CA.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-CH.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-CL.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-CO.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-CZ.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-DE.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-DK.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-EE.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-EG.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-ES.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-FI.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-FR.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-GB.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-GR.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-HR.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-HU.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-ID.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-IE.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-IL.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-IN.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-IS.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-IT.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-JP.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-KH.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-KR.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-KZ.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-LK.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-LT.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-LU.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-LV.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-MK.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-MX.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-MY.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-NG.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-NL.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-NO.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-NP.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-NZ.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-OT.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-PE.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-PH.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-PL.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-RO.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-RS.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-RU.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-SE.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-SG.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-TH.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-TJ.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-TM.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-TR.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-TW.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-UA.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-US.yaml
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/clash/clash-ZA.yaml
```

</details>

<details>
<summary>🔵 لینک‌های base64 (62 کشور)</summary>

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-AE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-AR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-AT.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-AU.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-BD.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-BE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-BG.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-BR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-CA.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-CH.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-CL.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-CO.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-CZ.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-DE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-DK.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-EE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-EG.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-ES.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-FI.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-FR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-GB.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-GR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-HR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-HU.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-ID.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-IE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-IL.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-IN.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-IS.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-IT.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-JP.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-KH.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-KR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-KZ.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-LK.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-LT.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-LU.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-LV.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-MX.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-MY.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-NG.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-NL.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-NO.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-NP.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-NZ.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-OT.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-PE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-PH.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-PL.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-RO.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-RS.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-RU.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-SE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-SG.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-TH.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-TJ.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-TM.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-TR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-TW.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-UA.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-US.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/base64/base64-ZA.txt
```

</details>

<details>
<summary>⚪ لینک‌های raw (62 کشور)</summary>

```
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-AE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-AR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-AT.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-AU.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-BD.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-BE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-BG.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-BR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-CA.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-CH.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-CL.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-CO.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-CZ.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-DE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-DK.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-EE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-EG.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-ES.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-FI.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-FR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-GB.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-GR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-HR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-HU.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-ID.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-IE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-IL.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-IN.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-IS.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-IT.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-JP.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-KH.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-KR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-KZ.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-LK.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-LT.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-LU.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-LV.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-MX.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-MY.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-NG.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-NL.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-NO.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-NP.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-NZ.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-OT.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-PE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-PH.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-PL.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-RO.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-RS.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-RU.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-SE.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-SG.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-TH.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-TJ.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-TM.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-TR.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-TW.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-UA.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-US.txt
https://raw.githubusercontent.com/ChiakoRh/WSK/main/subs/raw/raw-ZA.txt
```

</details>
<!-- DIRECT-LINKS-END -->

<a id="countries"></a>
## 🌍 لیست کشورها (خودکار آپدیت میشه)

<!-- COUNTRY-TABLE-START -->
| 🏳️ | کشور | mihomo (WhiteVPN/Clash) | clash کامل | base64 (v2rayNG) | raw | پروکسی / لینک |
|---|---|---|---|---|---|---|
| 🇦🇪 | `AE` | [mihomo-AE.yaml](subs/mihomo/mihomo-AE.yaml) | [clash-AE.yaml](subs/clash/clash-AE.yaml) | [base64-AE.txt](subs/base64/base64-AE.txt) | [raw-AE.txt](subs/raw/raw-AE.txt) | 1 / 1 |
| 🇦🇷 | `AR` | [mihomo-AR.yaml](subs/mihomo/mihomo-AR.yaml) | [clash-AR.yaml](subs/clash/clash-AR.yaml) | [base64-AR.txt](subs/base64/base64-AR.txt) | [raw-AR.txt](subs/raw/raw-AR.txt) | 1 / 1 |
| 🇦🇹 | `AT` | [mihomo-AT.yaml](subs/mihomo/mihomo-AT.yaml) | [clash-AT.yaml](subs/clash/clash-AT.yaml) | [base64-AT.txt](subs/base64/base64-AT.txt) | [raw-AT.txt](subs/raw/raw-AT.txt) | 21 / 14 |
| 🇦🇺 | `AU` | [mihomo-AU.yaml](subs/mihomo/mihomo-AU.yaml) | [clash-AU.yaml](subs/clash/clash-AU.yaml) | [base64-AU.txt](subs/base64/base64-AU.txt) | [raw-AU.txt](subs/raw/raw-AU.txt) | 6 / 2 |
| 🇧🇩 | `BD` | [mihomo-BD.yaml](subs/mihomo/mihomo-BD.yaml) | [clash-BD.yaml](subs/clash/clash-BD.yaml) | [base64-BD.txt](subs/base64/base64-BD.txt) | [raw-BD.txt](subs/raw/raw-BD.txt) | 6 / 3 |
| 🇧🇪 | `BE` | [mihomo-BE.yaml](subs/mihomo/mihomo-BE.yaml) | [clash-BE.yaml](subs/clash/clash-BE.yaml) | [base64-BE.txt](subs/base64/base64-BE.txt) | [raw-BE.txt](subs/raw/raw-BE.txt) | 56 / 32 |
| 🇧🇬 | `BG` | [mihomo-BG.yaml](subs/mihomo/mihomo-BG.yaml) | [clash-BG.yaml](subs/clash/clash-BG.yaml) | [base64-BG.txt](subs/base64/base64-BG.txt) | [raw-BG.txt](subs/raw/raw-BG.txt) | 7 / 3 |
| 🇧🇷 | `BR` | [mihomo-BR.yaml](subs/mihomo/mihomo-BR.yaml) | [clash-BR.yaml](subs/clash/clash-BR.yaml) | [base64-BR.txt](subs/base64/base64-BR.txt) | [raw-BR.txt](subs/raw/raw-BR.txt) | 21 / 7 |
| 🇨🇦 | `CA` | [mihomo-CA.yaml](subs/mihomo/mihomo-CA.yaml) | [clash-CA.yaml](subs/clash/clash-CA.yaml) | [base64-CA.txt](subs/base64/base64-CA.txt) | [raw-CA.txt](subs/raw/raw-CA.txt) | 36 / 17 |
| 🇨🇭 | `CH` | [mihomo-CH.yaml](subs/mihomo/mihomo-CH.yaml) | [clash-CH.yaml](subs/clash/clash-CH.yaml) | [base64-CH.txt](subs/base64/base64-CH.txt) | [raw-CH.txt](subs/raw/raw-CH.txt) | 65 / 44 |
| 🇨🇱 | `CL` | [mihomo-CL.yaml](subs/mihomo/mihomo-CL.yaml) | [clash-CL.yaml](subs/clash/clash-CL.yaml) | [base64-CL.txt](subs/base64/base64-CL.txt) | [raw-CL.txt](subs/raw/raw-CL.txt) | 2 / 1 |
| 🇨🇴 | `CO` | [mihomo-CO.yaml](subs/mihomo/mihomo-CO.yaml) | [clash-CO.yaml](subs/clash/clash-CO.yaml) | [base64-CO.txt](subs/base64/base64-CO.txt) | [raw-CO.txt](subs/raw/raw-CO.txt) | 2 / 2 |
| 🇨🇿 | `CZ` | [mihomo-CZ.yaml](subs/mihomo/mihomo-CZ.yaml) | [clash-CZ.yaml](subs/clash/clash-CZ.yaml) | [base64-CZ.txt](subs/base64/base64-CZ.txt) | [raw-CZ.txt](subs/raw/raw-CZ.txt) | 1 / 1 |
| 🇩🇪 | `DE` | [mihomo-DE.yaml](subs/mihomo/mihomo-DE.yaml) | [clash-DE.yaml](subs/clash/clash-DE.yaml) | [base64-DE.txt](subs/base64/base64-DE.txt) | [raw-DE.txt](subs/raw/raw-DE.txt) | 147 / 83 |
| 🇩🇰 | `DK` | [mihomo-DK.yaml](subs/mihomo/mihomo-DK.yaml) | [clash-DK.yaml](subs/clash/clash-DK.yaml) | [base64-DK.txt](subs/base64/base64-DK.txt) | [raw-DK.txt](subs/raw/raw-DK.txt) | 4 / 2 |
| 🇪🇪 | `EE` | [mihomo-EE.yaml](subs/mihomo/mihomo-EE.yaml) | [clash-EE.yaml](subs/clash/clash-EE.yaml) | [base64-EE.txt](subs/base64/base64-EE.txt) | [raw-EE.txt](subs/raw/raw-EE.txt) | 2 / 2 |
| 🇪🇬 | `EG` | [mihomo-EG.yaml](subs/mihomo/mihomo-EG.yaml) | [clash-EG.yaml](subs/clash/clash-EG.yaml) | [base64-EG.txt](subs/base64/base64-EG.txt) | [raw-EG.txt](subs/raw/raw-EG.txt) | 3 / 1 |
| 🇪🇸 | `ES` | [mihomo-ES.yaml](subs/mihomo/mihomo-ES.yaml) | [clash-ES.yaml](subs/clash/clash-ES.yaml) | [base64-ES.txt](subs/base64/base64-ES.txt) | [raw-ES.txt](subs/raw/raw-ES.txt) | 21 / 12 |
| 🇫🇮 | `FI` | [mihomo-FI.yaml](subs/mihomo/mihomo-FI.yaml) | [clash-FI.yaml](subs/clash/clash-FI.yaml) | [base64-FI.txt](subs/base64/base64-FI.txt) | [raw-FI.txt](subs/raw/raw-FI.txt) | 5 / 3 |
| 🇫🇷 | `FR` | [mihomo-FR.yaml](subs/mihomo/mihomo-FR.yaml) | [clash-FR.yaml](subs/clash/clash-FR.yaml) | [base64-FR.txt](subs/base64/base64-FR.txt) | [raw-FR.txt](subs/raw/raw-FR.txt) | 52 / 39 |
| 🇬🇧 | `GB` | [mihomo-GB.yaml](subs/mihomo/mihomo-GB.yaml) | [clash-GB.yaml](subs/clash/clash-GB.yaml) | [base64-GB.txt](subs/base64/base64-GB.txt) | [raw-GB.txt](subs/raw/raw-GB.txt) | 28 / 24 |
| 🇬🇷 | `GR` | [mihomo-GR.yaml](subs/mihomo/mihomo-GR.yaml) | [clash-GR.yaml](subs/clash/clash-GR.yaml) | [base64-GR.txt](subs/base64/base64-GR.txt) | [raw-GR.txt](subs/raw/raw-GR.txt) | 5 / 2 |
| 🇭🇷 | `HR` | [mihomo-HR.yaml](subs/mihomo/mihomo-HR.yaml) | [clash-HR.yaml](subs/clash/clash-HR.yaml) | [base64-HR.txt](subs/base64/base64-HR.txt) | [raw-HR.txt](subs/raw/raw-HR.txt) | 4 / 2 |
| 🇭🇺 | `HU` | [mihomo-HU.yaml](subs/mihomo/mihomo-HU.yaml) | [clash-HU.yaml](subs/clash/clash-HU.yaml) | [base64-HU.txt](subs/base64/base64-HU.txt) | [raw-HU.txt](subs/raw/raw-HU.txt) | 2 / 1 |
| 🇮🇩 | `ID` | [mihomo-ID.yaml](subs/mihomo/mihomo-ID.yaml) | [clash-ID.yaml](subs/clash/clash-ID.yaml) | [base64-ID.txt](subs/base64/base64-ID.txt) | [raw-ID.txt](subs/raw/raw-ID.txt) | 5 / 2 |
| 🇮🇪 | `IE` | [mihomo-IE.yaml](subs/mihomo/mihomo-IE.yaml) | [clash-IE.yaml](subs/clash/clash-IE.yaml) | [base64-IE.txt](subs/base64/base64-IE.txt) | [raw-IE.txt](subs/raw/raw-IE.txt) | 2 / 2 |
| 🇮🇱 | `IL` | [mihomo-IL.yaml](subs/mihomo/mihomo-IL.yaml) | [clash-IL.yaml](subs/clash/clash-IL.yaml) | [base64-IL.txt](subs/base64/base64-IL.txt) | [raw-IL.txt](subs/raw/raw-IL.txt) | 9 / 7 |
| 🇮🇳 | `IN` | [mihomo-IN.yaml](subs/mihomo/mihomo-IN.yaml) | [clash-IN.yaml](subs/clash/clash-IN.yaml) | [base64-IN.txt](subs/base64/base64-IN.txt) | [raw-IN.txt](subs/raw/raw-IN.txt) | 9 / 5 |
| 🇮🇸 | `IS` | [mihomo-IS.yaml](subs/mihomo/mihomo-IS.yaml) | [clash-IS.yaml](subs/clash/clash-IS.yaml) | [base64-IS.txt](subs/base64/base64-IS.txt) | [raw-IS.txt](subs/raw/raw-IS.txt) | 4 / 2 |
| 🇮🇹 | `IT` | [mihomo-IT.yaml](subs/mihomo/mihomo-IT.yaml) | [clash-IT.yaml](subs/clash/clash-IT.yaml) | [base64-IT.txt](subs/base64/base64-IT.txt) | [raw-IT.txt](subs/raw/raw-IT.txt) | 41 / 27 |
| 🇯🇵 | `JP` | [mihomo-JP.yaml](subs/mihomo/mihomo-JP.yaml) | [clash-JP.yaml](subs/clash/clash-JP.yaml) | [base64-JP.txt](subs/base64/base64-JP.txt) | [raw-JP.txt](subs/raw/raw-JP.txt) | 44 / 37 |
| 🇰🇭 | `KH` | [mihomo-KH.yaml](subs/mihomo/mihomo-KH.yaml) | [clash-KH.yaml](subs/clash/clash-KH.yaml) | [base64-KH.txt](subs/base64/base64-KH.txt) | [raw-KH.txt](subs/raw/raw-KH.txt) | 3 / 2 |
| 🇰🇷 | `KR` | [mihomo-KR.yaml](subs/mihomo/mihomo-KR.yaml) | [clash-KR.yaml](subs/clash/clash-KR.yaml) | [base64-KR.txt](subs/base64/base64-KR.txt) | [raw-KR.txt](subs/raw/raw-KR.txt) | 28 / 13 |
| 🇰🇿 | `KZ` | [mihomo-KZ.yaml](subs/mihomo/mihomo-KZ.yaml) | [clash-KZ.yaml](subs/clash/clash-KZ.yaml) | [base64-KZ.txt](subs/base64/base64-KZ.txt) | [raw-KZ.txt](subs/raw/raw-KZ.txt) | 3 / 2 |
| 🇱🇰 | `LK` | [mihomo-LK.yaml](subs/mihomo/mihomo-LK.yaml) | [clash-LK.yaml](subs/clash/clash-LK.yaml) | [base64-LK.txt](subs/base64/base64-LK.txt) | [raw-LK.txt](subs/raw/raw-LK.txt) | 6 / 3 |
| 🇱🇹 | `LT` | [mihomo-LT.yaml](subs/mihomo/mihomo-LT.yaml) | [clash-LT.yaml](subs/clash/clash-LT.yaml) | [base64-LT.txt](subs/base64/base64-LT.txt) | [raw-LT.txt](subs/raw/raw-LT.txt) | 5 / 3 |
| 🇱🇺 | `LU` | [mihomo-LU.yaml](subs/mihomo/mihomo-LU.yaml) | [clash-LU.yaml](subs/clash/clash-LU.yaml) | [base64-LU.txt](subs/base64/base64-LU.txt) | [raw-LU.txt](subs/raw/raw-LU.txt) | 3 / 2 |
| 🇱🇻 | `LV` | [mihomo-LV.yaml](subs/mihomo/mihomo-LV.yaml) | [clash-LV.yaml](subs/clash/clash-LV.yaml) | [base64-LV.txt](subs/base64/base64-LV.txt) | [raw-LV.txt](subs/raw/raw-LV.txt) | 3 / 2 |
| 🇲🇰 | `MK` | [mihomo-MK.yaml](subs/mihomo/mihomo-MK.yaml) | [clash-MK.yaml](subs/clash/clash-MK.yaml) | — (فقط mihomo) | — | 1 / 0 |
| 🇲🇽 | `MX` | [mihomo-MX.yaml](subs/mihomo/mihomo-MX.yaml) | [clash-MX.yaml](subs/clash/clash-MX.yaml) | [base64-MX.txt](subs/base64/base64-MX.txt) | [raw-MX.txt](subs/raw/raw-MX.txt) | 17 / 8 |
| 🇲🇾 | `MY` | [mihomo-MY.yaml](subs/mihomo/mihomo-MY.yaml) | [clash-MY.yaml](subs/clash/clash-MY.yaml) | [base64-MY.txt](subs/base64/base64-MY.txt) | [raw-MY.txt](subs/raw/raw-MY.txt) | 3 / 1 |
| 🇳🇬 | `NG` | [mihomo-NG.yaml](subs/mihomo/mihomo-NG.yaml) | [clash-NG.yaml](subs/clash/clash-NG.yaml) | [base64-NG.txt](subs/base64/base64-NG.txt) | [raw-NG.txt](subs/raw/raw-NG.txt) | 6 / 3 |
| 🇳🇱 | `NL` | [mihomo-NL.yaml](subs/mihomo/mihomo-NL.yaml) | [clash-NL.yaml](subs/clash/clash-NL.yaml) | [base64-NL.txt](subs/base64/base64-NL.txt) | [raw-NL.txt](subs/raw/raw-NL.txt) | 27 / 20 |
| 🇳🇴 | `NO` | [mihomo-NO.yaml](subs/mihomo/mihomo-NO.yaml) | [clash-NO.yaml](subs/clash/clash-NO.yaml) | [base64-NO.txt](subs/base64/base64-NO.txt) | [raw-NO.txt](subs/raw/raw-NO.txt) | 4 / 2 |
| 🇳🇵 | `NP` | [mihomo-NP.yaml](subs/mihomo/mihomo-NP.yaml) | [clash-NP.yaml](subs/clash/clash-NP.yaml) | [base64-NP.txt](subs/base64/base64-NP.txt) | [raw-NP.txt](subs/raw/raw-NP.txt) | 2 / 2 |
| 🇳🇿 | `NZ` | [mihomo-NZ.yaml](subs/mihomo/mihomo-NZ.yaml) | [clash-NZ.yaml](subs/clash/clash-NZ.yaml) | [base64-NZ.txt](subs/base64/base64-NZ.txt) | [raw-NZ.txt](subs/raw/raw-NZ.txt) | 8 / 4 |
| ❓ | `OT` | [mihomo-OT.yaml](subs/mihomo/mihomo-OT.yaml) | [clash-OT.yaml](subs/clash/clash-OT.yaml) | [base64-OT.txt](subs/base64/base64-OT.txt) | [raw-OT.txt](subs/raw/raw-OT.txt) | 2 / 550 |
| 🇵🇪 | `PE` | [mihomo-PE.yaml](subs/mihomo/mihomo-PE.yaml) | [clash-PE.yaml](subs/clash/clash-PE.yaml) | [base64-PE.txt](subs/base64/base64-PE.txt) | [raw-PE.txt](subs/raw/raw-PE.txt) | 2 / 2 |
| 🇵🇭 | `PH` | [mihomo-PH.yaml](subs/mihomo/mihomo-PH.yaml) | [clash-PH.yaml](subs/clash/clash-PH.yaml) | [base64-PH.txt](subs/base64/base64-PH.txt) | [raw-PH.txt](subs/raw/raw-PH.txt) | 7 / 4 |
| 🇵🇱 | `PL` | [mihomo-PL.yaml](subs/mihomo/mihomo-PL.yaml) | [clash-PL.yaml](subs/clash/clash-PL.yaml) | [base64-PL.txt](subs/base64/base64-PL.txt) | [raw-PL.txt](subs/raw/raw-PL.txt) | 14 / 13 |
| 🇷🇴 | `RO` | [mihomo-RO.yaml](subs/mihomo/mihomo-RO.yaml) | [clash-RO.yaml](subs/clash/clash-RO.yaml) | [base64-RO.txt](subs/base64/base64-RO.txt) | [raw-RO.txt](subs/raw/raw-RO.txt) | 1 / 1 |
| 🇷🇸 | `RS` | [mihomo-RS.yaml](subs/mihomo/mihomo-RS.yaml) | [clash-RS.yaml](subs/clash/clash-RS.yaml) | [base64-RS.txt](subs/base64/base64-RS.txt) | [raw-RS.txt](subs/raw/raw-RS.txt) | 3 / 2 |
| 🇷🇺 | `RU` | [mihomo-RU.yaml](subs/mihomo/mihomo-RU.yaml) | [clash-RU.yaml](subs/clash/clash-RU.yaml) | [base64-RU.txt](subs/base64/base64-RU.txt) | [raw-RU.txt](subs/raw/raw-RU.txt) | 2 / 2 |
| 🇸🇪 | `SE` | [mihomo-SE.yaml](subs/mihomo/mihomo-SE.yaml) | [clash-SE.yaml](subs/clash/clash-SE.yaml) | [base64-SE.txt](subs/base64/base64-SE.txt) | [raw-SE.txt](subs/raw/raw-SE.txt) | 28 / 15 |
| 🇸🇬 | `SG` | [mihomo-SG.yaml](subs/mihomo/mihomo-SG.yaml) | [clash-SG.yaml](subs/clash/clash-SG.yaml) | [base64-SG.txt](subs/base64/base64-SG.txt) | [raw-SG.txt](subs/raw/raw-SG.txt) | 19 / 14 |
| 🇹🇭 | `TH` | [mihomo-TH.yaml](subs/mihomo/mihomo-TH.yaml) | [clash-TH.yaml](subs/clash/clash-TH.yaml) | [base64-TH.txt](subs/base64/base64-TH.txt) | [raw-TH.txt](subs/raw/raw-TH.txt) | 7 / 3 |
| 🇹🇯 | `TJ` | [mihomo-TJ.yaml](subs/mihomo/mihomo-TJ.yaml) | [clash-TJ.yaml](subs/clash/clash-TJ.yaml) | [base64-TJ.txt](subs/base64/base64-TJ.txt) | [raw-TJ.txt](subs/raw/raw-TJ.txt) | 3 / 2 |
| 🇹🇲 | `TM` | [mihomo-TM.yaml](subs/mihomo/mihomo-TM.yaml) | [clash-TM.yaml](subs/clash/clash-TM.yaml) | [base64-TM.txt](subs/base64/base64-TM.txt) | [raw-TM.txt](subs/raw/raw-TM.txt) | 2 / 2 |
| 🇹🇷 | `TR` | [mihomo-TR.yaml](subs/mihomo/mihomo-TR.yaml) | [clash-TR.yaml](subs/clash/clash-TR.yaml) | [base64-TR.txt](subs/base64/base64-TR.txt) | [raw-TR.txt](subs/raw/raw-TR.txt) | 2 / 2 |
| 🇹🇼 | `TW` | [mihomo-TW.yaml](subs/mihomo/mihomo-TW.yaml) | [clash-TW.yaml](subs/clash/clash-TW.yaml) | [base64-TW.txt](subs/base64/base64-TW.txt) | [raw-TW.txt](subs/raw/raw-TW.txt) | 5 / 2 |
| 🇺🇦 | `UA` | [mihomo-UA.yaml](subs/mihomo/mihomo-UA.yaml) | [clash-UA.yaml](subs/clash/clash-UA.yaml) | [base64-UA.txt](subs/base64/base64-UA.txt) | [raw-UA.txt](subs/raw/raw-UA.txt) | 4 / 2 |
| 🇺🇸 | `US` | [mihomo-US.yaml](subs/mihomo/mihomo-US.yaml) | [clash-US.yaml](subs/clash/clash-US.yaml) | [base64-US.txt](subs/base64/base64-US.txt) | [raw-US.txt](subs/raw/raw-US.txt) | 553 / 315 |
| 🇿🇦 | `ZA` | [mihomo-ZA.yaml](subs/mihomo/mihomo-ZA.yaml) | [clash-ZA.yaml](subs/clash/clash-ZA.yaml) | [base64-ZA.txt](subs/base64/base64-ZA.txt) | [raw-ZA.txt](subs/raw/raw-ZA.txt) | 2 / 2 |
<!-- COUNTRY-TABLE-END -->

<a id="manual"></a>
## ⚙️ اجرای دستی

```bash
pip install pyyaml
python split.py
```

<a id="thanks"></a>
## تشکر از سازنده اصلی 🙏

همه‌ی اعتبار این ساب‌ها برای سازنده‌ی اصلیه. این ریپو فقط ساب اصلی رو بر اساس کشور تفکیک می‌کنه و هیچ سروری از خودش نداره.

- **Pedi ([iampedii](https://github.com/iampedii))** — سازنده‌ی ساب اصلی: [iampedii/whitedns-sub](https://github.com/iampedii/whitedns-sub)
- تیم/سازمان **[WhiteDNS](https://github.com/WhiteDNS)** — سازنده‌ی WhiteVPN و ابزارهای WhiteDNS

اگه از این ساب‌ها استفاده می‌کنی، لطفاً به ریپوهای اصلی ستاره بده ⭐

### 🚀 پروژه‌های WhiteDNS / iampedii

| پروژه | توضیح | لینک |
|---|---|---|
| WhiteVPN (Android) | VPN client مدرن اندروید با Mihomo — همین ساب، ساب داخلی این برنامه‌ست | https://github.com/WhiteDNS/WhiteVPN |
| WhiteVPN-Desktop | نسخه دسکتاپ WhiteVPN با همون موتور mihomo | https://github.com/WhiteDNS/WhiteVPN-Desktop |
| WhiteDNS-Android | DNS tunneling client اندروید (VPN و proxy) | https://github.com/WhiteDNS/WhiteDNS-Android |
| WhiteDNS-Wizard | ابزار CLI/TUI برای ساخت VPN با 3x-ui/Xray روی SSH | https://github.com/WhiteDNS/WhiteDNS-Wizard |
| WhiteDNS-Desktop | کلاینت دسکتاپ WhiteDNS | https://github.com/WhiteDNS/WhiteDNS-Desktop |
| WhiteAesther / Mobile | کلاینت‌های Aether (موتور ارتباط رمزنگاری‌شده) | https://github.com/WhiteDNS/WhiteAesther |
| CottenDNS | ابزار DNS تیم WhiteDNS | https://github.com/WhiteDNS/CottenDNS |
| WhiteDNS-cleanip-finder | پیدا کردن IP تمیز | https://github.com/WhiteDNS/WhiteDNS-cleanip-finder |
| IP-Range-Scout-Android | اسکن رنج IP برای DNS resolver | https://github.com/WhiteDNS/IP-Range-Scout-Android |
| range-scout | گرفتن رنج IP اپراتورها از RIPEstat و اسکن DNS | https://github.com/iampedii/range-scout |
| whitedns-sub (ساب اصلی) | ساب Mihomo/Clash/base64 که این ریپو ازش تفکیک می‌کنه | https://github.com/iampedii/whitedns-sub |

کانال تلگرام: [@whitedns](https://t.me/whitedns) — گروه: [@whitedns_group](https://t.me/whitedns_group)

# Kundalik — Android ilova (Capacitor)

Bu papka — sening HTML/CSS/JS kundaligingni haqiqiy Android ilovaga
(.apk) aylantiradigan Capacitor loyihasi. Eslatmalar Android tizimining
o'zi (AlarmManager) orqali ishlaydi — internet, server, push shart emas,
ilova butunlay yopiq bo'lsa ham keladi.

## Kerakli dasturlar (Windows'da bir marta o'rnatiladi)
1. **Node.js** (LTS) — https://nodejs.org
2. **Android Studio** — https://developer.android.com/studio
   (o'rnatishda "Android SDK" ham birga tushadi, alohida qidirma)

## Build qilish
Terminalda (Windows: cmd yoki PowerShell) shu papka ichida:

```
npm install
npx cap sync android
npx cap open android
```

Oxirgi buyruq Android Studio'ni ochadi. Undan keyin:
- Yuqorida **Build → Build Bundle(s) / APK(s) → Build APK(s)**
- Yoki telefonni USB orqali ulab (Developer options → USB debugging yoqilgan
  holda), yashil ▶ tugmasini bosib to'g'ridan-to'g'ri telefonga o'rnatish.

Tayyor `.apk` shu yerda chiqadi:
`android/app/build/outputs/apk/debug/app-debug.apk`

Shu faylni telefonga yuborib, ochib o'rnatasan (Play Store'dan tashqari
manbadan o'rnatishga ruxsat so'rashi mumkin — "Ruxsat berish" bos).

## Eslatma haqida — muhim nuqtalar
- Ilova birinchi ochilganda **"eslatmalarni yoqish"** tugmasini bosish shart —
  aks holda Android bildirishnoma yubormaydi.
- **Android 12 va undan yangi versiyalarda**: aniq vaqtli eslatma uchun
  tizim alohida ruxsat talab qiladi — Sozlamalar → Ilovalar → Kundalik →
  "Signal va eslatmalar" (Alarms & reminders) ni yoqib qo'yish tavsiya
  etiladi. Yoqilmasa, eslatma baribir keladi, lekin bir necha daqiqa
  kechikishi mumkin (Android quvvat tejash rejimi tufayli).
- **Xiaomi / Huawei / ba'zi Samsung** telefonlarda ilova uchun
  "Autostart" yoki "Battery — No restrictions" ni qo'lda yoqish kerak
  bo'lishi mumkin — aks holda tizim ilovani fonda o'ldirib qo'yishi va
  rejalashtirilgan signal ishlamay qolishi mumkin. Bu Androidning umumiy
  cheklovi, kod bilan bog'liq emas.
- Telefon o'chib-yonganda ham (reboot) rejalashtirilgan eslatmalar
  saqlanib qoladi — plagin ularni qayta tiklaydi.

## Kodni o'zgartirish
Asosiy fayl: `www/index.html` — shu yerda tahrirlab, so'ng:
```
npx cap sync android
```
buyrug'ini qayta ishga tushirasan, keyin Android Studio'da qayta build
qilasan.

## Web/PWA versiyasi
`www/index.html` bir xil faylda ikkalasini ham qo'llab-quvvatlaydi:
brauzerda ochilsa oddiy PWA sifatida (cheklangan eslatma), Android
ilova ichida ochilsa native eslatma sifatida ishlaydi. Shuning uchun
GitHub Pages versiyasini alohida saqlashning hojati yo'q — bitta manba.

## Eng oson yo'l: Android Studio'siz APK (GitHub Actions)

Bu papkada `.github/workflows/build-apk.yml` bor — GitHub'ning bepul
serverlari kodni o'zi build qilib, tayyor `.apk`ni sizga beradi.
Kompyuteringizga Node.js ham, Android Studio ham kerak emas.

1. github.com'da yangi **Public** repozitoriy oching, masalan `kundalik-app`.
2. Ushbu papkadagi **hamma fayl va papkalarni** (node_modules'dan tashqari,
   u repoga kerak emas) — `.github` papkasi ham ko'rinadigan bo'lsin
   (ba'zi kompyuterlarda yashirin fayllar ko'rsatilmagan bo'ladi) —
   repoga yuklang: **Add file → Upload files**, sudrab tashlang, **Commit**.
3. Repo yuqorisidagi **Actions** bo'limiga o'ting. "APK yasash" ishi
   avtomatik boshlangan bo'ladi (sariq nuqta → yashil belgi, 3-6 daqiqa).
4. Tugagach, o'sha ish sahifasining pastida **Artifacts** qismida
   `kundalik-apk` degan zip bo'ladi — yuklab oling, ichida `app-debug.apk`.
5. Shu faylni telefonga yuboring, oching, o'rnating (noma'lum manbadan
   o'rnatishga ruxsat berish so'raladi — "Ruxsat berish" bosing).

Kodni o'zgartirsangiz (masalan `www/index.html`), qayta yuklab
**Commit** qilishning o'zi yetarli — Action avtomatik qayta ishga tushib,
yangi APK tayyorlaydi.

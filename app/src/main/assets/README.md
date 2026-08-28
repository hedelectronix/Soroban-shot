# Soroban — hisoblagich mashq ilovasi

Yapon soroban va rus sho'ti (счёты) da hisoblashni o'rgatadi. Darslar, erkin rejim, raqam qo'yish va o'qish, qo'shish, ayirish, ko'paytirish, bo'lish. Internet talab qilmaydi.

---

## APK ni olish

Kompyuteringizga hech narsa o'rnatish shart emas. GitHub o'zi yig'ib beradi. Bir marta sozlaysiz, keyin har o'zgartirishda yangi APK avtomatik chiqadi.

### 1. Repozitoriy ochish

[github.com](https://github.com) ga kiring (akkaunt bo'lmasa oching — bepul).
O'ng yuqoridagi **+** → **New repository** → nom: `soroban` → **Create repository**.

### 2. Fayllarni yuklash

Ochilgan sahifada **uploading an existing file** havolasini bosing. Shu papkadagi hamma narsani ichki papkalari bilan birga sudrab tashlang, so'ng **Commit changes**.

> `.github` papkasi ham albatta yuklansin — APK ni yig'adigan qism o'sha yerda. Mac da u yashirin bo'lishi mumkin: `Cmd + Shift + .` bosib ko'rsating.

### 3. Kutish

**Actions** bo'limiga o'ting. "APK yig'ish" ishi o'zi ishga tushgan bo'ladi. 3–5 daqiqada yashil belgi chiqadi.

### 4. Telefonga o'rnatish

Repozitoriyning o'ng tomonidagi **Releases** bo'limiga o'ting — u yerda `soroban.apk` turadi.

Eng qulayi: shu havolani telefonda oching —

```
https://github.com/FOYDALANUVCHI/soroban/releases/latest
```

`FOYDALANUVCHI` o'rniga o'z GitHub nomingizni yozing. APK ni telefon brauzeridan to'g'ridan-to'g'ri yuklab olib, ochasiz. Android "noma'lum manbadan o'rnatish" haqida so'raganda ruxsat bering — ilova Play Market orqali emas, to'g'ridan-to'g'ri o'rnatilayotgani uchun shunday so'raydi.

Bu havola o'zgarmaydi. Keyinchalik ilovani yangilasangiz, o'sha havolada yangi APK turadi.

---

## Nimani qayerdan o'zgartirasiz

| Nimani | Qaysi fayl |
|---|---|
| Ilovaning o'zi — o'yin, darslar, dizayn | `app/src/main/assets/index.html` |
| Ilova nomi | `app/src/main/res/values/strings.xml` |
| Ikonka | `app/src/main/res/mipmap-*/ic_launcher.png` |
| Versiya | `app/build.gradle` — `versionName`, `versionCode` |

Faylni GitHub da bevosita tahrirlab saqlasangiz, yangi APK o'zi yig'iladi.

---

## Play Market

Bu yerdagi APK **debug** turida — o'zingiz va tanishlaringiz uchun yetarli, lekin Play Market qabul qilmaydi. Do'konga qo'ymoqchi bo'lsangiz imzolangan `release` build kerak. O'shanda ayting, sozlab beraman.

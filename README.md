[README-uz.md](https://github.com/user-attachments/files/36804203/README-uz.md)
# School21 Bioinformatika — Google va ustoz paneli

Bu yangilanish GitHub'dagi amaldagi index.html asosida tayyorlangan.
37 haftalik reja, kunlik topshiriqlar va hisobotlar saqlangan.

## 1. Supabase

1. Amaldagi loyihangizni Supabase Dashboard'dan oching.
2. Avval mavjud progress va reviews jadvallari hamda RLS siyosatlarining zaxirasini oling.
3. SQL Editor → New query → supabase-setup.sql faylidagi butun kodni joylashtiring → Run.
   Bu SQL progress/reviews jadvallarining eski RLS siyosatlarini xavfsiz yangisiga almashtiradi,
   eski qatorlarni o‘chirmaydi. Boshqa jadvallarga tegmaydi.
4. Authentication → Providers → Google'ni yoqing. Google Cloud Console'da OAuth Web client
   yarating yoki mavjudini tekshiring. Google Client ID va Client Secret faqat Supabase
   sozlamasiga kiritiladi (GitHub yoki HTML emas).
5. Google Cloud → Authorized redirect URIs bo‘limida Supabase Google Provider ko‘rsatgan callback URLni kiriting:
   https://xufcadjphxnqgqcdaoxz.supabase.co/auth/v1/callback
6. Supabase Authentication → URL Configuration:
   Site URL: https://selina-bf.github.io/bioinformatics/
   Redirect URLs: https://selina-bf.github.io/bioinformatics/
7. Google OAuth consent screen Testing rejimida bo‘lsa, faqat test users kirishi mumkin;
   barcha mo‘ljallangan o‘quvchilarga ruxsat berilishini sozlang.
8. Email confirmation'ni o‘chirish yoki anonim hisobdan foydalanish shart emas.

## 2. GitHub Pages

GitHub: https://github.com/Selina-bf/bioinformatics
main branch'dagi index.html faylini ushbu paketdagi index.html bilan almashtiring va commit qiling.
GitHub Pages deployment yakunlanguncha kuting.
Supabase publishable key mavjud index.html'dan saqlandi; service role key ishlatilmaydi.

## 3. Tekshirish

- Saytni oching, Google bilan kirish tugmasini bosing.
- Ustoz: bobodostovafarangiza@gmail.com bilan kiring. Ustoz paneli avtomatik ochilishi kerak.
- Boshqa Google hisobi orqali kirgan o‘quvchi avtomatik ro‘yxatga olinadi.
- O‘quvchi bitta vazifani belgilasin. Ustoz panelini Yangilash tugmasi bilan tekshiring.
- O‘quvchi hisobot yuklasin (PDF/TXT/MD, 5 MB gacha), ustoz faylni yuklab ko‘rsin, izoh bilan qabul/rad etsin.
- O‘quvchi boshqa talabaning progressini yoki ustoz panelini ko‘ra olmasligi kerak.
- RLS yordamida bevosita API orqali ham boshqa foydalanuvchi qatorlari o‘qilmasligini tekshiring.

## Muhim

- Ustoz huquqi Supabase'dagi tasdiqlangan Google identifikatsiyasi bo‘yicha belgilanadi;
  foydalanuvchi frontend orqali o‘ziga rol bera olmaydi.
- Eski nickname/parol bilan yaratilgan hisoblarning progressi Google hisobiga avtomatik bog‘lanmaydi.
  Kerak bo‘lsa, eski va yangi UIDlarni tasdiqlab, alohida migratsiya qiling.
- Amaldagi Supabase bazasiga kirish huquqi bo‘lmagani sababli SQL u yerda bajarilmagan
  va Google orqali jonli kirish hali sinovdan o'tmagan.
- Agar mavjud schema boshqa turdagi ustun yoki constraint ishlatsa, SQL migratsiyani
  bajarishdan oldin moslashtirish kerak. SQL transaction xato bo‘lsa rollback qiladi.
- O‘quvchining belgisi uning o‘zi bildirgan natijasi; hisobot ustoz tomonidan tasdiqlanadi.
- Boshqa Gmail orqali kirgan har qanday foydalanuvchi o‘quvchi bo‘ladi; faqat taklif bilan
  ro‘yxatga olish ushbu yangilanishda amalga oshirilmagan.

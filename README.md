# O'rinboy Servise — avtoservis veb-sayti (1-versiya)

## Ishga tushirish
`index.html` faylini ikki marta bosib brauzerda oching (server, build yoki internetdan boshqa narsa kerak emas; shrift va rasmlar uchun internet kerak).

## Admin kirish
Logotip (O'RINBOY SERVISE) ustiga 3 soniya ichida ketma-ket 5 marta bosing. Login: `admin`, parol: `admin1234`.
O'zgartirish: `js/data.js` boshidagi `OS.CFG` (USER, PASS). Sessiya 30 daqiqa faolsizlikdan keyin tugaydi.
OGOHLANTIRISH: bu frontend-demo autentifikatsiya, kod brauzerda ochiq, production uchun yagona himoya emas.

## Muhim cheklovlar (halol)
- Ma'lumotlar (buyurtma, sharh, reklama, sozlamalar) faqat shu brauzerning localStorage'ida saqlanadi: boshqa qurilmalarga ko'rinmaydi, brauzer tozalansa yo'qoladi. Real online booking uchun server va baza kerak.
- Telegram integratsiya bu versiyada YO'Q (holat: "Sozlanmagan"). Token frontendda saqlash xavfli, uni Git'ga qo'ymang.
- Reklama statistikasi faqat shu brauzerdagi lokal kuzatuv.
- Rasmlar Unsplash URLlari (`js/data.js`, `OS.IMG`): ishlatishdan oldin ochib tekshiring. Ochilmasa, "Rasm vaqtincha mavjud emas" bloki chiqadi.

## Tuzilma
index.html · css/style.css · js/data.js (sozlama, xizmat, avto, tarjima) · js/core.js (storage, vaqt, slot, modal) · js/ui.js (sayt) · js/admin.js (admin panel)

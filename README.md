# Informatika testlari — sessiyaga tayyorgarlik

300 ta test bo'yicha mashq, 50 savol / 70 daqiqalik sessiya simulyatsiyasi, xatolar ustida ishlash va statistika.
Server va baza yo'q: hammasi `index.html` ichida, natijalar har kimning brauzerida saqlanadi.

## Ochish
`index.html` ni brauzerda oching — internetsiz ham ishlaydi.

## Render.com'ga joylash
1. Render → **New → Static Site** → shu GitHub repo'ni tanlang.
2. Build Command: bo'sh qoldiring. Publish Directory: `.`
3. **Create Static Site** — bir-ikki daqiqada `https://<nom>.onrender.com` manzili tayyor bo'ladi.

(Yoki **New → Blueprint** tanlansa, `render.yaml` sozlamalarni o'zi qo'yadi.)

## Savollarni yangilash
Savollar `index.html` ichidagi `RAW` massivida: `["savol", "to'g'ri javob", "xato 1", "xato 2", "xato 3"]`.
Asl ma'lumot `questions.json` da, saytning to'liq tavsifi `SPEC.md` da.

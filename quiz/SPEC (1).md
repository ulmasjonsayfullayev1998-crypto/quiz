# Informatika testlari — sessiyaga tayyorgarlik sayti (texnik topshiriq)

## 1. Maqsad

Talabalar "Informatika" fanidan 300 ta test savolini qayta-qayta ishlab, sessiyaga tayyorlanadigan sayt. Har kim o'z natijasini o'zi ko'radi. Server, login va ma'lumotlar bazasi **yo'q**.

## 2. Texnologiya va cheklovlar

- Faqat statik fayllar: `index.html`, `style.css`, `app.js`, `questions.js`. Hech qanday freymvork, build jarayoni yoki tashqi kutubxona yo'q.
- Sayt **internetsiz** va `index.html` ni ikki marta bosib ochganda ham (`file://`) ishlashi kerak. Shu sababli savollar `fetch` bilan emas, `questions.js` orqali yuklanadi:
  ```js
  window.QUESTIONS = [ ... ];  // questions.json mazmuni
  ```
- GitHub Pages yoki Netlify'ga hech narsa o'zgartirmasdan joylashtirsa bo'ladi.
- Progress brauzerning `localStorage`ida saqlanadi. Har bir murojaat `try/catch` ichida bo'lsin: saqlab bo'lmasa ham sayt ishlayveradi.
- Interfeys tili: **o'zbek (lotin)**. Barcha matnlar `app.js` boshidagi bitta `UI` obyektida jamlansin.
- Mobil qurilma birinchi o'rinda (talabalar asosan telefondan ishlaydi). 360px kenglikda gorizontal scroll bo'lmasin, tugmalar kamida 44px balandlikda.

## 3. Ma'lumotlar

`questions.json` tayyor (300 ta savol, Word fayldan olingan):

```json
{ "id": 1, "savol": "AKT qisqartmasi o'zbek tilida nimani anglatadi?",
  "variantlar": ["Axborot-kommunikatsiya texnologiyalari", "...", "...", "..."],
  "togri": 0 }
```

- Har savolda 4 ta variant bor, `togri` — to'g'ri variant indeksi.
- **Muhim:** asl faylda to'g'ri javob har doim birinchi turadi. Shuning uchun variantlar har safar ko'rsatilganda **albatta aralashtiriladi** (Fisher–Yates). Aks holda test ma'nosini yo'qotadi.
- Variantlar ekranda A, B, C, D harflari bilan ko'rsatiladi.

## 4. Bosh sahifa

- Yuqorida: sayt nomi, umumiy progress ("300 tadan 142 tasi o'zlashtirilgan"), progress chizig'i.
- Rejim kartochkalari (5-bo'limdagi rejimlar).
- Pastda: "Statistika", "Progressni saqlash/yuklash", "Tungi rejim" tugmalari.

## 5. Rejimlar

### 5.1. Mashq (bloklar bo'yicha)
- 300 ta savol 25 tadan **12 ta blokka** bo'linadi: 1–25, 26–50, ..., 276–300.
- Har blok kartochkasida: o'zlashtirilgan savollar soni va eng yaxshi natija.
- Javob bosilishi bilan darhol natija ko'rinadi: to'g'ri variant yashil, xato tanlangan variant qizil rangda.
- "Keyingi" tugmasi. Blok oxirida natija ekrani chiqadi.
- Blok ichida savollar tartibini aralashtirish uchun tanlov ("Tartib bilan" / "Aralash").

### 5.2. Sessiya simulyatsiyasi (imtihon)
- Sozlamalar: savollar soni (25 / 50 / 100 / 300), vaqt (daqiqa, 0 bo'lsa cheklovsiz). Standart qiymat (haqiqiy sessiya sharti): **50 savol, 70 daqiqa**. Bosh sahifada "Sessiya: 50 savol · 70 daqiqa" degan bitta bosishda boshlanadigan tugma bo'lsin; boshqa sozlamalar "Boshqa variant" ichida.
- Savollar 300 tadan tasodifiy tanlanadi.
- Javob vaqtida to'g'ri yoki xato ekani **ko'rsatilmaydi**. Savollar orasida oldinga va orqaga o'tish mumkin, javobni o'zgartirish mumkin.
- Yuqorida taymer va savollar navigatsiyasi (raqamli katakchalar: javob berilgani, berilmagani, "keyinroq qarayman" deb belgilangani turli rangda).
- "Yakunlash" tugmasi (javobsiz savollar qolgan bo'lsa ogohlantiradi). Vaqt tugasa avtomatik yakunlanadi.
- Natija ekrani: to'g'ri javoblar soni, foiz, baho (6-bo'lim), sarflangan vaqt, keyin barcha savollar bo'yicha tahlil: tanlangan javob va to'g'ri javob.
- Tugallanmagan imtihon `localStorage`da saqlanadi. Sahifa yangilansa, "Davom ettirish" taklif qilinadi.

### 5.3. Xatolar ustida ishlash
- Ilgari kamida bir marta xato qilingan va hali o'zlashtirilmagan savollar.
- Mashq rejimidagi kabi ishlaydi (darhol natija).
- Ro'yxat bo'sh bo'lsa, buni bildiruvchi xabar chiqadi.

### 5.4. Belgilangan savollar
- Istalgan savolni yulduzcha bilan belgilash mumkin. Bu rejim faqat belgilangan savollarni beradi.

### 5.5. Barcha savollar (ko'rib chiqish va qidiruv)
- 300 ta savol ro'yxati to'g'ri javobi bilan birga (o'qib yodlash uchun).
- Matn bo'yicha qidiruv (savol va variantlar ichidan) hamda raqam bo'yicha o'tish.
- Qidiruv o'zbekcha apostrof variantlarini (`'`, `‘`, `’`, `ʻ`, `ʼ`) bir xil deb hisoblasin va katta-kichik harfni farqlamasin.

## 6. Baholash

Natija foizi besh ballik tizimga o'tkaziladi:

| Foiz | Baho |
|---|---|
| 86–100% | 5 (a'lo) |
| 71–85% | 4 (yaxshi) |
| 56–70% | 3 (qoniqarli) |
| 0–55% | 2 (qoniqarsiz) |

Chegaralar `app.js` boshidagi `GRADES` konstantasida tursin, keyin oson o'zgartirish uchun.

## 7. Progress va "o'zlashtirilgan" savol

Har savol uchun saqlanadi: `{ urinish, togri, xato, ketma_ket_togri, oxirgi_vaqt, belgilangan }`.

- Savol **o'zlashtirilgan** hisoblanadi, agar ketma-ket 2 marta to'g'ri javob berilgan bo'lsa.
- Xato javob `ketma_ket_togri` ni 0 ga tushiradi.
- Imtihon natijalari tarixi saqlanadi (sana, savollar soni, foiz, baho, vaqt). Oxirgi 50 tasi.

## 8. Statistika sahifasi

- O'zlashtirilgan, ishlangan, hali ishlanmagan savollar soni.
- Bloklar bo'yicha o'zlashtirish (12 ta gorizontal chiziq).
- Imtihon natijalari tarixi (jadval va oddiy chiziqli grafik, kutubxonasiz SVG).
- "Eng ko'p xato qilingan 10 ta savol".

## 9. Progressni ko'chirish (baza yo'qligi sababli)

- "Progressni yuklab olish": barcha progress `.json` fayl sifatida yuklanadi.
- "Progressni tiklash": shu faylni tanlab, boshqa telefon yoki kompyuterga o'tkazish.
- "Hammasini tozalash": tasdiqlash oynasi bilan.

## 10. Qulayliklar

- Klaviatura: `1–4` yoki `A–D` variant tanlash, `Enter` keyingi savol, `←/→` imtihonda savollar orasida o'tish.
- Tungi rejim: tizim sozlamasiga ergashadi, qo'lda almashtirish ham mumkin (tanlov saqlanadi).
- Shrift o'lchamini kattalashtirish tugmasi (A− / A+).
- Ekranlar orasida o'tish `location.hash` orqali (`#/`, `#/mashq/3`, `#/imtihon`, `#/statistika`), shunda telefondagi "orqaga" tugmasi to'g'ri ishlaydi.

## 11. Dizayn

- Toza, o'qishga qulay, ko'zni charchatmaydigan. Asosiy rang — to'q ko'k; to'g'ri javob — yashil, xato — qizil.
- Savol matni yirik (kamida 18px), variantlar to'liq kenglikdagi bosiladigan kartochkalar.
- Ranglar CSS o'zgaruvchilarida (`:root`), tungi rejim uchun alohida qiymatlar.
- Animatsiyalar yengil va qisqa (150–200ms).

## 12. Tekshirish (tayyor deb hisoblash shartlari)

- `index.html` ni internetsiz, to'g'ridan-to'g'ri ochganda ishlaydi.
- 300 ta savolning hammasi yuklanadi; har birida to'g'ri javob to'g'ri baholanadi (avtomatik tekshiruv skripti bilan).
- Variantlar har safar aralashadi; to'g'ri javob doim A bo'lib qolmaydi.
- 375px (telefon) va 1280px (kompyuter) kengliklarda Playwright skrinshotlari bilan tekshirilgan.
- Sahifa yangilanganda progress va tugallanmagan imtihon saqlanib qoladi.
- Konsolda xatolik yo'q.

## 13. Fayl tuzilmasi

```
quiz-sayt/
├── index.html
├── style.css
├── app.js
├── questions.js      # window.QUESTIONS = [...]  (questions.json dan yasaladi)
├── questions.json    # asl ma'lumot
└── README.md         # ochish va GitHub Pages'ga joylash yo'riqnomasi (o'zbekcha)
```

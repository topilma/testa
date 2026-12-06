# Marvel Uzbek — 4 botli tizim (premium)

## 1) Ishga tushirish
1. BotFather → `/revoke` → har bir bot uchun YANGI token oling.
2. `.env` tayyor. Yangi tokenlarni olganda faqat `BOT_TOKENS=` qatoridagi tokenlarni almashtiring (vergul bilan, bo'shliqsiz).
   Yangi BOT qo'shsangiz, uning ID'sini (token boshidagi raqam) `ALLOWED_BOT_IDS` ga ham qo'shing.
3. `pip install -r requirements.txt` → `python main.py`

## 2) GitHub: faqat siz ko'rasiz va ishlatasiz
- Repo **Private** bo'lsin: Settings → General → Danger Zone → *Change visibility → Private*.
- `.env` va `data.json` `.gitignore` da — GitHub'ga HECH QACHON chiqmaydi.
- Token bir marta commit bo'lgan bo'lsa: repo private bo'lsa ham tokenni `/revoke` qiling (git tarixi saqlaydi).
- Settings → Code security: *Secret scanning* va *Push protection* ni yoqing.
- Collaborators ro'yxatida boshqa odam bo'lmasin; 2FA yoqing.
- Kod ichida ham qulf bor: bot faqat `ALLOWED_BOT_IDS` dagi 3 ta bot bilan ishga tushadi,
  admin paneli faqat `ADMIN_ID` uchun ochiladi.

## 3) Admin (/admin) — faqat 5966473156
- 📂 Bo'limlar: ichma-ich (2–3–∞ qavat) bo'limlar; har birida matn, rasm, video, fayl, audio, GIF — aralash.
- 🎬 Filmlar: har bir film, har bir til uchun aniq havola (https://…) va/yoki video/fayl (1 GB gacha).
- 📢 Post: Bot 1 / Bot 2 / Bot 3 yoki hammasiga.
- 🔒 Himoya: yoqilsa, foydalanuvchi kontentni forward/saqlay olmaydi.

## 3.1) Ko'rinish doirasi va tarjima
- Har bir bo'lim uchun **🎯 Ko'rinish doirasi**: 🌍 hamma / 🇺🇿 faqat uzbek / 🇷🇺 faqat rus / 🇬🇧 faqat ingliz.
  Foydalanuvchi faqat o'z tiliga mos bo'limlarni ko'radi (ichma-ich bo'limlarda ham).
- **🌐 Tarjima** paneli (`deep-translator`, bepul, API kalitsiz): nimani tarjima qilishni tanlaysiz —
  🏷 tugma nomi, 📝 matn va izohlar, ichki bo'limlarga ham; qaysi tillarga; asl til (Avto yoki aniq).
- Tarjimani 👁🇺🇿 👁🇷🇺 👁🇬🇧 tugmalari bilan tekshiring, tugma nomini ✏️ qo'lda to'g'rilang.
- Video/rasmning o'zi tarjima qilinmaydi (faqat izohi). Formatlash (qalin/kursiv) buzilsa, bot matnni formatsiz tarjima qiladi.

## 4) Katta fayllar (20 MB dan katta)
Bot API boshqa botga fayl ko'chira olmaydi. Shuning uchun katta faylni admin bitta botga yuboradi,
bot "xuddi shu faylni @bot2 va @bot3 ga ham yuboring" deydi. Admin faylni forward qilsa, bot o'zi biriktiradi.
20 MB gacha fayllar uchala botga avtomatik ko'chadi (admin har uchala botga bir marta /start bosgan bo'lishi kerak).

## 5) Render / Railway / boshqa hosting
`.env` GitHub'ga yuklanmaydi (`.gitignore`), shuning uchun hosting panelida **Environment Variables** bo'limiga
`.env` dagi 4 ta qatorni (BOT_TOKENS, ADMIN_ID, ALLOWED_BOT_IDS, CHECK_SUB) qo'lda kiriting.
Start command: `python main.py`. Eslatma: Render bepul rejasida `data.json` har qayta ishga tushganda o'chadi.

## 6) VPS
VPS + Docker (ma'lumot saqlanishi uchun volume shart):
`docker build -t bots . && docker run -d --restart=always --env-file .env -v $PWD/data:/data bots`

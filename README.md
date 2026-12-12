<p align="center">
  <b>English</b> · <a href="#فارسی"><b>فارسی</b></a>
</p>

# Vocabulary Quiz — Computers & Networking (EN ⇄ FA)

A small, free, offline-capable web app (PWA) for studying English–Persian vocabulary from the chapter **"Computers and Networking"** (book pages 21–26, plus a few signal and digitization terms from pages 9–11) of *Practical Imaging Informatics: Foundations and Applications for PACS Professionals*. It was built for a specialized-English (زبان تخصصی) course.

All 268 words (255 from pages 21–26 plus 13 extra words) are explained from a **computing and networking** point of view — for example, *Modalities* are data-source devices, *Archives* are storage servers, and *Viewing stations* are client workstations.

<p align="center">
  <img src="assets/screenshots/home-en.png" width="230" alt="Home screen (English)">
  <img src="assets/screenshots/quiz-en.png" width="230" alt="Multiple-choice question">
  <img src="assets/screenshots/wordlist-fa.png" width="230" alt="Word list (Persian UI)">
</p>

**Live app:** <https://mehraty.github.io/vocab-quiz/>

## Features

- **Filter by book page** (21–26) and by **word type** (technical / general). A single **Extra words** button adds 13 signal and digitization terms from book pages 9–11.
- **Question types:** mixed, typing only, type the Persian meaning (English → Persian), type the English word (Persian → English), and two multiple-choice modes. Wrong choices are picked from the same book section, so they are harder to guess.
- **Pronunciation button** (text-to-speech from your device) next to English words.
- **Word list** with the same filters, search, book/alphabetical order, and a "hide meanings" mode for self-testing.
- **Mistakes are saved** on the device so you can review them later.
- **Interface in Persian and English** (switch on the first screen).
- **Installable and offline:** works as an app on Android and iPhone after the first visit.

## Install on your phone

1. Open the live link in your phone's browser.
2. **Android (Chrome):** menu ⋮ → *Install app* / *Add to Home screen*.
3. **iPhone (Safari):** Share button → *Add to Home Screen*.

## Run locally

```bash
git clone https://github.com/Mehraty/vocab-quiz.git
cd vocab-quiz
python3 -m http.server 8000 --directory docs
# open http://localhost:8000
```

## Project structure

```
vocab-quiz/
├── README.md
├── LICENSE
├── .gitignore
├── assets/
│   └── screenshots/        images used in this README
└── docs/                   the web app (published by GitHub Pages)
    ├── index.html          interface + quiz logic
    ├── words.js            the vocabulary data
    ├── manifest.json       PWA manifest
    ├── sw.js               service worker (offline cache)
    └── *.png               app icons
```

## Editing the word list

All words live in `docs/words.js` as one array. Each entry looks like this:

```js
{"e":"Hub","f":"هاب","fs":["هاب","هاب شبکه"],"k":"t","p":[24,25],"s":6}
```

| Field | Meaning |
|-------|---------|
| `e`  | English word shown in questions |
| `f`  | main Persian meaning shown in questions |
| `fs` | all Persian meanings accepted as a typed answer |
| `a`  | other accepted English spellings (optional) |
| `k`  | `t` technical, `g` general, `tg` both |
| `p`  | book pages the word appears on |
| `x`  | `1` marks an *extra word* (shown only when the **Extra words** button is on) |
| `s`  | section number (used to pick similar wrong choices) |


## Publish with GitHub Pages

*Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder: `/docs` → Save.* After a minute the link appears on the same page.

## Sources and copyright

- The book itself is **not** included in this repository. Please get it from your library or publisher.
- Source text: *Practical Imaging Informatics: Foundations and Applications for PACS Professionals*, chapter 2, "Computers and Networking" (A. Flanders).
- This repository contains only short vocabulary entries (a term and its Persian meaning) prepared for personal study. Persian meanings follow the course's word lists and class notes.

## License

The code is released under the [MIT License](LICENSE). The vocabulary data is shared for educational use only.

---

<div dir="rtl">

<h1 id="فارسی">آزمون واژگان — رایانه و شبکه (انگلیسی ⇄ فارسی)</h1>

<p align="center"><a href="#vocabulary-quiz--computers--networking-en--fa">English</a> · <b>فارسی</b></p>

یک وب‌اپ کوچک، رایگان و قابل‌استفاده بدون اینترنت (PWA) برای مطالعه‌ی واژگان انگلیسی–فارسی فصل **«Computers and Networking»** (صفحه‌های ۲۱ تا ۲۶ کتاب، به‌علاوه‌ی چند واژه‌ی سیگنال و دیجیتال‌سازی از صفحه‌های ۹ تا ۱۱) از کتاب *Practical Imaging Informatics: Foundations and Applications for PACS Professionals*. این پروژه برای درس زبان تخصصی ساخته شده است.

همه‌ی ۲۶۸ واژه (۲۵۵ واژه از صفحه‌های ۲۱ تا ۲۶ و ۱۳ واژه‌ی اضافه) از دیدگاه **رایانه و شبکه** معنی شده‌اند؛ مثلاً *Modalities* یعنی دستگاه‌های منبع داده، *Archives* یعنی سرورهای بایگانی و *Viewing stations* یعنی ایستگاه‌های کاری (کلاینت).

**لینک اپ:** <https://mehraty.github.io/vocab-quiz/>

## امکانات

- **انتخاب صفحه‌های کتاب** (۲۱ تا ۲۶) و **نوع کلمه** (تخصصی / عمومی). یک دکمه‌ی **کلمات اضافه** هم هست که ۱۳ واژه‌ی سیگنال و دیجیتال‌سازی از صفحه‌های ۹ تا ۱۱ را اضافه می‌کند.
- **نوع سؤال:** ترکیبی، فقط تایپی، تایپ معنی فارسی (انگلیسی ← فارسی)، تایپ کلمه‌ی انگلیسی (فارسی ← انگلیسی) و دو حالت چهارگزینه‌ای. گزینه‌های غلط از همان بخش کتاب انتخاب می‌شوند تا حدس زدن سخت‌تر باشد.
- **دکمه‌ی تلفظ** (خواندن کلمه توسط گوشی) کنار کلمات انگلیسی.
- **فهرست کلمات** با همان فیلترها، جست‌وجو، ترتیب کتاب یا الفبا و حالت «پنهان کردن معنی‌ها» برای خودآزمایی.
- **ذخیره‌ی اشتباه‌ها** روی دستگاه برای مرور بعدی.
- **رابط فارسی و انگلیسی** (از صفحه‌ی اول قابل تغییر است).
- **قابل نصب و آفلاین:** بعد از اولین باز کردن، مثل یک اپ روی اندروید و آیفون کار می‌کند.

## نصب روی گوشی

۱. لینک اپ را در مرورگر گوشی باز کنید.
۲. **اندروید (Chrome):** منوی ⋮ ← *Install app* یا *Add to Home screen*.
۳. **آیفون (Safari):** دکمه‌ی Share ← *Add to Home Screen*.

## اجرا روی رایانه

```bash
git clone https://github.com/Mehraty/vocab-quiz.git
cd vocab-quiz
python3 -m http.server 8000 --directory docs
# سپس http://localhost:8000 را باز کنید
```

## ساختار پروژه

```
vocab-quiz/
├── README.md
├── LICENSE
├── .gitignore
├── assets/
│   └── screenshots/        تصویرهای استفاده‌شده در این README
└── docs/                   خود اپ (با GitHub Pages منتشر می‌شود)
    ├── index.html          رابط کاربری و منطق آزمون
    ├── words.js            داده‌ی واژگان
    ├── manifest.json       مشخصات PWA
    ├── sw.js               سرویس‌ورکر (کش آفلاین)
    └── *.png               آیکن‌ها
```

## ویرایش فهرست کلمات

همه‌ی کلمات در فایل `docs/words.js` و در قالب یک آرایه هستند. هر کلمه این شکل را دارد:

```js
{"e":"Hub","f":"هاب","fs":["هاب","هاب شبکه"],"k":"t","p":[24,25],"s":6}
```

- `e`: کلمه‌ی انگلیسی که در سؤال نمایش داده می‌شود.
- `f`: معنی اصلی فارسی که در سؤال نمایش داده می‌شود.
- `fs`: همه‌ی معنی‌های فارسی که به‌عنوان پاسخ تایپی پذیرفته می‌شوند.
- `a`: املاهای انگلیسی دیگری که پذیرفته می‌شوند (اختیاری).
- `k`: مقدار `t` یعنی تخصصی، `g` یعنی عمومی و `tg` یعنی هر دو.
- `p`: صفحه‌های کتاب که کلمه در آن‌ها آمده است.
- `x`: مقدار `1` یعنی «کلمه‌ی اضافه» (فقط وقتی دکمه‌ی **کلمات اضافه** روشن باشد نمایش داده می‌شود).
- `s`: شماره‌ی بخش (برای انتخاب گزینه‌های غلط مشابه).


## انتشار با GitHub Pages

*Settings ← Pages ← Build and deployment ← Source: Deploy from a branch ← Branch: `main` و پوشه‌ی `/docs` ← Save.* بعد از حدود یک دقیقه لینک اپ همان‌جا نمایش داده می‌شود.

## منبع و حق نشر

- خود کتاب در این مخزن **قرار داده نشده است**؛ لطفاً آن را از کتابخانه یا ناشر تهیه کنید.
- منبع متن: کتاب *Practical Imaging Informatics: Foundations and Applications for PACS Professionals*، فصل دوم، «Computers and Networking» (A. Flanders).
- این مخزن فقط شامل واژه‌های کوتاه (اصطلاح و معنی فارسی آن) برای مطالعه‌ی شخصی است. معنی‌های فارسی بر اساس فهرست‌ها و یادداشت‌های کلاس درس تنظیم شده‌اند.

## مجوز

کد پروژه تحت [مجوز MIT](LICENSE) منتشر شده است. داده‌ی واژگان فقط برای استفاده‌ی آموزشی به اشتراک گذاشته شده است.

</div>

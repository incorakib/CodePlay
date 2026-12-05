# Codeplay — Play. Learn. Grow.

Codeplay হলো বাংলা + ইংরেজিতে কোডিং শেখার ওয়েবসাইট — HTML, CSS ও JavaScript, Basic থেকে Advanced পর্যন্ত।

Codeplay is a Bengali + English coding learning website — HTML, CSS and JavaScript, from Basic to Advanced.

## বৈশিষ্ট্য / Features (1–11)

1. **Lessons (পাঠ)** — 240 lessons: HTML 80, CSS 80, JavaScript 80. Level: 1–30 Basic, 31–55 Intermediate, 56–80 Advanced. প্রতিটি পাঠে বাংলা ও ইংরেজি ধারণা, starter code, solution code ও যাচাইয়ের needle আছে। v2.3: স্ট্যাটাস ফিল্টার (সম্পূর্ণ/অসম্পূর্ণ/বুকমার্ক), সর্ট, বুকমার্ক ☆/★, Prev/Next ও Mark as complete। v2.7: Resume কার্ড বাদ দেওয়া হয়েছে। v2.4: HTML/CSS/JavaScript আলাদা ট্র্যাক, প্রতিটি ট্র্যাকে Basic/Intermediate/Advanced সেকশনে নম্বর অনুযায়ী সাজানো তালিকা ও ট্র্যাকভিত্তিক প্রগ্রেস। v2.5: বিগিনার রোডম্যাপ বাদ দেওয়া হয়েছে।
2. **Interactive code editor (ইন্টারেক্টিভ কোড এডিটর)** — নিজের কোড লিখে চালাও ও যাচাই করো।
3. **Quizzes (কুইজ)** — **🤖 AI Quiz Generator**: প্রতিবার নতুন কুইজ তৈরি হয় — পাঠ থেকে ও ৭০+ টেমপ্লেট থেকে প্রশ্ন (HTML/CSS/JS, Basic/Intermediate/Advanced মিশ্রণ), প্রতিটি প্রশ্নে ৪টি অপশন ও বাংলা+ইংরেজি ব্যাখ্যা। API রুট `quiz/generate`, অফলাইনে লোকাল জেনারেটর। ২০টি প্রশ্ন, ৩০ সেকেন্ড করে, ১২/২০ পেলেই পাস (+20 পয়েন্ট)। v2.6: গেমের হারানো লেভেল ডেটা ফিরিয়ে আনা হয়েছে (৬টি লেভেল আবার কাজ করে); কুইজ এখন ২০ প্রশ্নের; ডিবাগে সমাধানের পরেও ব্যাখ্যা দেখায়; টপ বারের সার্চ বাদ; ড্যাশবোর্ড নতুন করে সাজানো (Daily Task + Next Challenge পাশাপাশি, তারপর চার্ট, Quick Access, ব্যাজ)। v2.7: কুইজের আটকে যাওয়া বাগ ঠিক করা হয়েছে (উত্তর দিয়ে পেজ ছেড়ে ফিরে এলেও Next বাটন ও ব্যাখ্যা ফিরে আসে); ডিবাগের ব্যাখ্যা এখন ধাপে ধাপে (৪ ধাপ) দেখায়; ড্যাশবোর্ড থেকে Your Badges সেকশন বাদ দেওয়া হয়েছে।
4. **Debug challenges (ডিবাগ চ্যালেঞ্জ)** — **🤖 AI Debug Generator** — প্রতিবার নতুন র‍্যান্ডম চ্যালেঞ্জ তৈরি করে (API রুট `debug/generate`, অফলাইনে লোকাল জেনারেটর), 120s টাইমার, +15 পয়েন্ট। v2.5: আগের ৭টি স্থির চ্যালেঞ্জ বাদ দেওয়া হয়েছে — এখন শুধু AI জেনারেটর।
5. **Code game (কোড গেম)** — ১২টি লেভেল: চলাচল, রত্ন সংগ্রহ, দেওয়াল এড়ানো, লুপ, লাভা ম্যাজ + ফাংশন, লুপ + if, নেস্টেড লুপ, ফাংশন ধাপ, if / else, আগে নিচে দেখো, লাভা নদী + লুপ, চূড়ান্ত চ্যালেঞ্জ। v2.9.3: মিনি গেম (ট্যাগ মেলানো ও বাগ খোঁজা) বাদ দেওয়া হয়েছে — এখন শুধু হিরো অ্যাডভেঞ্চারের ১২টি লেভেল।
6. **AI tutor (AI টিউটর)** — কীওয়ার্ড-ভিত্তিক বাংলা/ইংরেজি উত্তর ও কোড উদাহরণ। (v2.3-এ Hint বাদ দেওয়া হয়েছে।)
7. ~~Videos (ভিডিও) — v2.3-এ বাদ দেওয়া হয়েছে।~~
8. **Projects (প্রজেক্ট)** — 8টি: Personal Profile Page, Calculator, To-Do App, Landing Page, Quiz App, Image Gallery, Rock-Paper-Scissors Game, Countdown Timer — ধাপে ধাপে, কাজের কোডসহ।
9. **Badges, points & leaderboard (ব্যাজ, পয়েন্ট ও লিডারবোর্ড)** — 8টি ব্যাজ, পাঠে +10, গেমে +30, কুইজ পাসে +20 পয়েন্ট; লেভেল = floor(points/100)+1। লিডারবোর্ডে শুধু রেজিস্টার করা ব্যবহারকারীরা দেখা যায় (v2.3)।
10. **Profile, streak & certificate (প্রোফাইল, স্ট্রিক ও সার্টিফিকেট)** — স্ট্রিক, প্রোফাইল/অ্যাভাটার, নোটিফিকেশন এবং ট্র্যাকভিত্তিক সার্টিফিকেট। HTML/CSS/JavaScript-এর প্রতিটি ট্র্যাকের ৮০টি লেসন শেষ হলে সংশ্লিষ্ট সার্টিফিকেট আনলক হয়; লাইভ নাম প্রিভিউ, Kaushan Script নামের ফন্ট, আলাদা Orange/Blue/Gold থিম এবং A4 Landscape Print → Save as PDF সমর্থিত। v2.4: ড্যাশবোর্ডে **📅 Daily Task** — প্রতিদিন নতুন কাজ (পাঠ/কুইজ/গেম/ডিবাগ), সম্পন্ন করলে +20 পয়েন্ট, দৈনিক স্ট্রিকসহ।
11. **Bengali + English, light/dark theme (বাংলা + ইংরেজি, লাইট/ডার্ক থিম)** — ভাষা ও থিম সেটিংস সার্ভারে সংরক্ষিত হয়।

## চালানো / How to run

প্রয়োজন: PHP 8+ (SQLite সহ)। কোনো বাইরের CDN লাগে না; ডেটা লোকাল।

```bash
php -S localhost:8000 -t public
```

### XAMPP (Windows) / XAMPP দিয়ে চালানো

MySQL লাগবে না — ডেটাবেস SQLite। শুধু Apache চালু করো:

1. XAMPP Control Panel থেকে **Apache Start** করো।
2. `codeplay` ফোল্ডারটি `C:\xampp\htdocs\codeplay` এ রাখো।
3. ব্রাউজারে খোলো: `http://localhost/codeplay/public/`

`http://localhost/` দিয়ে খুলতে চাইলে `codeplay/public/` ফোল্ডারের ভেতরের সবকিছু `C:\xampp\htdocs\`-এ কপি করো।

অথবা স্ক্রিপ্ট দিয়ে:

```bash
bash run.sh
```

Windows-এ `run.bat` ডাবল-ক্লিক করো। তারপর ব্রাউজারে খোলো: http://localhost:8000

প্রথমবার চালালে SQLite ডেটাবেস নিজে থেকেই তৈরি হয়: `database/codeplay.sqlite`।

## ডেমো অ্যাকাউন্ট / Demo account


ডেমো ব্যবহারকারীর 120 পয়েন্ট, 3 দিনের স্ট্রিক ও লেভেল 2 আছে।


### সার্টিফিকেট / Certificates

- HTML: Orange theme + `</>` shield; CSS: Blue theme + `#` shield; JavaScript: Gold theme + `JS` shield.
- সার্টিফিকেট পেজে নাম লিখলে তিনটি প্রিভিউতেই সঙ্গে সঙ্গে আপডেট হয়।
- সংশ্লিষ্ট ট্র্যাকের ৮০টি লেসন সম্পন্ন না হওয়া পর্যন্ত ডাউনলোড/প্রিন্ট লক থাকবে।
- Download বাটনে ক্লিক করে Print dialog-এ **A4**, **Landscape**, এবং **Save as PDF** নির্বাচন করুন।
- নামের Kaushan Script ফন্ট লোড করতে ইন্টারনেট সংযোগে Google Fonts ব্যবহৃত হয়; সংযোগ না থাকলে cursive fallback দেখা যাবে।

## API সংক্ষেপ / API summary

বেস: `http://localhost:8000/api/index.php?route=...` — সব উত্তর JSON (`{"ok": true, ...}`)। বিস্তারিত দেখো [`docs/API.md`](docs/API.md)।

| Route | Method | কাজ |
|---|---|---|
| `auth/register` | POST | নাম, ইমেইল, পাসওয়ার্ড দিয়ে নিবন্ধন |
| `auth/login` | POST | লগইন, token + user দেয় |
| `auth/logout` | POST | টোকেন মুছে লগআউট |
| `auth/forgot` | POST | ইমেইলে reset token তৈরি করে (ডেমো: মেইল পাঠানো হয় না) |
| `auth/reset` | POST | reset token + নতুন পাসওয়ার্ড |
| `profile` | GET / POST | প্রোফাইল দেখা / বদলানো (অ্যাভাটার base64 সহ) |
| `lessons` | GET | পাঠের অগ্রগতি (subject / lesson_id ফিল্টার) |
| `progress` | POST | পাঠ সম্পূর্ণ করা, +10 পয়েন্ট |
| `game` | POST | গেম লেভেল সম্পূর্ণ করা, +30 পয়েন্ট |
| `quiz/generate` | GET / POST | AI কুইজ তৈরি — বিষয় (html/css/js/All) দিলে ২০টি নতুন প্রশ্ন দেয় (৮ Basic / ৭ Intermediate / ৫ Advanced) |
| `quiz` | POST | কুইজ জমা দেওয়া, পাস করলে +20 পয়েন্ট |
| `leaderboard` | GET | শুধু রেজিস্টার করা ব্যবহারকারী, weekly points অনুযায়ী |
| `tutor` | POST | প্রশ্নের কীওয়ার্ড-ভিত্তিক উত্তর |
| `tutor/hint` | POST | পুরনো রুট — ফ্রন্টএন্ড v2.3 থেকে আর কল করে না (backward compatibility-র জন্য রাখা আছে) |
| `certificate` | GET | লেভেল 5+ হলে সার্টিফিকেট যোগ্যতা |
| `notifications` | GET / POST | নোটিফিকেশন তালিকা / পড়া হিসেবে চিহ্নিত করা |
| `settings` | POST | ভাষা (bn/en) ও থিম (light/dark) |

অথেনটিকেশন: `Authorization: Bearer <token>` অথবা `?token=<token>`।

## প্রজেক্ট কাঠামো / Project structure

```
codeplay/
├── public/
│   ├── index.html              # মূল পেজ (অন্য এজেন্টের দায়িত্ব)
│   ├── api/
│   │   ├── config.php          # SQLite, PDO, JSON হেল্পার, টোকেন অথ, CORS, সিড
│   │   └── index.php           # রাউটার: সব API রুট
│   └── assets/
│       ├── css/style.css       # স্টাইল (অন্য এজেন্টের দায়িত্ব)
│       └── js/
│           ├── data.js         # 240 পাঠ, গেম, ব্যাজ, প্রজেক্ট, টিউটর KB
│           └── app.js          # ফ্রন্টএন্ড অ্যাপ (অন্য এজেন্টের দায়িত্ব)
├── database/
│   └── codeplay.sqlite         # প্রথম রানে নিজে থেকে তৈরি হয়
├── docs/
│   └── API.md                  # API ডকুমেন্টেশন
├── README.md
├── run.sh                      # php -S localhost:8000 -t public
└── run.bat                     # Windows-এর জন্য একই কাজ
```

## ডেটা / Data

`public/assets/js/data.js` এ `window.CODEPLAY_DATA` আছে: `lessons` (240), `gameLevels` (6), `badges` (8), `projects` (8), `tutorKB` (14)। কুইজ ও ডিবাগ চ্যালেঞ্জ এখন AI জেনারেটর তৈরি করে (v2.5) — data.js-এ স্থির প্রশ্ন/চ্যালেঞ্জ আর নেই।

v1: footer theke "Made for learners in Bangladesh and beyond 🇧🇩" ar "✓ JS OK • 240 lessons" lekha sorano hoyeche — footer-e ekhon shudhu version (v1) dekhay.

## আলাদা ZIP প্যাকেজ / Separate ZIP packages

প্রজেক্টটি একই folder structure বজায় রেখে আলাদা ZIP-এ ভাগ করা হয়েছে। সব ZIP extract করলে
একই `codeplay/` folder-এ merge হবে; তাই ফাইল overwrite করার আগে backup রাখবে।

- `codeplay-html.zip` — HTML entry page
- `codeplay-css.zip` — CSS stylesheet
- `codeplay-javascript.zip` — frontend application logic + learning data
- `codeplay-backend-php.zip` — PHP API
- `codeplay-images.zip` — image assets
- `codeplay-docs-tools.zip` — README, developer guide, API guide, setup scripts
- `codeplay-full-project.zip` — সম্পূর্ণ project একসাথে

বিস্তারিত folder map ও coding convention: [`docs/PACKAGE_GUIDE.md`](docs/PACKAGE_GUIDE.md)।


<<<<<<< HEAD


=======
Foysal
1111222
>>>>>>> 380bdfe9dc03531232e03e1b9cf0203219a45c05

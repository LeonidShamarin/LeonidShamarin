[English](README.md) | **Українська**

# Вітаю, я Леонід Шамарін 👋

**AI Automation Engineer (n8n / JavaScript / Python)**: інтеграції з ERP/CRM і маркетплейсами.
Full-stack розробник з фокусом на AI.

[![Роль](https://img.shields.io/badge/AI_Automation_Engineer-n8n_·_Python_·_JavaScript-6C4DF6)](https://github.com/LeonidShamarin)
[![Портфоліо](https://img.shields.io/badge/Портфоліо-Відкрити-0A7B70)](https://portfolio-shamarin-leonid.vercel.app/uk/avtomatyzator-biznesu)
[![Місто](https://img.shields.io/badge/Львів-Україна-green)](https://www.google.com/maps/place/Lviv)
[![Email](https://img.shields.io/badge/Email-leonideko1@gmail.com-red)](mailto:leonideko1@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Профіль-blue)](https://www.linkedin.com/in/leonid-shamarin/)

---

## 🚀 Про мене

Роблю автоматизацію процесів, інтеграції для e-commerce і власні мікросервіси на Python. Для
європейського ритейлера з кількома брендами це **понад 350 воркфлоу в n8n і Windmill**, **понад 5
сервісів на FastAPI/Flask** на Coolify та інтеграції з **понад 11 маркетплейсами**, разом з
інфраструктурою: Docker, Hetzner, Cloudflare, автодеплой з GitHub.

Інтеграції глибокі (Odoo через JSON-RPC, Bitrix24, VTEX, Metro DE, eBay, Mirakl), а найбільше мені
цікава робота з AI: визначення категорій і контенту зі структурованими відповідями та запасними
моделями, пошук по базах документів і агенти, які зупиняються і питають людину перед незворотною
дією. Досвід у фронтенді дозволяє зробити систему повністю, від даних до інтерфейсу.

---

## 🏆 Вибрані проєкти

Проєкти з автоматизації та AI, кожен із них **виміряний, а не просто показаний**. Цифри нижче з
власних тестових наборів або симуляцій кожного проєкту.

### [Voice CRM Agent](https://github.com/LeonidShamarin/voice-crm-agent) · [демо](https://voice-crm-agent-271417283995.us-central1.run.app)
Голосовий агент, який працює в EspoCRM під час розмови: додає, знаходить і змінює контакти, ставить
нагадування. Заповнює справжню веб-форму, зачитує дані і чекає на чітке "так". **Модель пропонує,
вирішує код**: після збереження запис відкривається знову і звіряється з домовленим. Англійська і
українська.

### [Outbound Lead Engine](https://github.com/LeonidShamarin/outbound-lead-engine) · [демо](https://outbound-lead-engine.vercel.app)
Конвеєр пошуку лідів на синтетичних даних: збагачення, яке спершу питає найдешевше джерело, оцінка,
листи від LLM з перевіркою, підписані вебхуки. У симуляції початкове правило зупинки гасило **82,9%**
гіпотез, які працювали вдвічі краще за його власний поріг; нове гасить 7,6%, ціною більшої вибірки. 29
з 30 листів правильні з першої відповіді, $0.38 за 1000.

### [Ad Watch](https://github.com/LeonidShamarin/ad-watch) · [демо](https://ad-watch-six.vercel.app)
Щоденний контроль Meta Ads і Google Ads. Надсилає проблеми в Telegram і нічого не змінює в кабінеті,
доки людина не натисне кнопку. Працює на синтетичних акаунтах і тестових серверах зі справжніми
форматами API.

### [Shop Pulse](https://github.com/LeonidShamarin/shop-pulse) · [демо](https://shop-pulse-smoky.vercel.app)
Дашборд магазину зі сповіщеннями і AI-асистентом. Після кожної відповіді код звіряє кожне число і дату
з даними, які отримав асистент. Модель не має доступу до SQL і бази, лише 7 дозволених функцій.

### [Temu, OpenCart і SAP](https://github.com/LeonidShamarin/temu-opencart-sync) · [демо](https://temu-opencart-sync.vercel.app)
Облік продажів і синхронізація залишків для магазину, де головний облік у SAP Business One. Перевірено
на імітації Temu API і в симуляції: 5 прогонів по 30 днів.

### [KB RAG Assistant](https://github.com/LeonidShamarin/kb-rag-assistant) · [демо](https://huggingface.co/spaces/LeonidShamarin/kb-rag-assistant)
Асистент по базі українських нормативних документів, перевірений на **122 контрольних питаннях**.
Найбільше вирішила модель ембедингів: all-MiniLM-L6-v2 дала hit@k 0.584 / MRR 0.372, а
multilingual-e5-small з тими самими 384 вимірами **0.990 / 0.955**. Найкращим став гібридний пошук з
українським стемером: 1.000 / 0.967. Відповіді посилаються на джерело, а коли даних немає, асистент
відмовляється, а не вигадує.

### [Doc to CRM](https://github.com/LeonidShamarin/doc-to-crm) · [демо](https://doc-to-crm.vercel.app)
Читає рахунки і накладні, PDF або фото з телефона, у записи обліку, а сумнівне віддає на перевірку
людині. **90% із 40 документів повністю правильні**; на перевірку потрапляє 88,9% проблемних без
хибних тривог. Власна впевненість моделі була 1.00 на 36 з 40 документів, зокрема й на помилкових, тому
рішення ухвалюють перехресні перевірки.

### [Inbox Agent](https://github.com/LeonidShamarin/inbox-agent) · [демо](https://inbox-agent-demo.vercel.app)
Агент з інструментами, який розбирає чергу звернень і **зупиняється перед незворотними діями**. Під час
перевірки він спробував 6 таких дій, і жодна не виконалася без людини. 2,62 кроку на сценарій при ліміті
6, $1.16 за 1000 звернень.

### [AI Request Classifier](https://github.com/LeonidShamarin/request-classifier-ai) · [демо](https://request-classifier-ai.vercel.app)
Перетворює внутрішні запити у довільній формі на структуровані записи: категорія, пріоритет, відділ,
підсумок. Для кожного виду збою API своя обробка, і жоден запит не губиться: якщо всі спроби невдалі, він
потрапляє в результат з позначкою для людини.

### [Lead Processor](https://github.com/LeonidShamarin/lead-processor) · [демо](https://lead-processor-eight.vercel.app)
Сервіс, який приймає заявку з лендингу, впорядковує її, оцінює через LLM і паралельно надсилає в Airtable
і Telegram. Якщо один з них не працює, лід не губиться; якщо не працює модель, оцінку дають правила.

Більше проєктів, зокрема фронтенд, у
**[портфоліо](https://portfolio-shamarin-leonid.vercel.app/)**.

---

## 🛠️ Навички

- **Автоматизація:** n8n.io, Windmill, проєктування REST і вебхуків
- **Мови:** Python, JavaScript, TypeScript, Node.js
- **Веб на Python:** FastAPI, Flask, uvicorn, gunicorn, pydantic, pytest
- **AI:** OpenAI, Google Gemini, xAI Grok (разом з Vision), Anthropic Claude, RAG, структуровані відповіді і запасні моделі
- **Автоматизація браузера:** Playwright (Chromium), TOTP/2FA
- **DevOps:** Docker, Coolify, Hetzner, Cloudflare, GitHub Actions
- **Хмара і зображення:** AWS (S3, CloudFront, IAM, Lambda), Thumbor
- **ERP / CRM:** Odoo (JSON-RPC), Bitrix24
- **Маркетплейси:** eBay, Bol.com, Mirakl, VTEX (OBI), Metro DE, Praktiker.de, Aukro, Okazii, Pigu
- **Фронтенд:** React.js, Angular, Redux, HTML5, CSS3, Sass, TailwindCSS, Material-UI, Bootstrap
- **Дані:** Supabase, MongoDB, SQL, Firebase, Airtable, Google Sheets API
- **Тестування:** pytest, Jest, React Testing Library, SonarQube

---

## 💼 Досвід

### Developer, n8n / JavaScript / Python, Hajus AG
*06/2025 - 07/2026*

Понад 350 воркфлоу для понад 11 європейських маркетплейсів; понад 5 мікросервісів на Python у
продакшені на Coolify; перенесення автопублікації OBI/VTEX з n8n на Windmill з визначенням категорій,
розмірів і атрибутів через AI; система аналізу цін на даних замовлень Bitrix24; обробка зображень на AWS
(S3 + CloudFront + Thumbor), що скоротила витрати на хостинг приблизно на 70%.

### Front-End розробник (стажування), SoftServe LLC
*11/2023 - 11/2024*

Застосунки на React/TypeScript з бекендом на Node.js/MongoDB, CI через GitHub Actions, модульні тести на
Jest.

### Інженер проєктів, Eco-Techgroup LLC
*06/2016 - 10/2022*

Повне ведення інженерних проєктів: команди різних спеціалістів, закупівлі, бюджет, спілкування з
клієнтами.

---

## 🎓 Сертифікати

Перелік із посиланнями на перевірку є в [англійській версії](README.md#-certificates), скани в
[теці на Drive](https://drive.google.com/drive/folders/1HmTlgvKdW3XtKHc_6xuCmTRQtIqBiuuJ?usp=drive_link).

**Освіта:** магістр комп'ютерних наук з відзнакою, Європейський університет (10/2022 - 01/2024)

---

## 📫 Контакти

- **Email**: [leonideko1@gmail.com](mailto:leonideko1@gmail.com)
- **LinkedIn**: [Leonid Shamarin](https://www.linkedin.com/in/leonid-shamarin/)
- **Портфоліо**: [portfolio-shamarin-leonid.vercel.app](https://portfolio-shamarin-leonid.vercel.app/)

Відкритий до роботи з автоматизації, інтеграцій та AI.

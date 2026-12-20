# Иван Ованисянц (`@huqiogg89`)

**Разработчик автоматизации бизнес-процессов · AI Product Builder** (MVP, Python, Next.js, Telegram-боты и Mini Apps, REST API, LLM-интеграции, n8n / Make, Docker).

Собираю и довожу до продакшна рабочие MVP, внутренние сервисы, парсеры и ботов от идеи и ТЗ до деплоя на Linux / Vercel — с фокусом на бизнес-логику, интеграции по API и проверку крайних кейсов. Студент 3 курса ИГУ («Международные отношения», 1 место во Всероссийском конкурсе по востоковедению 2026, зимняя школа по ИИ в Beijing Institute of Technology).

---

## Живые MVP и ключевые кейсы *(задача → решение → результат)*

- [**`plazma-buyer-portal`**](https://github.com/huqiogg89/plazma-buyer-portal) · [**Live Demo**](https://plazma-buyer-portal.vercel.app)
  - *Задача:* сделать понятный B2B-кабинет покупателя под заявку со статусами, частичным подбором позиций и счётом.
  - *Решение и результат:* за 1 день собран и задеплоен на Vercel прототип (`Next.js 15`, `React 19`, `TypeScript`, `Tailwind v4`, `Motion`) с 5-шаговым интерактивным степпером, поиском и сортировкой позиций, корректным расчётом в копейках без искажения «неподобранных» строк, PDF-счётом и `4/4` unit-тестами `Vitest`.

- [**`Alma_landing_and_quiz`**](https://github.com/huqiogg89/Alma_landing_and_quiz)
  - *Задача:* автоматизировать лидогенерацию и квалификацию B2B/health-клиентов без участия менеджера.
  - *Решение и результат:* продакшн-система с лендингом, скоринг-квизом, генерацией персональных PDF-отчётов, админ-панелью и доставкой через Telegram-бота (`Python`, `Flask`, `Gunicorn`, `PostgreSQL`, `Docker`, `Nginx`, `Playwright`).

- **Telegram Shop & Mini App** *(приватный продакшн-проект)*
  - *Задача:* запустить автономную продажу цифровых товаров с веб-витриной внутри Telegram.
  - *Решение и результат:* пользовательский и админский боты (`aiogram 3`), асинхронный `REST API` (`aiohttp`), `SQLite`, 4 платёжных шлюза через `Webhooks` и Mini App на Vercel — система обработала ~50 заказов и работает 24/7 на Ubuntu (`systemd` + Cloudflare Tunnel).

- **Threads Autopilot** *(приватный продакшн-проект)*
  - *Задача:* автоматизировать регулярный контент-продакшн и публикацию веток.
  - *Решение и результат:* сервис автокопирайтинга и отложенного постинга по расписанию на `FastAPI`, `aiogram 3`, `Gemini API`, `Meta Threads API`, `FFmpeg` и `Whisper` с автодеплоем из GitHub на Ubuntu (`systemd`).

- **Система OSINT-мониторинга для Дипакадемии МИД РФ** *(учебная практика / коммерческий проект)*
  - *Задача:* автоматизировать ежедневный сбор и отбор международной аналитики для научного состава.
  - *Решение и результат:* закрытый парсер ресурсов на 4 языках (включая китайский), многоступенчатый скоринг, перевод и саммаризация через LLM API с выдачей в Telegram Mini App.

- **AdPulse AI** *(командная разработка через Private Fork / PR)*
  - *Задача:* обновить интерфейс и мультиязычность платформы маркетинговой разведки.
  - *Решение и результат:* редизайн B2B-кабинета, экрана входа и навигации на `Next.js 16`, `React 19`, `Tailwind CSS`, подключение к `JSON API v1`, 6-язычная локализация и прохождение CI (`pytest`).

---

## Другие открытые утилиты и исследования

| Репозиторий | Что делает | Стек |
|---|---|---|
| [**Analysis_of_Digital_Silk_Road**](https://github.com/huqiogg89/Analysis_of_Digital_Silk_Road) | Сбор, очистка и визуализация базы технологических проектов КНР в странах АСЕАН (85+ проектов, 145 источников; 1 место на Всероссийском конкурсе, БГПУ 2026) | Python, парсинг данных, CSV/Excel, графики |
| [**Parser_YouTube_Comments_No_API**](https://github.com/huqiogg89/Parser_YouTube_Comments_No_API) | Выгрузка и фильтрация комментариев YouTube без официального API-ключа с экспортом в CSV | Python, yt-dlp, CSV |
| [**Parser_VK_Comments**](https://github.com/huqiogg89/Parser_VK_Comments) | CLI-утилита и модуль для сбора постов и комментариев сообществ ВКонтакте за период | Python, VK API, CSV |
| [**MD_2_PDF**](https://github.com/huqiogg89/MD_2_PDF) | Конвертер Markdown-документов в PDF с модульной архитектурой | Python |
| [**Skill_Revenue_search_companies**](https://github.com/huqiogg89/Skill_Revenue_search_companies) *(и коллекция AI-скиллов)* | Специализированные AI-скиллы для исследования выручки компаний, отраслевых кейсов и продуктового анализа | Prompt Engineering, AI Agents, Markdown |

---

## Технологический стек

- **Backend и боты:** Python, FastAPI, aiohttp, Flask, aiogram 3, REST API, Webhooks, JSON, httpx, pydantic
- **Frontend и MVP:** Next.js 15/16, React 19, TypeScript, Tailwind CSS, Motion, Vercel
- **Базы данных и парсинг:** PostgreSQL, SQLite, SQL, парсинг и очистка данных (`yt-dlp`, VK API, Apify), CSV / Excel
- **Автоматизация и AI:** n8n, Make.com, LLM API (OpenAI, Claude, Gemini), AI-агенты, промпт-инжиниринг, Cursor, Claude Code
- **Инфраструктура и тестирование:** Docker, Docker Compose, Linux (Ubuntu, `systemd`), Nginx, Git, GitHub, Cloudflare Tunnel/Workers, `pytest`, `Vitest`, `Playwright`
- **Языки:** Русский (родной), Английский (B2), Китайский (уровень B2 / оценка преподавателя HSK 5, без сертификата)

---

## Контакты

- **Telegram:** [`@oooo12345oooo`](https://t.me/oooo12345oooo)
- **Email:** `huqiogg89@gmail.com`
- **Локация:** Иркутск (удалённая работа, готов к графику по МСК)

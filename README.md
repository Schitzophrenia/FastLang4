# FastLang
## О проекте

FastLang - это веб-сервис для изучения иностранных языков, который помогает сделать обучение более удобным и интересным.

Идея проекта заключается в том, чтобы объединить практику общения, интерактивные задания и учебные материалы на одной платформе. Мы считаем, что для изучения языка недостаточно только запоминать слова и учить грамматику - важно также регулярно использовать язык на практике.

## Основные возможности

- **Поиск языкового партнёра** - возможность найти человека для практики иностранного языка.
- **Интерактивные задания** - короткие упражнения для развития языковых навыков.
- **Обратная связь от ИИ** - помощь в обнаружении ошибок и улучшении знаний.
- **Курсы и учебные материалы** - дополнительные ресурсы для изучения языков.

## Используемые технологии

При разработке проекта использовались следующие технологии:

- HTML - структура страниц сайта.
- CSS и SCSS - оформление и стилизация интерфейса.
- JavaScript - интерактивность и функциональность сайта.
- Дополнительные плагины - расширение возможностей интерфейса.
- MongoDB - хранение данных.

Серверная часть отвечает за обработку запросов и взаимодействие с базой данных.

## Демо-версия

Проект размещён на платформе Railway и доступен по ссылке:
https://fastlang-production.up.railway.app/index.html

## Запуск проекта

Для запуска фронтенда локально:

1. Склонируйте репозиторий:
   ```bash
   git clone https://github.com/Narn1a/FastLang.git
   ```
2. Откройте папку проекта.
3. Откройте файл `index.html` в браузере.

Для запуска серверной части следуйте инструкциям в папке бэкенда. Перед запуском необходимо настроить переменные окружения и подключение к MongoDB.

## Команда проекта

FastLang - студенческий стартап, разработанный командой из четырёх человек.

- **Лаврушин Михаил** - [backend/frontend разработка].
- **Ерболат Молдир** - [разработка и оформление страниц сайта].
- **Базарбекова Аружан** - [роль и вклад в проект].
- **Арыстан** - [роль и вклад в проект].

## Наша цель

Мы хотим сделать изучение иностранных языков более доступным и практичным, объединив общение, упражнения и учебные материалы в одном сервисе.


## What's new in v4

- **AI tutor** - a chat bubble on every lesson and course page. Set `OPENAI_API_KEY` (and optionally `OPENAI_MODEL`, default `gpt-4o-mini`) before `node server.js` for full AI answers. Without a key a basic built-in tutor still explains the lesson, quizzes and gives memory tips. The tutor reads the real lesson page on the server, so it always knows what you are studying.
- **Progress path** - each course overview is now a winding Duolingo-style path with locked / current / done lessons, an animated trail, XP and a day streak.
- **Reward chest** - finishing every lesson unlocks the chest at the end of the path. Opening it grants coins (150 for the main courses, 250 for the advanced ones). A chest can only be opened once per course.
- **Shop** (`shop.html`) - spend coins on Streak Freezes, path themes, chest skins and badges.
- **Advanced courses** - Advanced English, Advanced Japanese and Advanced Italian (6 lessons each), linked from `courses.html`.

Logged-in users have progress, coins and purchases saved on the server (in `data/users.json` or MongoDB). Guests keep them in the browser. All game rules live in `public/js/fl_core.js`, shared by the browser and the server. Courses and shop items are defined in `public/data/catalog.json`.

```
npm start                              # basic tutor
OPENAI_API_KEY=sk-... npm start        # full AI tutor (OpenAI)
```


## What's new in v5

- **Tutor that never goes silent** - if the AI key is missing or invalid (or the AI call fails), the chat now answers from ~55 predetermined, keyword-matched answers (`public/js/fl_tutor.js`): study plans, memory tricks, pronunciation, how coins/chests/the shop work, and grammar topics for English, Japanese and Italian. It also explains any word or phrase from the lesson you are on, runs quizzes and checks your answers, and offers clickable follow-up questions. A rejected key is remembered for 10 minutes so the API is not hit on every message. If the server itself cannot be reached, the same tutor runs in the browser. To add answers, edit the `KB` list in `fl_tutor.js`.
- **New courses** - Intermediate English, Introduction to Kanji and Intermediate Italian (8 lessons each, 200 coin chests). Each language now runs Introductory (10) -> Intermediate (8) -> Advanced (6). Definitions live in `public/data/catalog.json`.
- **Courses landing page** - new hero banner, patterned section backgrounds and nine custom cover illustrations (`public/images/courses_hero.svg`, `courses_pattern.svg`, `images/courses/*.svg`), with real course descriptions and lesson counts. Styles are in `styles/courses_landing.css`.


## What's new in v6

- **~90 more instant tutor answers** (`public/js/fl_tutor.js`, now 144 entries). A built-in phrasebook for English, Japanese and Italian: greetings, introductions, thank you / sorry, restaurant, directions, shopping, hotel, emergencies, numbers, days, colours, family, weather, telling the time, small talk, hobbies, jobs, opinions, invitations, polite requests, toasts and celebrations. Plus many more grammar answers (English tenses, comparatives, passive, idioms; Japanese adjectives, negatives, past, たい, question words, あります/います, dakuten, typing Japanese; Italian present tense, possessives, prepositions, piacere, reflexive verbs, future, conditional, accents), study advice (speed, immersion, shadowing, review schedule, goals, exams), small talk and jokes. Entries can carry a weight `w` so a specific phrase request beats a generic keyword. To add more, append to `PH` (phrasebook topics) or `KB2`.
- **Partner chat** (`partner.html`, open to everyone) - live one-to-one chat between two users. Visitors who are not logged in chat as anonymous guests ("Guest 4821", marked with a *guest* tag, identified by a random `gid` cookie, 20 messages a minute); registered users keep their own name. The menu item is written into every page's HTML.
- **One page background**: `public/styles/site_bg.css` (loaded last on every page) gives all pages the Courses page look: soft grey with the faint letter pattern.
  - Pick the language you speak and the one you are learning; **Find me a partner** suggests an online user whose languages fit yours.
  - Live delivery, "is typing...", read receipts (✓ / ✓✓), unread badges, online/offline dots, and messages saved so a conversation can continue later (offline users see them on their next visit).
  - Technology: **Server-Sent Events** for the live stream (`GET /api/pchat/stream`) plus normal JSON POSTs for sending. No new dependencies, and it works behind proxies such as Railway. Server code is in `pchat.js`; the page is `public/partner.html` with `public/js/partner.js` and `public/styles/partner.css`.
  - Storage: messages go to MongoDB (`messages` collection) when `MONGODB_URI` is set, otherwise to `DATA_DIR/messages.json`. On Railway attach a volume and set `DATA_DIR` to its path, otherwise the JSON file is lost on redeploy.
  - Safety: only a public id and display name are shown to other users (never the email), 1000-character limit, rate limits, all text rendered as plain text (no HTML injection).
  - Runs as one server process (online users are tracked in memory). To run several instances you would need a shared pub/sub such as Redis.


## What's new in v7

- **AI tutor now runs on OpenAI.** The server calls the OpenAI Chat Completions API (`POST /v1/chat/completions`) with `OPENAI_API_KEY`. The system prompt, the lesson context the tutor reads from the page, the rate limits and the built-in fallback tutor are unchanged. The key stays on the server and is never sent to the browser.
  - `OPENAI_API_KEY` - your key (starts with `sk-`). Without it the built-in tutor answers.
  - `OPENAI_MODEL` - optional, default `gpt-4o-mini`. Any chat model your key can use works.
  - `OPENAI_BASE_URL` - optional, default `https://api.openai.com/v1` (for Azure, OpenRouter or a proxy).
  - You can put these in a file named `.env` next to `server.js` (see `.env.example`); real environment variables win over the file. On Railway add them under *Variables*.
  - A rejected key, or an account with no credit left (`insufficient_quota`), is remembered for 10 minutes and the built-in answers are used meanwhile.
- **Reviews** (`reviews.html`, menu item *Reviews* on every page, plus a "What learners say" strip on the home page once there are reviews).
  - Anyone can read reviews at any time, logged in or not. Filter by course, sort by newest or highest rated, see the average and a bar per star.
  - Logged-in users can write one review (1-5 stars, optional course, 5-1000 characters). Writing again edits it, and it can be deleted. Guests are asked to log in to write.
  - Only the display name is shown, never the email. Text is rendered as plain text, writes are rate limited (10 per hour per user).
  - Storage: MongoDB (`reviews` collection) when `MONGODB_URI` is set, otherwise `DATA_DIR/reviews.json` (attach a volume on Railway, as for messages). Server code is in `reviews.js`, the page is `public/reviews.html` with `public/js/reviews.js` and `public/styles/reviews.css`.
  - API: `GET /api/reviews?course=&sort=new|top&limit=&offset=`, `POST /api/reviews`, `DELETE /api/reviews`.

# AI Web Presenter — план реализации

## Продукт

Универсальный AI-инструмент: пользователь указывает URL (и опции), система анализирует приложение, строит сценарий и проводит **живую** презентацию на реальном сайте — автонавигация, озвучка, субтитры; воспроизведение можно останавливать и повторять.

### Флоу

```


Логин → URL (+описание, креды, язык, длительность) → анализ → план → ревью/редактирование → Play → действия на сайте + TTS + субтитры
```

## Архитектура (без отдельного FastAPI)

| Слой | Роль |
|------|------|
| **Next.js (App Router)** | UI, auth, REST API, вызовы AI/TTS, БД; прогресс в UI — **SSE или polling** |
| **PostgreSQL** | Пользователи, презентации, анализы, планы, шаги, сессии, очередь команд |
| **Chrome Extension (MV3)** | Исполнение на целевой вкладке: DOM, клики, скролл, навигация, субтитры, аудио |

**Почему extension:** обход Same-Origin Policy, управление любым открытым сайтом без стриминга «видео с экрана» как основного режима.

### Связь без обязательного WebSocket

- **Браузер (веб-приложение) ↔ Next.js:** HTTP + при длинных задачах **SSE** (`/api/.../events`) или polling по `jobId` / `sessionId`.
- **Extension ↔ Next.js:** `GET` следующей команды (короткий **polling** или long polling) + `POST` результата (`command_completed`, `dom_snapshot`, ошибки).

AI-провайдеры (Claude/OpenAI) вызываются **только с сервера** (HTTPS request/response; при необходимости стриминг ответа провайдера — тот же HTTP). Extension **не хранит** API-ключи.

### Схема

```
┌─────────────────┐     HTTPS (poll + POST)      ┌──────────────────────┐
│ Chrome Extension │ ◄──────────────────────────► │ Next.js              │
│ (content + SW)   │                               │ API + Auth + DB      │
└────────┬────────┘                               │ AI + TTS             │
         │ executes on tab                        └──────────┬───────────┘
         ▼                                                    │
   Живой целевой сайт                              ┌──────────▼───────────┐
                                                    │ PostgreSQL           │
                                                    └──────────────────────┘
┌─────────────────┐     HTTPS + SSE/poll         ┌──────────────────────┐
│ Web App (Next)  │ ◄──────────────────────────► │ (тот же Next.js)     │
└─────────────────┘                               └──────────────────────┘
```

## Модули extension (MV3)

| Модуль | Задача |
|--------|--------|
| Service Worker | Polling API, маршрутизация сообщений в content script, `chrome.alarms` + keep-alive (избежать убийства SW) |
| Content script | Извлечение DOM, выполнение действий, Shadow DOM overlay субтитров, `<audio>` по URL |
| Popup | Статус, ссылка на веб-приложение, подсказка «откройте вкладку с целевым сайтом» |

**Селекторы (приоритет):** `data-testid` → `id` → `aria-label` → текстовые эвристики → CSS path.

**Service Worker:** состояние сессии в `chrome.storage.session`; при рестарте SW — переподключение по сохранённому `sessionId`.

## Данные и API (ориентир)

### Сущности

- `User`, `Presentation`, `PresentationAnalysis`, `PresentationPlan`, `PresentationStep`, `AudioAsset`, `PlaybackSession`
- Очередь команд для extension: тип (`navigate`, `click`, `scroll`, `fill_input`, `extract_dom`, `screenshot`, `show_subtitle`, `play_audio`), payload, статус

### Шаг плана (тип)

```typescript
interface PresentationStep {
  step_number: number
  page_url: string
  title: string
  narration_text: string
  estimated_duration_seconds: number
  actions: StepAction[] // navigate, click, scroll, fill_input, highlight
  wait_after_actions_ms: number
}
```

### Креды для логина на целевом сайте

Хранение на сервере (шифрование, например AES-256-GCM). В extension передаются **однократно** в payload команды `fill_input`, extension их **не персистит**.

## Структура репозитория (предлагаемая)

```
presenter/
├── apps/
│   └── web/                    # Next.js (App Router)
│       ├── app/
│       ├── lib/                # db, ai, tts, encryption, orchestration
│       └── ...
├── packages/
│   └── extension/              # MV3
│       ├── src/background/
│       ├── src/content/
│       ├── src/popup/
│       └── manifest.json
├── docker-compose.yml          # PostgreSQL (локально)
├── IMPLEMENTATION_PLAN.md
└── ...
```

## Фазы реализации

### Фаза 0 — Каркас

- [ ] Репозиторий: `apps/web` + `packages/extension` (или единый каталог по желанию)
- [ ] Next.js: роутинг, БД (Prisma/Drizzle), миграции, регистрация/логин
- [ ] `docker-compose.yml` — Postgres
- [ ] Extension: manifest V3, SW + content + popup-заглушки

### Фаза 1 — Протокол extension без WS

- [ ] Модели сессии воспроизведения и команд
- [ ] API: создать сессию, poll «следующая команда», POST результат
- [ ] Extension: цикл polling + исполнение no-op команд (проверка сквозного пути)

### Фаза 2 — Сбор контекста с живого сайта

- [ ] DOM snapshot (навигация, интерактивы, заголовки, формы, усечённый текст)
- [ ] Скриншот: `chrome.tabs.captureVisibleTab` по команде с сервера
- [ ] Сохранение снапшотов в БД (JSONB)

### Фаза 3 — AI: анализ и план

- [ ] Абстракция провайдера (Claude/OpenAI), ключ пользователя на сервере
- [ ] Use case: обход/сбор страниц через команды extension → AI → `analysis` + черновик плана
- [ ] UI: создание презентации; страница деталей со статусом (SSE/poll)
- [ ] Редактирование плана перед запуском

### Фаза 4 — TTS

- [ ] Генерация аудио по шагам (например Google Cloud TTS), хранение файлов (S3-совместимое / локально в dev)
- [ ] Масштабирование длительности под выбранное пользователем время; при необходимости SSML `prosody`

### Фаза 5 — Playback

- [ ] Extension: исполнение `navigate`, `click`, `scroll`, `fill_input`, субтитры, `play_audio` по URL
- [ ] Серверный оркестратор шагов и очереди команд
- [ ] UI плеера: play / pause / stop / повтор

### Фаза 6 — Надёжность и настройки

- [ ] Fallback селекторы, таймауты, пропуск шага при фатальной ошибке
- [ ] Настройки: провайдер AI, ключ API
- [ ] Документация по установке extension (load unpacked)

## Верификация MVP

1. Поднять Postgres (`docker compose up`) и Next.js (`pnpm dev` / `npm run dev`)
2. Установить extension (Chrome → Extensions → Load unpacked)
3. Регистрация, создание презентации по публичному URL
4. Проверить: анализ → план → правки → воспроизведение с озвучкой и субтитрами на живой вкладке
5. Проверить паузу/стоп/повтор
6. (Опционально) простой сценарий логина с переданными кредами

## Риски

- Хрупкость селекторов при смене вёрстки; SPA и задержки контента — явные ожидания и повторный `extract_dom`
- iframe / canvas / закрытый Shadow DOM — ограниченная автоматизация
- CAPTCHA, 2FA — вне автоматизации MVP
- Юридические ограничения сайтов (ToS) — предупреждение пользователю

## Примечание по хостингу

На **serverless** (например классический Vercel) длинные фоновые задачи и частый polling к одной сессии лучше проектировать через **очередь задач** и/или отдельный long-running worker при росте нагрузки. Для MVP достаточно одного Node-процесса (Docker/VPS) или аккуратного разбиения «запрос → job в БД → worker».

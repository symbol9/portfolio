
# Нефёдов Александр — AI Engineer / Python Backend

Коммерческий опыт: **2+ года**.  
Telegram: [@optinef](https://t.me/optinef) · Email: nefiodovsaha92@gmail.com

## Jurisaw — B2B SaaS для автоматизации банкротства

Платформа ([jurisaw.ru](https://jurisaw.ru)), которая разбирает архивы должника (10–90 PDF/сканов, до 1000+ страниц), извлекает данные, сверяет долги с ФССП и DaData и генерирует готовый пакет судебных документов.

**Роль:** Solo Fullstack / AI Engineer (архитектура, AI-пайплайн, бэкенд, фронтенд, деплой)

**Что сделано под капотом:**
- **AI и разбор PDF:** классификация документов (кредитные отчеты, личные данные, имущество, счета/выписки из банков), извлечение данных через Pydantic Structured Outputs.
- **Мульти-LLM и телеметрия:** роутинг провайдеров ИИ, авторемонт сломанного JSON, замер TTFT/TPS и логирование токенов и стоимости в PostgreSQL, использование локальной модели для обработки персональных данных.
- **Финансовый движок и обогащение:** дедупликация долгов с помощью кода + LLM, поиск цепочек цессий, интеграции с ФССП и DaData (кэш в Redis 14–30 дней), генерация готовых DOCX для отправки в суд.
- **Безопасность и B2B-инфраструктура:** шифрование ПДн на уровне полей БД, каскадное удаление дел, ARQ-воркер (периодически запускается и проверяет: подписки, холды партнёров в реферальной программе, очистка файлов), автобэкап базы данных.
- **Монетизация и коммуникации:** Backend-Driven UI витрина тарифов и пороговых пакетов, счета с ГОСТ QR-кодом, двухуровневая реферальная программа (холд → выплаты), тикет-поддержка, email-рассылки и алерты в Telegram.
- **Frontend (Vue 3 + TS + Pinia):** feature-based архитектура, **Split-Screen вьюер на `PDF.js`** с прыжком к исходному скану/странице и фоновым автосохранением (`PATCH`-очередь), **интерактивный редактор шаблона заявления**, админка с разной статистикой по LLM и задачам, и zero-downtime автообновление SPA.

**Стек:** `Python` · `FastAPI` · `SQLAlchemy` · `PostgreSQL` · `Redis` · `ARQ` · `Pydantic` · `PyMuPDF` · `python-docx` · `Gemini` · `vLLM` · `OpenRouter` · `Gemma 4` · `Vue 3` · `TypeScript` · `Pinia` · `PDF.js` · `Docker` · `Nginx` · `DaData` · `ФССП`

### Скриншоты
> *Все персональные данные и показатели на скриншотах — обезличенные тестовые/мок-данные со stage-окружения.*

<table>
  <tr>
    <th align="center">Лендинг платформы</th>
    <th align="center">Рабочее пространство (ВБФЛ / Арбитраж)</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/jurisaw/landing.png" alt="Лендинг Jurisaw" /></td>
    <td align="center"><img src="assets/jurisaw/workspace.png" alt="Рабочее пространство" /></td>
  </tr>
  <tr>
    <th align="center">Split-Screen проверка со сканом (PDF.js)</th>
    <th align="center">Интерактивный редактор шаблона заявления</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/jurisaw/split-screen.png" alt="Split-Screen проверка" /></td>
    <td align="center"><img src="assets/jurisaw/word-editor.png" alt="Интерактивный редактор шаблонов" /></td>
  </tr>
  <tr>
    <th align="center">Телеметрия генераций и LLM (мок-данные / stage)</th>
    <th align="center">SaaS админ-панель (тарифы и пороги пакетов)</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/jurisaw/admin-llm.png" alt="Телеметрия генераций и LLM (stage)" /></td>
    <td align="center"><img src="assets/jurisaw/admin-tariffs.png" alt="SaaS админ-панель: тарифы" /></td>
  </tr>
  <tr>
    <th align="center">Тарифы и биллинг (Backend-Driven UI)</th>
    <th align="center">Партнёрская программа (треки и выплаты)</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/jurisaw/billing.png" alt="Тарифы и биллинг" /></td>
    <td align="center"><img src="assets/jurisaw/referral.png" alt="Партнёрская программа" /></td>
  </tr>
</table>

<details>
<summary>Архитектура модулей (Backend + Frontend)</summary>

```text
Backend (app/)                              Frontend (src/)
├── api/routers/     # REST & Review        ├── app/             # Layout, Router (SPA auto-update), SEO
├── applications/    # Orchestration        ├── features/
├── core/            # LLM, DB, Crypto      │   ├── admin/       # Телеметрия LLM, биллинг, рассылки
├── domains/                                │   ├── auth/        # B2B-регистрация, OTP, RBAC
│   ├── arbitration/ # Суд, DOCX, шабл.     │   ├── organization/# Настройки, Word-редактор, тарифы
│   ├── vbfl/        # МФЦ                  │   ├── referral/    # Треки, холд, выплаты
│   ├── financial/   # Дедуп, цессии        │   ├── review/      # Split-Screen PDF.js, автосейв
│   ├── billing/     # Счета, рефералка     │   ├── support/     # Тикет-система
│   ├── support/     # Тикеты, Postmark     │   └── workspace/   # Загрузка архивов, polling
│   └── ...          # auth, org, task      ├── pages/           # Views
├── infrastructure/  # PDF, DaData, ФССП    └── shared/          # UI-кит, API-клиент, форматтеры
└── worker/          # ARQ & CRON
```

</details>


## 10minbot — SaaS-конструктор AI-агентов

B2B-платформа ([10minbot.com](https://10minbot.com)) для запуска AI-агентов без кода: единый кабинет для 5 каналов (Telegram, Avito, Max, VK, виджет на сайте), выбор модели, база знаний, биллинг и перехват диалогов оператором.

**Роль:** Backend (FastAPI), AI/RAG, админ-панель, интеграции, деплой, ~90 дней

**Что сделано под капотом:**
- **Архитектура:** слоистый бэкенд (API → сервисы → CRUD → модели БД), транзакции через Unit of Work, роли организаций, i18n и фоновые задачи на Arq + Redis.
- **Провайдеры:** паттерн Factory с единым интерфейсом под 6 LLM (OpenAI, Claude, Gemini, Grok, YandexGPT, Ollama) и унифицированная обработка вебхуков 5 каналов.
- **RAG и AI-логика:** загрузка файлов (Qdrant + S3), парсинг ссылок сайта, песочница тестирования, сбор заявок (с tool calling)/оценок и остановка ИИ при перехвате оператором.
- **Биллинг и прод:** списание кредитов и конвертация валют, подписки/промокоды через ЮKassa, своя админка, Docker Compose (`stage`/`prod`), Nginx, GitHub Actions и интеграционные тесты.

**Стек:** `Python` · `FastAPI` · `SQLAlchemy` · `PostgreSQL` · `Redis` · `Qdrant` · `S3` · `Docker` · `Nginx` · `GitHub Actions` · `pytest` · `ЮKassa`

<table>
  <tr>
    <th align="center">Главная и баланс</th>
    <th align="center">Каналы подключения</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/10minbot/dashboard.png" alt="Дашборд" /></td>
    <td align="center"><img src="assets/10minbot/channels.png" alt="Каналы" /></td>
  </tr>
  <tr>
    <th align="center">Настройка агента и песочница</th>
    <th align="center">Выбор LLM и прайсинг</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/10minbot/agent-setup.png" alt="Настройка" /></td>
    <td align="center"><img src="assets/10minbot/models.png" alt="Модели" /></td>
  </tr>
  <tr>
    <th colspan="2" align="center">Админ-панель (управление AI-моделями)</th>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="assets/10minbot/admin-models.png" alt="Админ-панель: AI Модели" width="75%" /></td>
  </tr>
</table>
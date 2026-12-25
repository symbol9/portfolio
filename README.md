
## 10minbot — SaaS-конструктор AI-агентов

B2B-платформа ([10minbot.com](https://10minbot.com)) для запуска AI-агентов без кода: единый кабинет для 5 каналов (Telegram, Avito, Max, VK, виджет на сайте), выбор модели, база знаний, биллинг и перехват диалогов оператором.

**Роль:** Backend (FastAPI), AI/RAG, админ-панель, интеграции, деплой · *Evmservice, ~90 дней*

**Что сделано под капотом:**
- **Архитектура:** `api/v1 → services → crud → db/models`, транзакции через `UnitOfWork`, роли организаций, i18n, фоновые задачи (`worker.py` + Redis).
- **Фабрики провайдеров:** `ai_factory.py` + `parameter_mapper.py` (единый интерфейс под OpenAI, Claude, Gemini, Grok, YandexGPT, Ollama) и `channel_factory.py` (унифицированные вебхуки 5 каналов).
- **RAG и AI-логика:** загрузка файлов (Qdrant + S3), парсинг ссылок сайта, песочница тестирования, сбор заявок/оценок и остановка ИИ при перехвате оператором.
- **Биллинг и прод:** списание кредитов (`pricing_service`, `currency_service`), подписки и промокоды через ЮKassa, своя админка (`app/admin`), Docker Compose (`dev`/`stage`/`prod`), Nginx, GitHub Actions и интеграционные тесты (`tests/integration/`).

**Стек:** `Python` · `FastAPI` · `SQLAlchemy` · `PostgreSQL` · `Redis` · `Qdrant` · `S3` · `Docker` · `Nginx` · `GitHub Actions` · `pytest` · `ЮKassa`

| Главная и баланс | Каналы подключения |
| :---: | :---: |
| ![Дашборд](assets/10minbot/dashboard.png) | ![Каналы](assets/10minbot/channels.png) |

| Настройка агента и песочница | Выбор LLM и прайсинг |
| :---: | :---: |
| ![Настройка](assets/10minbot/agent-setup.png) | ![Модели](assets/10minbot/models.png) |

</details>
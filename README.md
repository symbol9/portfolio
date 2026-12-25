
## 10minbot — SaaS-конструктор AI-агентов

B2B-платформа ([10minbot.com](https://10minbot.com)) для запуска AI-агентов без кода: единый кабинет для 5 каналов (Telegram, Avito, Max, VK, виджет на сайте), выбор модели, база знаний, биллинг и перехват диалогов оператором.

**Роль:** Backend (FastAPI), AI/RAG, админ-панель, интеграции, деплой · ~90 дней*

**Что сделано под капотом:**
- **Архитектура:** слоистый бэкенд (API → сервисы → CRUD → модели БД), транзакции через Unit of Work, роли организаций, i18n и фоновые задачи на Arq + Redis.
- **Провайдеры:** паттерн Factory с единым интерфейсом под 6 LLM (OpenAI, Claude, Gemini, Grok, YandexGPT, Ollama) и унифицированная обработка вебхуков 5 каналов.
- **RAG и AI-логика:** загрузка файлов (Qdrant + S3), парсинг ссылок сайта, песочница тестирования, сбор заявок/оценок и остановка ИИ при перехвате оператором.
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
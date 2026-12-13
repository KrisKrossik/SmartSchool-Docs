# Архитектура, безопасность, тестирование и CI/CD CodeHogwarts 0.3.0

**Статус документа:** описание релиз-кандидата из архива `CodeHogwarts-Ready` от 13.12.2026.  
**Связанные документы:** `README.md`, `API_Contracts.md`, `requirements.md`, `Database_Schema.md`.

## 1. Что изменилось в версии 0.3.0

В релиз-кандидате frontend и backend разделены на два самостоятельных проекта:

- `codehog-backend` — FastAPI JSON API, бизнес-сценарии, работа с данными, проверка кода и помощник;
- `codehog-frontend` — статическое SPA на HTML, CSS и JavaScript ([отдельный GitHub-репозиторий](https://github.com/alenaalesina057-ctrl/codehog-frontend));
- `SmartSchool-Docs` — аналитическая и проектная документация.

Backend не рендерит HTML, не использует Jinja-шаблоны и не раздаёт frontend-статику. Поиск по `codehog-backend/app` не выявляет `Jinja2Templates`, `TemplateResponse`, `StaticFiles` или `FileResponse`. Frontend получает данные через HTTP JSON API.

## 2. Слои backend и ответственность

```text
Браузер
  │ HTML / CSS / JavaScript
  ▼
codehog-frontend (SPA)
  │ HTTP JSON API, credentials: include
  ▼
codehog-backend
  ├── app/main.py                 создание FastAPI-приложения и middleware
  ├── app/api/routes/             HTTP-маршруты и зависимости
  ├── app/schemas/                Pydantic DTO запросов и ответов
  ├── app/services/               сценарии приложения и бизнес-правила
  ├── app/repositories/           повторно используемые запросы и ownership-проверки
  ├── app/models/                 SQLAlchemy-модели
  ├── app/core/                   middleware безопасности
  ├── app/database.py             engine и сессии SQLAlchemy
  └── app/config.py               настройки окружения
```

Основной поток обработки: **HTTP route → application service → persistence/model → Pydantic response**. `create_app()` собирает FastAPI-приложение, middleware и роутеры; `Depends` предоставляет сессию БД и текущего пользователя. Схемы Pydantic отделяют публичный API от внутренних ORM-моделей.

**Ограничение архитектуры, которое важно не скрывать:** каталоги `repositories` и `services` созданы, но Repository pattern внедрён не сквозным образом. Часть сервисов — например `admin.py`, `economy.py`, `awards.py`, `placement.py`, `course.py` и `prefetch.py` — по-прежнему выполняет запросы SQLAlchemy через `Session` напрямую. Следовательно, разделение HTTP-слоя и бизнес-сценариев достигнуто, но полное отделение persistence-слоя остаётся задачей дальнейшего рефакторинга.

## 3. Независимость frontend и backend

- Frontend хранит `index.html`, JavaScript, CSS, изображения и собственный Node dev server.
- Backend предоставляет JSON и OpenAPI/Swagger; он не знает расположения SPA.
- URL API задаётся через runtime-конфигурацию `CODEHOG_API_BASE_URL`.
- При локальной разработке frontend и backend могут работать на разных origins; backend разрешает только точные origins из `CORS_ORIGINS`.
- В production Caddy маршрутизирует публичные пути к статическому frontend и FastAPI backend, сохраняя процессы и репозитории раздельными.

Основные адреса production, указанные в переданном отчёте:

| Назначение | Адрес |
|---|---|
| Приложение | `https://maks.my/codehog/` |
| Health backend | `https://maks.my/codehog/health` |
| Swagger UI | `https://maks.my/codehog/hog/docs` |
| OpenAPI JSON | `https://maks.my/codehog/hog/openapi.json` |

## 4. Ёжик-помощник: помощь без готового решения

Помощник вызывается через `POST /hog/tasks/{task_id}/assistant`. Он получает вопрос, черновик кода, условие задания и стартовый материал после проверки владельца задания.

Защита состоит из нескольких уровней:

1. В prompt не передаются `task.answer`, `task.solution` и `task.checks`.
2. Прямая просьба выдать правильный ответ или готовое решение отклоняется до вызова модели (`source=policy`).
3. Ответ внешней модели считается недоверенным и проходит серверный фильтр. При обнаружении признаков эталона возвращается локальная подсказка (`source=safety_filter`).
4. Если модель недоступна, используется локальная подсказка (`source=static`).
5. DTO нерешённого задания не содержит `answer`, `solution`, `checks` или `checks_json`.

Помощник должен давать следующий шаг, наводящий вопрос или небольшой эксперимент, но не выполнять задание вместо ученика.

**Ограничение:** фильтр эвристический. Он проверяет прямые запросы и ряд совпадений с эталоном, но не доказывает невозможность выдачи альтернативного или перефразированного решения. Для усиления нужны adversarial-тесты, расширенная проверка ответов и отдельная модерация.

## 5. Безопасность и известные ограничения

| Область | Что реализовано в 0.3.0 | Ограничение |
|---|---|---|
| Пароли | bcrypt-хеширование | Нет функции восстановления пароля |
| Сессии | Подписанные cookie с ограниченным сроком, HttpOnly, настраиваемые Secure/SameSite | Настройки production должны проверяться на реальном домене |
| Доступ | `RequiredUser`, `AdminUser`, ownership-проверки уроков и заданий | Нужны дополнительные тесты на все административные сценарии |
| CORS/Origin | Точный allowlist, отказ от неизвестного Origin для изменяющих запросов | Настройки должны совпадать с фактическим origin frontend |
| HTTP headers | CSP, `X-Frame-Options`, `nosniff`, Referrer Policy, Permissions Policy; HSTS при secure cookie | CSP требует проверки при добавлении новых внешних ресурсов |
| Rate limit | Ограничение для входа/регистрации и помощника | Счётчики хранятся в памяти одного процесса; для нескольких workers нужен общий backend, например Redis |
| SQLite | Foreign keys и busy timeout | Подходит для учебного одноинстансового стенда; при росте записи потребуется оценка PostgreSQL |
| Sandbox | Отдельный Python-процесс, отдельный временный каталог, timeout и resource limits, статические запреты некоторых импортов/вызовов | Это не полноценная изоляция произвольного кода: сеть и файловая система не гарантированно закрыты. Для публичного исполнения нужен контейнер без сети и с ограниченными правами |
| Admin | Аналитика, список пользователей, бонусы, сброс прогресса и служебные действия | Полноценного CRUD-редактора уроков, заданий, мемов и скинов нет |

## 6. Автоматические проверки

### Backend

В проекте определены 9 pytest-тестов:

| Файл | Количество | Основное покрытие |
|---|---:|---|
| `tests/test_application.py` | 4 | Health, JSON-only boundary, security headers, CORS, регистрация/вход/выход, скрытие ответов, ownership, диагностика с нулевого опыта |
| `tests/test_assistant.py` | 3 | Отказ на запрос готового решения, фильтрация ответа модели, отсутствие эталона и скрытых проверок в prompt |
| `tests/test_sandbox.py` | 2 | Запуск корректного кода и отказ на запрещённый вызов |

Команды:

```bash
python -m pip install -r requirements-dev.txt
python -m ruff check app tests
python -m ruff format --check app tests
python -m pytest -q
```

### Frontend

В проекте определены 3 Node-теста:

1. SPA shell, health frontend и runtime-конфигурация API;
2. production base path, frontend assets и граница между frontend routes и backend API;
3. CSP, разрешённый API origin и защита от path traversal.

Команды:

```bash
npm ci
npm run check
npm test
```

`npm run check` проверяет синтаксис JavaScript в статических файлах и `server.mjs`. В переданной копии фактически проверяется 10 JavaScript-файлов.

### Границы тестового покрытия

12 автотестов проверяют критические границы, но не означают полное автоматическое покрытие всех Happy Path. В частности, требуется расширить тесты экономики, конкурентных операций, всех административных действий, полной последовательности уроков и негативных сценариев.

## 7. CI/CD

В backend и frontend предусмотрены отдельные `.github/workflows/ci-cd.yml`.

| Репозиторий | Quality job | Deploy job |
|---|---|---|
| Backend | Python 3.12, установка `requirements-dev.txt`, Ruff, pytest | После успешного quality на `main`: обновление backend, установка production-зависимостей, перезапуск `codehog.service`, health check |
| Frontend | Node 22, `npm ci`, `npm run check`, `npm test` | После успешного quality на `main`: публикация статических файлов, проверка Caddy-конфигурации и reload |

Deploy зависит от успешного quality. Для реального запуска требуются GitHub Secrets `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, `DEPLOY_PORT` и настроенный production environment.

**Статус из переданного архива:** файлы workflows присутствуют и прошли локальный структурный разбор по отчёту Максима. Реальные GitHub Actions в момент формирования архива ещё не запускались; успешный CI/CD можно заявлять только после публикации веток и появления зелёных запусков в GitHub.

## 8. Состояние развёртывания

В `PRODUCTION.md` и `ПРОВЕРКА_ГОТОВНОСТИ.md` Максим указывает, что ручной deploy через Caddy и systemd был выполнен, production health показывал `ai:true`, а живой ответ модели проверялся отдельно от статического fallback. Это зафиксированный отчёт переданной команды; он не заменяет проверку текущего состояния сайта и не доказывает успешность GitHub Actions.

Команды для локальной проверки после установки зависимостей приведены в `codehog-backend/README.md` и `codehog-frontend/README.md`. Инструкции по ручному deploy находятся в каталогах `deploy/` обоих проектов.

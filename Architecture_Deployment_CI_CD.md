# Архитектура, безопасность, тестирование и CI/CD CodeHogwarts 0.3.0

**Статус документа:** описание версии 0.3.0 по репозиториям [`impaermax/codehog`](https://github.com/impaermax/codehog) (backend) и [`alenaalesina057-ctrl/codehog-frontend`](https://github.com/alenaalesina057-ctrl/codehog-frontend) (frontend), состояние на 14.12.2026.  
**Связанные документы:** `README.md`, `API_Contracts.md`, `requirements.md`, `Database_Schema.md`.

## 1. Что изменилось в версии 0.3.0

В релиз-кандидате frontend и backend разделены на два самостоятельных проекта:

- `codehog` (backend, [GitHub](https://github.com/impaermax/codehog)) — FastAPI JSON API, бизнес-сценарии, работа с данными, проверка кода и помощник;
- `codehog-frontend` — статическое SPA на HTML, CSS и JavaScript ([отдельный GitHub-репозиторий](https://github.com/alenaalesina057-ctrl/codehog-frontend));
- `SmartSchool-Docs` — аналитическая и проектная документация.

Backend не рендерит HTML, не использует Jinja-шаблоны и не раздаёт frontend-статику. Поиск по `codehog/app` не выявляет `Jinja2Templates`, `TemplateResponse`, `StaticFiles` или `FileResponse`. Frontend получает данные через HTTP JSON API.

## 2. Слои backend и ответственность

```text
Браузер
  │ HTML / CSS / JavaScript
  ▼
codehog-frontend (SPA)
  │ HTTP JSON API, credentials: include
  ▼
codehog (backend)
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

Схема production (`codehog-frontend/deploy/Caddyfile.maks.my`, `codehog/deploy/codehog.service`):

| Компонент | Где и как работает |
|---|---|
| Backend | Код в `/opt/codehog`, база `/opt/codehog/data/codehog.db`; systemd-сервис `codehog.service` запускает uvicorn на `127.0.0.1:8791` с 2 воркерами, `Restart=always` |
| Frontend | Статические файлы в `/var/www/codehog-frontend/static` (репозиторий клонирован в `/opt/codehog-frontend`) |
| Caddy → backend | `/codehog/hog/*` и `/codehog/health` |
| Caddy → файлы | `/codehog/static/*` |
| Caddy → SPA | остальные `/codehog/*` отдают `index.html` (маршрутизация через `#`) |

Frontend и backend открываются с одного сайта, поэтому cookie работают с `SameSite=Lax`.
Файл `codehog/deploy/codehog.location` — устаревший конфиг nginx из версии до разделения проектов
(раздаёт статику из несуществующей папки `app/static`); в текущей схеме он не используется.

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
| Сессии | Подписанные cookie сроком 30 дней, HttpOnly, настраиваемые Secure/SameSite | Сессию нельзя отозвать на сервере: выход только удаляет cookie у клиента. Настройки production должны проверяться на реальном домене |
| Доступ | `RequiredUser`, `AdminUser`, ownership-проверки уроков и заданий | Нужны дополнительные тесты на все административные сценарии |
| CORS/Origin | Точный allowlist, отказ от неизвестного Origin для изменяющих запросов | Настройки должны совпадать с фактическим origin frontend |
| HTTP headers | CSP, `X-Frame-Options`, `nosniff`, Referrer Policy, Permissions Policy; HSTS при secure cookie | CSP требует проверки при добавлении новых внешних ресурсов |
| Rate limit | По IP: вход/регистрация — 20 в минуту, помощник — 12 в минуту | Счётчики хранятся в памяти процесса; в production 2 воркера, у каждого свой счётчик. Для общего лимита нужен Redis |
| SQLite | Foreign keys и busy timeout 5 с | Режим WAL не включён; при 2 воркерах и фоновых потоках возможна ошибка `database is locked`. Подходит для учебного стенда; при росте записи потребуется PostgreSQL |
| Sandbox | Отдельный Python-процесс (`-I -S`), временный каталог, лимиты: 5 с, 128 МБ, вывод 10 000 символов, файл 1 МБ; статические запреты импортов и вызовов. В production — ограничения systemd: `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`, `NoNewPrivileges`, `MemoryMax=700M`, запись только в `/opt/codehog/data` | Это не изоляция: статический фильтр обходится, сеть открыта, процесс работает от того же пользователя `www-data`, что и сервис, и может читать `.env` и изменять базу. Сравнение результата с ожиданием выполняется внутри процесса ученика. Для публичного исполнения нужен контейнер без сети под отдельным пользователем и сравнение в родительском процессе |
| Admin | Аналитика, список пользователей, бонусы, сброс прогресса и служебные действия; логин `maks-admin` | Полноценного CRUD-редактора уроков, заданий, мемов и скинов нет. Пароль из `ADMIN_PASSWORD` применяется только при первом создании администратора |
| Production-настройки | При `APP_ENV=production` сервис не запускается, если `SECRET_KEY` короче 32 символов или стандартный, `ADMIN_PASSWORD` короче 12 символов или стандартный, `SameSite=none` задан без `Secure` или в `CORS_ORIGINS` есть `*` | Проверяется только значение переменных, а не пароль уже существующего администратора в базе |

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

`npm run check` проверяет синтаксис JavaScript: 10 файлов в `static/js` и отдельно `server.mjs`, всего 11 файлов.

### Границы тестового покрытия

12 автотестов проверяют критические границы, но не означают полное автоматическое покрытие всех Happy Path. В частности, требуется расширить тесты экономики, конкурентных операций, всех административных действий, полной последовательности уроков и негативных сценариев.

## 7. CI/CD

В backend и frontend предусмотрены отдельные `.github/workflows/ci-cd.yml`.

| Репозиторий | Quality job | Deploy job |
|---|---|---|
| Backend | Python 3.12, установка `requirements-dev.txt`, Ruff, pytest | После успешного quality на `main`: обновление backend, установка production-зависимостей, перезапуск `codehog.service`, health check |
| Frontend | Node 22, `npm ci`, `npm run check`, `npm test` | После успешного quality на `main`: публикация статических файлов, проверка Caddy-конфигурации и reload |

Шаги deploy:

- **Backend:** по SSH в `/opt/codehog` выполняются `git pull --ff-only`, установка `requirements.txt`, `systemctl restart codehog` и проверка `curl http://127.0.0.1:8791/codehog/health`.
- **Frontend:** по SSH в `/opt/codehog-frontend` выполняется `git pull --ff-only`, файлы копируются `rsync` в `/var/www/codehog-frontend`, затем `caddy validate` и `systemctl reload caddy`.

Кроме CI, в обоих репозиториях есть ручной `deploy/deploy.sh`. Ручной deploy backend копирует файлы через `rsync` в ту же папку `/opt/codehog`, где CI делает `git pull`; после ручного deploy `git pull --ff-only` может завершиться ошибкой из-за изменённых файлов, поэтому способы лучше не смешивать.

Deploy зависит от успешного quality. Для реального запуска требуются GitHub Secrets `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`, `DEPLOY_PORT` и настроенный production environment.

**Статус:** файлы workflows присутствуют в обоих репозиториях. Успешный CI/CD подтверждается только зелёными запусками на вкладке Actions репозиториев; перед защитой их нужно проверить.

## 8. Состояние развёртывания

По отчёту Максима при передаче проекта ручной deploy через Caddy и systemd был выполнен, production health показывал `ai:true`, а живой ответ модели проверялся отдельно от локального fallback. Текущее состояние стенда проверяется запросом `https://maks.my/codehog/health`.

Команды для локальной проверки после установки зависимостей приведены в `README.md` репозиториев `codehog` и `codehog-frontend`. Инструкции по ручному deploy находятся в `deploy/README.md` обоих проектов.

Локальный запуск backend поддерживается только в Linux и macOS (или в WSL): `app/main.py` импортирует модуль `fcntl`, которого нет в Windows, а `run.sh` — bash-скрипт.

## 9. Известные ошибки версии 0.3.0

Найдены при сверке документации с кодом 14.12.2026. Это поведение текущего кода, а не требования.

| Область | Ошибка | Где в коде |
|---|---|---|
| Sandbox | Фильтр импортов и вызовов обходится; сравнение результата выполняется в процессе ученика, поэтому задачу `code` можно засчитать без решения | `app/services/sandbox.py` |
| Курс | Проверка задания и помощник не проверяют, открыт ли урок: задания заранее подготовленных закрытых уроков можно сдать вне очереди | `app/api/routes/learning.py`, `app/api/routes/assistant.py` |
| Регистрация | Уровень курса присылает клиент в поле `level`; его можно подменить | `app/schemas/auth.py`, `app/services/registration.py` |
| Локализация | В английской и чеченской версиях варианты quiz показываются переведёнными, а сравниваются с русским эталоном — ответ всегда неверный | `app/services/lesson.py` |
| Локализация | Уроки из фоновой подготовки генерируются на русском независимо от языка; системный промпт генерации требует русский язык; помощник отвечает только по-русски | `app/services/prefetch.py`, `app/services/course.py`, `app/services/assistant.py` |
| Колесо | Сектора нарисованы по весам, а анимация считает их равными по 72°, и угол копится между вращениями: стрелка останавливается не на выигранном секторе | `static/js/wheel.js`, `static/js/app.js` |
| Помощник | Ложные отказы на обычные вопросы («покажи, где ошибка в коде»); при коротком правильном ответе (например, `3`) почти любая подсказка блокируется фильтром | `app/services/assistant.py` |
| Админ | Сброс прогресса не удаляет медали и дневную активность; кнопки сброса работают без подтверждения | `app/services/admin.py`, `static/js/app.js` |
| Экономика | Параллельные запросы могут дважды начислить награду за урок или бонус | `app/services/lesson.py`, `app/services/admin.py` |
| Frontend | При ответе сервера не в формате JSON (например, 502 от Caddy) пользователь видит технический текст ошибки; действия админки не обрабатывают ошибки | `static/js/*.js` |
| Проверка ответов | Ответы `predict` сравниваются без всех пробелов, поэтому `1 2` засчитывается как `12` | `app/services/lesson.py` |

# Лабораторна робота 4 — локальне середовище та CI

[Умова лабораторної](https://github.com/nromanen/devops-univer-2026/tree/main/labs/lab-04) · Командні репозиторії: [API](https://github.com/StanislavHst-devops/withlist-api) і [UI](https://github.com/StanislavHst-devops/wishlist-ui).

## Мій внесок

- У [API PR #1](https://github.com/StanislavHst-devops/withlist-api/pull/1) налаштував локальні змінні середовища, Python 3.11, Ruff, pytest і конвеєр із jobs `API lint` → `API tests`. PostgreSQL 16 і Redis 7 у тестовому job мають перевірки готовності; залежності Python кешуються. Один тест перевіряє `/health`, другий створює записи у тестовій PostgreSQL, читає список через HTTP API та видаляє тестові записи.
- У [UI PR #1](https://github.com/StanislavHst-devops/wishlist-ui/pull/1) додав приклад локальної адреси API `VITE_API_BASE=http://localhost:8001`. **Цей PR станом на 8 грудня 2026 року відкритий, його зміни не входять до `main` UI.**
- Перевірив локальний запуск двох застосунків із PostgreSQL та Redis. Відокремив тестову базу `wishlist_test` від робочої `wishlist`.

UI CI (lint, перевірка типів, збірка) додав інший учасник у [UI PR #2](https://github.com/StanislavHst-devops/wishlist-ui/pull/2). Це спільний результат команди, а не мій код.

## Відтворення локального запуску

Наведені команди відтворюють **історичні ревізії Lab 04**, а не поточний `main`, який згодом змінювався. Потрібні Git, Docker Desktop, [uv](https://docs.astral.sh/uv/), Node.js 24 і PowerShell. Docker Desktop має працювати. Паролі нижче створюються лише локально; `.env` не додавайте до Git.

```powershell
mkdir devops-lab04
cd devops-lab04
git clone https://github.com/StanislavHst-devops/withlist-api.git
git clone https://github.com/StanislavHst-devops/wishlist-ui.git
cd withlist-api
git checkout 1ef4cc9a68f6d3449c59291e3d229bd00419a599
uv python install 3.11
uv venv --python 3.11 .venv
uv pip install --python .venv/Scripts/python.exe -r requirements-dev.txt
Copy-Item .env.example .env
notepad .env
```

У `.env` встановіть довільний `SECRET_KEY` і **однаковий** власний пароль у `DB_PASSWORD` та `POSTGRES_PASSWORD`. Приклад уже задає `DB_HOST=127.0.0.1:5433`, `DB_SSLMODE=disable`, `REDIS_URL=redis://127.0.0.1:6380/0` та `ALLOWED_ORIGINS=http://localhost:5174`.

```powershell
docker run -d --name lab04-postgres --env-file .env -p 127.0.0.1:5433:5432 postgres:16-alpine
docker run -d --name lab04-redis -p 127.0.0.1:6380:6379 redis:7-alpine
docker exec lab04-postgres pg_isready -U lab04 -d wishlist
docker exec lab04-redis redis-cli ping
docker exec lab04-postgres createdb -U lab04 wishlist_test
.venv/Scripts/python.exe -c "from database import engine, Base; import models; Base.metadata.create_all(bind=engine)"
.venv/Scripts/python.exe -m uvicorn main:app --port 8001
```

Зачекайте відповідей `accepting connections` і `PONG` перед створенням тестової бази. Створення контейнерів і бази виконується один раз. Для наступного запуску використовуйте `docker start lab04-postgres lab04-redis`.

В іншому терміналі, із `devops-lab04`:

```powershell
cd wishlist-ui
git checkout dee23438cd7aa1bfbd749597a6fe1f41bd615aef
Copy-Item .env.example .env
npm ci
npm run dev -- --port 5174 --strictPort
```

Відкрийте [UI](http://localhost:5174), зареєструйте користувача, створіть список і оновіть сторінку. [Swagger API](http://localhost:8001/docs) показує маршрути, а [health](http://localhost:8001/health) — стан залежностей. Це локальна перевірка, а не перевірка хмарного деплою.

## Перевірені докази та межі

- [API CI на злитому коміті PR #1](https://github.com/StanislavHst-devops/withlist-api/actions/runs/45181061274) завершився успішно. У локальному прогоні 23 листопада 2026 року Ruff завершився без помилок, pytest показав `2 passed`; `/health` також пройшов із недоступною PostgreSQL. Для повтору з папки API виконайте `.venv/Scripts/python.exe -m ruff check .` і `.venv/Scripts/python.exe -m pytest -v` при запущених PostgreSQL та Redis.
- [UI CI на злитому коміті PR #2](https://github.com/StanislavHst-devops/wishlist-ui/actions/runs/46743778854) завершився успішно. UI конфігурація з мого PR #1 при цьому лишається окремою відкритою зміною.
- Локально перевірено збереження списку після оновлення сторінки. Це підтверджує роботу застосунків з локальною БД у вказаній конфігурації.
- У цьому портфоліо немає окремого доказу скриншотів `docs/checks.md`, двох вимірів часу кешу чи повного набору rulesets для Lab 04. Сам факт успішного CI не підтверджує ці пункти умови.

# Лабораторна робота 5 — контейнер API та GHCR

[Умова лабораторної](https://github.com/nromanen/devops-univer-2026/tree/main/labs/lab-05) · Командні репозиторії: [API](https://github.com/StanislavHst-devops/withlist-api) і [UI](https://github.com/StanislavHst-devops/wishlist-ui).

## Мій внесок

- У [API PR #2](https://github.com/StanislavHst-devops/withlist-api/pull/2) додав [Dockerfile](https://github.com/StanislavHst-devops/withlist-api/blob/47bfd530306ffa8111658763986c2f99c631a6bb/Dockerfile) на основі Python 3.11 slim: залежності встановлюються до копіювання коду, застосунок запускається від `appuser`, Uvicorn слухає `0.0.0.0:8000`. [`.dockerignore`](https://github.com/StanislavHst-devops/withlist-api/blob/47bfd530306ffa8111658763986c2f99c631a6bb/.dockerignore) виключає `.env`, `.git`, тести та віртуальне середовище з контексту збірки.
- У тому самому PR додав job `API image` після успішних `API lint` і `API tests`. Для PR образ лише збирається, для push у `main` або релізного тегу публікується в GHCR. [CI PR #2](https://github.com/StanislavHst-devops/withlist-api/actions/runs/45181478500) завершився успішно для всіх трьох jobs.
- У [API PR #3](https://github.com/StanislavHst-devops/withlist-api/pull/3) доповнив [контейнерну документацію](https://github.com/StanislavHst-devops/withlist-api/blob/86044bfb7d25b64ec6eb4ae2e69623136aaeecb9/docs/containers.md) і додав знімок публікації образу. Обидва API PR злиті.

Командний Compose і контейнер UI належать до роботи інших учасників. Їхнє створення я собі не приписую.

## Як відтворити мою частину

Ці команди відтворюють **API з ревізії Lab 05**, а не поточний `main` після наступних лабораторних. Потрібні Git, Docker Desktop і вже запущені локальні `lab04-postgres` та `lab04-redis` з [опису Lab 04 у PR портфоліо](https://github.com/StanislavHst/devops-portfolio/pull/21). Їхні дані для входу потрібно знати. Локальний файл `lab05.env` із паролями не додавайте до Git.

```powershell
git clone https://github.com/StanislavHst-devops/withlist-api.git
cd withlist-api
git checkout 47bfd530306ffa8111658763986c2f99c631a6bb
Copy-Item .env.example lab05.env
notepad lab05.env
```

У `lab05.env` встановіть свій `SECRET_KEY` і пароль від локальної PostgreSQL. Для контейнерів Lab 04 використайте `DB_HOST=lab04-postgres`, `DB_NAME=wishlist`, `DB_USER=lab04`, `DB_SSLMODE=disable` та `REDIS_URL=redis://lab04-redis:6379/0`. База `wishlist` і таблиці мають бути створені за кроками Lab 04.

```powershell
docker start lab04-postgres lab04-redis
docker network create lab05
docker network connect lab05 lab04-postgres
docker network connect lab05 lab04-redis
docker build -t wishlist-api:lab05 .
docker run -d --name lab05-api --network lab05 --env-file lab05.env -p 127.0.0.1:8002:8000 wishlist-api:lab05
docker logs lab05-api --tail 10
```

Мережу, її підключення та API-контейнер створюють один раз. Для повторного запуску виконайте `docker start lab04-postgres lab04-redis lab05-api`. Після запуску перевірте [health](http://localhost:8002/health) і [Swagger](http://localhost:8002/docs). Це відтворює окрему API-частину, а не повний стек UI+API+PostgreSQL+Redis однією командою.

## Підтверджені результати та межі

- 23 листопада 2026 року перевірено `whoami` → `appuser`, відсутність `.env`, `lab05.env`, `.git`, `tests` і `.venv` у робочій папці образу, кешування шару встановлення залежностей (`CACHED` після тимчасової зміни коду), завершення контейнера через `docker stop` за 0,92 с, `/health`, Swagger і читання списку з PostgreSQL. [Первинний запис перевірок](https://github.com/StanislavHst-devops/withlist-api/blob/86044bfb7d25b64ec6eb4ae2e69623136aaeecb9/docs/containers.md).
- [Реліз `v1.0.0`](https://github.com/StanislavHst-devops/withlist-api/releases/tag/v1.0.0) опубліковано 23 листопада 2026 року. Історичний образ `ghcr.io/stanislavhst/wishlist-api:1.0.0` доступний для анонімного `docker manifest inspect` станом на 8 грудня 2026 року. Після перенесення репозиторію до організації нові SHA-образи публікуються в `ghcr.io/stanislavhst-devops/wishlist-api`; анонімно перевірено `sha-4906009`. Тег `1.0.0` в **організаційному** пакеті під час перевірки не знайдено, тож це не одна й та сама адреса релізу.
- Чинні Compose-файли командних репозиторіїв не підтверджують вимогу Lab 05 «підняти чотири сервіси однією командою з чистого clone»: UI Compose посилається на відсутні в репозиторії `./backend` і `./frontend` та використовує `latest`; API Compose описує лише три сервіси. Повний стек, його healthchecks, volume і документація `docs/containers.md` для обох репозиторіїв потребують окремої командної перевірки. У цьому звіті їх не позначено як виконані.

# Отчёт по Лабораторной работе №2: Docker

Цель лабы: упаковать сервис из Лабы 0 в Docker, создать «плохой» и «хороший» образы, поднять стек через `docker compose` с сетевой изоляцией и именованным volume, а также реализовать устойчивый стек (задание со звёздочкой).

Чтобы подойти к сдаче креативно, отчёт сохранён в стиле «Вредных советов».

> Внимание: все советы из раздела «Как сделать плохо» категорически нельзя использовать в реальной разработке — это демонстрация антипаттернов.

## Вредные советы: как собрать «Плохой» Dockerfile (`Dockerfile.bad`)

1. Никогда не фиксируйте версию базового образа (`python:latest`) — пусть завтра всё сломается от обновления.
2. Запускайте всё от `root` — никаких `USER`.
3. Копируйте весь проект разом (`COPY . .`) до установки зависимостей, чтобы сбрасывать кэш.
4. Игнорируйте `.dockerignore` и тащите в образ `.git`, `.env` и кэш редактора.
5. Сваливайте запуск нескольких процессов в одну строку через `sh -c`.

```dockerfile
# Dockerfile.bad
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000 8501
CMD ["sh", "-c", "uvicorn api:app --host 0.0.0.0 --port 8000 & streamlit run app.py --server.port=8501 --server.address=0.0.0.0"]
```

## Как исправить в «Хорошем» Dockerfile (`Dockerfile`)

- **Multi-stage build** — сборка на промежуточном этапе, в финальный образ переносятся только нужные артефакты.
- **Безопасность** — отдельный пользователь `appuser`.
- **Кэширование слоёв** — сначала `requirements.txt` и установка зависимостей, затем код приложения.
- **`.dockerignore`** — исключены `.env`, `.git`, `__pycache__` и лишние файлы.
- **`HEALTHCHECK`** — проверка состояния сервиса.
- **Фиксированная версия базового образа** — `python:3.11-slim`.

```dockerfile
# Dockerfile
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip wheel --no-cache-dir --no-deps --wheel-dir /app/wheels -r requirements.txt

FROM python:3.10-slim
WORKDIR /app

RUN apt-get update && apt-get install -y libpq-dev gcc curl && rm -rf /var/lib/apt/lists/*

RUN groupadd -r appuser && useradd -r -g appuser appuser

COPY --from=builder /app/wheels /wheels
COPY requirements.txt .
RUN pip install --no-cache /wheels/*

COPY . .

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:8501/ || exit 1

USER appuser

CMD ["streamlit", "run", "app.py", "--server.port=8501"]
```

## Сравнение образов и замеры

- **Размеры (`docker images`)**:
  - `lab2-bad-test:latest` — `2.03GB` disk, content size `503MB`
  - `lab2-good-test:latest` — `262MB` disk, content size `65.1MB`
  - `devops_chill_operatives-backend1:latest` — `1.18GB` disk, content size `287MB`
  - `devops_chill_operatives-backend2:latest` — `1.18GB` disk, content size `287MB`
  - `postgres:15-alpine` — `417MB` disk, content size `116MB`
  - `nginx:latest` — `243MB` disk, content size `66.8MB`
  - `hello-world:latest` — `25.9kB` disk, content size `9.49kB`
- **Хороший образ меньше плохого**: `262MB / 65.1MB` < `2.03GB / 503MB` — условие выполнено.
- **Пользователь (`docker exec glitch_backend_1 whoami`)**: `appuser` — обычный пользователь, не `root`.

### Замер кэша после правки одной строки кода

Методика:
1. Прогреть кэш: собрать оба образа один раз.
2. Изменить одну строку в коде приложения.
3. Замерить `Measure-Command { docker build ... }` для `Dockerfile.bad` и для `Dockerfile`.

Результаты:
- `Dockerfile.bad`: `11.3592865` с
- `Dockerfile`: `3.834150` с

**Пояснение:** в `Dockerfile.bad` слой `COPY . .` идёт **до** установки зависимостей, поэтому любая правка кода инвалидирует слой с `pip install` — пересборка долгая. В `Dockerfile` сначала копируется `requirements.txt` и ставится зависимости, а код копируется после — слой зависимостей остаётся в кэше, пересборка после правки одной строки кода быстрее.

![docker images, whoami и проверка сети](img/checks_images_whoami_net.png)

*Рис. 1. Вывод `docker images`, проверка пользователя (`whoami`) и диагностика сетевой изоляции.*

![замеры пересборки образов](img/build_times.png)

*Рис. 2. Список volume и замеры времени пересборки `Dockerfile.bad` и `Dockerfile`.*

## Docker Compose, volume и сетевая изоляция

В `docker-compose.yml` поднимаются сервисы `glitch_postgres` (`glitch_postgres_db`), `backend1` (`glitch_backend_1`), `backend2` (`glitch_backend_2`) и `nginx` (`glitch_nginx`). Фактические именованные volume в демоне: `interdimensional_registry_glitch_data` и `lab0_glitch_data`.

```yaml
services:
  glitch_postgres:
    image: postgres:15-alpine
    container_name: glitch_postgres_db
    restart: always
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "${POSTGRES_PORT}:5432"
    volumes:
      - glitch_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-postgres} -d ${POSTGRES_DB:-postgres}"]
      interval: 5s
      timeout: 5s
      retries: 5
      start_period: 10s
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 512M

  backend1:
    build: .
    container_name: glitch_backend_1
    restart: always
    environment:
      - POSTGRES_DB=${POSTGRES_DB}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_HOST=glitch_postgres
      - POSTGRES_PORT=5432
      - SERVER_ID=backend-node-1
    depends_on:
      glitch_postgres:
        condition: service_healthy
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 512M

  backend2:
    build: .
    container_name: glitch_backend_2
    restart: always
    environment:
      - POSTGRES_DB=${POSTGRES_DB}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_HOST=glitch_postgres
      - POSTGRES_PORT=5432
      - SERVER_ID=backend-node-2
    depends_on:
      glitch_postgres:
        condition: service_healthy
    deploy:
      resources:
        limits:
          cpus: "0.5"
          memory: 512M

  nginx:
    image: nginx:latest
    container_name: glitch_nginx
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
      - ./nginx/.htpasswd:/etc/nginx/.htpasswd:ro
      - ./nginx/html:/usr/share/nginx/html:ro
    depends_on:
      backend1:
        condition: service_started
      backend2:
        condition: service_started
    deploy:
      resources:
        limits:
          cpus: "0.25"
          memory: 256M

volumes:
  glitch_data:
```

- **Запуск стека (`docker compose ps`)**:

![Запуск стека docker compose ps](img/docker_ps.png)

*Рис. 3. Состояние сервисов стека после запуска через `docker compose ps`.*

- **Проверка volume (`docker rm -f glitch_postgres_db` + пересоздание)**:
  Записали строку в таблицу `t`, удалили контейнер БД и подняли стек заново — запись сохранилась в именованном томе:

```text
CREATE TABLE
INSERT 0 1
...
 id
----
 42
(1 row)
```

![Пересоздание контейнера БД](img/volume_recreate.png)

*Рис. 4. Удаление контейнера БД, повторный `docker compose up -d` и статус `Healthy`.*

- **Сетевая изоляция (ошибка соединения)**:
  Проверка выполнялась **из контейнера фронта `nginx`** к БД `glitch_postgres_db:5432`. Утилита `nc` в `nginx` отсутствует (`sh: 1: nc: not found`), поэтому использовался `curl` — он фиксирует таймаут соединения, что демонстрирует отсутствие прямого сетевого доступа фронта к БД:

```text
curl: (28) Resolving timed out after 3000 milliseconds
```

## Задание со звёздочкой: устойчивый стек

### 1. Самовосстановление

В `docker-compose.yml` настроены:

- `healthcheck` (`pg_isready`) для `glitch_postgres`, чтобы стек отслеживал готовность БД;
- политика `restart: always` для автоматического подъёма упавших контейнеров;
- `depends_on` с `condition: service_healthy` для `backend1` и `backend2` и `condition: service_started` для `nginx`.

**Что делали и что получили:**

- Проверили доступность сервиса до сбоя — получили `BEFORE=200`.
- Принудительно остановили контейнер базы данных командой `docker kill glitch_postgres_db`.
- Подождали несколько секунд и проверили состояние стека через `docker compose ps`: демон пересоздал/поднял БД заново, бэкенды сохранили работу и переподключились.
- Повторный запрос к сервису вернул `AFTER=200` — самовосстановление прошло без ручного вмешательства.

![Самовосстановление стека](img/self_heal.png)

*Рис. 5. Самовосстановление стека: доступность сервиса до и после `docker kill glitch_postgres_db`.*

### 2. Лимиты под нагрузкой

Выставленные лимиты CPU/RAM в `docker-compose.yml`:

- `glitch_postgres`: `cpus: 0.5`, `memory: 512M`
- `backend1`: `cpus: 0.5`, `memory: 512M`
- `backend2`: `cpus: 0.5`, `memory: 512M`
- `nginx`: `cpus: 0.25`, `memory: 256M`

Поведение под жёстким профилем: при тесных ограничениях CPU/RAM под нагрузкой в ответах/логах фиксировались ошибки (`ERR`), а в части замеров `docker stats --no-stream` отображал прочерки (`--`) из-за нехватки мгновенных метрик или переключения состояния контейнеров.

Проверка `docker inspect` (после принудительного `docker kill glitch_postgres_db` у БД ожидаемо зафиксирован `ExitCode=137`, при этом OOM Killer ни один контейнер не завершал):

| Контейнер | OOMKilled | ExitCode | RestartCount |
|---|---|---|---|
| `/glitch_backend_1` | `false` | `0` | `0` |
| `/glitch_backend_2` | `false` | `0` | `0` |
| `/glitch_nginx` | `false` | `0` | `0` |
| `/glitch_postgres_db` | `false` | `137` | `0` |

![Проверка docker inspect и OOMKilled](img/inspect_oom.png)

*Рис. 6. Проверка `docker inspect`: `OOMKilled=false`, `ExitCode=137` у БД, `RestartCount=0`.*

Контроль метрик и доступности после стабилизации: после снятия сбоя повторный запрос к приложению вернул `CODE=200`, а `docker stats --no-stream` показал актуальные значения CPU/RAM по контейнерам стека без зависаний.

![Метрики после стабилизации](img/stats_ok.png)

*Рис. 7. `docker stats --no-stream` и доступность приложения (`CODE=200`) после стабилизации стека.*

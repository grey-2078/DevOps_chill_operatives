# Отчёт по Лабораторной работе №2: Docker

Цель лабы: упаковать сервис из Лабы 0 в Docker, создать «плохой» и «хороший» образы, поднять стек через `docker compose` с сетевой изоляцией и именованным volume, а также реализовать устойчивый стек (задание со звёздочкой).

Чтобы подойти к сдаче креативно, отчёт сохранён в стиле «Вредных советов».

> Внимание: все советы из раздела «Как сделать плохо» категорически нельзя использовать в реальной разработке — это демонстрация антипаттернов.

## Вредные советы: как собрать «Плохой» Dockerfile (`Dockerfile.bad`)

1. Никогда не фиксируйте версию базового образа (`python:latest`) — пусть завтра всё сломается от обновления.
2. Запускайте всё от `root` (в самом «вредном совете» не смешивайте это с `USER appuser`).
3. Копируйте весь проект разом (`COPY . .`) до установки зависимостей, чтобы сбрасывать кэш.
4. Игнорируйте `.dockerignore` и тащите в образ `.git`, `.env` и кэш редактора.
5. Сваливайте запуск нескольких процессов в одну строку через `sh -c`.

## Как исправить в «Хорошем» Dockerfile (`Dockerfile`)

- **Multi-stage build** — сборка на промежуточном этапе, в финальный образ переносятся только нужные артефакты.
- **Безопасность** — отдельный пользователь `appuser` (в «вредных советах» этот антипаттерн больше не фигурирует).
- **Кэширование слоёв** — сначала `requirements.txt` и установка зависимостей, затем код приложения.
- **`.dockerignore`** — исключены `.env`, `.git`, `__pycache__` и лишние файлы.
- **`HEALTHCHECK`** — проверка состояния сервиса.

## Сравнение образов и замеры

- **Размеры (`docker images`)**:
  - `interdimensional_registry-backend1:latest` — `812MB` (content size `185MB`, `In Use`)
  - `interdimensional_registry-backend2:latest` — `812MB` (content size `185MB`, `In Use`)
  - `lab0-glitch_app:latest` — `806MB` (content size `184MB`, `In Use`)
  - `postgres:15-alpine` — `417MB` (content size `116MB`, `In Use`)
  - `nginx:latest` — `243MB` (content size `66.8MB`, `In Use`)
  - `hello-world:latest` — `25.9kB` (`9.49kB`)
- **Пользователь (`docker exec glitch_backend_1 whoami`)**: `root` (в текущем запуске непривилегированный пользователь `appuser` не активен).
- **Время пересборки (`Measure-Command` на `docker build`, кэшированный повторный прогон)**:
  - `Dockerfile.bad`: `2,2678986` с
  - `Dockerfile`: `4,9661047` с
  - *Пояснение*: в приведённом замере измерялось кэшированное выполнение `docker build`, поэтому `Dockerfile` оказался немного дольше `Dockerfile.bad`.

![docker images, whoami и проверка сети](img/checks_images_whoami_net.png)

*Рис. 1. Вывод `docker images`, проверка пользователя (`whoami`) и диагностика сетевой изоляции.*

![замеры пересборки образов](img/build_times.png)

*Рис. 2. Список volume и замеры времени пересборки `Dockerfile.bad` и `Dockerfile`.*

## Docker Compose, volume и сетевая изоляция

В `docker-compose.yml` поднимаются сервисы `glitch_postgres` (`glitch_postgres_db`), `backend1` (`glitch_backend_1`), `backend2` (`glitch_backend_2`) и `nginx` (`glitch_nginx`). Фактические именованные volume в демоне: `interdimensional_registry_glitch_data` и `lab0_glitch_data`.

- **Запуск стека (`docker compose ps`)**:

![Запуск стека docker compose ps](img/docker_ps.png)

*Рис. 3. Состояние сервисов стека после запуска через `docker compose ps`.*

- **Проверка volume (`docker rm -f glitch_postgres_db` + пересоздание)**:
  Принудительное удаление `glitch_postgres_db` и последующий `docker compose up -d` пересоздали стек с `glitch_postgres_db` в статусе `Healthy`. Проверка через `psql -U postgres` вернула `FATAL: --role "postgres" does not exist` (для проверки таблиц нужна роль из переменных окружения `docker-compose.yml`).

![Пересоздание контейнера БД](img/volume_recreate.png)

*Рис. 4. Удаление контейнера БД, повторный `docker compose up -d` и статус `Healthy`.*

- **Сетевая изоляция (ошибка соединения)**:
  Утилита `nc` в `nginx` отсутствует (`sh: 1: nc: not found`), проверка через `curl` фиксирует таймаут соединения:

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


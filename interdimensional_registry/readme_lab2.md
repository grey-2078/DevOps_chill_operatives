# Отчёт по Лабораторной работе №2: Docker

Цель лабы: упаковать сервис из Лабы 0 в Docker, создать «плохой» и «хороший» образы, поднять стек через `docker compose` с сетевой изоляцией и именованным volume, а также реализовать устойчивый стек (задание со звёздочкой).

Чтобы подойти к сдаче креативно, отчёт сохранён в стиле «Вредных советов».

> Внимание: все советы из раздела «Как сделать плохо» категорически нельзя использовать в реальной разработке — это демонстрация антипаттернов.

---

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

### Сравнение образов и замеры (выводы команд + скриншоты)

- **Размеры (`docker images`)**: *вставить вывод `docker images` для bad и good + скрин из репо*
- **Пользователь (`docker exec <контейнер> whoami`)**: *вставить вывод `whoami` (`appuser`) + скрин из репо*
- **Время пересборки после правки 1 строки кода** (`time docker build ...`):
  - `Dockerfile.bad`: *вставить замер для плохого образа*
  - `Dockerfile`: *вставить замер для хорошего образа*
  - *Пояснение*: при изменении кода в плохом образе сбрасывается кэш тяжёлых шагов, а в хорошем пересобирается только слой кода.

---

## Docker Compose, volume и сетевая изоляция

В `docker-compose.yml` поднимаются сервисы `glitch_postgres` (`glitch_postgres_db`), `backend1` (`glitch_backend_1`), `backend2` (`glitch_backend_2`) и `nginx` (`glitch_nginx`) с именованным volume `glitch_data`.

- **Запуск стека (`docker compose ps`)**:

  ![Запуск стека docker compose ps](img/docker_ps.png)

![docker images, whoami и проверка сети](img/checks_images_whoami_net.png)
![замеры пересборки образов](img/build_times.png)
![Пересоздание контейнера БД](img/volume_recreate.png)

- **Проверка volume (`docker rm` + сохранность данных)**:
  1. Записать тестовую запись.
  2. Удалить контейнер БД (`docker rm -f glitch_postgres_db`).
  3. Поднять стек (`docker compose up -d`) и убедиться, что данные на месте.
  *Вставить вывод до/после и скрин из репо.*
- **Сетевая изоляция (ошибка соединения)**:
  Проверка доступа из контейнера фронта/nginx к порту БД (`nc -zv` / `curl -v`) должна фиксировать именно ошибку соединения (`Connection refused`, `Name or service not known` или `timed out`), а не «пустой ответ». *Вставить вывод и скрин из репо.*

---

## Задание со звёздочкой: устойчивый стек

### 1. Самовосстановление
В `docker-compose.yml` настроены:
- `healthcheck` (`pg_isready`) для `glitch_postgres`;
- политика `restart: always`;
- `depends_on` с `condition: service_healthy` для `backend1` и `backend2` и `condition: service_started` для `nginx`.

**Проверка:**
1. До сбоя: `BEFORE=200`.
2. Остановка БД: `docker kill glitch_postgres_db`.
3. Стек сам поднял БД, бэкенд переподключился, повторный запрос: `AFTER=200`.

![Самовосстановление БД](img/self_heal.png)

![Проверка OOM в docker inspect](img/inspect_oom.png)
![Показатели docker stats](img/stats_ok.png)

### 2. Лимиты под нагрузкой
- **Жёсткий профиль**: при тесных лимитах CPU/RAM под нагрузкой пошли `ERR`, а `docker stats --no-stream` провалился в `--`.
- **Проверка `docker inspect`**:
  ```text
  /glitch_backend_1 OOMKilled=false ExitCode=0 RestartCount=0
  /glitch_backend_2 OOMKilled=false ExitCode=0 RestartCount=0
  /glitch_nginx OOMKilled=false ExitCode=0 RestartCount=0
  /glitch_postgres_db OOMKilled=false ExitCode=0 RestartCount=0
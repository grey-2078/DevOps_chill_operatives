# Лабораторная работа №3 — CI/CD

## Цель
Настроить CI/CD-пайплайн для сервиса из Лабы 0/2 так, чтобы плохой код не доезжал до продакшена, а хороший автоматически собирался, проверялся, сканировался на уязвимости, публиковался и деплоился.

Сервис: `DevOps_chill_operatives` (React + Vite + TypeScript, сборка образа через multi-stage Docker + `nginx-unprivileged`).

Схема хорошего пайплайна:

`lint/test → сборка образа → сканирование Trivy → push в GHCR → деплой → smoke-test (curl)`

---

## 1. Плохой пайплайн (`bad-pipeline.yml`)

```yaml
name: Bad Pipeline (anti-patterns)

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  bad-ci:
    runs-on: ubuntu-latest

    env:
      # BAD PRACTICE 1: секреты захардкожены в YAML
      REGISTRY_PASSWORD: "SuperSecretPassword123!"
      DB_PASSWORD: "admin12345"

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      # BAD PRACTICE 2: нет lint/test перед сборкой
      # BAD PRACTICE 3: npm install без кеша и без фиксации версий
      - name: Install and build
        run: |
          npm install
          npm run build

      # BAD PRACTICE 4: сборка на :latest без Trivy-скана
      - name: Build image
        run: docker build -f Dockerfile.bad -t chill-app:latest . || true

      # BAD PRACTICE 5: ошибки деплоя/проверки скрыты через || true
      - name: Blind deploy and check
        run: |
          docker run -d -p 8081:8080 --name bad-app chill-app:latest || true
          curl http://localhost:8081 || true
```

### Разбор плохих практик

1. **Секреты в открытом виде:** пароли `REGISTRY_PASSWORD` и `DB_PASSWORD` захардкожены прямо в YAML-файле и попадают в историю Git.
2. **Нет проверки кода (lint/test):** пайплайн сразу переходит к сборке, поэтому ошибки типов и линтера не блокируются до деплоя.
3. **Нет фиксации зависимостей и кеширования:** используется `npm install` вместо `npm ci`, кеш зависимостей и слоёв Docker не настроен.
4. **Образ на плавающем теге `:latest` и без сканирования:** стадия Trivy отсутствует, уязвимости не выявляются, версия образа не фиксируется.
5. **Скрытие ошибок через `|| true`:** падение сборки, деплоя или `curl` не валит пайплайн, из-за чего нерабочий сервис выглядит «зелёным».
6. **Дополнительно (в ходе работы):** в репозиторий попала папка `node_modules` с Windows-шимами, из-за чего на Linux-раннере возникла ошибка `vite: Permission denied`. Папку убрали из Git и добавили корневой `.gitignore`.

---

## 2. Хороший пайплайн (`good-pipeline.yml`)

```yaml
name: Good Pipeline (CI/CD)

on:
  push:
    branches: [ main ]
  workflow_dispatch:

permissions:
  contents: read
  packages: write

jobs:
  lint-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4.1.7

      - uses: actions/setup-node@v4.0.2
        with:
          node-version: '20.15.0'
          cache: 'npm'

      - name: Install deps
        run: npm ci

      - name: Lint / Typecheck
        run: npm run lint

  build:
    needs: lint-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4.1.7

      - uses: docker/setup-buildx-action@v3.5.0

      - name: Build image
        uses: docker/build-push-action@v6.7.0
        with:
          context: .
          file: ./Dockerfile.good
          push: false
          load: true
          tags: chill-app:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Save image
        run: docker save chill-app:${{ github.sha }} -o /tmp/app.tar

      - uses: actions/upload-artifact@v4.3.3
        with:
          name: docker-image
          path: /tmp/app.tar

  trivy-scan:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4.1.8
        with:
          name: docker-image
          path: /tmp

      - name: Load image
        run: docker load -i /tmp/app.tar

      - name: Trivy gate (CRITICAL)
        run: |
          docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.50.1 image --exit-code 1 --severity CRITICAL --no-progress chill-app:${{ github.sha }}

      - name: Trivy report (CRITICAL,HIGH)
        if: always()
        run: |
          docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.50.1 image --exit-code 0 --severity CRITICAL,HIGH --no-progress chill-app:${{ github.sha }}

  push:
    needs: trivy-scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4.1.8
        with:
          name: docker-image
          path: /tmp

      - name: Load image
        run: docker load -i /tmp/app.tar

      - name: Login to GHCR
        uses: docker/login-action@v3.3.0
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Tag and push
        run: |
          IMAGE=ghcr.io/$(echo "${{ github.repository }}" | tr '[:upper:]' '[:lower:]')
          docker tag chill-app:${{ github.sha }} $IMAGE:${{ github.sha }}
          docker push $IMAGE:${{ github.sha }}

  deploy:
    needs: push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4.1.8
        with:
          name: docker-image
          path: /tmp

      - name: Load image
        run: docker load -i /tmp/app.tar

      - name: Deploy container
        run: docker run -d --name chill-app -p 8081:8080 chill-app:${{ github.sha }}

      - name: Smoke test curl
        run: |
          for i in {1..15}; do
            if curl -fsS http://localhost:8081 > /tmp/curl_out.html; then
              break
            fi
            sleep 1
          done
          echo "=== CURL HTTP CODE ==="
          curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8081
          echo "=== CURL BODY (first 20 lines) ==="
          head -n 20 /tmp/curl_out.html

      - name: Cleanup
        if: always()
        run: docker rm -f chill-app || true
```

### Что исправлено по сравнению с плохим пайплайном

1. **Секреты через `${{ secrets.* }}`:** используется `secrets.GITHUB_TOKEN` для авторизации в GHCR; пароли не хранятся в YAML.
2. **Зафиксированные версии:** экшены (`@v4.1.7`, `@v4.0.2`, `@v6.7.0`), Node (`20.15.0`), Trivy (`0.50.1`) и базовые образы (`node:20-alpine`, `nginx-unprivileged:1.25-alpine`) зафиксированы.
3. **Проверка кода:** `npm ci` и `npm run lint` (`tsc --noEmit`) на первой стадии; при ошибке остальные стадии не запускаются.
4. **Кеширование зависимостей и слоёв:** `cache: 'npm'` в `actions/setup-node` и `cache-from/to: type=gha` в Docker Buildx.
5. **Security-gate Trivy:** сканирование образа с `--exit-code 1 --severity CRITICAL`; при наличии CRITICAL пайплайн останавливается до `push` и `deploy`.
6. **Публикация в GHCR:** образ тегируется по `github.sha` и пушится в `ghcr.io/<repo>`.
7. **Деплой и реальная проверка:** контейнер запускается на `8081:8080`, выполняется цикл ожидания и `curl` с выводом HTTP-кода и тела ответа; ошибки не скрываются через `|| true`.

---

## 3. Демонстрация 1: Пайплайн ловит плохой код

В файл `src/main.tsx` намеренно внесена ошибка типов:

```ts
const brokenCheck: number = "bad code";
```

После пуша стадия `lint-test` упала на `tsc --noEmit` (ошибка `TS2322`), а стадии `build`, `trivy-scan`, `push` и `deploy` получили статус **Skipped** — деплой не произошёл.

![Красный прогон Good Pipeline](image.png)
![](image-1.png)

---

## 4. Демонстрация 2: Security-gate (Trivy) до/после

### До исправления (жирный базовый образ)

Временно в `Dockerfile.good` финальная стадия была заменена на старый «жирный» образ `FROM nginx:1.19` (без обновления пакетов). Trivy-скан упал на стадии `Trivy gate (CRITICAL)`.

| Этап | Базовый образ | CRITICAL | HIGH | Итог скана |
|------|---------------|----------|------|------------|
| До | `nginx:1.19` (debian 10.9) | 42 | 147 | FAIL |
| После | `nginxinc/nginx-unprivileged:1.25-alpine` (alpine 3.19.1) + `apk upgrade` | 0 | 0 | PASS |

![Trivy до: падение security-gate](image-3.png)
![Trivy до: лог с уязвимостями](image-2.png)

### Что именно исправили и почему стало меньше уязвимостей

- Перешли со старого Debian-образа `nginx:1.19` на свежий минимальный `alpine`-образ `nginxinc/nginx-unprivileged:1.25-alpine`.
- Добавили обновление пакетов `RUN apk update && apk upgrade --no-cache`.
- Настроили запуск от непривилегированного пользователя `nginx` и порт `8080` (`EXPOSE 8080`).
- В `alpine` меньше системных пакетов и они новее, поэтому количество CRITICAL/HIGH CVE снизилось до нуля; после исправления `trivy-scan` стал зелёным.

![](image-5.png)
![](image-6.png)
![Trivy после: 0 CRITICAL, 0 HIGH на alpine 3.19.1](image-7.png)
---

## 5. Демонстрация 3: Хороший код доезжает сам

После исправления кода и возврата лёгкого образа `Good Pipeline` прошёл все стадии зелёным

![](image-8.png)

Вывод smoke-test `curl` из шага `Smoke test curl`:

```text
=== CURL HTTP CODE ===
200
=== CURL BODY (first 20 lines) ===
<!doctype html>
<html lang="ru">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Единый Реестр Межпространственных Недоразумений</title>
    <meta name="description" content="Интерактивный реестр межпространственных аномалий, бюрократический учет инцидентов и аудит Docker-инфраструктуры." />
    <meta property="og:title" content="Единый Реестр Межпространственных Недоразумений" />
    <meta property="og:description" content="Интерактивный реестр межпространственных аномалий, бюрократический учет инцидентов и аудит Docker-инфраструктуры." />
    <meta property="og:type" content="website" />
    <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220%22%22><text y=%2226%22 font-size=%2226%22>🪐</text></svg>">
    <script type="module" crossorigin src="/assets/index-BD5jCLfT.js"></script>
    <link rel="stylesheet" crossorigin href="/assets/index-CmtSbm5G.css">
  </head>
  <body class="bg-slate-950 text-slate-100 min-h-screen">
    <div id="root"></div>
  </body>
</html>
```

---
![](image-4.png)
## 6. История про Васю (Habr)

Прочитали статью `https://habr.com/ru/articles/689234/`. В ней показано, как утечка секретов и паролей из открытых конфигов и репозиториев (включая YAML-пайплайны) приводит к компрометации инфраструктуры, доступу к серверам и базам данных, а также к финансовым и репутационным потерям. Поэтому секреты нельзя хардкодить в YAML — их хранят в защищённых секретах CI/CD (GitHub Secrets, Vault), ограничивают права токенов и ротируют при утечке.

---

## Вывод

В ходе лабораторной работы реализованы плохой и хороший пайплайны CI/CD. Показано, что хороший пайплайн блокирует код с ошибками типов и образы с CRITICAL-уязвимостями до деплоя, кеширует зависимости и слои, использует секреты CI, фиксирует версии и автоматически деплоит сервис с проверкой живости через `curl`.

---

## 7. Со звёздочкой - откат (rollback)

### Версионирование образов
Каждый образ собирается и публикуется в GHCR с неизменяемым тегом по полному SHA коммита (`ghcr.io/grey-2078/devops_chill_operatives:<github.sha>`). Тег `:latest` для деплоя не используется, поэтому предыдущая рабочая версия всегда доступна в реестре. Подтверждённая рабочая версия: `b87440ea015498497beb5e6215948edf3f9afa45`.

### Схема отката
Откат выполняется через ручной запуск workflow `.github/workflows/rollback.yml` (`workflow_dispatch`) с параметром `image_tag`. Джоба логинится в GHCR, останавливает текущий контейнер, поднимает указанный рабочий образ на порту `8081:8080`, проверяет ответ через `curl` и замеряет время отката.

### Демонстрация «сломали - откатили - сервис снова живой»

1. **Сломали прод:** в `Dockerfile.good` временно добавлен `CMD ["sh", "-c", "exit 1"]` — контейнер падает на старте, `deploy` в `Good Pipeline #11` упал, `Smoke test curl` не получил ответ.

![Сломали прод: deploy упал после успешных build, trivy-scan и push](image-9.png)

2. **Выполнили откат:** запущен workflow `Rollback` с тегом рабочей версии `b87440ea015498497beb5e6215948edf3f9afa45`.

![](image-11.png)

![](image-10.png)

### Время отката
Откат занял **4 секунды** до получения HTTP 200 от сервиса (весь запуск `Rollback #1` — 18 секунд, джоба — 9 секунд).

Вывод отката:
```text
=== ROLLBACK HTTP CODE ===
200
=== ROLLBACK TIME (sec) ===
4
=== CURL BODY (first 10 lines) ===
<!doctype html>
<html lang="ru">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Единый Реестр Межпространственных Недоразумений</title>
    <meta name="description" content="Интерактивный реестр межпространственных аномалий, бюрократический учет инцидентов и аудит Docker-инфраструктуры." />
    <meta property="og:title" content="Единый Реестр Межпространственных Недоразумений" />
    <meta property="og:description" content="Интерактивный реестр межпространственных аномалий, бюрократический учет инцидентов и аудит Docker-инфраструктуры." />
    <meta property="og:type" content="website" />
chill-app
...
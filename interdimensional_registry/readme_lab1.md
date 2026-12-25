# DevOps_chill_operative

Привет из пространства реализации фич! В этот раз мы реализовали откаустойчивый NGINX, благодаря чему теперь есть **отказоустойчивость** (при условии рабочего сервера), ведь бэкенд делится **аж на два!** Сейчас расскажем и покажем как это работает.


# Файлы
Сделал много, аж на несколько папок набралось. Если говорить про ключевые:
*   **`docker-compose.yml`** — Инструкция для Docker. Запускает все файлы, объединяет в одну сеть, пробрасывает порты... Много делает в общем. Без него точно ничего не запустится.
*   **`default.conf`** — С этим файлом больше всего возни было. Никак не хотела работать переадресация, кастомная 404 тоже не работала... Но наша команда упертых разработчиков решила, что файл работать будет. **WAAAGH!**
*   **`check.sh`** — вот и автопроверка. Посмотрите в /photo результаты работы упертых разработчиков и выводы этого скрипта. Сам скрипт можно посмотреть прямо в этой папке (для удобства в /photo будет тоже). 

Остальные файлы в nginx нужны для общего функционирования приложения. Что-то содержит кастомные html, что-то отвечает за сертификаты, пароли, окружение и прочие штуки, которые показывать мы стесняемся. Что-то является воплощением силы дружбы нашей команды, но об этом ниже.

# Итоги
авточек: <img width="1370" height="1418" alt="image" src="https://github.com/user-attachments/assets/bf4b8639-3c8b-413e-b704-3aa17070da4c" />
кастомные страницы:
<img width="2356" height="438" alt="image" src="https://github.com/user-attachments/assets/3f2fc8bf-938c-4f2a-be2b-0a087efea856" />
<img width="2364" height="500" alt="image" src="https://github.com/user-attachments/assets/65eb83c6-328b-433d-b7cf-482a9ca8960d" />
неавторизованный вход:
<img width="2356" height="704" alt="image" src="https://github.com/user-attachments/assets/c47cbc0c-ab55-4c46-9b98-3b659f6ff700" />

симулируем падение бэкенда (по ссылке видео с демонстрацией, не рикролл):
https://github.com/user-attachments/assets/60c00d1e-0b0d-47c2-9928-9c54edd29d6b

---

## Часть со звёздочкой: поиск уязвимостей конфигурации nginx

**Цель:** продемонстрировать, как ошибки конфигурации nginx дают пользователям доступ к разделам и данным, которые не планировалось открывать.

**Метод:** локально в Docker развёрнут учебный стенд `detectify/vulnerable-nginx` (nginx 1.31.8 + Apache). Проверки выполнялись только на этом изолированном стенде по адресу `http://localhost:5000`. Внешние сайты не атаковались, DDoS и подбор паролей не использовались.

**Анализ конфигурации.** В ходе работы был получен файл `conf.d/default.conf`:

![Скриншот 1: утечка конфигурации conf.d/default.conf](https://raw.githubusercontent.com/grey-2078/DevOps_chill_operatives/main/03_config_leak.png)

*Скриншот 1 — ответ `curl` на запрос `/conf.d/default.conf`: HTTP 200 и полный текст конфигурации nginx.*

```nginx
server {
    listen 5000;
    server_name ~^(.+)$;
    root /etc/nginx;

    location /cats {
        alias /usr/share/nginx/html/;
    }

    location /image {
        proxy_pass http://apache:80/catpictures/;
    }

    location /image-credits {
        return 302 https://placekitten.com/attribution.html?originalPath=$uri;
    }

    location /login/ {
        auth_basic "must login";
        auth_basic_user_file /etc/nginx/.htpasswd;
        alias /usr/share/login/;
    }
}

![Скриншот 2: утечка файла .htpasswd](https://raw.githubusercontent.com/grey-2078/DevOps_chill_operatives/main/01_htpasswd_leak.png)

*Скриншот 2 — ответ `curl` на запрос `/.htpasswd`: HTTP 200 и содержимое файла с учётной записью `username:{PLAIN}findAwayToAccessThisFile`.*



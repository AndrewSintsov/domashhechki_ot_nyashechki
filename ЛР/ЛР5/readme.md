# Лабораторная работа №5. Nginx

**Выполнил:** Синцов Андрей Алексеевич  
**Группа:** 4ИСИП-923  
**Преподаватель:** Рыбаков Александр Сергеевич

**Цель:** изучить настройку Nginx в качестве обратного прокси для PHP-приложения «К столу».

## 1. Подготовка проекта

Проект расположен в каталоге `C:/xampp/htdocs/k-stolu-mvc`. Для проверки создана временная копия приложения. Публичная папка `public` содержит входной файл `index.php` и каталог статических ресурсов `assets`. PHP обрабатывает запросы через MVC, SQLite используется для хранения данных. Рабочие файлы пользователя и исходная база данных не изменялись.

![Интерфейс сайта](screenshots/01-home-previous.jpg)

Рисунок 1. Главная страница проекта «К столу» (скриншот ранее работающего приложения)

## 2. Схема работы

```text
Браузер -> Nginx (127.0.0.1:8080) -> PHP (127.0.0.1:8081)
                                     -> MVC -> SQLite
```

Nginx принимает HTTP-запросы и передает их PHP-серверу. Для `/assets/` предусмотрено кэширование статических ресурсов, для остальных страниц - проксирование запросов без принудительного кэширования персональных данных.

## 3. Файл конфигурации nginx.conf

```nginx
worker_processes 1;
events { worker_connections 1024; }
http {
    include mime.types;
    default_type application/octet-stream;
    sendfile on;
    server_tokens off;
    gzip on;
    gzip_min_length 1024;
    gzip_vary on;
    gzip_types text/plain text/css text/xml application/xml application/json application/javascript image/svg+xml;
    server {
        listen 127.0.0.1:8080;
        server_name localhost;
        client_max_body_size 64k;
        location ~ ^/(app|config|storage)(/|$) { return 404; }
        location /assets/ {
            proxy_pass http://127.0.0.1:8081;
            proxy_set_header Host $http_host;
            expires 1d;
        }
        location / {
            proxy_pass http://127.0.0.1:8081;
            proxy_http_version 1.1;
            proxy_set_header Host $http_host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

Листинг 1. Конфигурация Nginx

Параметр `gzip` включает сжатие текста, CSS, JS и других подходящих типов содержимого. `proxy_pass` задает адрес приложения, заголовки `X-Real-IP` и `X-Forwarded-For` передают сведения о клиенте. Прослушивание ограничено локальным интерфейсом. Конфигурация предназначена для учебного стенда, а не для публичного сервера.

## 4. Команды для запуска стенда

В отдельном терминале PowerShell запускается PHP. Для демонстрации используется корневой каталог `public` и отдельное хранилище, чтобы не изменять существующую базу данных:

```powershell
$env:APP_STORAGE = "$env:TEMP/k-stolu-nginx-lab"
New-Item -ItemType Directory -Force $env:APP_STORAGE
C:/xampp/php/php.exe -d extension=pdo_sqlite -S 127.0.0.1:8081 -t C:/xampp/htdocs/k-stolu-mvc/public
```

После распаковки Nginx для Windows необходимо скопировать [nginx.conf](nginx.conf) в его каталог `conf`, сохранив стандартный `mime.types`. В терминале из каталога Nginx выполнить:

```powershell
.\nginx.exe -t
.\nginx.exe
curl.exe -I http://localhost:8080/
.\nginx.exe -s quit
```

Проверка `-t` проверяет синтаксис конфигурации, затем запускается Nginx и отправляется HTTP-запрос. После проверки сервер можно остановить командой `-s quit`.

## 5. Результаты проверки

Временно запущена изолированная копия PHP-приложения на порту 8081. Получены следующие ответы:

| Запрос | HTTP |
|---|---:|
| `/` | 200 |
| `/index.php?page=login` | 200 |
| `/index.php?page=register` | 200 |
| `/index.php?page=planner` без авторизации | 303 |
| `/robots.txt` | 200 |
| `/sitemap.xml` | 200 |

Фактические результаты сохранены в [proverka.txt](proverka.txt). PHP-сервер после проверки остановлен. Nginx на компьютере отсутствует, загрузка дистрибутива не завершилась; поэтому тест `nginx -t`, запуск прокси на 8080 и скриншот запущенного Nginx пока не выполнены. Их необходимо выполнить после установки Nginx.

## Вывод

Подготовлена конфигурация обратного прокси, определены правила сжатия и кэширования статических ресурсов. Проверена работоспособность PHP-бэкенда и доступность файлов из ЛР3. Для завершения практической части требуется установить Nginx и проверить запросы через порт 8080.

**Источники:** [Nginx для Windows](https://nginx.org/en/docs/windows.html), [параметры командной строки](https://nginx.org/en/docs/switches.html).

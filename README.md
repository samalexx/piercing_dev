# Piercing Dev

Docker-инфраструктура для локальной разработки.

## Структура

```
piercing_dev/
├── docker-compose.yml
├── etc/
│   ├── apache/
│   │   ├── apache-start.sh
│   │   ├── conf-available/ws.conf
│   │   └── sites-enabled/site.conf
│   └── php8.2/
│       ├── Dockerfile
│       └── config/php.ini
└── projects/
    └── piercing/   ← сюда клонируется код сайта
```

## Быстрый старт

```bash
# 1. Клонировать этот репозиторий
git clone <url>

# 2. Клонировать код сайта
cd projects
git clone <url-piercing>

# 3. Запустить
cd ..
docker-compose up -d
```

**Сайт**: http://localhost:8080  

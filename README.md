# Наставник — план по принципу домино

Веб-приложение: пользователь вводит цель, ИИ генерирует план на 4 недели по принципу домино.

## Структура проекта

```
domino-mentor/
├── main.py          # FastAPI бэкенд
├── requirements.txt # Зависимости Python
├── Procfile         # Для Railway
└── static/
    └── index.html   # Фронтенд
```

---

## Деплой на Railway (бесплатно, 5 минут)

### 1. Залей код на GitHub

1. Зайди на https://github.com и создай новый репозиторий (например `domino-mentor`)
2. Загрузи все файлы проекта в репозиторий

### 2. Задеплой на Railway

1. Зайди на https://railway.app и войди через GitHub
2. Нажми **New Project → Deploy from GitHub repo**
3. Выбери репозиторий `domino-mentor`
4. Railway автоматически обнаружит Python и задеплоит приложение

### 3. Добавь API ключ

1. В Railway открой свой проект → вкладка **Variables**
2. Нажми **New Variable**
3. Добавь переменную:
   - Имя: `ANTHROPIC_API_KEY`
   - Значение: твой ключ с https://console.anthropic.com

### 4. Готово!

Railway выдаст тебе URL вида `https://domino-mentor-production.up.railway.app` — это и есть твоё приложение.

---

## Локальный запуск (для теста)

```bash
# Установи зависимости
pip install -r requirements.txt

# Задай API ключ
export ANTHROPIC_API_KEY=sk-ant-...

# Запусти сервер
uvicorn main:app --reload --port 8000
```

Открой в браузере: http://localhost:8000

---

## Получить API ключ Anthropic

1. Зайди на https://console.anthropic.com
2. Войди или зарегистрируйся
3. Перейди в **API Keys → Create Key**
4. Скопируй ключ (начинается с `sk-ant-`)

Новые аккаунты получают бесплатные кредиты для тестирования.

# Блогикум. Часть 2

Модели Category, Location и Post, миграции, админ-панель, ORM-запросы и фильтрация публикаций.

## Запуск

Создайте виртуальное окружение и активируйте его. Затем:

```bash
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py runserver
```

Сайт: http://localhost:8000/. Для создания администратора: `python blogicum/manage.py createsuperuser`.

## Проверка

```bash
python -m pytest
```

Учебная конфигурация предназначена для локального запуска. База данных, окружение, загруженные изображения и письма не публикуются.

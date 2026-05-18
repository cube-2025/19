# Конференции.РФ — Django-проект для демоэкзамена

Реализовано по фото задания, вариант №2, 09.02.07.

## Функции

- регистрация с проверкой логина, пароля, ФИО, телефона и e-mail;
- авторизация и сообщения об ошибке при неверном логине/пароле;
- личный кабинет с историей заявок;
- оформление заявки: выбор помещения из выпадающего списка, дата в формате ДД.ММ.ГГГГ, запрет прошедшей даты, способ оплаты;
- администраторская панель для `Admin26 / Demo20`;
- статусы заявок: `Новая`, `Мероприятие назначено`, `Мероприятие завершено`;
- отзыв доступен пользователю только после изменения статуса администратором;
- фильтры, поиск, сортировка, пагинация и уведомление о новых заявках;
- слайдер из 4 одинаковых по размеру изображений, автопереключение каждые 3 секунды, кнопки вперед/назад;
- отдельная страница каталога помещений;
- проверка телефона в формате +7XXXXXXXXXX;
- адаптивный интерфейс под смартфон 390×844 и микроанимации.

## Запуск

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py seed_demo
python manage.py runserver
```

Открыть: `http://127.0.0.1:8000/`

Админ демо-панели: `Admin26` / `Demo20`.
Django admin: `http://127.0.0.1:8000/django-admin/`

## Git-коммиты для сдачи

```bash
git init
git add .
git commit -m "init django project and database models"
git add .
git commit -m "add user auth and booking workflow"
git add .
git commit -m "add admin panel responsive design and image slider"
git add .
git commit -m "add room catalog and stronger validation"
```

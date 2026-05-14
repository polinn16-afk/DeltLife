# DeltLife — трекер привычек

**Ссылка на сайт:** https://Niklies.pythonanywhere.com

**Тестовый доступ:**  
Логин: `demo`  
Пароль: `demo123`

---

## Функционал

- Регистрация и вход
- Добавление / удаление привычек
- Ежедневная отметка выполнения
- Календарь прогресса (цветовая индикация)
- Статистика с графиками
- Личный кабинет (аватар, редактирование)

---

## Технологии

- Flask, SQLAlchemy, SQLite
- Bootstrap 5, Chart.js
- PythonAnywhere (хостинг)

---

## Запуск локально

```bash
pip install -r requirements.txt
python app.py


DeltLife/
├── app.py
├── requirements.txt
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── calendar.html
│   ├── stats.html
│   └── profile.html
└── static/
    ├── style.css
    └── uploads/

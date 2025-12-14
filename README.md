# Анализ лояльности пользователей Яндекс Афиши

## 📋 Описание проекта
Данный проект представляет собой комплексный анализ поведения пользователей платформы Яндекс Афиша с целью выявления факторов, влияющих на повторные покупки билетов. Проект выполнен в рамках курса по анализу данных.

## 🔧 Технологический стек
Python 3.12+
Pandas - обработка и анализ данных
NumPy - численные вычисления
Matplotlib & Seaborn - визуализация
SQLAlchemy - работа с базой данных
SciPy - статистический анализ
Phik - корреляционный анализ

## 🚀 Установка и запуск
1. Клонирование репозитория
bashgit clone https://github.com/yourusername/yandex-afisha-analysis.git
cd yandex-afisha-analysis
2. Создание виртуального окружения
bashpython -m venv venv
source venv/bin/activate  # для Linux/Mac
# или
venv\Scripts\activate  # для Windows
3. Установка зависимостей
bashpip install -r requirements.txt
4. Настройка переменных окружения
Создайте файл .env на основе .env.example и заполните данные для подключения к базе данных:
bashcp .env.example .env
# Отредактируйте .env, добавив свои учетные данные
5. Запуск Jupyter Notebook
bashjupyter notebook
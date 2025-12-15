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
```bash
git clone git@github.com:NECROshizo/afisha_analyse_project.git
cd afisha_analyse_project
```
2. Создание виртуального окружения
```bash
python -m venv venv
source venv/bin/activate  # для Linux/Mac
# или
venv\Scripts\activate  # для Windows
```
3. Установка зависимостей
```bash
pip install -r requirements.txt
```
5. Настройка переменных окружения
Создайте файл .env на основе .env.example и заполните данные для подключения к базе данных:
```bash
cp .env.example .env
```
# Отредактируйте .env, добавив свои учетные данные
5. Запуск Jupyter Notebook
```bash
jupyter notebook
```

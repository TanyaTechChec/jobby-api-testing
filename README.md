# Jobby API Testing (Postman)

## 📌 Описание
Тестирование пользовательского флоу API:
- Регистрация
- Редактирование профиля
- Удаление профиля

## 🚀 Как запустить
1. Импортировать коллекцию: `collection/jobby.postman_collection.json`
2. Импортировать environment: `environment/jobby_env.json`
3. Активировать Environment в Postman
4. Запуск запросов:
   - Register User
   - Edit StudentProfile
   - Delete Profile

## ✅ Проверки
- Статусы ответов (200/201)
- Проверка success=true для удаления
- Токен и user_id сохраняются автоматически

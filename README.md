# Лабораторная работа №28. 
Веб-сервер на C#: список любимых игр с полным управлением
### Описание:
1) Было повторено создание веб‑сервера на ASP.NET Core.

2) Были закреплены понятия маршрутизации и HTTP‑методов.

3) Было освоено хранение данных в памяти сервера.

4) Были освоены новые HTTP‑методы: POST, DELETE и PUT.

5) освоено возвращение правильных HTTP‑статусов (200, 201, 404).

6) Было проведено знакомство с инструментом curl для отправки HTTP‑запросов из терминала.

### Инструкция по запуску (одна команда)
```
dotnet run
```
### Таблица всех маршрутов
|Метод|Маршрут|Описание|Статус|
|---|---|---|---|
GET|/api/games|Получить все игры|200
GET|/api/games/{id}|Получить игру по id|200 / 404
POST|/api/games|Добавить игру|201
DELETE|/api/games/{id}|Удалить игру|204 / 404
### 4. Примеры curl-команд для каждого маршрута 
1. Получить все игры
```
curl http://localhost:5000/api/games
```
2. Получить избранные игры
```
curl http://localhost:5000/api/games/favourites
```
3. Получить игру по ID
```
curl http://localhost:5000/api/games/1
```
4. Добавить новую игру
```
curl -X POST http://localhost:5000/api/games \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Cyberpunk 2077",
    "genre": "RPG",
    "releaseYear": 2020,
    "isFavourite": true
  }'
```
5. Добавить игру с пустым названием (проверка валидации)
```
curl -X POST http://localhost:5000/api/games \
  -H "Content-Type: application/json" \
  -d '{"title": "", "genre": "RPG", "releaseYear": 2020}'
```
6. Удалить игру
```
curl -X DELETE http://localhost:5000/api/games/1
```
7. Обновить игру
```
curl -X PUT http://localhost:5000/api/games/2 \
  -H "Content-Type: application/json" \
  -d '{
    "title": "The Witcher 3: Wild Hunt",
    "genre": "RPG",
    "releaseYear": 2015,
    "isFavourite": false
  }'
```
8. Проверить статусный код ответа (с заголовками)
```
curl -i http://localhost:5000/api/games/999
```
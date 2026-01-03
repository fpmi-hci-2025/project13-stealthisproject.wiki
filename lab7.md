# Лабораторная работа №7: Backend Development & DevOps

**Разработка серверной части и настройка CI/CD.**

## Цель работы
Реализовать основную функциональность бэкенда, задокументировать API и настроить конвейеры CI/CD.

## Технологический стек
*   **Язык**: Go (Golang)
*   **Фреймворк**: Gin или Echo
*   **База данных**: PostgreSQL
*   **CI/CD**: GitHub Actions
*   **Качество кода**: SonarQube / GolangCI-Lint

## Задачи

### 1. Настройка проекта
- [ ] Инициализация Go module (`go mod init`).
- [ ] Настройка структуры проекта (Standard Go Layout: `cmd`, `internal`, `pkg`).
- [ ] Настройка Docker/Docker Compose для локальной разработки (App + DB).

### 2. Реализация базы данных
- [ ] Определение схемы БД (миграции) для сущностей:
    - Users, Passengers
    - Orders, Tickets
    - Trains, Carriages, Seats
    - Routes, Stations
- [ ] Реализация паттерна Repository для доступа к данным.

### 3. Реализация API
*   **Auth Module**:
    - `POST /auth/register`
    - `POST /auth/login` (JWT)
*   **User Module**:
    - `GET /users/me`, `PUT /users/me`
*   **Core Business Logic**:
    - `GET /routes/search` (Поиск рейсов)
    - `POST /orders` (Создание заказа)
    - `GET /orders` (Просмотр заказов)
*   **Admin Module**:
    - CRUD операции для Маршрутов и Поездов.

### 4. Документация и качество
- [ ] Генерация Swagger/OpenAPI документации.
- [ ] Настройка GitHub Actions (`.github/workflows/ci.yml`):
    - Сборка (Build)
    - Тестирование (`go test`)
    - Линтинг (GolangCI-Lint)

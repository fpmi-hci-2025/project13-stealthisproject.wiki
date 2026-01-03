# Лабораторная работа №8: Frontend UI Development

**Разработка пользовательского интерфейса (Web & Mobile).**

## Цель работы
Реализовать UI для веб и мобильного приложений, используя моковые данные (без интеграции с реальным API).

## Технологический стек
*   **Web**: React (Vite)
*   **Mobile**: Flutter
*   **CI/CD**: GitHub Actions
*   **Linter**: ESLint (Web), flutter_lints (Mobile)

## Задачи

### 1. Web Application (React)
- [ ] **Настройка проекта**:
    - Инициализация (`npm create vite@latest`).
    - Настройка роутинга (`react-router-dom`).
    - Подключение библиотеку UI (Material UI / Tailwind).
- [ ] **Реализация UI**:
    - **Home**: Форма поиска рейсов.
    - **Search Results**: Список поездов (Mock data).
    - **Seat Selection**: Визуальная схема вагона.
    - **Booking**: Ввод данных пассажиров.
    - **Dashboard**: Список заказов.
- [ ] **State Management**: Локальное состояние для корзины/бронирования.

### 2. Mobile Application (Flutter)
- [ ] **Настройка проекта**:
    - Инициализация (`flutter create`).
    - Настройка навигации (`go_router`).
- [ ] **Реализация UI**:
    - **Home**: Экран поиска.
    - **Results**: Список найденных поездов.
    - **Detail**: Детали рейса и выбор места.
    - **Profile**: Просмотр билетов.

### 3. CI/CD
- [ ] **Web**: GitHub Action для build & lint.
- [ ] **Mobile**: GitHub Action для `flutter analyze` и `flutter test`.

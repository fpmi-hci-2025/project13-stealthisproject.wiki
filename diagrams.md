# Архитектурные диаграммы

В этом разделе представлены ключевые диаграммы системы. Схемы переписаны на **Mermaid**, чтобы они корректно отображались в GitHub Wiki без сторонних сервисов.

## 1. System Context (Контекст системы)

Взаимодействие системы с внешними акторами и системами.

```mermaid
graph TD
    %% Styling
    classDef person fill:#08427B,stroke:#073B6F,color:#ffffff
    classDef system fill:#1168BD,stroke:#3C7FC0,color:#ffffff
    classDef external fill:#999999,stroke:#8A8A8A,color:#ffffff

    %% Nodes
    Passenger("Пассажир<br/><small>Покупает билеты</small>"):::person
    Admin("Администратор<br/><small>Управляет рейсами</small>"):::person
    
    TicketSystem("Система ЖД Билетов<br/><small>Поиск и покупка</small>"):::system
    
    Payment("Платежный шлюз"):::external
    Email("Email Сервис"):::external
    LegacyDB("БД Вокзала (Legacy)"):::external

    %% Relations
    Passenger -->|Ищет рейсы, покупает| TicketSystem
    Admin -->|Добавляет маршруты| TicketSystem
    
    TicketSystem -->|Инициирует транзакции| Payment
    TicketSystem -->|Отправляет письма| Email
    TicketSystem -->|Синхронизирует расписание| LegacyDB
    
    Payment -.->|Подтверждает оплату| TicketSystem
```

## 2. Container Diagram (Контейнеры)

Высокоуровневая архитектура системы: приложения, API, базы данных.

```mermaid
graph TD
    %% Styling
    classDef person fill:#08427B,stroke:#073B6F,color:#ffffff
    classDef container fill:#438DD5,stroke:#3C7FC0,color:#ffffff
    classDef db fill:#438DD5,stroke:#3C7FC0,color:#ffffff,shape:cylinder
    classDef external fill:#999999,stroke:#8A8A8A,color:#ffffff

    %% Actors
    Passenger("Пассажир"):::person

    %% System Boundary
    subgraph "Система ЖД Билетов"
        WebApp("Веб-приложение<br/><small>[React, TS]</small>"):::container
        MobileApp("Мобильное приложение<br/><small>[Flutter]</small>"):::container
        
        ApiGateway("API Gateway<br/><small>[Nginx/Go]</small>"):::container
        Backend("Backend API<br/><small>[Go/Gin]</small>"):::container
        
        DB[("Database<br/><small>[PostgreSQL]</small>")]:::db
        Cache[("Cache<br/><small>[Redis]</small>")]:::db
    end

    %% External
    Payment("Платежный шлюз"):::external
    Email("Email Сервис"):::external

    %% Relationships
    Passenger -->|HTTPS| WebApp
    Passenger -->|HTTPS| MobileApp
    
    WebApp -->|JSON/HTTPS| ApiGateway
    MobileApp -->|JSON/HTTPS| ApiGateway
    
    ApiGateway -->|gRPC/HTTP| Backend
    
    Backend -->|SQL| DB
    Backend -->|RESP| Cache
    
    Backend -->|JSON/HTTPS| Payment
    Backend -->|SMTP| Email
```

## 3. Component Diagram (Компоненты Backend)

Структура Backend API: контроллеры, сервисы и репозитории.

```mermaid
graph TD
    %% Styling
    classDef container fill:#438DD5,stroke:#3C7FC0,color:#ffffff
    classDef component fill:#85BBF0,stroke:#78A8D8,color:#000000
    classDef db fill:#438DD5,stroke:#3C7FC0,color:#ffffff,shape:cylinder

    %% External Containers
    ApiGateway("API Gateway"):::container
    DB[("Database<br/><small>[PostgreSQL]</small>")]:::db

    %% Backend Container
    subgraph "Backend API Container"
        %% Controllers
        AuthCtrl("Auth Controller"):::component
        SearchCtrl("Search Controller"):::component
        OrderCtrl("Order Controller"):::component
        
        %% Services
        SearchSvc("Search Service"):::component
        OrderSvc("Order Service"):::component
        PaymentSvc("Payment Service"):::component
        
        %% Repos
        RouteRepo("Route Repository"):::component
        OrderRepo("Order Repository"):::component
    end

    %% Wiring
    ApiGateway -->|Login| AuthCtrl
    ApiGateway -->|Search| SearchCtrl
    ApiGateway -->|Order| OrderCtrl
    
    SearchCtrl --> SearchSvc
    OrderCtrl --> OrderSvc
    
    SearchSvc --> RouteRepo
    OrderSvc --> OrderRepo
    OrderSvc --> PaymentSvc
    OrderSvc --> RouteRepo
    
    RouteRepo -->|SELECT| DB
    OrderRepo -->|INSERT| DB
```

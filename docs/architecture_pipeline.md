# Pipeline и архитектура проекта

## 1. Общая архитектура системы

```mermaid
graph TB
    Client[Клиент/Браузер] --> FastAPI[FastAPI Application]
    
    FastAPI --> AuthRouter[Auth Router<br/>/auth/*]
    FastAPI --> UsersRouter[Users Router<br/>/users/*]
    
    AuthRouter --> AuthSchemas[Auth Schemas<br/>Валидация данных]
    UsersRouter --> AuthSchemas
    
    AuthRouter --> UserRepo[UserRepository]
    AuthRouter --> SessionRepo[SessionRepository]
    UsersRouter --> UserRepo
    UsersRouter --> SessionRepo
    
    UserRepo --> BaseRepo[BaseRepository<br/>CRUD операции]
    SessionRepo --> BaseRepo
    
    BaseRepo --> AsyncSession[AsyncSession<br/>SQLAlchemy]
    AsyncSession --> Engine[AsyncEngine<br/>Connection Pool]
    Engine --> PostgreSQL[(PostgreSQL<br/>База данных)]
    
    style FastAPI fill:#4A90E2
    style PostgreSQL fill:#336791
    style Engine fill:#FFA500
```

## 2. Поток обработки запроса (Request Flow)

```mermaid
sequenceDiagram
    participant C as Клиент
    participant F as FastAPI
    participant R as Router
    participant S as Schema
    participant Repo as Repository
    participant DB as PostgreSQL
    
    C->>F: HTTP Request
    F->>R: Route Handler
    R->>S: Валидация данных
    S-->>R: Валидированные данные
    
    R->>Repo: Вызов метода репозитория
    Repo->>DB: SQL Query (async)
    DB-->>Repo: Результат запроса
    Repo-->>R: Объект модели
    
    R->>R: Бизнес-логика
    R-->>F: Response Model
    F-->>C: HTTP Response (JSON)
```

## 3. Pipeline процесса регистрации (Register)

```mermaid
flowchart TD
    Start([POST /auth/register]) --> Validate[Валидация RegisterRequest<br/>email, password, nickname]
    Validate -->|Невалидно| Error1[HTTP 422<br/>Validation Error]
    Validate -->|Валидно| CheckUser[Проверка существования<br/>user_repo.get_by_field email]
    
    CheckUser -->|Пользователь существует| Error2[HTTP 400<br/>User already exists]
    CheckUser -->|Пользователь не найден| HashPass[Хеширование пароля<br/>bcrypt.hashpw]
    
    HashPass --> CreateUser[Создание User объекта<br/>uuid, email, hashed_password, nickname]
    CreateUser --> SaveUser[Сохранение в БД<br/>user_repo.add]
    
    SaveUser --> GenTokens[Генерация токенов<br/>access_token, refresh_token]
    GenTokens --> HashTokens[Хеширование токенов<br/>bcrypt.hashpw]
    
    HashTokens --> CreateSession[Создание Session<br/>hashed_token, hashed_refresh, user_id, expire_at]
    CreateSession --> SaveSession[Сохранение сессии<br/>session_repo.add]
    
    SaveSession --> SetCookies[Установка cookies<br/>access_token, refresh_token]
    SetCookies --> Return[Возврат LoginResponse<br/>token, refresh_token]
    Return --> End([200 OK])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style Error1 fill:#FF6B6B
    style Error2 fill:#FF6B6B
```

## 4. Pipeline процесса входа (Login)

```mermaid
flowchart TD
    Start([POST /auth/login]) --> Validate[Валидация LoginRequest<br/>email, password]
    Validate -->|Невалидно| Error1[HTTP 422<br/>Validation Error]
    Validate -->|Валидно| FindUser[Поиск пользователя<br/>user_repo.get_by_field email]
    
    FindUser -->|Пользователь не найден| Error2[HTTP 401<br/>Invalid credentials]
    FindUser -->|Пользователь найден| CheckPass{Проверка пароля<br/>user.password == login_data.password}
    
    CheckPass -->|Неверный пароль| Error2
    CheckPass -->|Верный пароль| GenTokens[Генерация токенов<br/>secrets.token_urlsafe]
    
    GenTokens --> HashTokens[Хеширование токенов<br/>bcrypt.hashpw]
    HashTokens --> CreateSession[Создание Session<br/>hashed_token, hashed_refresh, user_id]
    CreateSession --> SaveSession[Сохранение сессии<br/>session_repo.add]
    
    SaveSession --> SetCookies[Установка cookies<br/>access_token, refresh_token]
    SetCookies --> Return[Возврат LoginResponse<br/>token, refresh_token]
    Return --> End([200 OK])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style Error1 fill:#FF6B6B
    style Error2 fill:#FF6B6B
    style CheckPass fill:#FFD700
```

## 5. Pipeline получения текущего пользователя (Get Current User)

```mermaid
flowchart TD
    Start([GET /users/me]) --> ExtractToken[Извлечение access_token<br/>из Cookie]
    ExtractToken -->|Токен отсутствует| Error1[HTTP 401<br/>Invalid token]
    ExtractToken -->|Токен есть| FindSession[Поиск сессии<br/>session_repo.get_by_token]
    
    FindSession -->|Сессия не найдена| Error1
    FindSession -->|Сессия найдена| CheckExpiry{Проверка срока<br/>expire_at < now}
    
    CheckExpiry -->|Истек срок| Error1
    CheckExpiry -->|Срок действителен| GetUser[Получение пользователя<br/>user_repo.get session.user_id]
    
    GetUser -->|Пользователь не найден| Error2[HTTP 404<br/>User not found]
    GetUser -->|Пользователь найден| Return[Возврат данных<br/>nickname, email]
    Return --> End([200 OK])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style Error1 fill:#FF6B6B
    style Error2 fill:#FF6B6B
    style CheckExpiry fill:#FFD700
```

## 6. Структура базы данных (ER Diagram)

```mermaid
erDiagram
    USER ||--o{ SESSION : has
    USER ||--o{ PRODUCT : creates
    USER ||--o{ ORDER : places
    USER ||--o{ VERIFICATION : has
    
    ORDER ||--o{ ORDER_PRODUCT_LINK : contains
    PRODUCT ||--o{ ORDER_PRODUCT_LINK : included_in
    
    USER {
        uuid id PK
        string email UK
        string phone UK
        string password
        string nickname
        string avatar
        bool is_email_verified
        int flags
        datetime created_at
        datetime updated_at
    }
    
    SESSION {
        int id PK
        string token
        string refresh
        uuid user_id FK
        datetime created_at
        datetime expire_at
    }
    
    PRODUCT {
        int id PK
        string title
        string body
        int price
        enum status
        uuid user_id FK
        datetime created_at
    }
    
    ORDER {
        int id PK
        enum status
        uuid user_id FK
        datetime created_at
    }
    
    ORDER_PRODUCT_LINK {
        int order_id PK,FK
        int product_id PK,FK
    }
    
    VERIFICATION {
        int id PK
        enum type
        string token
        uuid user_id FK
    }
```

## 7. Архитектура слоев приложения (Layered Architecture)

```mermaid
graph TB
    subgraph "Presentation Layer"
        API[FastAPI Routes<br/>HTTP Endpoints]
    end
    
    subgraph "Application Layer"
        Router[Router Handlers<br/>Бизнес-логика]
        Schema[Pydantic Schemas<br/>Валидация]
    end
    
    subgraph "Domain Layer"
        Model[SQLModel Models<br/>Сущности]
    end
    
    subgraph "Data Access Layer"
        Repo[Repositories<br/>CRUD операции]
        BaseRepo[BaseRepository<br/>Общие методы]
    end
    
    subgraph "Infrastructure Layer"
        Engine[Database Engine<br/>Connection Pool]
        DB[(PostgreSQL)]
    end
    
    API --> Router
    Router --> Schema
    Router --> Repo
    Repo --> BaseRepo
    Repo --> Model
    BaseRepo --> Engine
    Engine --> DB
    
    style API fill:#4A90E2
    style Router fill:#50C878
    style Model fill:#FFA500
    style Repo fill:#9370DB
    style Engine fill:#FF6347
    style DB fill:#336791
```

## 8. Pipeline обновления токена (Refresh Token)

```mermaid
flowchart TD
    Start([POST /auth/refresh]) --> ExtractToken[Извлечение refresh_token<br/>из Cookie]
    ExtractToken -->|Токен отсутствует| Error1[HTTP 401<br/>Unauthorized]
    ExtractToken -->|Токен есть| FindSession[Поиск сессии<br/>session_repo.get_by_refresh_token]
    
    FindSession -->|Сессия не найдена| Error1
    FindSession -->|Сессия найдена| CheckExpiry{Проверка срока<br/>expire_at < now}
    
    CheckExpiry -->|Истек срок| Error1
    CheckExpiry -->|Срок действителен| GenNewTokens[Генерация новых токенов<br/>access_token, refresh_token]
    
    GenNewTokens --> HashNewTokens[Хеширование новых токенов<br/>bcrypt.hashpw]
    HashNewTokens --> UpdateSession[Обновление сессии<br/>session_repo.update<br/>token, refresh, expire_at]
    
    UpdateSession --> SetCookies[Установка новых cookies<br/>access_token, refresh_token]
    SetCookies --> Return[Возврат LoginResponse<br/>новые токены]
    Return --> End([200 OK])
    
    style Start fill:#90EE90
    style End fill:#90EE90
    style Error1 fill:#FF6B6B
    style CheckExpiry fill:#FFD700
```

## 9. Временная диаграмма обработки запроса

```mermaid
gantt
    title Время обработки запроса /auth/login
    dateFormat X
    axisFormat %Ls
    
    section Валидация
    Проверка схемы           :0, 5ms
    section БД
    Поиск пользователя       :5, 20ms
    section Криптография
    Проверка пароля          :25, 15ms
    Генерация токенов        :40, 2ms
    Хеширование токенов      :42, 10ms
    section БД
    Сохранение сессии        :52, 15ms
    section Ответ
    Формирование ответа      :67, 3ms
```

## 10. Компонентная диаграмма

```mermaid
graph LR
    subgraph "FastAPI App"
        Main[main.py<br/>FastAPI instance]
        Lifespan[Lifespan<br/>init_db]
    end
    
    subgraph "Routers"
        Auth[auth.py<br/>/auth/*]
        Users[users.py<br/>/users/*]
    end
    
    subgraph "Database Layer"
        Engine[engine.py<br/>AsyncEngine]
        Models[models/<br/>SQLModel]
        Repos[repositories/<br/>Repositories]
    end
    
    subgraph "Schemas"
        AuthSchema[auth.py<br/>Pydantic]
    end
    
    Main --> Lifespan
    Main --> Auth
    Main --> Users
    Auth --> AuthSchema
    Users --> AuthSchema
    Auth --> Repos
    Users --> Repos
    Repos --> Models
    Repos --> Engine
    Engine --> Models
    Lifespan --> Engine
    
    style Main fill:#4A90E2
    style Engine fill:#FF6347
```

## Описание компонентов

### FastAPI Application (main.py)
- Точка входа приложения
- Инициализация базы данных при старте
- Подключение роутеров

### Routers (app/routers/)
- **auth.py**: Аутентификация и авторизация
  - `/auth/register` - регистрация
  - `/auth/login` - вход
  - `/auth/refresh` - обновление токена
  - `/auth/logout` - выход
- **users.py**: Работа с пользователями
  - `/users/me` - текущий пользователь
  - `/users/{id}` - пользователь по ID

### Repositories (app/database/repositories/)
- **BaseRepository**: Базовые CRUD операции
- **UserRepository**: Работа с пользователями
- **SessionRepository**: Управление сессиями
- **ProductRepository**: Управление продуктами
- **OrderRepository**: Управление заказами
- **VerificationRepository**: Верификация

### Models (app/database/models/)
- **User**: Пользователь
- **Session**: Сессия с токенами
- **Product**: Товар
- **Order**: Заказ
- **Verification**: Верификация
- **OrderProductLink**: Связь заказ-товар

### Database Engine (app/database/engine.py)
- Настройка подключения к PostgreSQL
- Управление пулом соединений
- Создание асинхронных сессий

## Потоки данных

### 1. Регистрация пользователя
```
Client → FastAPI → AuthRouter → Schema Validation → 
UserRepository (check) → UserRepository (create) → 
SessionRepository (create) → Response → Client
```

### 2. Вход пользователя
```
Client → FastAPI → AuthRouter → Schema Validation → 
UserRepository (find) → Password Check → 
SessionRepository (create) → Response → Client
```

### 3. Получение текущего пользователя
```
Client → FastAPI → UsersRouter → get_current_user → 
SessionRepository (find) → UserRepository (get) → 
Response → Client
```

## Критические точки производительности

1. **Поиск по токенам** - отсутствие индексов
2. **Хеширование паролей** - синхронная операция
3. **Последовательные запросы** - можно параллелизовать
4. **Отсутствие кеширования** - каждый запрос идет в БД


# Pipeline - Обзор процессов системы

## Быстрая навигация по процессам

### 🔐 Аутентификация

#### Регистрация (`POST /auth/register`)
```
[Клиент] 
  ↓ HTTP POST
[FastAPI] 
  ↓ Валидация RegisterRequest
[Auth Router] 
  ↓ Проверка существования email
[UserRepository.get_by_field] 
  ↓ Если пользователь не существует
[Создание User] → [Хеширование пароля] → [Сохранение в БД]
  ↓
[Генерация токенов] → [Хеширование токенов] → [Создание Session]
  ↓
[Сохранение Session] → [Установка cookies] → [Ответ клиенту]
```

#### Вход (`POST /auth/login`)
```
[Клиент] 
  ↓ HTTP POST
[FastAPI] 
  ↓ Валидация LoginRequest
[Auth Router] 
  ↓ Поиск пользователя по email
[UserRepository.get_by_field] 
  ↓ Проверка пароля
[Если пароль верный] 
  ↓
[Генерация токенов] → [Хеширование] → [Создание Session]
  ↓
[Сохранение] → [Cookies] → [Ответ]
```

#### Обновление токена (`POST /auth/refresh`)
```
[Клиент с refresh_token в cookie]
  ↓
[Auth Router] 
  ↓ Поиск сессии по refresh_token
[SessionRepository.get_by_refresh_token]
  ↓ Проверка срока действия
[Генерация новых токенов] → [Хеширование] → [Обновление Session]
  ↓
[Новые cookies] → [Ответ]
```

### 👤 Работа с пользователями

#### Получение текущего пользователя (`GET /users/me`)
```
[Клиент с access_token в cookie]
  ↓
[Users Router] 
  ↓ Dependency: get_current_user
[SessionRepository.get_by_token]
  ↓ Проверка срока действия
[UserRepository.get] 
  ↓
[Возврат данных пользователя]
```

#### Получение пользователя по ID (`GET /users/{id}`)
```
[Клиент]
  ↓
[Users Router]
  ↓
[UserRepository.get(id)]
  ↓
[Ответ с nickname]
```

## Архитектурные слои

```
┌─────────────────────────────────────┐
│   Presentation Layer                │
│   FastAPI Routes                    │
│   /auth/*, /users/*                 │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Application Layer                 │
│   Router Handlers                   │
│   Бизнес-логика                     │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Domain Layer                      │
│   SQLModel Models                   │
│   User, Session, Product, Order     │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Data Access Layer                 │
│   Repositories                      │
│   CRUD операции                     │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│   Infrastructure Layer              │
│   AsyncEngine + Connection Pool     │
│   PostgreSQL                        │
└─────────────────────────────────────┘
```

## Взаимодействие компонентов

```
┌─────────┐
│ Клиент  │
└────┬────┘
     │ HTTP Request
     ▼
┌─────────────────┐
│   FastAPI App   │
│   (main.py)     │
└────┬────────────┘
     │
     ├──────────────┬──────────────┐
     ▼              ▼              ▼
┌─────────┐   ┌─────────┐   ┌─────────┐
│  Auth   │   │  Users  │   │  Other  │
│ Router  │   │ Router  │   │ Routers │
└────┬────┘   └────┬────┘   └─────────┘
     │             │
     ├─────────────┤
     ▼             ▼
┌─────────────────────┐
│   Repositories      │
│  User, Session, etc │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  AsyncSession       │
│  (SQLAlchemy)       │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Connection Pool    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│    PostgreSQL       │
└─────────────────────┘
```

## Последовательность операций (пример: Login)

```
Время →
│
├─ [0ms]    Получение HTTP запроса
├─ [2ms]    Валидация LoginRequest
├─ [4ms]    Поиск пользователя в БД (20ms)
├─ [24ms]   Проверка пароля (синхронно, блокирует)
├─ [39ms]   Генерация токенов
├─ [40ms]   Хеширование токенов (10ms, блокирует)
├─ [50ms]   Сохранение сессии в БД (15ms)
├─ [65ms]   Установка cookies
└─ [67ms]   Отправка ответа
```

## Узкие места (Bottlenecks)

### 🔴 Критические
1. **Поиск по токенам без индексов**
   - `Session.token` - нет индекса
   - `Session.refresh` - нет индекса
   - Время: O(n) вместо O(log n)

2. **Синхронное хеширование**
   - `bcrypt.hashpw()` блокирует event loop
   - Время: 10-15ms на операцию

3. **Последовательные запросы**
   - В `get_current_user`: сначала сессия, потом пользователь
   - Можно выполнить параллельно

### 🟡 Средние
4. **Отсутствие кеширования**
   - Каждый запрос идет в БД
   - Сессии можно кешировать в Redis

5. **Нет connection pooling настроек**
   - Дефолтные настройки могут быть неоптимальны

## Рекомендации по оптимизации

### Параллельная обработка
```python
# Вместо:
session = await session_repo.get_by_token(token)
user = await user_repo.get(session.user_id)

# Использовать:
session, user = await asyncio.gather(
    session_repo.get_by_token(token),
    user_repo.get(user_id)  # если user_id известен
)
```

### Асинхронное хеширование
```python
# Вместо:
hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt())

# Использовать:
hashed = await asyncio.to_thread(
    bcrypt.hashpw, 
    password.encode(), 
    bcrypt.gensalt()
)
```

### Кеширование
```python
# Redis для сессий
@cache(ttl=3600)
async def get_session(token: str):
    return await session_repo.get_by_token(token)
```

### Индексы
```sql
CREATE INDEX idx_session_token ON session(token);
CREATE INDEX idx_session_refresh ON session(refresh);
CREATE INDEX idx_session_user_id ON session(user_id);
CREATE INDEX idx_product_user_id ON product(user_id);
CREATE INDEX idx_order_user_id ON "order"(user_id);
```


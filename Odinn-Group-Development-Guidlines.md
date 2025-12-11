# Архитектурный стандарт разработки сервисов

> Универсальные принципы архитектуры, качества кода и инженерных практик

**Версия:** 1.0  
**Дата:** Декабрь 2024

---

## Содержание

1. [Философия и принципы](#1-философия-и-принципы)
2. [Архитектура сервисов](#2-архитектура-сервисов)
3. [Структура проекта](#3-структура-проекта)
4. [Качество кода](#4-качество-кода)
5. [Тестирование](#5-тестирование)
6. [API Design](#6-api-design)
7. [Работа с данными](#7-работа-с-данными)
8. [Наблюдаемость](#8-наблюдаемость)
9. [Безопасность](#9-безопасность)
10. [Масштабирование и отказоустойчивость](#10-масштабирование-и-отказоустойчивость)
11. [CI/CD и DevOps](#11-cicd-и-devops)
12. [Документация](#12-документация)
- [Приложение: Языко-специфичные стандарты](#приложение-языко-специфичные-стандарты)

---

## 1. Философия и принципы

### 1.1. Миссия

Создавать надёжные, масштабируемые и поддерживаемые сервисы, которые:
- Легко понять новому разработчику
- Просто тестировать и деплоить
- Безопасно эксплуатировать в production
- Возможно развивать без накопления технического долга

### 1.2. Ключевые принципы

#### Простота превыше сложности

> "Простота — это высшая степень изысканности" — Леонардо да Винчи

- Выбирай простое решение, пока не доказана необходимость сложного
- Избегай преждевременной оптимизации и over-engineering
- Код должен быть понятен без комментариев
- Если решение требует длинного объяснения — оно слишком сложное

#### Явное лучше неявного

- Конфигурация через переменные окружения, не магические значения
- Зависимости передаются явно (Dependency Injection)
- Ошибки обрабатываются явно, не игнорируются
- Типы данных указываются явно (статическая типизация)

#### Единообразие важнее индивидуальности

- Все сервисы следуют одной архитектуре
- Одинаковая структура проектов
- Единые соглашения об именовании
- Стандартизированные инструменты и процессы

#### Автоматизация рутины

- Форматирование кода — автоматическое
- Проверка стиля — в CI/CD
- Тесты — обязательны и автоматизированы
- Деплой — через pipeline, не вручную

#### Fail Fast, Fail Loud

- Ошибки должны проявляться как можно раньше
- Валидация на входе, не в глубине системы
- Логирование всех аномалий
- Мониторинг и алерты на отклонения

### 1.3. Инженерные ценности

| Ценность | Проявление |
|----------|------------|
| **Надёжность** | Тесты, типизация, graceful degradation |
| **Читаемость** | Понятный код важнее короткого |
| **Поддерживаемость** | Модульность, слабая связанность |
| **Наблюдаемость** | Логи, метрики, трейсы |
| **Безопасность** | Security by design, не by obscurity |

### 1.4. Технический долг

Технический долг — это осознанный компромисс, а не случайность.

**Правила работы с техдолгом:**

1. **Документируй** — каждый компромисс фиксируется в ADR или TODO с причиной
2. **Планируй погашение** — долг без плана погашения = legacy
3. **Не накапливай проценты** — мелкий долг исправляй сразу
4. **Измеряй** — отслеживай метрики качества кода

```
// Плохо: непонятный TODO
// TODO: fix this later

// Хорошо: контекст и план
// TODO(JIRA-123): Временное решение для совместимости с v1 API.
// Удалить после миграции клиентов (Q2 2025).
```

---

## 2. Архитектура сервисов

### 2.1. Layered Architecture

Все сервисы следуют слоистой архитектуре с чётким разделением ответственности:

```
┌─────────────────────────────────────────────────────────┐
│                  Presentation Layer                     │
│            (HTTP handlers, WebSocket, gRPC)             │
│                                                         │
│   • Принимает входящие запросы                          │
│   • Валидирует входные данные                           │
│   • Формирует ответы                                    │
│   • НЕ содержит бизнес-логику                           │
├─────────────────────────────────────────────────────────┤
│                  Application Layer                      │
│                     (Services)                          │
│                                                         │
│   • Бизнес-логика и правила                             │
│   • Оркестрация операций                                │
│   • Управление транзакциями                             │
│   • НЕ знает о HTTP/transport                           │
├─────────────────────────────────────────────────────────┤
│                    Domain Layer                         │
│              (Entities, Value Objects)                  │
│                                                         │
│   • Доменные модели                                     │
│   • Бизнес-правила валидации                            │
│   • НЕ зависит от инфраструктуры                        │
├─────────────────────────────────────────────────────────┤
│                Infrastructure Layer                     │
│        (Repositories, External Services, Cache)         │
│                                                         │
│   • Работа с БД                                         │
│   • Внешние API                                         │
│   • Кэширование                                         │
│   • Файловая система                                    │
└─────────────────────────────────────────────────────────┘
```

### 2.2. Принцип направления зависимостей

Зависимости направлены **внутрь** — от внешних слоёв к внутренним:

```
Presentation → Application → Domain ← Infrastructure
                    ↓
              Infrastructure
```

- Presentation знает об Application
- Application знает о Domain и использует абстракции Infrastructure
- Domain не знает ни о ком
- Infrastructure реализует интерфейсы, определённые в Application

### 2.3. Ответственность слоёв

| Слой | Ответственность | Запрещено |
|------|-----------------|-----------|
| **Presentation** | Роутинг, валидация ввода, сериализация ответа | Бизнес-логика, прямой доступ к БД |
| **Application** | Бизнес-операции, транзакции, события | Знание о HTTP, SQL-запросы напрямую |
| **Domain** | Бизнес-правила, валидация сущностей | Любые внешние зависимости |
| **Infrastructure** | Persistence, внешние сервисы, кэш | Бизнес-логика |

### 2.4. Dependency Injection

Зависимости передаются явно через конструктор или параметры:

```
// Плохо: скрытая зависимость
class UserService {
  createUser() {
    const db = Database.getInstance(); // Скрытая зависимость
    db.save(...);
  }
}

// Хорошо: явная зависимость
class UserService {
  constructor(private userRepository: UserRepository) {}
  
  createUser() {
    this.userRepository.save(...);
  }
}
```

**Преимущества:**
- Тестируемость (легко подменить mock)
- Явные зависимости (видно что нужно классу)
- Слабая связанность (зависимость от абстракции)

### 2.5. Модульность

Код организован в модули по бизнес-доменам, не по техническим слоям:

```
// Плохо: организация по слоям
src/
├── controllers/
│   ├── user.controller.ts
│   └── order.controller.ts
├── services/
│   ├── user.service.ts
│   └── order.service.ts
└── repositories/
    ├── user.repository.ts
    └── order.repository.ts

// Хорошо: организация по модулям
src/
├── modules/
│   ├── users/
│   │   ├── user.controller.ts
│   │   ├── user.service.ts
│   │   ├── user.repository.ts
│   │   └── user.types.ts
│   └── orders/
│       ├── order.controller.ts
│       ├── order.service.ts
│       ├── order.repository.ts
│       └── order.types.ts
```

**Правило:** всё, что относится к одному домену, должно находиться рядом.

---

## 3. Структура проекта

### 3.1. Стандартная структура

Каждый сервис следует единой структуре:

```
service-name/
├── src/                        # Исходный код
│   ├── main.{ts,py}            # Точка входа
│   ├── config/                 # Конфигурация
│   ├── core/                   # Ядро (БД, кэш, безопасность)
│   ├── modules/                # Бизнес-модули
│   │   └── <module>/
│   │       ├── router/controller
│   │       ├── service
│   │       ├── repository
│   │       ├── schemas/types
│   │       └── models (если ORM)
│   ├── common/                 # Общие утилиты
│   │   ├── middleware/
│   │   ├── errors/
│   │   └── utils/
│   └── health/                 # Health checks
│
├── tests/                      # Тесты
│   ├── unit/
│   ├── integration/
│   ├── fixtures/
│   ├── mocks/
│   └── factories/
│
├── docs/                       # Документация
│   ├── api/                    # OpenAPI spec
│   ├── architecture/
│   │   └── decisions/          # ADR
│   └── runbook/                # Операционные инструкции
│
├── docker/                     # Docker-файлы
├── .github/workflows/          # CI/CD
├── README.md
└── {package.json,pyproject.toml}
```

### 3.2. Соглашения об именовании

#### Файлы и директории

| Тип | Стиль | Пример |
|-----|-------|--------|
| Директории | kebab-case или snake_case | `user-service/`, `user_service/` |
| Файлы модулей | snake_case или kebab-case | `user.service.ts`, `user_service.py` |
| Тестовые файлы | `.test.` или `test_` | `user.test.ts`, `test_user.py` |
| Конфиг-файлы | lowercase | `config.ts`, `settings.py` |

#### Код

| Тип | Стиль | Пример |
|-----|-------|--------|
| Классы | PascalCase | `UserService`, `OrderRepository` |
| Интерфейсы/Типы | PascalCase | `UserProfile`, `CreateOrderRequest` |
| Функции/методы | camelCase / snake_case | `getUserById()` / `get_user_by_id()` |
| Переменные | camelCase / snake_case | `userCount` / `user_count` |
| Константы | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT` |
| Приватные | underscore prefix | `_internalMethod`, `_private_field` |

#### Специфичные правила

```
// Булевы переменные — с префиксом is/has/can/should
isActive, hasPermission, canEdit, shouldRetry

// Коллекции — множественное число
users, orderItems, validIds

// Обработчики событий — с префиксом on/handle
onUserCreated, handleOrderSubmit

// Фабрики — с префиксом create/build
createUser, buildOrderRequest
```

### 3.3. Организация импортов

Импорты группируются и сортируются:

1. **Стандартная библиотека** языка
2. **Сторонние зависимости** (npm/pip packages)
3. **Внутренние абсолютные** импорты
4. **Относительные** импорты

Каждая группа отделяется пустой строкой.

---

## 4. Качество кода

### 4.1. Принципы чистого кода

#### Функции

- **Делают одну вещь** — одна функция = одна ответственность
- **Маленькие** — до 20-30 строк, в идеале до 10
- **Минимум аргументов** — 0-3 идеально, больше 5 — рефакторинг
- **Без побочных эффектов** — или явно документированы
- **Один уровень абстракции** — не смешивать высокоуровневую логику с деталями

```
// Плохо: делает несколько вещей
function processOrder(order) {
  // валидация (10 строк)
  // расчёт скидки (15 строк)
  // сохранение в БД (5 строк)
  // отправка email (10 строк)
}

// Хорошо: декомпозиция
function processOrder(order) {
  validateOrder(order);
  const total = calculateTotal(order);
  await saveOrder(order, total);
  await notifyCustomer(order);
}
```

#### Именование

- **Имена раскрывают намерение** — `getUserActiveOrders()` vs `getData()`
- **Избегай аббревиатур** — `customer` vs `cust`, `transaction` vs `tx`
- **Консистентность** — одно понятие = одно слово везде
- **Контекст в имени** — `user.name` vs `userName` в отдельной переменной

```
// Плохо
const d = new Date();        // что за d?
const list = getUsers();     // list чего?
function process(data) {}    // process как? data какая?

// Хорошо
const createdAt = new Date();
const activeUsers = getActiveUsers();
function validateOrderItems(items) {}
```

#### Комментарии

- **Код должен быть самодокументируемым**
- Комментарий = признак того, что код недостаточно ясен
- **Допустимы:** TODO, FIXME, пояснение бизнес-правил, ссылки на документацию
- **Не нужны:** пересказ кода, закомментированный код, очевидные пояснения

```
// Плохо: пересказ кода
// Увеличиваем счётчик на 1
counter++;

// Хорошо: бизнес-правило
// Согласно требованиям ЦБ, транзакции старше 3 лет архивируются
if (transaction.age > THREE_YEARS) {
  archive(transaction);
}
```

### 4.2. Метрики качества

| Метрика | Описание | Порог |
|---------|----------|-------|
| **Test Coverage** | Покрытие кода тестами | ≥ 80% |
| **Cyclomatic Complexity** | Количество независимых путей в коде | ≤ 10 на функцию |
| **Cognitive Complexity** | Сложность понимания кода | ≤ 15 на функцию |
| **Lines per Function** | Размер функций | ≤ 50 строк |
| **Function Arguments** | Количество аргументов | ≤ 5 |
| **File Length** | Размер файла | ≤ 400 строк |
| **Duplication** | Дублирование кода | ≤ 3% |
| **Documentation Coverage** | Покрытие документацией | ≥ 80% публичного API |

### 4.3. Статический анализ

Обязательные проверки в CI:

| Проверка | Node.js | Python |
|----------|---------|--------|
| Линтер | ESLint | Ruff |
| Форматтер | Prettier | Ruff |
| Типы | TypeScript | mypy |
| Сложность | ESLint rules | Ruff + radon |
| Безопасность | npm audit | Ruff (bandit rules) |
| Зависимости | npm audit | pip-audit, safety |

### 4.4. Code Review Guidelines

**Что проверять:**

1. **Архитектура** — соответствие слоям, направление зависимостей
2. **Логика** — корректность, edge cases, обработка ошибок
3. **Читаемость** — понятные имена, структура, отсутствие магии
4. **Тесты** — покрытие, качество, читаемость тестов
5. **Безопасность** — валидация, санитизация, секреты
6. **Производительность** — очевидные проблемы (N+1, утечки)

**Как давать фидбек:**

```
// Плохо
"Это неправильно"
"Почему ты так сделал?"

// Хорошо
"Предлагаю вынести в отдельную функцию для читаемости"
"Рассмотрел ли ты случай, когда user = null?"
"Мне кажется, здесь может быть N+1 проблема. Что думаешь?"
```

---

## 5. Тестирование

### 5.1. Пирамида тестирования

```
        ╱╲
       ╱  ╲         E2E Tests (5-10%)
      ╱    ╲        Медленные, хрупкие, дорогие
     ╱──────╲
    ╱        ╲      Integration Tests (20-30%)
   ╱          ╲     Проверяют взаимодействие компонентов
  ╱────────────╲
 ╱              ╲   Unit Tests (60-70%)
╱                ╲  Быстрые, изолированные, надёжные
──────────────────
```

### 5.2. Уровни тестирования

| Уровень | Что тестируем | Изоляция | Скорость |
|---------|---------------|----------|----------|
| **Unit** | Отдельные функции, классы, модули | Полная (моки) | Очень быстро |
| **Integration** | Взаимодействие компонентов, API endpoints | Частичная (реальная БД) | Средне |
| **E2E** | Полные сценарии пользователя | Нет (реальное окружение) | Медленно |

### 5.3. Требования к тестам

#### Покрытие

| Метрика | Минимум | Цель |
|---------|---------|------|
| Line Coverage | 80% | 90% |
| Branch Coverage | 80% | 85% |
| Function Coverage | 80% | 90% |

#### Качество тестов

- **Изолированные** — тесты не зависят друг от друга
- **Повторяемые** — одинаковый результат при каждом запуске
- **Быстрые** — unit-тесты < 100ms, integration < 5s
- **Понятные** — тест как документация к коду
- **Поддерживаемые** — изменение кода ≠ переписывание всех тестов

### 5.4. Структура теста (AAA)

```
// Arrange — подготовка данных и окружения
const user = createTestUser({ role: 'admin' });
const mockRepository = createMockUserRepository();
mockRepository.findById.mockResolvedValue(user);
const service = new UserService(mockRepository);

// Act — выполнение тестируемого действия
const result = await service.getProfile(user.id);

// Assert — проверка результата
expect(result.id).toBe(user.id);
expect(result.role).toBe('admin');
expect(mockRepository.findById).toHaveBeenCalledWith(user.id);
```

### 5.5. Именование тестов

Формат: `should [expected behavior] when [condition]`

```
// Плохо
test('login')
test('login test')
test('test user login')

// Хорошо
test('should return tokens when credentials are valid')
test('should throw UnauthorizedError when user not found')
test('should invalidate all sessions when password changed')
```

### 5.6. Что тестировать

**Обязательно:**
- Бизнес-логика (services)
- Валидация входных данных
- Граничные случаи (edge cases)
- Обработка ошибок
- Критические пути (авторизация, платежи)

**Не обязательно:**
- Сторонние библиотеки
- Тривиальный код (геттеры/сеттеры)
- Конфигурация
- Внешние сервисы (мокаем)

### 5.7. Моки и стабы

**Когда мокать:**
- Внешние сервисы (API, email, SMS)
- База данных в unit-тестах
- Текущее время/дату
- Случайные значения

**Когда НЕ мокать:**
- Тестируемый код
- Простые value objects
- В integration-тестах (где возможно)

```
// Мок репозитория для unit-теста
const mockUserRepo = {
  findById: jest.fn(),
  save: jest.fn(),
};

// Реальная БД для integration-теста
beforeEach(async () => {
  await cleanDatabase();
  await seedTestData();
});
```

---

## 6. API Design

### 6.1. REST Principles

Следуем REST-архитектуре для HTTP API:

#### Ресурсо-ориентированные URL

```
// Хорошо — существительные, иерархия
GET    /api/v1/users
GET    /api/v1/users/{id}
POST   /api/v1/users
PATCH  /api/v1/users/{id}
DELETE /api/v1/users/{id}
GET    /api/v1/users/{id}/orders

// Плохо — глаголы, процедуры
GET    /api/v1/getUser?id=123
POST   /api/v1/createUser
POST   /api/v1/deleteUser
```

#### HTTP методы

| Метод | Использование | Идемпотентность | Безопасность |
|-------|---------------|-----------------|--------------|
| GET | Получение ресурса | Да | Да |
| POST | Создание ресурса | Нет | Нет |
| PUT | Полная замена ресурса | Да | Нет |
| PATCH | Частичное обновление | Да* | Нет |
| DELETE | Удаление ресурса | Да | Нет |

#### HTTP статусы

| Код | Значение | Когда использовать |
|-----|----------|-------------------|
| 200 | OK | Успешный GET, PATCH, PUT |
| 201 | Created | Успешный POST с созданием ресурса |
| 204 | No Content | Успешный DELETE |
| 400 | Bad Request | Ошибка валидации |
| 401 | Unauthorized | Отсутствует/невалидный токен |
| 403 | Forbidden | Нет прав на операцию |
| 404 | Not Found | Ресурс не найден |
| 409 | Conflict | Конфликт (дубликат) |
| 422 | Unprocessable Entity | Семантическая ошибка |
| 429 | Too Many Requests | Rate limiting |
| 500 | Internal Server Error | Необработанная ошибка |

### 6.2. Версионирование API

Версия указывается в URL:

```
/api/v1/users
/api/v2/users
```

**Правила:**
- Major версия при breaking changes
- Поддержка минимум 2 версий одновременно
- Deprecation notice за 6 месяцев до удаления
- Документирование изменений между версиями

### 6.3. Формат запросов и ответов

#### Успешный ответ (единичный ресурс)

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@example.com",
  "name": "John Doe",
  "createdAt": "2024-01-15T10:30:00Z",
  "updatedAt": "2024-01-15T10:30:00Z"
}
```

#### Успешный ответ (коллекция с пагинацией)

```json
{
  "data": [
    { "id": "...", "name": "..." },
    { "id": "...", "name": "..." }
  ],
  "meta": {
    "total": 100,
    "page": 1,
    "perPage": 20,
    "totalPages": 5
  }
}
```

#### Ответ с ошибкой

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      },
      {
        "field": "password",
        "message": "Must be at least 8 characters"
      }
    ]
  }
}
```

### 6.4. Пагинация

Используем offset-based или cursor-based пагинацию:

```
# Offset-based (простой, но медленный на больших данных)
GET /api/v1/users?page=2&perPage=20

# Cursor-based (быстрый, для бесконечного скролла)
GET /api/v1/users?cursor=eyJpZCI6MTAwfQ&limit=20
```

### 6.5. Фильтрация и сортировка

```
# Фильтрация
GET /api/v1/users?status=active&role=admin

# Сортировка
GET /api/v1/users?sort=createdAt&order=desc

# Поиск
GET /api/v1/users?search=john
```

### 6.6. OpenAPI Specification

Каждый API документируется через OpenAPI 3.x:
- Автогенерация из кода (предпочтительно)
- Доступно в `/docs` или `/swagger`
- Актуализируется автоматически

---

## 7. Работа с данными

### 7.1. Выбор хранилища

| Тип данных | Рекомендуемое хранилище |
|------------|------------------------|
| Структурированные, транзакционные | PostgreSQL |
| Кэш, сессии, очереди | Redis |
| Полнотекстовый поиск | PostgreSQL FTS / Elasticsearch |
| Файлы, медиа | S3-совместимое хранилище |
| Логи, события | ClickHouse / Loki |

### 7.2. Принципы работы с БД

#### Миграции

- **Версионируются** — каждое изменение схемы = миграция
- **Обратимы** — есть up и down
- **Атомарны** — одна миграция = одно логическое изменение
- **Иммутабельны** — примененная миграция не изменяется

```
migrations/
├── 20240115_001_create_users_table.sql
├── 20240115_002_add_user_role.sql
└── 20240120_001_create_orders_table.sql
```

#### Индексы

- Создавай индексы для полей в WHERE и ORDER BY
- Используй составные индексы для частых комбинаций
- Избегай over-indexing (замедляет записи)
- Регулярно анализируй slow queries

#### N+1 проблема

```
// Плохо: N+1 запросов
const users = await getUsers(); // 1 запрос
for (const user of users) {
  user.orders = await getOrders(user.id); // N запросов
}

// Хорошо: 2 запроса
const users = await getUsers(); // 1 запрос
const orders = await getOrdersForUsers(users.map(u => u.id)); // 1 запрос
// Сопоставление в памяти
```

### 7.3. Кэширование

#### Стратегии

| Стратегия | Описание | Когда использовать |
|-----------|----------|-------------------|
| **Cache-Aside** | Приложение управляет кэшем | Общий случай |
| **Write-Through** | Запись в кэш и БД одновременно | Критичные данные |
| **Write-Behind** | Запись в кэш, асинхронно в БД | Высокая нагрузка на запись |
| **TTL** | Автоматическое истечение | Некритичные данные |

#### Инвалидация

```
// Паттерн ключей
user:profile:{userId}
user:sessions:{userId}:*
orders:user:{userId}:list

// Инвалидация при изменении
await cache.delete(`user:profile:${userId}`);
await cache.deletePattern(`user:sessions:${userId}:*`);
```

### 7.4. Транзакции

- **Явные транзакции** для операций с несколькими записями
- **Минимальная длительность** — только необходимые операции
- **Правильный уровень изоляции** — обычно Read Committed
- **Обработка deadlocks** — retry с exponential backoff

---

## 8. Наблюдаемость

### 8.1. Три столпа наблюдаемости

```
                    Observability
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
       Metrics        Logging        Tracing
       (Числа)        (События)     (Контекст)
          │              │              │
     Prometheus       Loki/ELK      Jaeger/Tempo
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                      Grafana
```

### 8.2. Логирование

#### Формат

- **JSON** — для машинной обработки
- **stdout** — для контейнеризации
- **Структурированные поля** — не строковая интерполяция

```json
{
  "level": "info",
  "time": "2024-01-15T10:30:00.000Z",
  "msg": "User logged in",
  "service": "auth-service",
  "requestId": "req-123",
  "userId": "user-456",
  "duration": 45
}
```

#### Уровни логов

| Уровень | Использование |
|---------|---------------|
| **ERROR** | Ошибки, требующие внимания |
| **WARN** | Потенциальные проблемы |
| **INFO** | Значимые бизнес-события |
| **DEBUG** | Детали для отладки (не в prod) |

#### Что логировать

**Обязательно:**
- Начало/конец HTTP-запросов
- Ошибки с stack trace
- Аутентификация/авторизация
- Бизнес-события (создание заказа, платёж)

**Запрещено:**
- Пароли, токены, ключи API
- Персональные данные (PII) без маскирования
- Данные банковских карт

### 8.3. Метрики

#### Обязательные метрики

**RED Metrics (для сервисов):**
- **R**ate — запросов в секунду
- **E**rrors — процент ошибок
- **D**uration — время ответа (p50, p95, p99)

**USE Metrics (для ресурсов):**
- **U**tilization — процент использования
- **S**aturation — очередь ожидания
- **E**rrors — ошибки ресурса

#### Примеры метрик

```
# HTTP метрики
http_requests_total{method="GET", endpoint="/users", status="200"}
http_request_duration_seconds{method="GET", endpoint="/users"}

# Бизнес-метрики
orders_created_total
payments_processed_total{status="success"}
user_registrations_total

# Ресурсы
db_connections_active
redis_connections_total
```

### 8.4. Health Checks

Каждый сервис предоставляет:

| Endpoint | Назначение | Проверяет |
|----------|------------|-----------|
| `/health/live` | Liveness probe | Приложение запущено |
| `/health/ready` | Readiness probe | Готов принимать трафик (БД, Redis) |
| `/metrics` | Prometheus scrape | Метрики |

---

## 9. Безопасность

### 9.1. Принципы безопасности

- **Defense in Depth** — многослойная защита
- **Principle of Least Privilege** — минимум необходимых прав
- **Security by Design** — безопасность с начала разработки
- **Zero Trust** — не доверять ничему по умолчанию

### 9.2. Аутентификация

#### JWT токены

- **Access Token** — короткоживущий (15-30 минут)
- **Refresh Token** — долгоживущий (7-30 дней), httpOnly cookie
- **Алгоритм** — RS256 или HS256 (секрет ≥ 256 бит)

#### Хранение паролей

- **Алгоритм** — Argon2id (предпочтительно) или bcrypt
- **Не использовать** — MD5, SHA-1, SHA-256 без salt

### 9.3. Авторизация

- Проверка прав на уровне Service, не только Controller
- RBAC (Role-Based) или ABAC (Attribute-Based)
- Проверка владения ресурсом (user может видеть только свои заказы)

### 9.4. Валидация и санитизация

```
// Всегда валидировать входные данные
// На входе в Controller/Router

// Защита от SQL Injection — параметризованные запросы
// Плохо
query(`SELECT * FROM users WHERE id = '${userId}'`);
// Хорошо
query('SELECT * FROM users WHERE id = $1', [userId]);

// Защита от XSS — экранирование вывода
// Санитизация HTML если необходимо хранить
```

### 9.5. Секреты

- **Никогда в коде** — только через переменные окружения
- **Никогда в логах** — маскировать
- **Ротация** — регулярная смена ключей
- **Vault** — для критичных секретов (опционально)

### 9.6. HTTPS и CORS

- **HTTPS** — всегда в production
- **CORS** — явно указывать разрешённые origins
- **Security Headers** — CSP, HSTS, X-Frame-Options

---

## 10. Масштабирование и отказоустойчивость

### 10.1. Stateless Services

Сервисы должны быть stateless:

- **Сессии** — в Redis, не в памяти процесса
- **Файлы** — в S3, не на локальном диске
- **Конфигурация** — через ENV, не в файлах
- **Любой инстанс** может обработать любой запрос

### 10.2. Graceful Shutdown

При получении SIGTERM:

1. Перестать принимать новые запросы
2. Дождаться завершения текущих (timeout 30s)
3. Закрыть соединения (БД, Redis, очереди)
4. Завершиться с кодом 0

```
┌─────────────────────────────────────────────────────────┐
│                    SIGTERM received                      │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│              Stop accepting new requests                 │
│              (close server listener)                     │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│             Wait for in-flight requests                  │
│                 (timeout: 30 seconds)                    │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│               Close external connections                 │
│              (database, redis, queues)                   │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                    Exit with code 0                      │
└─────────────────────────────────────────────────────────┘
```

### 10.3. Отказоустойчивость

#### Circuit Breaker

Защита от каскадных отказов при недоступности зависимости:

```
         ┌─────────────┐
         │   CLOSED    │ ─── Нормальная работа
         └──────┬──────┘
                │ failures > threshold
                ▼
         ┌─────────────┐
         │    OPEN     │ ─── Быстрый отказ, без вызовов
         └──────┬──────┘
                │ timeout
                ▼
         ┌─────────────┐
         │  HALF-OPEN  │ ─── Пробный вызов
         └─────────────┘
                │
       success  │  failure
          ┌─────┴─────┐
          ▼           ▼
       CLOSED       OPEN
```

#### Retry с Exponential Backoff

```
Attempt 1: immediate
Attempt 2: wait 1s
Attempt 3: wait 2s
Attempt 4: wait 4s
Attempt 5: wait 8s (max)
```

#### Timeouts

- **Connect timeout** — 3-5 секунд
- **Read timeout** — зависит от операции (5-30 секунд)
- **Всегда устанавливать** — нет timeout = зависший процесс

### 10.4. Rate Limiting

Защита от перегрузки:

- **По IP** — для публичных эндпоинтов
- **По User** — для авторизованных
- **По Endpoint** — разные лимиты для разных операций

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 99
X-RateLimit-Reset: 1640000000
```

---

## 11. CI/CD и DevOps

### 11.1. Pipeline

```
┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
│  Lint   │ → │  Test   │ → │  Build  │ → │ Deploy  │ → │ Verify  │
│         │   │         │   │         │   │ Staging │   │         │
└─────────┘   └─────────┘   └─────────┘   └─────────┘   └─────────┘
                                                │
                                                ▼
                                         ┌─────────┐
                                         │ Deploy  │
                                         │  Prod   │
                                         └─────────┘
```

### 11.2. Обязательные этапы

| Этап | Что проверяем | Блокирует |
|------|---------------|-----------|
| **Lint** | Стиль кода, типы | PR merge |
| **Unit Tests** | Бизнес-логика | PR merge |
| **Integration Tests** | API, БД | PR merge |
| **Security Scan** | Зависимости, SAST | PR merge |
| **Build** | Сборка образа | Deploy |
| **Deploy Staging** | Smoke tests | Prod deploy |
| **Deploy Prod** | Health checks | — |

### 11.3. Git Workflow

**Trunk-Based Development:**
- `main` — всегда deployable
- Feature branches — короткоживущие (< 2 дней)
- Pull Requests — обязательный review
- Squash merge — чистая история

**Commit Messages:**

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Типы: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

```
feat(auth): add refresh token rotation
fix(users): handle duplicate email error
docs(api): update authentication section
refactor(orders): extract pricing logic to service
```

### 11.4. Docker

- **Multi-stage builds** — минимальный размер образа
- **Non-root user** — безопасность
- **Health check** — в Dockerfile
- **Deterministic builds** — фиксированные версии

---

## 12. Документация

### 12.1. Обязательные документы

| Документ | Где | Формат |
|----------|-----|--------|
| README | Корень репозитория | Markdown |
| API Spec | `/docs/api/` или auto-generated | OpenAPI 3.x |
| ADR | `/docs/architecture/decisions/` | Markdown |
| Runbook | `/docs/runbook/` | Markdown |
| Changelog | `CHANGELOG.md` | Keep a Changelog |

### 12.2. README структура

```markdown
# Service Name

Краткое описание (1-2 предложения).

## Quick Start

Как запустить локально за минимум шагов.

## Prerequisites

- Node.js 20+
- PostgreSQL 15+
- Redis 7+

## Installation

## Configuration

Таблица переменных окружения.

## Development

Команды для разработки.

## Testing

Как запустить тесты.

## Deployment

Как деплоить.

## API Documentation

Ссылка на Swagger/docs.

## Architecture

Краткое описание или ссылка на ADR.

## Contributing

Как контрибьютить.

## License
```

### 12.3. ADR (Architecture Decision Records)

Фиксируем значимые архитектурные решения:

```markdown
# ADR-001: Title

## Status

Proposed | Accepted | Deprecated | Superseded by ADR-XXX

## Context

Какую проблему решаем? Какие ограничения?

## Decision

Что решили сделать?

## Consequences

### Positive
- ...

### Negative
- ...

### Risks
- ...
```

### 12.4. Runbook

Операционные инструкции для дежурных:

- Как проверить здоровье сервиса
- Типичные проблемы и решения
- Как откатить деплой
- Контакты ответственных
- Эскалация инцидентов

---

## Приложение: Языко-специфичные стандарты

Этот документ определяет общие принципы. Детали реализации описаны в языко-специфичных стандартах:

### Node.js / TypeScript

📄 **[nodejs-service-architecture-standard.md](https://github.com/codemeetspeople/guidline/wiki/NodeJS-Guidline)**

- Fastify + Prisma + Zod
- TypeScript strict mode
- ESLint + Prettier
- Vitest
- Конкретные примеры кода и конфигурации

### Python

📄 **[python-service-architecture-standard.md](https://github.com/codemeetspeople/guidline/wiki/Python-Guidline)**

- FastAPI + SQLAlchemy + Pydantic
- Type hints + mypy strict
- Ruff (PEP 8, PEP 257)
- pytest + coverage
- Конкретные примеры кода и конфигурации

---

## Changelog

### v1.0.0 (Декабрь 2024)

- Начальная версия документа
- Определены базовые принципы архитектуры
- Описаны требования к качеству кода
- Стандартизированы подходы к тестированию
- Унифицированы требования к CI/CD


# Стандарт архитектуры Node.js Web-сервисов Odinn Group

> Требования к архитектуре, структуре, тестированию и документации

**Версия:** 1.0  
**Дата:** Декабрь 2024

---

## Содержание

1. [Введение](#1-введение)
2. [Архитектурный паттерн](#2-архитектурный-паттерн)
3. [Технологический стек](#3-технологический-стек)
4. [Структура проекта](#4-структура-проекта)
5. [Примеры реализации](#5-примеры-реализации)
6. [Тестирование](#6-тестирование)
7. [Логирование и мониторинг](#7-логирование-и-мониторинг)
8. [Горизонтальное масштабирование](#8-горизонтальное-масштабирование)
9. [База данных и миграции](#9-база-данных-и-миграции)
10. [Документация](#10-документация)
11. [API Design](#11-api-design)
12. [Линтинг и форматирование](#12-линтинг-и-форматирование)
13. [CI/CD Pipeline](#13-cicd-pipeline)
- [Приложение A: Чек-лист соответствия](#приложение-a-чек-лист-соответствия)
- [Приложение B: package.json скрипты](#приложение-b-packagejson-скрипты)

---

## 1. Введение

### 1.1. Цель документа

Настоящий документ определяет единые требования к архитектуре, структуре кода, тестированию и документированию Node.js веб-сервисов. Соблюдение данных стандартов обеспечивает:

- Единообразие кодовой базы всех сервисов
- Упрощение онбординга новых разработчиков
- Предсказуемость при деплое и оперировании
- Горизонтальную масштабируемость
- Простоту интеграции с системами мониторинга

### 1.2. Область применения

Стандарт применяется ко всем новым Node.js сервисам и рекомендуется для постепенной миграции существующих сервисов. Требования являются обязательными, если явно не указано иное.

---

## 2. Архитектурный паттерн

### 2.1. Layered Architecture

Сервисы должны следовать слоистой архитектуре (Layered Architecture) с элементами Clean Architecture. Данный подход обеспечивает разделение ответственности и тестируемость.

```
┌─────────────────────────────────────────────────────────┐
│                    HTTP Layer                           │
│              (Controllers, Middleware)                  │
├─────────────────────────────────────────────────────────┤
│                  Application Layer                      │
│                    (Services)                           │
├─────────────────────────────────────────────────────────┤
│                   Domain Layer                          │
│            (Entities, Business Rules)                   │
├─────────────────────────────────────────────────────────┤
│                Infrastructure Layer                     │
│      (Repositories, External Services, Cache)          │
└─────────────────────────────────────────────────────────┘
```

### 2.2. Принципы архитектуры

1. **Направление зависимостей:** Controllers → Services → Repositories. Верхние слои зависят от нижних, но не наоборот.

2. **Изоляция бизнес-логики:** Service-слой не должен знать о HTTP, заголовках или формате запросов.

3. **Абстракция данных:** Repository инкапсулирует работу с БД. При смене ORM изменения локализованы.

4. **Dependency Injection:** Зависимости передаются через конструктор для тестируемости.

### 2.3. Ответственность слоёв

| Слой | Ответственность | Запрещено |
|------|-----------------|-----------|
| **Routes** | URL, HTTP-методы, валидация, middleware | Бизнес-логика, прямые запросы к БД |
| **Controller** | Извлечение данных из request, вызов сервисов, формирование response | Бизнес-логика, работа с БД |
| **Service** | Бизнес-логика, оркестрация, транзакции | HTTP-специфика, прямой доступ к Prisma |
| **Repository** | CRUD операции, абстракция над ORM | Бизнес-логика, HTTP |

---

## 3. Технологический стек

### 3.1. Обязательные технологии

| Компонент | Технология | Обоснование |
|-----------|------------|-------------|
| Язык | **TypeScript 5.x** | Статическая типизация, улучшенная поддержка IDE |
| Runtime | **Node.js 20 LTS+** | Долгосрочная поддержка, стабильность |
| Фреймворк | **Fastify** | Производительность, встроенная валидация схем |
| ORM | **Prisma** | Типизация, автогенерация миграций |
| Валидация | **Zod** | Runtime-проверки, вывод типов из схем |
| СУБД | **PostgreSQL 15+** | Надёжность, JSON-поддержка, расширяемость |
| Кэш/Сессии | **Redis 7+** | Скорость, поддержка кластеризации |
| Логирование | **Pino** | Производительность, JSON-формат, интеграция с Fastify |
| Тестирование | **Vitest** | Скорость, совместимость с Jest API |
| Метрики | **prom-client** | Prometheus-совместимость, интеграция с Grafana |

### 3.2. Дополнительные библиотеки

- **ioredis** — Redis-клиент
- **argon2** — хэширование паролей
- **jsonwebtoken** — JWT-токены
- **nodemailer** — отправка email
- **@faker-js/faker** — генерация тестовых данных

### 3.3. Инфраструктура мониторинга

- **Prometheus** — сбор метрик
- **Grafana** — визуализация метрик и алерты
- **Loki + Promtail** — агрегация логов

---

## 4. Структура проекта

### 4.1. Файловая структура

Каждый сервис должен следовать единой структуре каталогов:

```
service-name/
├── src/
│   ├── app.ts                      # Инициализация Fastify, плагины
│   ├── server.ts                   # Точка входа, graceful shutdown
│   │
│   ├── config/
│   │   ├── index.ts                # Экспорт конфигурации
│   │   ├── app.config.ts           # Параметры приложения
│   │   ├── database.config.ts      # PostgreSQL
│   │   ├── redis.config.ts         # Redis
│   │   └── env.schema.ts           # Zod-схема для .env
│   │
│   ├── modules/
│   │   └── <module-name>/
│   │       ├── <module>.routes.ts
│   │       ├── <module>.controller.ts
│   │       ├── <module>.service.ts
│   │       ├── <module>.repository.ts
│   │       ├── <module>.schemas.ts
│   │       └── <module>.types.ts
│   │
│   ├── infrastructure/
│   │   ├── database/
│   │   │   └── prisma.client.ts
│   │   ├── cache/
│   │   │   ├── redis.client.ts
│   │   │   ├── cache.service.ts
│   │   │   └── session.store.ts
│   │   ├── mail/
│   │   │   └── mail.service.ts
│   │   └── metrics/
│   │       └── prometheus.ts
│   │
│   ├── common/
│   │   ├── middleware/
│   │   ├── plugins/
│   │   ├── errors/
│   │   ├── utils/
│   │   └── types/
│   │
│   └── health/
│       ├── health.routes.ts
│       └── health.controller.ts
│
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── fixtures/
│   ├── mocks/
│   └── factories/
│
├── docs/
│   ├── api/
│   │   └── openapi.yaml
│   ├── architecture/
│   │   ├── decisions/
│   │   └── diagrams/
│   └── runbook/
│
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
│
├── .github/workflows/
├── .env.example
├── tsconfig.json
├── vitest.config.ts
└── package.json
```

### 4.2. Правила именования

| Тип | Паттерн | Пример |
|-----|---------|--------|
| Файлы модулей | `<module>.<layer>.ts` | `users.service.ts` |
| Классы | PascalCase | `UsersService` |
| Интерфейсы | PascalCase (без I-префикса) | `UserProfile` |
| Константы | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| Функции/методы | camelCase | `findByEmail()` |
| Тестовые файлы | `<name>.test.ts` | `auth.service.test.ts` |

---

## 5. Примеры реализации

### 5.1. Routes

Routes определяют эндпоинты, схемы валидации и подключают middleware.

```typescript
// src/modules/auth/auth.routes.ts
import { FastifyInstance } from 'fastify';
import { ZodTypeProvider } from 'fastify-type-provider-zod';
import { AuthController } from './auth.controller';
import { loginBodySchema, loginResponseSchema } from './auth.schemas';

export async function authRoutes(fastify: FastifyInstance) {
  const controller = new AuthController(/* dependencies */);

  fastify.withTypeProvider<ZodTypeProvider>().route({
    method: 'POST',
    url: '/login',
    schema: {
      body: loginBodySchema,
      response: { 200: loginResponseSchema }
    },
    handler: controller.login
  });
}
```

### 5.2. Controller

Controller обрабатывает HTTP-запросы и делегирует логику сервисам.

```typescript
// src/modules/auth/auth.controller.ts
import { FastifyRequest, FastifyReply } from 'fastify';
import { AuthService } from './auth.service';
import { LoginBody, LoginResponse } from './auth.schemas';

export class AuthController {
  constructor(private readonly authService: AuthService) {}

  login = async (
    request: FastifyRequest<{ Body: LoginBody }>,
    reply: FastifyReply
  ): Promise<LoginResponse> => {
    const { email, password } = request.body;
    const tokens = await this.authService.login(email, password);
    
    reply.setCookie('refreshToken', tokens.refreshToken, {
      httpOnly: true,
      secure: true,
      sameSite: 'strict',
      path: '/api/v1/auth'
    });

    return tokens;
  };
}
```

### 5.3. Service

Service содержит бизнес-логику и оркестрирует вызовы других компонентов.

```typescript
// src/modules/auth/auth.service.ts
import * as argon2 from 'argon2';
import { UsersRepository } from '../users/users.repository';
import { SessionStore } from '../../infrastructure/cache/session.store';
import { TokenService } from './token.service';
import { UnauthorizedError } from '../../common/errors/auth.error';
import { Logger } from '../../infrastructure/logger';

export class AuthService {
  constructor(
    private readonly usersRepository: UsersRepository,
    private readonly sessionStore: SessionStore,
    private readonly tokenService: TokenService,
    private readonly logger: Logger
  ) {}

  async login(email: string, password: string): Promise<TokenPair> {
    const user = await this.usersRepository.findByEmail(email);
    
    if (!user) {
      this.logger.info({ email }, 'Login attempt for non-existent user');
      throw new UnauthorizedError('Invalid credentials');
    }

    const isValidPassword = await argon2.verify(user.passwordHash, password);
    if (!isValidPassword) {
      throw new UnauthorizedError('Invalid credentials');
    }

    const accessToken = this.tokenService.generateAccessToken({
      sub: user.id,
      email: user.email
    });
    const refreshToken = this.tokenService.generateRefreshToken();

    await this.sessionStore.saveRefreshToken(user.id, refreshToken);

    this.logger.info({ userId: user.id }, 'User logged in successfully');

    return { accessToken, refreshToken };
  }
}
```

### 5.4. Repository

Repository инкапсулирует работу с базой данных.

```typescript
// src/modules/users/users.repository.ts
import { PrismaClient } from '@prisma/client';
import { User } from './users.types';

export class UsersRepository {
  constructor(private readonly prisma: PrismaClient) {}

  async findById(id: string): Promise<User | null> {
    return this.prisma.user.findUnique({ where: { id } });
  }

  async findByEmail(email: string): Promise<User | null> {
    return this.prisma.user.findUnique({ where: { email } });
  }

  async create(data: CreateUserData): Promise<User> {
    return this.prisma.user.create({ data });
  }

  async updateById(
    id: string,
    data: Partial<Pick<User, 'name' | 'avatarUrl'>>
  ): Promise<User> {
    return this.prisma.user.update({ where: { id }, data });
  }
}
```

### 5.5. Schemas (валидация)

```typescript
// src/modules/auth/auth.schemas.ts
import { z } from 'zod';

export const loginBodySchema = z.object({
  email: z.string().email('Invalid email format'),
  password: z.string().min(1, 'Password is required')
});

export const loginResponseSchema = z.object({
  accessToken: z.string(),
  refreshToken: z.string()
});

export type LoginBody = z.infer<typeof loginBodySchema>;
export type LoginResponse = z.infer<typeof loginResponseSchema>;
```

### 5.6. Types

```typescript
// src/modules/users/users.types.ts
export interface User {
  id: string;
  email: string;
  passwordHash: string;
  name: string | null;
  avatarUrl: string | null;
  createdAt: Date;
  updatedAt: Date;
}

export interface UserProfile {
  id: string;
  email: string;
  name: string | null;
  avatarUrl: string | null;
  createdAt: Date;
}

export function toUserProfile(user: User): UserProfile {
  return {
    id: user.id,
    email: user.email,
    name: user.name,
    avatarUrl: user.avatarUrl,
    createdAt: user.createdAt,
  };
}
```

### 5.7. Custom Errors

```typescript
// src/common/errors/app.error.ts
export class AppError extends Error {
  constructor(
    message: string,
    public readonly statusCode: number = 500,
    public readonly code: string = 'INTERNAL_ERROR'
  ) {
    super(message);
    this.name = this.constructor.name;
    Error.captureStackTrace(this, this.constructor);
  }
}

// src/common/errors/auth.error.ts
import { AppError } from './app.error';

export class UnauthorizedError extends AppError {
  constructor(message: string = 'Unauthorized') {
    super(message, 401, 'UNAUTHORIZED');
  }
}

// src/common/errors/not-found.error.ts
import { AppError } from './app.error';

export class NotFoundError extends AppError {
  constructor(message: string = 'Resource not found') {
    super(message, 404, 'NOT_FOUND');
  }
}
```

### 5.8. Middleware

```typescript
// src/common/middleware/authenticate.ts
import { FastifyRequest, FastifyReply } from 'fastify';
import { TokenService } from '../../modules/auth/token.service';
import { UnauthorizedError } from '../errors/auth.error';

export async function authenticate(
  request: FastifyRequest,
  reply: FastifyReply
): Promise<void> {
  const authHeader = request.headers.authorization;

  if (!authHeader?.startsWith('Bearer ')) {
    throw new UnauthorizedError('Missing or invalid authorization header');
  }

  const token = authHeader.slice(7);

  try {
    const tokenService = request.server.diContainer.resolve(TokenService);
    const payload = tokenService.verifyAccessToken(token);

    request.user = {
      id: payload.sub,
      email: payload.email,
    };
  } catch (error) {
    throw new UnauthorizedError('Invalid or expired token');
  }
}
```

---

## 6. Тестирование

### 6.1. Требования к покрытию

| Метрика | Минимум |
|---------|---------|
| Statements | **80%** |
| Branches | **80%** |
| Functions | **80%** |
| Lines | **80%** |

### 6.2. Уровни тестирования

| Уровень | Что тестируем | Моки |
|---------|---------------|------|
| **Unit** | Бизнес-логика сервисов, edge cases, обработка ошибок | Repository, Cache, внешние сервисы |
| **Integration** | HTTP → Response, валидация, полный flow | Реальная тестовая БД и Redis |
| **E2E** | Полные пользовательские сценарии | Ничего (реальное окружение) |

### 6.3. Структура тестов

```
tests/
├── unit/
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.service.test.ts
│   │   │   └── token.service.test.ts
│   │   └── users/
│   │       └── users.service.test.ts
│   └── common/
│       └── middleware/
│           └── authenticate.test.ts
│
├── integration/
│   ├── auth.test.ts
│   ├── users.test.ts
│   ├── setup.ts
│   └── helpers/
│       ├── app.helper.ts
│       └── db.helper.ts
│
├── fixtures/
│   └── users.fixture.ts
│
├── mocks/
│   ├── repositories.mock.ts
│   ├── services.mock.ts
│   └── logger.mock.ts
│
└── factories/
    └── user.factory.ts
```

### 6.4. Конфигурация Vitest

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import path from 'path';

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
    include: ['tests/**/*.test.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'],
      include: ['src/**/*.ts'],
      exclude: [
        'src/**/*.d.ts',
        'src/**/index.ts',
        'src/server.ts',
        'src/**/*.schemas.ts'
      ],
      thresholds: {
        branches: 80,
        functions: 80,
        lines: 80,
        statements: 80
      }
    },
    setupFiles: ['tests/setup.ts'],
    testTimeout: 10000
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src')
    }
  }
});
```

### 6.5. Пример Mock-фабрики

```typescript
// tests/mocks/repositories.mock.ts
import { vi } from 'vitest';
import { UsersRepository } from '@/modules/users/users.repository';

export function createMockUsersRepository(): jest.Mocked<UsersRepository> {
  return {
    findById: vi.fn(),
    findByEmail: vi.fn(),
    create: vi.fn(),
    updateById: vi.fn(),
  } as unknown as jest.Mocked<UsersRepository>;
}
```

### 6.6. Пример Data Factory

```typescript
// tests/factories/user.factory.ts
import { faker } from '@faker-js/faker';
import { User, UserProfile } from '@/modules/users/users.types';

export function createUser(overrides: Partial<User> = {}): User {
  const now = new Date();

  return {
    id: faker.string.uuid(),
    email: faker.internet.email(),
    passwordHash: '$argon2id$v=19$m=65536,t=3,p=4$hash',
    name: faker.person.fullName(),
    avatarUrl: faker.image.avatar(),
    createdAt: now,
    updatedAt: now,
    ...overrides,
  };
}

export function createUsers(count: number, overrides: Partial<User> = {}): User[] {
  return Array.from({ length: count }, () => createUser(overrides));
}
```

### 6.7. Пример Unit-теста

```typescript
// tests/unit/modules/auth/auth.service.test.ts
import { describe, it, expect, beforeEach, vi } from 'vitest';
import * as argon2 from 'argon2';
import { AuthService } from '@/modules/auth/auth.service';
import { UnauthorizedError } from '@/common/errors/auth.error';
import { createMockUsersRepository } from '../../../mocks/repositories.mock';
import { createMockSessionStore, createMockTokenService } from '../../../mocks/services.mock';
import { createMockLogger } from '../../../mocks/logger.mock';
import { createUser } from '../../../factories/user.factory';

vi.mock('argon2');

describe('AuthService', () => {
  let authService: AuthService;
  let mockUsersRepository: ReturnType<typeof createMockUsersRepository>;
  let mockSessionStore: ReturnType<typeof createMockSessionStore>;
  let mockTokenService: ReturnType<typeof createMockTokenService>;
  let mockLogger: ReturnType<typeof createMockLogger>;

  beforeEach(() => {
    mockUsersRepository = createMockUsersRepository();
    mockSessionStore = createMockSessionStore();
    mockTokenService = createMockTokenService();
    mockLogger = createMockLogger();

    authService = new AuthService(
      mockUsersRepository,
      mockSessionStore,
      mockTokenService,
      mockLogger
    );

    vi.clearAllMocks();
  });

  describe('login', () => {
    const validEmail = 'test@example.com';
    const validPassword = 'password123';

    it('should return tokens when credentials are valid', async () => {
      // Arrange
      const user = createUser({ email: validEmail });
      const expectedAccessToken = 'access-token-123';
      const expectedRefreshToken = 'refresh-token-456';

      mockUsersRepository.findByEmail.mockResolvedValue(user);
      vi.mocked(argon2.verify).mockResolvedValue(true);
      mockTokenService.generateAccessToken.mockReturnValue(expectedAccessToken);
      mockTokenService.generateRefreshToken.mockReturnValue(expectedRefreshToken);

      // Act
      const result = await authService.login(validEmail, validPassword);

      // Assert
      expect(result).toEqual({
        accessToken: expectedAccessToken,
        refreshToken: expectedRefreshToken,
      });
      expect(mockUsersRepository.findByEmail).toHaveBeenCalledWith(validEmail);
      expect(argon2.verify).toHaveBeenCalledWith(user.passwordHash, validPassword);
    });

    it('should throw UnauthorizedError when user not found', async () => {
      mockUsersRepository.findByEmail.mockResolvedValue(null);

      await expect(
        authService.login('nonexistent@example.com', validPassword)
      ).rejects.toThrow(UnauthorizedError);

      expect(argon2.verify).not.toHaveBeenCalled();
    });

    it('should throw UnauthorizedError when password is invalid', async () => {
      const user = createUser({ email: validEmail });
      mockUsersRepository.findByEmail.mockResolvedValue(user);
      vi.mocked(argon2.verify).mockResolvedValue(false);

      await expect(
        authService.login(validEmail, 'wrong-password')
      ).rejects.toThrow(UnauthorizedError);

      expect(mockTokenService.generateAccessToken).not.toHaveBeenCalled();
    });
  });
});
```

### 6.8. Пример Integration-теста

```typescript
// tests/integration/auth.test.ts
import { describe, it, expect, beforeAll, afterAll, beforeEach } from 'vitest';
import { FastifyInstance } from 'fastify';
import {
  setupTestApp,
  teardownTestApp,
  getApp,
  getPrisma,
  getRedis,
} from './helpers/app.helper';
import { cleanDatabase, seedTestUser } from './helpers/db.helper';

describe('Auth API', () => {
  let app: FastifyInstance;

  beforeAll(async () => {
    app = await setupTestApp();
  });

  afterAll(async () => {
    await teardownTestApp();
  });

  beforeEach(async () => {
    await cleanDatabase(getPrisma());
    await getRedis().flushdb();
  });

  describe('POST /api/v1/auth/login', () => {
    const testUser = {
      email: 'test@example.com',
      password: 'SecurePassword123!',
      name: 'Test User',
    };

    beforeEach(async () => {
      await seedTestUser(getPrisma(), testUser);
    });

    it('should return tokens for valid credentials', async () => {
      const response = await app.inject({
        method: 'POST',
        url: '/api/v1/auth/login',
        payload: {
          email: testUser.email,
          password: testUser.password,
        },
      });

      expect(response.statusCode).toBe(200);

      const body = response.json();
      expect(body).toHaveProperty('accessToken');
      expect(body).toHaveProperty('refreshToken');
    });

    it('should return 401 for non-existent user', async () => {
      const response = await app.inject({
        method: 'POST',
        url: '/api/v1/auth/login',
        payload: {
          email: 'nonexistent@example.com',
          password: 'password',
        },
      });

      expect(response.statusCode).toBe(401);
    });

    it('should return 400 for invalid email format', async () => {
      const response = await app.inject({
        method: 'POST',
        url: '/api/v1/auth/login',
        payload: {
          email: 'not-an-email',
          password: 'password',
        },
      });

      expect(response.statusCode).toBe(400);
    });
  });
});
```

### 6.9. Test Helpers

```typescript
// tests/integration/helpers/app.helper.ts
import { FastifyInstance } from 'fastify';
import { buildApp } from '@/app';
import { PrismaClient } from '@prisma/client';
import { Redis } from 'ioredis';

let app: FastifyInstance;
let prisma: PrismaClient;
let redis: Redis;

export async function setupTestApp(): Promise<FastifyInstance> {
  prisma = new PrismaClient({
    datasources: {
      db: { url: process.env.TEST_DATABASE_URL },
    },
  });

  redis = new Redis(process.env.TEST_REDIS_URL);

  app = await buildApp({ prisma, redis, logger: false });

  return app;
}

export async function teardownTestApp(): Promise<void> {
  await app?.close();
  await prisma?.$disconnect();
  redis?.disconnect();
}

export function getApp(): FastifyInstance { return app; }
export function getPrisma(): PrismaClient { return prisma; }
export function getRedis(): Redis { return redis; }
```

```typescript
// tests/integration/helpers/db.helper.ts
import { PrismaClient } from '@prisma/client';
import * as argon2 from 'argon2';

export async function cleanDatabase(prisma: PrismaClient): Promise<void> {
  await prisma.message.deleteMany();
  await prisma.user.deleteMany();
}

export async function seedTestUser(
  prisma: PrismaClient,
  data: { email: string; password: string; name?: string }
) {
  const passwordHash = await argon2.hash(data.password);
  return prisma.user.create({
    data: { email: data.email, passwordHash, name: data.name },
  });
}
```

---

## 7. Логирование и мониторинг

### 7.1. Требования к логам

1. **Формат:** JSON (для машинной обработки)
2. **Вывод:** stdout (для контейнеризации)
3. **Ротация:** Внешняя (Promtail/logrotate)
4. **Уровни:** error, warn, info, debug

### 7.2. Обязательные поля лога

```json
{
  "level": "info",
  "time": "2024-01-15T10:30:00.000Z",
  "msg": "User logged in",
  "service": "user-service",
  "requestId": "uuid-v4",
  "userId": "user-123",
  "duration": 45
}
```

### 7.3. Health Check эндпоинты

| Эндпоинт | Назначение |
|----------|------------|
| `/health/live` | Приложение запущено (Kubernetes liveness probe) |
| `/health/ready` | Готово принимать трафик: DB и Redis подключены (readiness probe) |
| `/metrics` | Prometheus-метрики для Grafana |

### 7.4. Обязательные метрики

**Инфраструктурные:**

- `http_requests_total{method, route, status}`
- `http_request_duration_seconds{method, route}`
- `nodejs_heap_size_bytes`
- `db_pool_connections{state}`
- `redis_connections_active`

**Бизнес-метрики (примеры):**

- `user_registrations_total`
- `login_attempts_total{success}`
- `password_resets_total`

### 7.5. Стек логирования

```
Instances ──► stdout ──► Promtail ──► Loki ──► Grafana
```

---

## 8. Горизонтальное масштабирование

### 8.1. Принципы Stateless

Сервисы должны быть stateless для горизонтального масштабирования. Любой инстанс должен обрабатывать любой запрос.

1. **Сессии в Redis:** Не хранить состояние в памяти процесса
2. **Без sticky sessions:** Load balancer может направить запрос на любой инстанс
3. **Rate limiting через Redis:** Счётчики общие для всех инстансов
4. **Конфигурация через ENV:** Не хардкодить параметры

### 8.2. Graceful Shutdown

При получении SIGTERM сервис должен:

1. Перестать принимать новые запросы
2. Дождаться завершения текущих запросов (timeout 30s)
3. Закрыть соединения с DB и Redis
4. Завершиться с кодом 0

```typescript
// src/server.ts
const shutdown = async (signal: string) => {
  logger.info({ signal }, 'Received shutdown signal');
  
  // Перестать принимать новые запросы
  await fastify.close();
  
  // Закрыть соединения
  await prisma.$disconnect();
  redis.disconnect();
  
  logger.info('Graceful shutdown completed');
  process.exit(0);
};

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

### 8.3. Схема инфраструктуры

```
                    ┌─────────────┐
                    │   Grafana   │
                    └──────┬──────┘
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
     ┌──────────┐   ┌────────────┐   ┌──────────┐
     │Prometheus│   │    Loki    │   │  Alerts  │
     └────┬─────┘   └─────┬──────┘   └──────────┘
          │               │
          │   ┌───────────┴───────────┐
          │   │       Promtail        │
          │   └───────────┬───────────┘
          │               │
     ┌────┴───────────────┴────┐
     │   Load Balancer         │
     └────┬────────────────────┘
          │
┌─────────┴─────────┬─────────────────┐
│                   │                 │
▼                   ▼                 ▼
┌─────────┐   ┌─────────┐   ┌─────────┐
│Instance │   │Instance │   │Instance │
│    1    │   │    2    │   │    3    │
└────┬────┘   └────┬────┘   └────┬────┘
     │             │             │
     └─────────────┼─────────────┘
                   │
      ┌────────────┴────────────┐
      │                         │
 ┌────▼────┐              ┌─────▼─────┐
 │PostgreSQL│              │   Redis   │
 └──────────┘              └───────────┘
```

---

## 9. База данных и миграции

### 9.1. Prisma Schema

```prisma
// prisma/schema.prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id           String    @id @default(uuid())
  email        String    @unique
  passwordHash String    @map("password_hash")
  name         String?
  avatarUrl    String?   @map("avatar_url")
  createdAt    DateTime  @default(now()) @map("created_at")
  updatedAt    DateTime  @updatedAt @map("updated_at")

  sentMessages     Message[] @relation("SentMessages")
  receivedMessages Message[] @relation("ReceivedMessages")

  @@map("users")
}

model Message {
  id         String   @id @default(uuid())
  content    String
  senderId   String   @map("sender_id")
  receiverId String   @map("receiver_id")
  readAt     DateTime? @map("read_at")
  createdAt  DateTime @default(now()) @map("created_at")

  sender   User @relation("SentMessages", fields: [senderId], references: [id])
  receiver User @relation("ReceivedMessages", fields: [receiverId], references: [id])

  @@map("messages")
}
```

### 9.2. Правила миграций

1. **Никогда не изменять** существующие миграции после применения в production
2. **Все миграции должны быть обратимы** (down-миграция)
3. **Деструктивные изменения** разбивать на этапы:
   - Этап 1: Добавить новое поле
   - Этап 2: Мигрировать данные
   - Этап 3: Удалить старое поле (после проверки)
4. **Seed data хранить отдельно** от миграций

### 9.3. Команды Prisma

```bash
# Создать миграцию
npx prisma migrate dev --name add_user_role

# Применить в production
npx prisma migrate deploy

# Сгенерировать клиент
npx prisma generate

# Seed данные
npx prisma db seed

# Сбросить БД (только dev)
npx prisma migrate reset
```

---

## 10. Документация

### 10.1. Обязательные документы

| Документ | Расположение | Формат |
|----------|--------------|--------|
| API спецификация | `docs/api/openapi.yaml` | OpenAPI 3.x |
| Архитектурные решения | `docs/architecture/decisions/` | ADR (Markdown) |
| Диаграммы | `docs/architecture/diagrams/` | PlantUML, Mermaid |
| Runbook | `docs/runbook/` | Markdown |
| README | `README.md` | Markdown |

### 10.2. ADR (Architecture Decision Records)

ADR фиксируют причины принятия архитектурных решений.

```markdown
# ADR-001: Выбор Fastify вместо Express

## Статус
Принято

## Контекст
Необходим веб-фреймворк для нового сервиса. Рассматривались Express и Fastify.

## Решение
Выбран Fastify.

## Последствия

### Положительные
- Высокая производительность (в 2-3 раза быстрее Express)
- Встроенная валидация схем
- Лучшая поддержка TypeScript

### Отрицательные
- Меньше готовых middleware чем для Express
- Команде потребуется время на изучение
```

### 10.3. README.md

Обязательные разделы README:

1. Описание сервиса и его назначение
2. Требования (Node.js версия, зависимости)
3. Инструкция по локальному запуску
4. Переменные окружения (.env.example)
5. Команды для тестирования
6. Ссылки на дополнительную документацию

---

## 11. API Design

### 11.1. Версионирование

API версионируется через URL prefix:

```
/api/v1/*
/api/v2/*
```

### 11.2. Формат URL

- **Коллекции:** `/api/v1/users`
- **Ресурс:** `/api/v1/users/:id`
- **Вложенные:** `/api/v1/users/:id/messages`
- **Действия:** `/api/v1/auth/login`, `/api/v1/password/reset`

### 11.3. HTTP методы

| Метод | Использование | Пример |
|-------|---------------|--------|
| **GET** | Получение ресурса | `GET /users/123` |
| **POST** | Создание ресурса | `POST /users` |
| **PATCH** | Частичное обновление | `PATCH /users/123` |
| **PUT** | Полная замена | `PUT /users/123` |
| **DELETE** | Удаление ресурса | `DELETE /users/123` |

### 11.4. HTTP статусы

| Статус | Использование |
|--------|---------------|
| **200** | Успешный запрос |
| **201** | Ресурс создан |
| **204** | Успех без контента (DELETE) |
| **400** | Ошибка валидации |
| **401** | Не авторизован |
| **403** | Доступ запрещён |
| **404** | Ресурс не найден |
| **409** | Конфликт (дубликат) |
| **500** | Внутренняя ошибка |

### 11.5. Формат ответов

**Успешный ответ:**

```json
{
  "id": "uuid",
  "email": "user@example.com",
  "name": "John Doe",
  "createdAt": "2024-01-15T10:30:00.000Z"
}
```

**Список с пагинацией:**

```json
{
  "data": [...],
  "meta": {
    "total": 100,
    "page": 1,
    "perPage": 20,
    "totalPages": 5
  }
}
```

**Ошибка:**

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email format",
    "details": [
      { "field": "email", "message": "Must be valid email" }
    ]
  }
}
```

---

## 12. Линтинг и форматирование

### 12.1. ESLint конфигурация

```javascript
// eslint.config.js
import eslint from '@eslint/js';
import tseslint from 'typescript-eslint';
import prettier from 'eslint-config-prettier';

export default tseslint.config(
  eslint.configs.recommended,
  ...tseslint.configs.recommended,
  prettier,
  {
    rules: {
      '@typescript-eslint/explicit-function-return-type': 'warn',
      '@typescript-eslint/no-unused-vars': ['error', { 
        argsIgnorePattern: '^_' 
      }],
      '@typescript-eslint/no-explicit-any': 'warn'
    }
  }
);
```

### 12.2. Prettier конфигурация

```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "es5",
  "printWidth": 100,
  "tabWidth": 2
}
```

### 12.3. Git hooks (Husky + lint-staged)

```json
// package.json
{
  "lint-staged": {
    "*.ts": ["eslint --fix", "prettier --write"],
    "*.{json,md,yaml}": ["prettier --write"]
  }
}
```

```bash
# Установка
npm install -D husky lint-staged
npx husky install
npx husky add .husky/pre-commit "npx lint-staged"
```

---

## 13. CI/CD Pipeline

### 13.1. Обязательные этапы

1. **Lint** — проверка стиля кода
2. **Type check** — проверка типов TypeScript
3. **Unit tests** — запуск unit-тестов
4. **Integration tests** — тесты с реальной БД
5. **Coverage check** — проверка порога покрытия
6. **Build** — сборка Docker-образа

### 13.2. GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      
      redis:
        image: redis:7
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Lint
        run: npm run lint
      
      - name: Type check
        run: npm run typecheck
      
      - name: Generate Prisma Client
        run: npx prisma generate
      
      - name: Run migrations
        run: npx prisma migrate deploy
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/test
      
      - name: Run tests
        run: npm run test:coverage
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/test
          REDIS_URL: redis://localhost:6379
          JWT_SECRET: test-secret-key-minimum-32-characters
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  build:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Docker image
        run: docker build -t service-name:${{ github.sha }} .
      
      - name: Push to registry
        run: |
          # Push to your container registry
          echo "Push image to registry"
```

### 13.3. Dockerfile

```dockerfile
# docker/Dockerfile
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
COPY prisma ./prisma/

RUN npm ci
RUN npx prisma generate

COPY . .
RUN npm run build

# Production image
FROM node:20-alpine

WORKDIR /app

COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/prisma ./prisma
COPY --from=builder /app/package*.json ./

ENV NODE_ENV=production

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

---

## Приложение A: Чек-лист соответствия

Перед релизом убедиться:

- [ ] Структура проекта соответствует стандарту
- [ ] Все слои (routes, controller, service, repository) разделены
- [ ] Покрытие тестами >= 80%
- [ ] Health check эндпоинты реализованы (`/health/live`, `/health/ready`)
- [ ] Метрики экспортируются в `/metrics`
- [ ] Логи в JSON формате на stdout
- [ ] Graceful shutdown реализован
- [ ] OpenAPI спецификация актуальна
- [ ] README содержит все обязательные разделы
- [ ] Миграции протестированы (up/down)
- [ ] Переменные окружения документированы в `.env.example`
- [ ] CI pipeline проходит
- [ ] Docker-образ собирается
- [ ] ADR написаны для ключевых решений

---

## Приложение B: package.json скрипты

```json
{
  "name": "service-name",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "lint": "eslint src",
    "lint:fix": "eslint src --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "test:unit": "vitest run tests/unit",
    "test:integration": "vitest run tests/integration",
    "db:migrate": "prisma migrate dev",
    "db:migrate:deploy": "prisma migrate deploy",
    "db:generate": "prisma generate",
    "db:seed": "prisma db seed",
    "db:studio": "prisma studio",
    "prepare": "husky install"
  },
  "dependencies": {
    "@fastify/cookie": "^9.0.0",
    "@prisma/client": "^5.0.0",
    "argon2": "^0.31.0",
    "fastify": "^4.0.0",
    "ioredis": "^5.0.0",
    "jsonwebtoken": "^9.0.0",
    "pino": "^8.0.0",
    "prom-client": "^15.0.0",
    "zod": "^3.0.0"
  },
  "devDependencies": {
    "@faker-js/faker": "^8.0.0",
    "@types/node": "^20.0.0",
    "@typescript-eslint/eslint-plugin": "^7.0.0",
    "@typescript-eslint/parser": "^7.0.0",
    "eslint": "^9.0.0",
    "eslint-config-prettier": "^9.0.0",
    "husky": "^9.0.0",
    "lint-staged": "^15.0.0",
    "prettier": "^3.0.0",
    "prisma": "^5.0.0",
    "tsx": "^4.0.0",
    "typescript": "^5.0.0",
    "vitest": "^1.0.0"
  },
  "prisma": {
    "seed": "tsx prisma/seed.ts"
  }
}
```

---

## Приложение C: .env.example

```bash
# Application
NODE_ENV=development
PORT=3000
HOST=0.0.0.0

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your-secret-key-minimum-32-characters
JWT_ACCESS_TOKEN_TTL=15m
JWT_REFRESH_TOKEN_TTL=604800

# Logging
LOG_LEVEL=info

# CORS
CORS_ORIGIN=http://localhost:3000
```

---

## Приложение D: tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "lib": ["ES2022"],
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "tests"]
}
```


# Стандарт архитектуры Python Web-сервисов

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
12. [Стандарты качества кода](#12-стандарты-качества-кода)
13. [Линтинг и форматирование](#13-линтинг-и-форматирование)
14. [CI/CD Pipeline](#14-cicd-pipeline)
- [Приложение A: Чек-лист соответствия](#приложение-a-чек-лист-соответствия)
- [Приложение B: Makefile](#приложение-b-makefile)
- [Приложение C: pyproject.toml](#приложение-c-pyprojecttoml)

---

## 1. Введение

### 1.1. Цель документа

Настоящий документ определяет единые требования к архитектуре, структуре кода, тестированию и документированию Python веб-сервисов на базе FastAPI. Соблюдение данных стандартов обеспечивает:

- Единообразие кодовой базы всех сервисов
- Упрощение онбординга новых разработчиков
- Предсказуемость при деплое и оперировании
- Горизонтальную масштабируемость
- Простоту интеграции с системами мониторинга

### 1.2. Область применения

Стандарт применяется ко всем новым Python сервисам и рекомендуется для постепенной миграции существующих сервисов. Требования являются обязательными, если явно не указано иное.

---

## 2. Архитектурный паттерн

### 2.1. Layered Architecture

Сервисы должны следовать слоистой архитектуре (Layered Architecture) с элементами Clean Architecture. Данный подход обеспечивает разделение ответственности и тестируемость.

```
┌─────────────────────────────────────────────────────────┐
│                    HTTP Layer                           │
│              (Routers, Dependencies)                    │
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

1. **Направление зависимостей:** Routers → Services → Repositories. Верхние слои зависят от нижних, но не наоборот.

2. **Изоляция бизнес-логики:** Service-слой не должен знать о HTTP, заголовках или формате запросов.

3. **Абстракция данных:** Repository инкапсулирует работу с БД. При смене ORM изменения локализованы.

4. **Dependency Injection:** FastAPI предоставляет встроенную систему DI через `Depends()`.

### 2.3. Ответственность слоёв

| Слой | Ответственность | Запрещено |
|------|-----------------|-----------|
| **Router** | URL, HTTP-методы, валидация (Pydantic), dependencies | Бизнес-логика, прямые запросы к БД |
| **Service** | Бизнес-логика, оркестрация, транзакции | HTTP-специфика, прямой доступ к Session |
| **Repository** | CRUD операции, абстракция над SQLAlchemy | Бизнес-логика, HTTP |
| **Schemas** | Валидация входных/выходных данных (Pydantic) | Логика |
| **Models** | ORM-модели SQLAlchemy | Бизнес-логика |

---

## 3. Технологический стек

### 3.1. Обязательные технологии

| Компонент | Технология | Обоснование |
|-----------|------------|-------------|
| Язык | **Python 3.12+** | Современные фичи, улучшенная производительность |
| Фреймворк | **FastAPI** | Производительность, автодокументация, типизация |
| ORM | **SQLAlchemy 2.x** | Зрелость, гибкость, async-поддержка |
| Миграции | **Alembic** | Стандарт для SQLAlchemy |
| Валидация | **Pydantic v2** | Интеграция с FastAPI, производительность |
| СУБД | **PostgreSQL 15+** | Надёжность, JSON-поддержка, расширяемость |
| Кэш/Сессии | **Redis 7+** | Скорость, поддержка кластеризации |
| Логирование | **structlog** | Структурированные логи, JSON-формат |
| Тестирование | **pytest** | Гибкость, богатая экосистема плагинов |
| Покрытие | **coverage.py** | Стандарт для Python |
| Метрики | **prometheus-client** | Prometheus-совместимость |
| ASGI-сервер | **uvicorn** | Производительность, async |

### 3.2. Дополнительные библиотеки

- **redis** (redis-py) — Redis-клиент с async-поддержкой
- **argon2-cffi** — хэширование паролей
- **python-jose** или **PyJWT** — JWT-токены
- **httpx** — async HTTP-клиент (для тестов и внешних запросов)
- **factory-boy** — генерация тестовых данных
- **faker** — генерация фейковых данных

### 3.3. Инфраструктура мониторинга

- **Prometheus** — сбор метрик
- **Grafana** — визуализация метрик и алерты
- **Loki + Promtail** — агрегация логов

### 3.4. Инструменты разработки

| Инструмент | Назначение |
|------------|------------|
| **ruff** | Линтер + форматтер (замена flake8, isort, black) |
| **mypy** | Статическая проверка типов |
| **poetry** или **uv** | Управление зависимостями |
| **pre-commit** | Git hooks |

---

## 4. Структура проекта

### 4.1. Файловая структура

Каждый сервис должен следовать единой структуре каталогов:

```
service-name/
├── src/
│   └── app/
│       ├── __init__.py
│       ├── main.py                     # Точка входа, создание FastAPI app
│       ├── config.py                   # Pydantic Settings
│       │
│       ├── core/
│       │   ├── __init__.py
│       │   ├── database.py             # SQLAlchemy engine, session
│       │   ├── redis.py                # Redis client
│       │   ├── security.py             # JWT, password hashing
│       │   └── exceptions.py           # Кастомные исключения
│       │
│       ├── modules/
│       │   ├── __init__.py
│       │   ├── auth/
│       │   │   ├── __init__.py
│       │   │   ├── router.py           # FastAPI router
│       │   │   ├── service.py          # Бизнес-логика
│       │   │   ├── schemas.py          # Pydantic models
│       │   │   └── dependencies.py     # Depends() для этого модуля
│       │   │
│       │   ├── users/
│       │   │   ├── __init__.py
│       │   │   ├── router.py
│       │   │   ├── service.py
│       │   │   ├── repository.py       # CRUD операции
│       │   │   ├── schemas.py
│       │   │   └── models.py           # SQLAlchemy models
│       │   │
│       │   └── messages/
│       │       ├── __init__.py
│       │       ├── router.py
│       │       ├── service.py
│       │       ├── repository.py
│       │       ├── schemas.py
│       │       └── models.py
│       │
│       ├── common/
│       │   ├── __init__.py
│       │   ├── dependencies.py         # Общие Depends()
│       │   ├── middleware.py           # Middleware
│       │   ├── pagination.py           # Пагинация
│       │   └── responses.py            # Стандартные ответы
│       │
│       └── health/
│           ├── __init__.py
│           └── router.py               # Health checks
│
├── alembic/
│   ├── versions/                       # Миграции
│   ├── env.py
│   └── script.py.mako
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py                     # Fixtures
│   ├── unit/
│   │   ├── __init__.py
│   │   └── modules/
│   │       ├── auth/
│   │       │   └── test_service.py
│   │       └── users/
│   │           └── test_service.py
│   │
│   ├── integration/
│   │   ├── __init__.py
│   │   ├── test_auth.py
│   │   └── test_users.py
│   │
│   └── factories/
│       ├── __init__.py
│       └── user_factory.py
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
├── alembic.ini
├── pyproject.toml
├── Makefile
├── .env.example
└── README.md
```

### 4.2. Правила именования

| Тип | Паттерн | Пример |
|-----|---------|--------|
| Модули (папки) | snake_case | `users`, `auth` |
| Файлы | snake_case | `user_service.py` |
| Классы | PascalCase | `UserService` |
| Pydantic schemas | PascalCase | `UserCreate`, `UserResponse` |
| SQLAlchemy models | PascalCase (singular) | `User`, `Message` |
| Функции/методы | snake_case | `find_by_email()` |
| Константы | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| Тестовые файлы | `test_*.py` | `test_auth_service.py` |

---

## 5. Примеры реализации

### 5.1. Конфигурация (Pydantic Settings)

```python
# src/app/config.py
from functools import lru_cache
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
    )

    # Application
    app_name: str = "user-service"
    debug: bool = False
    
    # Database
    database_url: str
    database_pool_size: int = 5
    database_max_overflow: int = 10
    
    # Redis
    redis_url: str = "redis://localhost:6379"
    
    # JWT
    jwt_secret: str
    jwt_algorithm: str = "HS256"
    jwt_access_token_expire_minutes: int = 15
    jwt_refresh_token_expire_days: int = 7
    
    # Logging
    log_level: str = "INFO"


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

### 5.2. Database Setup

```python
# src/app/core/database.py
from collections.abc import AsyncGenerator
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)
from sqlalchemy.orm import DeclarativeBase

from app.config import get_settings

settings = get_settings()

engine = create_async_engine(
    settings.database_url,
    pool_size=settings.database_pool_size,
    max_overflow=settings.database_max_overflow,
    echo=settings.debug,
)

async_session_maker = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
)


class Base(DeclarativeBase):
    pass


async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with async_session_maker() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

### 5.3. SQLAlchemy Models

```python
# src/app/modules/users/models.py
from datetime import datetime
from uuid import uuid4

from sqlalchemy import String, DateTime, func
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.core.database import Base


class User(Base):
    __tablename__ = "users"

    id: Mapped[str] = mapped_column(
        UUID(as_uuid=False),
        primary_key=True,
        default=lambda: str(uuid4()),
    )
    email: Mapped[str] = mapped_column(
        String(255),
        unique=True,
        index=True,
        nullable=False,
    )
    password_hash: Mapped[str] = mapped_column(String(255), nullable=False)
    name: Mapped[str | None] = mapped_column(String(255))
    avatar_url: Mapped[str | None] = mapped_column(String(500))
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        onupdate=func.now(),
    )

    # Relationships
    sent_messages: Mapped[list["Message"]] = relationship(
        back_populates="sender",
        foreign_keys="Message.sender_id",
    )
    received_messages: Mapped[list["Message"]] = relationship(
        back_populates="receiver",
        foreign_keys="Message.receiver_id",
    )
```

### 5.4. Pydantic Schemas

```python
# src/app/modules/users/schemas.py
from datetime import datetime
from pydantic import BaseModel, EmailStr, ConfigDict


# Base schemas
class UserBase(BaseModel):
    email: EmailStr
    name: str | None = None


# Request schemas
class UserCreate(UserBase):
    password: str


class UserUpdate(BaseModel):
    name: str | None = None
    avatar_url: str | None = None


# Response schemas
class UserResponse(UserBase):
    model_config = ConfigDict(from_attributes=True)

    id: str
    avatar_url: str | None
    created_at: datetime


class UserInDB(UserResponse):
    password_hash: str
```

```python
# src/app/modules/auth/schemas.py
from pydantic import BaseModel, EmailStr


class LoginRequest(BaseModel):
    email: EmailStr
    password: str


class TokenResponse(BaseModel):
    access_token: str
    refresh_token: str
    token_type: str = "bearer"


class TokenPayload(BaseModel):
    sub: str  # user_id
    email: str
    exp: int
```

### 5.5. Repository

```python
# src/app/modules/users/repository.py
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.modules.users.models import User
from app.modules.users.schemas import UserCreate


class UserRepository:
    def __init__(self, session: AsyncSession):
        self.session = session

    async def get_by_id(self, user_id: str) -> User | None:
        result = await self.session.execute(
            select(User).where(User.id == user_id)
        )
        return result.scalar_one_or_none()

    async def get_by_email(self, email: str) -> User | None:
        result = await self.session.execute(
            select(User).where(User.email == email)
        )
        return result.scalar_one_or_none()

    async def create(self, user_data: UserCreate, password_hash: str) -> User:
        user = User(
            email=user_data.email,
            name=user_data.name,
            password_hash=password_hash,
        )
        self.session.add(user)
        await self.session.flush()
        await self.session.refresh(user)
        return user

    async def update(self, user: User, **kwargs) -> User:
        for key, value in kwargs.items():
            if hasattr(user, key) and value is not None:
                setattr(user, key, value)
        await self.session.flush()
        await self.session.refresh(user)
        return user

    async def delete(self, user: User) -> None:
        await self.session.delete(user)
        await self.session.flush()
```

### 5.6. Service

```python
# src/app/modules/auth/service.py
import structlog
from datetime import timedelta

from app.core.exceptions import UnauthorizedException
from app.core.security import verify_password, create_access_token, create_refresh_token
from app.modules.users.repository import UserRepository
from app.modules.auth.schemas import LoginRequest, TokenResponse
from app.infrastructure.cache.session_store import SessionStore

logger = structlog.get_logger()


class AuthService:
    def __init__(
        self,
        user_repository: UserRepository,
        session_store: SessionStore,
    ):
        self.user_repository = user_repository
        self.session_store = session_store

    async def login(self, credentials: LoginRequest) -> TokenResponse:
        # Find user
        user = await self.user_repository.get_by_email(credentials.email)
        
        if not user:
            logger.info("login_attempt_nonexistent_user", email=credentials.email)
            raise UnauthorizedException("Invalid credentials")

        # Verify password
        if not verify_password(credentials.password, user.password_hash):
            logger.info("login_invalid_password", user_id=user.id)
            raise UnauthorizedException("Invalid credentials")

        # Generate tokens
        access_token = create_access_token(
            data={"sub": user.id, "email": user.email}
        )
        refresh_token = create_refresh_token()

        # Store refresh token in Redis
        await self.session_store.save_refresh_token(user.id, refresh_token)

        logger.info("user_logged_in", user_id=user.id)

        return TokenResponse(
            access_token=access_token,
            refresh_token=refresh_token,
        )
```

```python
# src/app/modules/users/service.py
import structlog
from app.modules.users.repository import UserRepository
from app.modules.users.schemas import UserResponse
from app.infrastructure.cache.cache_service import CacheService
from app.core.exceptions import NotFoundException

logger = structlog.get_logger()


class UserService:
    CACHE_TTL = 300  # 5 minutes

    def __init__(
        self,
        user_repository: UserRepository,
        cache: CacheService,
    ):
        self.user_repository = user_repository
        self.cache = cache

    async def get_profile(self, user_id: str) -> UserResponse:
        cache_key = f"user:profile:{user_id}"

        # Try cache first
        cached = await self.cache.get(cache_key)
        if cached:
            logger.debug("user_profile_cache_hit", user_id=user_id)
            return UserResponse.model_validate_json(cached)

        # Fetch from DB
        user = await self.user_repository.get_by_id(user_id)
        
        if not user:
            raise NotFoundException("User not found")

        response = UserResponse.model_validate(user)

        # Cache the result
        await self.cache.set(
            cache_key,
            response.model_dump_json(),
            ttl=self.CACHE_TTL,
        )

        return response
```

### 5.7. Router

```python
# src/app/modules/auth/router.py
from fastapi import APIRouter, Depends, Response
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.database import get_db
from app.modules.auth.schemas import LoginRequest, TokenResponse
from app.modules.auth.service import AuthService
from app.modules.users.repository import UserRepository
from app.infrastructure.cache.session_store import SessionStore, get_session_store

router = APIRouter(prefix="/auth", tags=["auth"])


def get_auth_service(
    db: AsyncSession = Depends(get_db),
    session_store: SessionStore = Depends(get_session_store),
) -> AuthService:
    user_repository = UserRepository(db)
    return AuthService(user_repository, session_store)


@router.post("/login", response_model=TokenResponse)
async def login(
    credentials: LoginRequest,
    response: Response,
    auth_service: AuthService = Depends(get_auth_service),
) -> TokenResponse:
    tokens = await auth_service.login(credentials)
    
    # Set refresh token as httpOnly cookie
    response.set_cookie(
        key="refresh_token",
        value=tokens.refresh_token,
        httponly=True,
        secure=True,
        samesite="strict",
        path="/api/v1/auth",
        max_age=7 * 24 * 60 * 60,  # 7 days
    )
    
    return tokens
```

```python
# src/app/modules/users/router.py
from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.database import get_db
from app.common.dependencies import get_current_user
from app.modules.users.schemas import UserResponse, UserUpdate
from app.modules.users.service import UserService
from app.modules.users.repository import UserRepository
from app.modules.auth.schemas import TokenPayload
from app.infrastructure.cache.cache_service import CacheService, get_cache_service

router = APIRouter(prefix="/users", tags=["users"])


def get_user_service(
    db: AsyncSession = Depends(get_db),
    cache: CacheService = Depends(get_cache_service),
) -> UserService:
    user_repository = UserRepository(db)
    return UserService(user_repository, cache)


@router.get("/me", response_model=UserResponse)
async def get_current_user_profile(
    current_user: TokenPayload = Depends(get_current_user),
    user_service: UserService = Depends(get_user_service),
) -> UserResponse:
    return await user_service.get_profile(current_user.sub)


@router.patch("/me", response_model=UserResponse)
async def update_current_user(
    user_data: UserUpdate,
    current_user: TokenPayload = Depends(get_current_user),
    user_service: UserService = Depends(get_user_service),
) -> UserResponse:
    return await user_service.update_profile(current_user.sub, user_data)
```

### 5.8. Dependencies

```python
# src/app/common/dependencies.py
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

from app.core.security import decode_access_token
from app.modules.auth.schemas import TokenPayload
from app.core.exceptions import UnauthorizedException

security = HTTPBearer()


async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
) -> TokenPayload:
    try:
        payload = decode_access_token(credentials.credentials)
        return TokenPayload(**payload)
    except Exception:
        raise UnauthorizedException("Invalid or expired token")
```

### 5.9. Security Utils

```python
# src/app/core/security.py
from datetime import datetime, timedelta, UTC
from typing import Any
import secrets

from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError
from jose import jwt, JWTError

from app.config import get_settings

settings = get_settings()
ph = PasswordHasher()


def hash_password(password: str) -> str:
    return ph.hash(password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    try:
        ph.verify(hashed_password, plain_password)
        return True
    except VerifyMismatchError:
        return False


def create_access_token(data: dict[str, Any]) -> str:
    to_encode = data.copy()
    expire = datetime.now(UTC) + timedelta(
        minutes=settings.jwt_access_token_expire_minutes
    )
    to_encode.update({"exp": expire})
    return jwt.encode(
        to_encode,
        settings.jwt_secret,
        algorithm=settings.jwt_algorithm,
    )


def create_refresh_token() -> str:
    return secrets.token_hex(32)


def decode_access_token(token: str) -> dict[str, Any]:
    try:
        payload = jwt.decode(
            token,
            settings.jwt_secret,
            algorithms=[settings.jwt_algorithm],
        )
        return payload
    except JWTError as e:
        raise ValueError("Invalid token") from e
```

### 5.10. Custom Exceptions

```python
# src/app/core/exceptions.py
from fastapi import HTTPException, status


class AppException(HTTPException):
    def __init__(
        self,
        status_code: int,
        detail: str,
        code: str = "INTERNAL_ERROR",
    ):
        super().__init__(status_code=status_code, detail=detail)
        self.code = code


class UnauthorizedException(AppException):
    def __init__(self, detail: str = "Unauthorized"):
        super().__init__(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail=detail,
            code="UNAUTHORIZED",
        )


class NotFoundException(AppException):
    def __init__(self, detail: str = "Resource not found"):
        super().__init__(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=detail,
            code="NOT_FOUND",
        )


class ValidationException(AppException):
    def __init__(self, detail: str = "Validation error"):
        super().__init__(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail=detail,
            code="VALIDATION_ERROR",
        )


class ConflictException(AppException):
    def __init__(self, detail: str = "Resource already exists"):
        super().__init__(
            status_code=status.HTTP_409_CONFLICT,
            detail=detail,
            code="CONFLICT",
        )
```

### 5.11. Infrastructure Services

```python
# src/app/infrastructure/cache/cache_service.py
from redis.asyncio import Redis

from app.core.redis import get_redis_client


class CacheService:
    def __init__(self, redis: Redis):
        self.redis = redis

    async def get(self, key: str) -> str | None:
        return await self.redis.get(key)

    async def set(self, key: str, value: str, ttl: int | None = None) -> None:
        if ttl:
            await self.redis.setex(key, ttl, value)
        else:
            await self.redis.set(key, value)

    async def delete(self, key: str) -> None:
        await self.redis.delete(key)


async def get_cache_service() -> CacheService:
    redis = await get_redis_client()
    return CacheService(redis)
```

```python
# src/app/infrastructure/cache/session_store.py
from redis.asyncio import Redis

from app.config import get_settings
from app.core.redis import get_redis_client

settings = get_settings()


class SessionStore:
    PREFIX = "session:refresh:"

    def __init__(self, redis: Redis):
        self.redis = redis

    async def save_refresh_token(self, user_id: str, token: str) -> None:
        key = f"{self.PREFIX}{user_id}:{token}"
        ttl = settings.jwt_refresh_token_expire_days * 24 * 60 * 60
        await self.redis.setex(key, ttl, user_id)

    async def validate_refresh_token(self, user_id: str, token: str) -> bool:
        key = f"{self.PREFIX}{user_id}:{token}"
        value = await self.redis.get(key)
        return value == user_id

    async def revoke_refresh_token(self, user_id: str, token: str) -> None:
        key = f"{self.PREFIX}{user_id}:{token}"
        await self.redis.delete(key)

    async def revoke_all_user_tokens(self, user_id: str) -> None:
        pattern = f"{self.PREFIX}{user_id}:*"
        keys = []
        async for key in self.redis.scan_iter(pattern):
            keys.append(key)
        if keys:
            await self.redis.delete(*keys)


async def get_session_store() -> SessionStore:
    redis = await get_redis_client()
    return SessionStore(redis)
```

### 5.12. Main Application

```python
# src/app/main.py
from contextlib import asynccontextmanager
from collections.abc import AsyncGenerator

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
import structlog

from app.config import get_settings
from app.core.database import engine
from app.core.redis import redis_client
from app.modules.auth.router import router as auth_router
from app.modules.users.router import router as users_router
from app.health.router import router as health_router
from app.common.middleware import LoggingMiddleware

settings = get_settings()
logger = structlog.get_logger()


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncGenerator[None, None]:
    # Startup
    logger.info("starting_application", app_name=settings.app_name)
    yield
    # Shutdown
    logger.info("shutting_down_application")
    await engine.dispose()
    await redis_client.close()


def create_app() -> FastAPI:
    app = FastAPI(
        title=settings.app_name,
        debug=settings.debug,
        lifespan=lifespan,
    )

    # Middleware
    app.add_middleware(
        CORSMiddleware,
        allow_origins=["*"],  # Configure properly in production
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )
    app.add_middleware(LoggingMiddleware)

    # Routers
    app.include_router(health_router, prefix="/health")
    app.include_router(auth_router, prefix="/api/v1")
    app.include_router(users_router, prefix="/api/v1")

    return app


app = create_app()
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

### 6.3. Конфигурация pytest

```ini
# pyproject.toml
[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
filterwarnings = [
    "ignore::DeprecationWarning",
]
addopts = [
    "-v",
    "--strict-markers",
    "--tb=short",
]

[tool.coverage.run]
source = ["src"]
branch = true
omit = [
    "*/tests/*",
    "*/__init__.py",
]

[tool.coverage.report]
exclude_lines = [
    "pragma: no cover",
    "if TYPE_CHECKING:",
    "raise NotImplementedError",
]
fail_under = 80
```

### 6.4. Fixtures (conftest.py)

```python
# tests/conftest.py
import asyncio
from collections.abc import AsyncGenerator, Generator
from typing import Any

import pytest
from httpx import AsyncClient, ASGITransport
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine, async_sessionmaker
from redis.asyncio import Redis

from app.main import app
from app.core.database import Base, get_db
from app.core.redis import get_redis_client
from app.config import get_settings

settings = get_settings()

# Test database
TEST_DATABASE_URL = settings.database_url.replace(
    "/dbname", "/test_dbname"
)

test_engine = create_async_engine(TEST_DATABASE_URL, echo=False)
test_session_maker = async_sessionmaker(
    test_engine,
    class_=AsyncSession,
    expire_on_commit=False,
)


@pytest.fixture(scope="session")
def event_loop() -> Generator[asyncio.AbstractEventLoop, None, None]:
    loop = asyncio.get_event_loop_policy().new_event_loop()
    yield loop
    loop.close()


@pytest.fixture(scope="session")
async def setup_database() -> AsyncGenerator[None, None]:
    async with test_engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    async with test_engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)


@pytest.fixture
async def db_session(setup_database) -> AsyncGenerator[AsyncSession, None]:
    async with test_session_maker() as session:
        yield session
        await session.rollback()


@pytest.fixture
async def redis_client() -> AsyncGenerator[Redis, None]:
    client = Redis.from_url(settings.redis_url, decode_responses=True)
    yield client
    await client.flushdb()
    await client.close()


@pytest.fixture
async def client(
    db_session: AsyncSession,
    redis_client: Redis,
) -> AsyncGenerator[AsyncClient, None]:
    async def override_get_db():
        yield db_session

    async def override_get_redis():
        return redis_client

    app.dependency_overrides[get_db] = override_get_db
    app.dependency_overrides[get_redis_client] = override_get_redis

    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test",
    ) as ac:
        yield ac

    app.dependency_overrides.clear()
```

### 6.5. Factories

```python
# tests/factories/user_factory.py
import factory
from factory import fuzzy
from argon2 import PasswordHasher

from app.modules.users.models import User

ph = PasswordHasher()


class UserFactory(factory.Factory):
    class Meta:
        model = User

    id = factory.Faker("uuid4")
    email = factory.Faker("email")
    name = factory.Faker("name")
    password_hash = factory.LazyAttribute(
        lambda _: ph.hash("TestPassword123!")
    )
    avatar_url = None


class UserDictFactory(factory.DictFactory):
    email = factory.Faker("email")
    name = factory.Faker("name")
    password = "TestPassword123!"
```

### 6.6. Mocks

```python
# tests/mocks/repositories.py
from unittest.mock import AsyncMock, MagicMock

from app.modules.users.repository import UserRepository


def create_mock_user_repository() -> MagicMock:
    mock = MagicMock(spec=UserRepository)
    mock.get_by_id = AsyncMock(return_value=None)
    mock.get_by_email = AsyncMock(return_value=None)
    mock.create = AsyncMock()
    mock.update = AsyncMock()
    mock.delete = AsyncMock()
    return mock
```

```python
# tests/mocks/services.py
from unittest.mock import AsyncMock, MagicMock

from app.infrastructure.cache.cache_service import CacheService
from app.infrastructure.cache.session_store import SessionStore


def create_mock_cache_service() -> MagicMock:
    mock = MagicMock(spec=CacheService)
    mock.get = AsyncMock(return_value=None)
    mock.set = AsyncMock()
    mock.delete = AsyncMock()
    return mock


def create_mock_session_store() -> MagicMock:
    mock = MagicMock(spec=SessionStore)
    mock.save_refresh_token = AsyncMock()
    mock.validate_refresh_token = AsyncMock(return_value=True)
    mock.revoke_refresh_token = AsyncMock()
    mock.revoke_all_user_tokens = AsyncMock()
    return mock
```

### 6.7. Unit Test Example

```python
# tests/unit/modules/auth/test_service.py
import pytest
from unittest.mock import AsyncMock, patch

from app.modules.auth.service import AuthService
from app.modules.auth.schemas import LoginRequest
from app.core.exceptions import UnauthorizedException
from tests.factories.user_factory import UserFactory
from tests.mocks.repositories import create_mock_user_repository
from tests.mocks.services import create_mock_session_store


class TestAuthService:
    @pytest.fixture
    def mock_user_repository(self):
        return create_mock_user_repository()

    @pytest.fixture
    def mock_session_store(self):
        return create_mock_session_store()

    @pytest.fixture
    def auth_service(self, mock_user_repository, mock_session_store):
        return AuthService(mock_user_repository, mock_session_store)

    async def test_login_success(
        self,
        auth_service: AuthService,
        mock_user_repository,
        mock_session_store,
    ):
        # Arrange
        user = UserFactory.build()
        mock_user_repository.get_by_email.return_value = user

        credentials = LoginRequest(
            email=user.email,
            password="TestPassword123!",
        )

        with patch(
            "app.modules.auth.service.verify_password",
            return_value=True,
        ):
            # Act
            result = await auth_service.login(credentials)

        # Assert
        assert result.access_token is not None
        assert result.refresh_token is not None
        mock_user_repository.get_by_email.assert_called_once_with(user.email)
        mock_session_store.save_refresh_token.assert_called_once()

    async def test_login_user_not_found(
        self,
        auth_service: AuthService,
        mock_user_repository,
    ):
        # Arrange
        mock_user_repository.get_by_email.return_value = None
        credentials = LoginRequest(
            email="nonexistent@example.com",
            password="password",
        )

        # Act & Assert
        with pytest.raises(UnauthorizedException) as exc_info:
            await auth_service.login(credentials)

        assert "Invalid credentials" in str(exc_info.value.detail)

    async def test_login_invalid_password(
        self,
        auth_service: AuthService,
        mock_user_repository,
    ):
        # Arrange
        user = UserFactory.build()
        mock_user_repository.get_by_email.return_value = user

        credentials = LoginRequest(
            email=user.email,
            password="wrong_password",
        )

        with patch(
            "app.modules.auth.service.verify_password",
            return_value=False,
        ):
            # Act & Assert
            with pytest.raises(UnauthorizedException):
                await auth_service.login(credentials)
```

### 6.8. Integration Test Example

```python
# tests/integration/test_auth.py
import pytest
from httpx import AsyncClient
from sqlalchemy.ext.asyncio import AsyncSession

from app.modules.users.models import User
from app.core.security import hash_password


class TestAuthAPI:
    @pytest.fixture
    async def test_user(self, db_session: AsyncSession) -> User:
        user = User(
            email="test@example.com",
            password_hash=hash_password("SecurePassword123!"),
            name="Test User",
        )
        db_session.add(user)
        await db_session.commit()
        await db_session.refresh(user)
        return user

    async def test_login_success(
        self,
        client: AsyncClient,
        test_user: User,
    ):
        response = await client.post(
            "/api/v1/auth/login",
            json={
                "email": test_user.email,
                "password": "SecurePassword123!",
            },
        )

        assert response.status_code == 200
        data = response.json()
        assert "access_token" in data
        assert "refresh_token" in data
        assert data["token_type"] == "bearer"

    async def test_login_invalid_credentials(self, client: AsyncClient):
        response = await client.post(
            "/api/v1/auth/login",
            json={
                "email": "nonexistent@example.com",
                "password": "password",
            },
        )

        assert response.status_code == 401

    async def test_login_invalid_email_format(self, client: AsyncClient):
        response = await client.post(
            "/api/v1/auth/login",
            json={
                "email": "not-an-email",
                "password": "password",
            },
        )

        assert response.status_code == 422  # Validation error


class TestUsersAPI:
    @pytest.fixture
    async def auth_headers(
        self,
        client: AsyncClient,
        test_user: User,
    ) -> dict[str, str]:
        response = await client.post(
            "/api/v1/auth/login",
            json={
                "email": test_user.email,
                "password": "SecurePassword123!",
            },
        )
        token = response.json()["access_token"]
        return {"Authorization": f"Bearer {token}"}

    @pytest.fixture
    async def test_user(self, db_session: AsyncSession) -> User:
        user = User(
            email="test@example.com",
            password_hash=hash_password("SecurePassword123!"),
            name="Test User",
        )
        db_session.add(user)
        await db_session.commit()
        await db_session.refresh(user)
        return user

    async def test_get_me_success(
        self,
        client: AsyncClient,
        test_user: User,
        auth_headers: dict[str, str],
    ):
        response = await client.get(
            "/api/v1/users/me",
            headers=auth_headers,
        )

        assert response.status_code == 200
        data = response.json()
        assert data["email"] == test_user.email
        assert data["name"] == test_user.name
        assert "password_hash" not in data

    async def test_get_me_unauthorized(self, client: AsyncClient):
        response = await client.get("/api/v1/users/me")

        assert response.status_code == 403  # No credentials

    async def test_get_me_invalid_token(self, client: AsyncClient):
        response = await client.get(
            "/api/v1/users/me",
            headers={"Authorization": "Bearer invalid_token"},
        )

        assert response.status_code == 401
```

### 6.9. Запуск тестов

```bash
# Все тесты
pytest

# С покрытием
pytest --cov=src --cov-report=html --cov-report=term

# Только unit-тесты
pytest tests/unit

# Только integration-тесты
pytest tests/integration

# Конкретный файл
pytest tests/unit/modules/auth/test_service.py

# С verbose output
pytest -v

# Параллельный запуск (нужен pytest-xdist)
pytest -n auto
```

---

## 7. Логирование и мониторинг

### 7.1. Настройка structlog

```python
# src/app/core/logging.py
import logging
import sys

import structlog
from app.config import get_settings

settings = get_settings()


def configure_logging() -> None:
    structlog.configure(
        processors=[
            structlog.contextvars.merge_contextvars,
            structlog.processors.add_log_level,
            structlog.processors.TimeStamper(fmt="iso"),
            structlog.processors.StackInfoRenderer(),
            structlog.processors.format_exc_info,
            structlog.processors.UnicodeDecoder(),
            structlog.processors.JSONRenderer(),
        ],
        wrapper_class=structlog.make_filtering_bound_logger(
            logging.getLevelName(settings.log_level)
        ),
        context_class=dict,
        logger_factory=structlog.PrintLoggerFactory(),
        cache_logger_on_first_use=True,
    )

    # Configure standard library logging
    logging.basicConfig(
        format="%(message)s",
        stream=sys.stdout,
        level=logging.getLevelName(settings.log_level),
    )
```

### 7.2. Logging Middleware

```python
# src/app/common/middleware.py
import time
from uuid import uuid4

import structlog
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import Response

logger = structlog.get_logger()


class LoggingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next) -> Response:
        request_id = str(uuid4())
        
        structlog.contextvars.clear_contextvars()
        structlog.contextvars.bind_contextvars(
            request_id=request_id,
            method=request.method,
            path=request.url.path,
        )

        start_time = time.perf_counter()

        response = await call_next(request)

        duration_ms = (time.perf_counter() - start_time) * 1000

        logger.info(
            "request_completed",
            status_code=response.status_code,
            duration_ms=round(duration_ms, 2),
        )

        response.headers["X-Request-ID"] = request_id
        return response
```

### 7.3. Health Check эндпоинты

```python
# src/app/health/router.py
from fastapi import APIRouter, Depends
from sqlalchemy import text
from sqlalchemy.ext.asyncio import AsyncSession
from redis.asyncio import Redis

from app.core.database import get_db
from app.core.redis import get_redis_client

router = APIRouter(tags=["health"])


@router.get("/live")
async def liveness():
    """Kubernetes liveness probe."""
    return {"status": "ok"}


@router.get("/ready")
async def readiness(
    db: AsyncSession = Depends(get_db),
    redis: Redis = Depends(get_redis_client),
):
    """Kubernetes readiness probe."""
    errors = []

    # Check database
    try:
        await db.execute(text("SELECT 1"))
    except Exception as e:
        errors.append(f"database: {str(e)}")

    # Check Redis
    try:
        await redis.ping()
    except Exception as e:
        errors.append(f"redis: {str(e)}")

    if errors:
        return {"status": "unhealthy", "errors": errors}

    return {"status": "ok"}
```

### 7.4. Prometheus Metrics

```python
# src/app/core/metrics.py
from prometheus_client import Counter, Histogram, Info, generate_latest, CONTENT_TYPE_LATEST
from starlette.requests import Request
from starlette.responses import Response

from app.config import get_settings

settings = get_settings()

# Metrics
REQUEST_COUNT = Counter(
    "http_requests_total",
    "Total HTTP requests",
    ["method", "endpoint", "status"],
)

REQUEST_LATENCY = Histogram(
    "http_request_duration_seconds",
    "HTTP request latency",
    ["method", "endpoint"],
)

APP_INFO = Info("app", "Application info")
APP_INFO.info({
    "name": settings.app_name,
    "version": "1.0.0",
})


async def metrics_endpoint(request: Request) -> Response:
    return Response(
        content=generate_latest(),
        media_type=CONTENT_TYPE_LATEST,
    )
```

```python
# src/app/common/middleware.py (добавить к LoggingMiddleware)
from app.core.metrics import REQUEST_COUNT, REQUEST_LATENCY


class MetricsMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next) -> Response:
        method = request.method
        endpoint = request.url.path

        with REQUEST_LATENCY.labels(method=method, endpoint=endpoint).time():
            response = await call_next(request)

        REQUEST_COUNT.labels(
            method=method,
            endpoint=endpoint,
            status=response.status_code,
        ).inc()

        return response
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

```python
# src/app/main.py
import signal
import structlog

logger = structlog.get_logger()


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncGenerator[None, None]:
    # Startup
    logger.info("starting_application")
    
    # Handle shutdown signals
    loop = asyncio.get_event_loop()
    
    def handle_shutdown(sig):
        logger.info("shutdown_signal_received", signal=sig.name)
    
    for sig in (signal.SIGTERM, signal.SIGINT):
        loop.add_signal_handler(sig, handle_shutdown, sig)
    
    yield
    
    # Shutdown
    logger.info("shutting_down_application")
    
    # Close connections
    await engine.dispose()
    await redis_client.close()
    
    logger.info("graceful_shutdown_completed")
```

### 8.3. Uvicorn с несколькими workers

```bash
# Production запуск
uvicorn app.main:app \
    --host 0.0.0.0 \
    --port 8000 \
    --workers 4 \
    --loop uvloop \
    --http httptools
```

```python
# gunicorn.conf.py (альтернатива)
import multiprocessing

bind = "0.0.0.0:8000"
workers = multiprocessing.cpu_count() * 2 + 1
worker_class = "uvicorn.workers.UvicornWorker"
keepalive = 120
timeout = 30
graceful_timeout = 30
```

---

## 9. База данных и миграции

### 9.1. Alembic Setup

```ini
# alembic.ini
[alembic]
script_location = alembic
prepend_sys_path = .
sqlalchemy.url = driver://user:pass@localhost/dbname

[loggers]
keys = root,sqlalchemy,alembic

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARN
handlers = console

[logger_sqlalchemy]
level = WARN
handlers =
qualname = sqlalchemy.engine

[logger_alembic]
level = INFO
handlers =
qualname = alembic

[handler_console]
class = StreamHandler
args = (sys.stderr,)
level = NOTSET
formatter = generic

[formatter_generic]
format = %(levelname)-5.5s [%(name)s] %(message)s
datefmt = %H:%M:%S
```

```python
# alembic/env.py
import asyncio
from logging.config import fileConfig

from sqlalchemy import pool
from sqlalchemy.engine import Connection
from sqlalchemy.ext.asyncio import async_engine_from_config

from alembic import context
from app.config import get_settings
from app.core.database import Base

# Import all models to register them with Base.metadata
from app.modules.users.models import User
from app.modules.messages.models import Message

config = context.config
settings = get_settings()

# Set database URL from settings
config.set_main_option("sqlalchemy.url", settings.database_url)

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata


def run_migrations_offline() -> None:
    url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )

    with context.begin_transaction():
        context.run_migrations()


def do_run_migrations(connection: Connection) -> None:
    context.configure(connection=connection, target_metadata=target_metadata)

    with context.begin_transaction():
        context.run_migrations()


async def run_async_migrations() -> None:
    connectable = async_engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)

    await connectable.dispose()


def run_migrations_online() -> None:
    asyncio.run(run_async_migrations())


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

### 9.2. Команды Alembic

```bash
# Создать миграцию автоматически
alembic revision --autogenerate -m "add_user_role"

# Создать пустую миграцию
alembic revision -m "seed_initial_data"

# Применить миграции
alembic upgrade head

# Откатить последнюю миграцию
alembic downgrade -1

# Показать историю миграций
alembic history

# Показать текущую версию
alembic current
```

### 9.3. Пример миграции

```python
# alembic/versions/20240115_create_users_table.py
"""create users table

Revision ID: abc123
Revises: 
Create Date: 2024-01-15 10:00:00.000000
"""
from typing import Sequence, Union

from alembic import op
import sqlalchemy as sa
from sqlalchemy.dialects import postgresql

revision: str = 'abc123'
down_revision: Union[str, None] = None
branch_labels: Union[str, Sequence[str], None] = None
depends_on: Union[str, Sequence[str], None] = None


def upgrade() -> None:
    op.create_table(
        'users',
        sa.Column('id', postgresql.UUID(as_uuid=False), nullable=False),
        sa.Column('email', sa.String(255), nullable=False),
        sa.Column('password_hash', sa.String(255), nullable=False),
        sa.Column('name', sa.String(255), nullable=True),
        sa.Column('avatar_url', sa.String(500), nullable=True),
        sa.Column('created_at', sa.DateTime(timezone=True), server_default=sa.func.now()),
        sa.Column('updated_at', sa.DateTime(timezone=True), server_default=sa.func.now()),
        sa.PrimaryKeyConstraint('id'),
    )
    op.create_index('ix_users_email', 'users', ['email'], unique=True)


def downgrade() -> None:
    op.drop_index('ix_users_email', table_name='users')
    op.drop_table('users')
```

### 9.4. Правила миграций

1. **Никогда не изменять** существующие миграции после применения в production
2. **Все миграции должны быть обратимы** (downgrade)
3. **Деструктивные изменения** разбивать на этапы
4. **Seed data** — отдельные скрипты, не миграции

---

## 10. Документация

### 10.1. Обязательные документы

| Документ | Расположение | Формат |
|----------|--------------|--------|
| API спецификация | `docs/api/openapi.yaml` или автогенерация | OpenAPI 3.x |
| Архитектурные решения | `docs/architecture/decisions/` | ADR (Markdown) |
| Диаграммы | `docs/architecture/diagrams/` | PlantUML, Mermaid |
| Runbook | `docs/runbook/` | Markdown |
| README | `README.md` | Markdown |

### 10.2. FastAPI автодокументация

FastAPI автоматически генерирует OpenAPI схему:

- **Swagger UI:** `/docs`
- **ReDoc:** `/redoc`
- **OpenAPI JSON:** `/openapi.json`

```python
# Улучшение документации через docstrings и metadata
@router.post(
    "/login",
    response_model=TokenResponse,
    summary="User login",
    description="Authenticate user and return JWT tokens",
    responses={
        401: {"description": "Invalid credentials"},
        422: {"description": "Validation error"},
    },
)
async def login(credentials: LoginRequest) -> TokenResponse:
    """
    Authenticate a user with email and password.
    
    - **email**: User's email address
    - **password**: User's password
    
    Returns access and refresh tokens on success.
    """
    ...
```

### 10.3. ADR формат

```markdown
# ADR-001: Выбор FastAPI вместо Flask

## Статус
Принято

## Контекст
Необходим веб-фреймворк для нового async Python сервиса.

## Решение
Выбран FastAPI.

## Последствия

### Положительные
- Встроенная async поддержка
- Автоматическая OpenAPI документация
- Валидация через Pydantic

### Отрицательные
- Меньше готовых расширений чем для Flask
```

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
- **Ресурс:** `/api/v1/users/{id}`
- **Вложенные:** `/api/v1/users/{id}/messages`
- **Действия:** `/api/v1/auth/login`, `/api/v1/password/reset`

### 11.3. HTTP методы и статусы

| Метод | Использование | Success Status |
|-------|---------------|----------------|
| **GET** | Получение | 200 |
| **POST** | Создание | 201 |
| **PATCH** | Частичное обновление | 200 |
| **PUT** | Полная замена | 200 |
| **DELETE** | Удаление | 204 |

### 11.4. Формат ответов

**Успешный ответ:**

```json
{
  "id": "uuid",
  "email": "user@example.com",
  "name": "John Doe",
  "created_at": "2024-01-15T10:30:00Z"
}
```

**Ошибка (стандарт FastAPI):**

```json
{
  "detail": "Invalid credentials"
}
```

**Кастомная ошибка:**

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email format",
    "details": [
      {"field": "email", "message": "Must be valid email"}
    ]
  }
}
```

### 11.5. Пагинация

```python
# src/app/common/pagination.py
from pydantic import BaseModel


class PaginationParams(BaseModel):
    page: int = 1
    per_page: int = 20


class PaginatedResponse[T](BaseModel):
    data: list[T]
    meta: dict


def paginate(items: list, total: int, params: PaginationParams) -> dict:
    return {
        "data": items,
        "meta": {
            "total": total,
            "page": params.page,
            "per_page": params.per_page,
            "total_pages": (total + params.per_page - 1) // params.per_page,
        },
    }
```

---

## 12. Стандарты качества кода

### 12.1. PEP 8 — Style Guide for Python Code

PEP 8 — официальный стандарт оформления Python-кода. Основные правила:

**Отступы и длина строк:**
- 4 пробела для отступов (не табы)
- Максимальная длина строки: 79-99 символов (мы используем 100)
- Продолжение строки выравнивается по открывающей скобке или с дополнительным отступом

```python
# Правильно — выравнивание по скобке
def long_function_name(var_one, var_two,
                       var_three, var_four):
    print(var_one)

# Правильно — висячий отступ
def long_function_name(
    var_one, var_two,
    var_three, var_four,
):
    print(var_one)

# Неправильно
def long_function_name(var_one, var_two,
    var_three, var_four):
    print(var_one)
```

**Пробелы:**

```python
# Правильно
spam(ham[1], {eggs: 2})
x = 1
y = 2
long_variable = 3

def complex(real, imag=0.0):
    return magic(r=real, i=imag)

# Неправильно
spam( ham[ 1 ], { eggs: 2 } )
x             = 1
y             = 2
long_variable = 3

def complex(real, imag = 0.0):
    return magic(r = real, i = imag)
```

**Импорты:**

```python
# Правильно — каждый импорт на отдельной строке
import os
import sys
from collections.abc import Callable, Sequence

from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.database import get_db
from app.modules.users.service import UserService

# Неправильно
import sys, os
from fastapi import *
```

**Порядок импортов (isort):**
1. Стандартная библиотека
2. Сторонние библиотеки
3. Локальные импорты

Каждая группа отделяется пустой строкой.

**Именование:**

| Тип | Стиль | Пример |
|-----|-------|--------|
| Модули | snake_case | `user_service.py` |
| Пакеты | snake_case | `auth_module` |
| Классы | PascalCase | `UserService` |
| Исключения | PascalCase + Error/Exception | `ValidationError` |
| Функции | snake_case | `get_user_by_id` |
| Методы | snake_case | `calculate_total` |
| Переменные | snake_case | `user_count` |
| Константы | UPPER_SNAKE_CASE | `MAX_CONNECTIONS` |
| Type variables | PascalCase (короткие) | `T`, `KT`, `VT` |
| Private | _prefix | `_internal_method` |
| "Dunder" | __name__ | `__init__`, `__str__` |

**Сравнения:**

```python
# Правильно
if foo is None:
    ...
if not seq:  # проверка на пустоту
    ...
if isinstance(obj, int):
    ...

# Неправильно
if foo == None:
    ...
if len(seq) == 0:
    ...
if type(obj) is int:
    ...
```

### 12.2. PEP 257 — Docstring Conventions

PEP 257 определяет стандарт написания docstrings.

**Однострочные docstrings:**

```python
def square(n: int) -> int:
    """Return the square of a number."""
    return n * n
```

- Тройные кавычки даже для однострочных
- Без пустой строки до/после
- Точка в конце
- Описывает что делает функция, не как

**Многострочные docstrings:**

```python
def fetch_user(user_id: str, include_deleted: bool = False) -> User | None:
    """Fetch a user by ID from the database.

    Retrieves user information including profile data and preferences.
    By default, soft-deleted users are excluded from results.

    Args:
        user_id: The unique identifier of the user.
        include_deleted: Whether to include soft-deleted users.

    Returns:
        User object if found, None otherwise.

    Raises:
        DatabaseError: If database connection fails.
        ValidationError: If user_id format is invalid.

    Example:
        >>> user = await fetch_user("123e4567-e89b-12d3-a456-426614174000")
        >>> print(user.email)
        'user@example.com'
    """
    ...
```

**Docstrings для классов:**

```python
class UserService:
    """Service for user-related business logic.

    Handles user creation, authentication, profile management,
    and related operations. Uses repository pattern for data access.

    Attributes:
        repository: User repository for database operations.
        cache: Cache service for caching user profiles.

    Example:
        >>> service = UserService(repository, cache)
        >>> user = await service.create_user(user_data)
    """

    def __init__(
        self,
        repository: UserRepository,
        cache: CacheService,
    ) -> None:
        """Initialize UserService with dependencies.

        Args:
            repository: Repository for user data access.
            cache: Cache service for performance optimization.
        """
        self.repository = repository
        self.cache = cache
```

**Docstrings для модулей:**

```python
"""User authentication and authorization module.

This module provides functionality for user authentication,
JWT token management, and session handling.

Typical usage:
    from app.modules.auth.service import AuthService

    auth_service = AuthService(user_repo, session_store)
    tokens = await auth_service.login(credentials)
"""
```

**Стили docstrings:**

Мы используем **Google Style** (читаемый, хорошо поддерживается):

```python
def function(arg1: str, arg2: int = 0) -> bool:
    """Short description.

    Longer description if needed.

    Args:
        arg1: Description of arg1.
        arg2: Description of arg2. Defaults to 0.

    Returns:
        Description of return value.

    Raises:
        ValueError: If arg1 is empty.
    """
```

Альтернатива — **NumPy Style** (для научных проектов):

```python
def function(arg1, arg2=0):
    """
    Short description.

    Parameters
    ----------
    arg1 : str
        Description of arg1.
    arg2 : int, optional
        Description of arg2 (default is 0).

    Returns
    -------
    bool
        Description of return value.
    """
```

### 12.3. PEP 484/585 — Type Hints

Обязательное использование type hints во всём коде:

```python
from collections.abc import Callable, Sequence
from typing import Any, TypeVar

T = TypeVar("T")


# Функции
def greet(name: str) -> str:
    return f"Hello, {name}"


async def fetch_users(
    limit: int = 10,
    offset: int = 0,
) -> list[User]:
    ...


# Переменные (где не очевидно)
items: list[str] = []
mapping: dict[str, int] = {}


# Optional (Python 3.10+)
def find_user(user_id: str) -> User | None:
    ...


# Callable
Handler = Callable[[Request], Response]


# Generic
def first(items: Sequence[T]) -> T | None:
    return items[0] if items else None
```

### 12.4. Объективные критерии качества кода

**Автоматически измеряемые метрики:**

| Метрика | Инструмент | Порог | Описание |
|---------|------------|-------|----------|
| **Test Coverage** | coverage.py | ≥80% | Покрытие тестами |
| **Type Coverage** | mypy | 100% | Все функции типизированы |
| **Cyclomatic Complexity** | ruff/radon | ≤10 | Сложность функций |
| **Cognitive Complexity** | ruff | ≤15 | Когнитивная сложность |
| **Maintainability Index** | radon | ≥20 (A/B) | Индекс поддерживаемости |
| **Lines per Function** | ruff | ≤50 | Размер функций |
| **Arguments per Function** | ruff | ≤5 | Количество аргументов |
| **Docstring Coverage** | interrogate | ≥80% | Документированность |

**Cyclomatic Complexity (CC):**

```python
# CC = 1 (простая функция)
def add(a: int, b: int) -> int:
    return a + b


# CC = 4 (есть ветвления)
def process(value: int) -> str:
    if value < 0:          # +1
        return "negative"
    elif value == 0:       # +1
        return "zero"
    elif value < 10:       # +1
        return "small"
    else:
        return "large"


# CC > 10 — требуется рефакторинг
```

**Измерение сложности с radon:**

```bash
# Установка
pip install radon

# Cyclomatic Complexity
radon cc src -a -s

# Maintainability Index
radon mi src -s

# Halstead metrics
radon hal src
```

**Docstring Coverage с interrogate:**

```bash
pip install interrogate

# Проверка
interrogate -v src

# В CI
interrogate --fail-under 80 src
```

```toml
# pyproject.toml
[tool.interrogate]
ignore-init-method = true
ignore-init-module = true
ignore-magic = true
ignore-semiprivate = false
ignore-private = false
ignore-property-decorators = false
ignore-module = false
fail-under = 80
exclude = ["tests", "docs"]
verbose = 1
```

### 12.5. Дополнительные PEP для изучения

| PEP | Название | Описание |
|-----|----------|----------|
| PEP 8 | Style Guide | Стиль кода |
| PEP 257 | Docstring Conventions | Документирование |
| PEP 484 | Type Hints | Аннотации типов |
| PEP 585 | Type Hinting Generics | `list[int]` вместо `List[int]` |
| PEP 604 | Union Types | `X \| Y` вместо `Union[X, Y]` |
| PEP 612 | Parameter Specification | ParamSpec для декораторов |
| PEP 673 | Self Type | Тип Self |
| PEP 681 | Data Class Transforms | dataclass_transform |
| PEP 695 | Type Parameter Syntax | `def f[T](x: T)` (Python 3.12+) |

---

## 13. Линтинг и форматирование

### 13.1. Ruff — единый инструмент

Ruff заменяет множество инструментов: flake8, isort, black, pyupgrade, autoflake и другие. Написан на Rust, работает в 10-100 раз быстрее аналогов.

**Полная конфигурация с пояснениями:**

```toml
# pyproject.toml
[tool.ruff]
# Версия Python для проверки совместимости
target-version = "py312"

# Максимальная длина строки
line-length = 100

# Директории с исходным кодом (для определения first-party imports)
src = ["src", "tests"]

# Исключить из проверки
exclude = [
    ".git",
    ".mypy_cache",
    ".ruff_cache",
    ".venv",
    "venv",
    "__pycache__",
    "alembic/versions",  # автогенерированные миграции
]

[tool.ruff.lint]
# Выбранные наборы правил
select = [
    # === Базовые (обязательные) ===
    "E",      # pycodestyle errors (PEP 8)
    "W",      # pycodestyle warnings (PEP 8)
    "F",      # Pyflakes (ошибки логики)
    "I",      # isort (сортировка импортов)
    
    # === Качество кода ===
    "B",      # flake8-bugbear (частые ошибки)
    "C4",     # flake8-comprehensions (оптимизация comprehensions)
    "UP",     # pyupgrade (современный синтаксис Python)
    "SIM",    # flake8-simplify (упрощение кода)
    "PIE",    # flake8-pie (разные улучшения)
    "RUF",    # Ruff-specific rules
    
    # === Безопасность ===
    "S",      # flake8-bandit (безопасность)
    
    # === Типизация ===
    "ANN",    # flake8-annotations (проверка type hints)
    "TCH",    # flake8-type-checking (оптимизация импортов типов)
    
    # === Документация ===
    "D",      # pydocstyle (docstrings, PEP 257)
    
    # === Чистота кода ===
    "ARG",    # flake8-unused-arguments
    "ERA",    # eradicate (закомментированный код)
    "PL",     # Pylint (выборочно)
    "PERF",   # Perflint (производительность)
    "FURB",   # refurb (модернизация кода)
    
    # === Именование ===
    "N",      # pep8-naming
    
    # === Асинхронность ===
    "ASYNC",  # flake8-async
    
    # === Логирование ===
    "LOG",    # flake8-logging
    "G",      # flake8-logging-format
    
    # === Pytest ===
    "PT",     # flake8-pytest-style
    
    # === Return statements ===
    "RET",    # flake8-return
    
    # === Тип данных ===
    "DTZ",    # flake8-datetimez (timezone-aware datetime)
]

# Игнорируемые правила
ignore = [
    # Длина строки — контролируется formatter
    "E501",
    
    # Конфликт с FastAPI Depends()
    "B008",   # function-call-in-default-argument
    
    # Docstrings — разрешаем пропускать в некоторых местах
    "D100",   # Missing docstring in public module
    "D104",   # Missing docstring in public package
    "D106",   # Missing docstring in public nested class
    "D107",   # Missing docstring in __init__
    
    # Docstring formatting (конфликты)
    "D203",   # one-blank-line-before-class (конфликт с D211)
    "D213",   # multi-line-summary-second-line (конфликт с D212)
    
    # Type annotations — разрешаем self/cls без аннотации
    "ANN101", # Missing type annotation for self
    "ANN102", # Missing type annotation for cls
    "ANN401", # Dynamically typed expressions (Any)
    
    # Pylint — слишком строгие
    "PLR0913", # Too many arguments
    "PLR2004", # Magic value used in comparison
    
    # Security — false positives для тестов
    "S101",   # assert используется в pytest
]

# Правила только для определённых файлов
[tool.ruff.lint.per-file-ignores]
# Тесты — разрешаем assert и magic values
"tests/**/*.py" = [
    "S101",    # assert allowed
    "ARG",     # unused arguments in fixtures
    "ANN",     # type annotations optional
    "D",       # docstrings optional
    "PLR2004", # magic values allowed
]
# Миграции Alembic
"alembic/**/*.py" = [
    "D",       # no docstrings required
    "ANN",     # no type annotations required
]
# Конфигурация
"src/app/config.py" = [
    "S105",    # hardcoded password (false positive for defaults)
]

# Настройки isort
[tool.ruff.lint.isort]
known-first-party = ["app"]
force-single-line = false
lines-after-imports = 2
section-order = [
    "future",
    "standard-library", 
    "third-party",
    "first-party",
    "local-folder",
]

# Настройки pydocstyle (PEP 257)
[tool.ruff.lint.pydocstyle]
convention = "google"  # или "numpy"

# Настройки Pylint
[tool.ruff.lint.pylint]
max-args = 7
max-branches = 12
max-returns = 6
max-statements = 50

# Настройки flake8-annotations
[tool.ruff.lint.flake8-annotations]
allow-star-arg-any = true
suppress-none-returning = true

# Настройки McCabe (сложность)
[tool.ruff.lint.mccabe]
max-complexity = 10

# Настройки formatter
[tool.ruff.format]
quote-style = "double"
indent-style = "space"
skip-magic-trailing-comma = false
line-ending = "auto"
docstring-code-format = true
docstring-code-line-length = 80
```

### 13.2. Описание ключевых правил

**Pyflakes (F) — логические ошибки:**

```python
# F401: imported but unused
import os  # <- удалить неиспользуемый импорт

# F841: local variable assigned but never used
def example():
    unused = 42  # <- удалить или использовать

# F811: redefinition of unused name
def func():
    pass
def func():  # <- дубликат
    pass
```

**Bugbear (B) — частые ошибки:**

```python
# B006: mutable default argument
def bad(items: list = []):  # Опасно!
    items.append(1)
    return items

def good(items: list | None = None):
    if items is None:
        items = []
    items.append(1)
    return items

# B007: unused loop variable
for _ in range(10):  # Используй _ для неиспользуемых
    print("hello")

# B904: raise without from in except
try:
    risky()
except ValueError:
    raise RuntimeError("failed")  # Плохо
    raise RuntimeError("failed") from None  # Хорошо
```

**Simplify (SIM) — упрощение кода:**

```python
# SIM102: nested if → single if with and
# Плохо
if a:
    if b:
        ...
# Хорошо
if a and b:
    ...

# SIM108: ternary instead of if-else
# Плохо
if condition:
    x = 1
else:
    x = 2
# Хорошо
x = 1 if condition else 2

# SIM110: any/all instead of loop
# Плохо
result = False
for item in items:
    if item.is_valid:
        result = True
        break
# Хорошо
result = any(item.is_valid for item in items)
```

**Security (S) — безопасность:**

```python
# S105: hardcoded password
password = "secret123"  # Плохо!

# S106: hardcoded password in function argument
connect(password="secret")  # Плохо!

# S608: SQL injection
query = f"SELECT * FROM users WHERE id = {user_id}"  # Плохо!

# S324: insecure hash function
import hashlib
hashlib.md5(data)  # Плохо для паролей!
```

**Datetime (DTZ) — timezone-aware:**

```python
# DTZ001: datetime.now() without timezone
from datetime import datetime, UTC

# Плохо
now = datetime.now()

# Хорошо
now = datetime.now(UTC)
```

### 13.3. Команды Ruff

```bash
# Проверка
ruff check src tests

# Проверка с автоисправлением
ruff check --fix src tests

# Только показать что исправится
ruff check --fix --diff src tests

# Форматирование
ruff format src tests

# Проверка форматирования (для CI)
ruff format --check src tests

# Смотреть изменения без применения
ruff format --diff src tests

# Конкретное правило
ruff check --select=F401 src

# Статистика по правилам
ruff check --statistics src
```

### 13.4. MyPy — статическая проверка типов

```toml
# pyproject.toml
[tool.mypy]
python_version = "3.12"

# Строгий режим
strict = true
warn_return_any = true
warn_unused_ignores = true
warn_redundant_casts = true
warn_unused_configs = true

# Дополнительные проверки
disallow_untyped_defs = true
disallow_incomplete_defs = true
disallow_untyped_decorators = true
check_untyped_defs = true
no_implicit_optional = true
strict_equality = true

# Плагины
plugins = [
    "pydantic.mypy",
    "sqlalchemy.ext.mypy.plugin",
]

# Игнорировать отсутствие stub-файлов
ignore_missing_imports = false

# Настройки для Pydantic
[tool.mypy.plugins.pydantic]
init_forbid_extra = true
init_typed = true
warn_required_dynamic_aliases = true

# Исключения для сторонних библиотек без типов
[[tool.mypy.overrides]]
module = [
    "redis.*",
    "uvicorn.*",
]
ignore_missing_imports = true

# Ослабленные правила для тестов
[[tool.mypy.overrides]]
module = "tests.*"
disallow_untyped_defs = false
disallow_untyped_decorators = false
```

**Команды mypy:**

```bash
# Проверка
mypy src

# С отчётом
mypy src --html-report reports/mypy

# Показать error codes
mypy src --show-error-codes

# Игнорировать кэш
mypy src --no-incremental
```

**Типичные ошибки и решения:**

```python
# error: Incompatible return value type
def get_user() -> User:
    return None  # Ошибка!

def get_user() -> User | None:  # Исправлено
    return None

# error: Missing return statement
def process(x: int) -> str:
    if x > 0:
        return "positive"
    # Ошибка: нет return для x <= 0

# error: Item "None" of "Optional[X]" has no attribute "y"
user: User | None = get_user()
print(user.name)  # Ошибка!

if user is not None:  # Исправлено
    print(user.name)
# или
print(user.name if user else "Unknown")
```

### 13.5. Pre-commit hooks

```yaml
# .pre-commit-config.yaml
default_language_version:
  python: python3.12

repos:
  # Ruff — линтер и форматтер
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.3.4
    hooks:
      - id: ruff
        name: ruff lint
        args: [--fix, --exit-non-zero-on-fix]
      - id: ruff-format
        name: ruff format

  # MyPy — проверка типов
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.9.0
    hooks:
      - id: mypy
        name: mypy
        additional_dependencies:
          - pydantic>=2.0
          - sqlalchemy[mypy]>=2.0
          - types-redis

  # Базовые проверки
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
        args: [--unsafe]  # для docker-compose
      - id: check-toml
      - id: check-json
      - id: check-added-large-files
        args: [--maxkb=1000]
      - id: check-merge-conflict
      - id: debug-statements
      - id: detect-private-key

  # Проверка docstrings
  - repo: https://github.com/econchick/interrogate
    rev: 1.5.0
    hooks:
      - id: interrogate
        args: [-vv, --fail-under=80, src]
        pass_filenames: false

  # Проверка безопасности зависимостей
  - repo: https://github.com/pyupio/safety
    rev: 2.3.5
    hooks:
      - id: safety
        args: [check, --full-report]

  # Проверка YAML
  - repo: https://github.com/adrienverge/yamllint
    rev: v1.35.1
    hooks:
      - id: yamllint
        args: [-d, relaxed]

ci:
  autofix_commit_msg: "style: auto-fix by pre-commit hooks"
  autoupdate_commit_msg: "chore: update pre-commit hooks"
```

**Установка и использование:**

```bash
# Установка
pip install pre-commit
pre-commit install

# Запуск на всех файлах
pre-commit run --all-files

# Обновление версий hooks
pre-commit autoupdate

# Пропуск проверок (в крайних случаях)
git commit --no-verify -m "wip: temporary commit"
```

---

## 14. CI/CD Pipeline

### 14.1. GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      
      - name: Install dependencies
        run: |
          pip install ruff mypy
          pip install -e ".[dev]"
      
      - name: Run ruff
        run: ruff check src tests
      
      - name: Run mypy
        run: mypy src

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
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      
      - name: Install dependencies
        run: |
          pip install -e ".[dev]"
      
      - name: Run migrations
        run: alembic upgrade head
        env:
          DATABASE_URL: postgresql+asyncpg://test:test@localhost:5432/test
      
      - name: Run tests with coverage
        run: pytest --cov=src --cov-report=xml --cov-report=term
        env:
          DATABASE_URL: postgresql+asyncpg://test:test@localhost:5432/test
          REDIS_URL: redis://localhost:6379
          JWT_SECRET: test-secret-key-minimum-32-characters
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Docker image
        run: docker build -t service-name:${{ github.sha }} .
```

### 14.2. Dockerfile

```dockerfile
# docker/Dockerfile
FROM python:3.12-slim as builder

WORKDIR /app

# Install build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY pyproject.toml ./
RUN pip install --no-cache-dir build && \
    pip install --no-cache-dir .

# Production image
FROM python:3.12-slim

WORKDIR /app

# Copy installed packages from builder
COPY --from=builder /usr/local/lib/python3.12/site-packages /usr/local/lib/python3.12/site-packages
COPY --from=builder /usr/local/bin /usr/local/bin

# Copy application code
COPY src/ ./src/
COPY alembic/ ./alembic/
COPY alembic.ini ./

# Create non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

ENV PYTHONPATH=/app/src
ENV PYTHONUNBUFFERED=1

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## Приложение A: Чек-лист соответствия

Перед релизом убедиться:

**Архитектура и структура:**
- [ ] Структура проекта соответствует стандарту
- [ ] Все слои (router, service, repository) разделены
- [ ] Зависимости направлены правильно (внутрь)

**Качество кода (PEP 8 / PEP 257):**
- [ ] Код соответствует PEP 8 (ruff check проходит)
- [ ] Все публичные функции/классы имеют docstrings
- [ ] Docstrings соответствуют Google Style
- [ ] Покрытие docstrings >= 80% (interrogate)

**Типизация:**
- [ ] Type hints везде (mypy --strict проходит)
- [ ] Нет `Any` без явной необходимости
- [ ] Pydantic models используют `ConfigDict`

**Тестирование:**
- [ ] Покрытие тестами >= 80%
- [ ] Unit-тесты для всех сервисов
- [ ] Integration-тесты для API endpoints
- [ ] Все тесты проходят (pytest)

**Безопасность:**
- [ ] Нет hardcoded secrets (S105, S106)
- [ ] Нет SQL injection (S608)
- [ ] Используется argon2 для паролей
- [ ] JWT токены имеют expiration

**Инфраструктура:**
- [ ] Health check эндпоинты реализованы (`/health/live`, `/health/ready`)
- [ ] Метрики экспортируются в `/metrics`
- [ ] Логи в JSON формате на stdout (structlog)
- [ ] Graceful shutdown реализован

**Документация:**
- [ ] OpenAPI документация актуальна (`/docs`, `/redoc`)
- [ ] README содержит все обязательные разделы
- [ ] ADR написаны для ключевых решений
- [ ] Переменные окружения документированы в `.env.example`

**База данных:**
- [ ] Миграции протестированы (upgrade/downgrade)
- [ ] Индексы созданы для частых запросов
- [ ] Нет N+1 запросов

**CI/CD:**
- [ ] CI pipeline проходит (lint, mypy, tests)
- [ ] Docker-образ собирается
- [ ] Pre-commit hooks установлены

**Метрики качества:**
- [ ] Cyclomatic Complexity <= 10 для функций
- [ ] Функции <= 50 строк
- [ ] Аргументов функций <= 7

---

## Приложение B: Makefile

```makefile
.PHONY: help install dev test lint format migrate run docker quality

# Цвета для вывода
YELLOW := \033[1;33m
GREEN := \033[1;32m
NC := \033[0m # No Color

help: ## Показать справку
	@echo "$(GREEN)Available commands:$(NC)"
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | \
		awk 'BEGIN {FS = ":.*?## "}; {printf "  $(YELLOW)%-18s$(NC) %s\n", $$1, $$2}'

# ==================== УСТАНОВКА ====================

install: ## Установить production зависимости
	pip install -e .

dev: ## Установить dev зависимости и pre-commit
	pip install -e ".[dev]"
	pre-commit install

# ==================== ТЕСТИРОВАНИЕ ====================

test: ## Запустить все тесты с покрытием
	pytest --cov=src --cov-report=html --cov-report=term-missing

test-unit: ## Запустить только unit-тесты
	pytest tests/unit -v

test-integration: ## Запустить только integration-тесты
	pytest tests/integration -v

test-fast: ## Быстрый запуск тестов без покрытия
	pytest -x -q

# ==================== КАЧЕСТВО КОДА ====================

lint: ## Проверить код линтером
	ruff check src tests
	mypy src

lint-fix: ## Исправить ошибки линтера автоматически
	ruff check --fix src tests

format: ## Отформатировать код
	ruff format src tests

format-check: ## Проверить форматирование (для CI)
	ruff format --check src tests

typecheck: ## Проверка типов
	mypy src --show-error-codes

quality: ## Полная проверка качества кода
	@echo "$(GREEN)Running ruff...$(NC)"
	ruff check src tests
	@echo "$(GREEN)Running ruff format check...$(NC)"
	ruff format --check src tests
	@echo "$(GREEN)Running mypy...$(NC)"
	mypy src
	@echo "$(GREEN)Running interrogate...$(NC)"
	interrogate -vv src
	@echo "$(GREEN)Running radon cc...$(NC)"
	radon cc src -a -s --total-average
	@echo "$(GREEN)All checks passed!$(NC)"

security: ## Проверка безопасности
	ruff check --select=S src
	pip-audit

docstrings: ## Проверить покрытие docstrings
	interrogate -vv --fail-under 80 src

complexity: ## Проверить сложность кода
	radon cc src -a -s --total-average
	radon mi src -s

# ==================== БАЗА ДАННЫХ ====================

migrate: ## Применить миграции
	alembic upgrade head

migrate-create: ## Создать новую миграцию
	@read -p "Migration name: " name; \
	alembic revision --autogenerate -m "$$name"

migrate-rollback: ## Откатить последнюю миграцию
	alembic downgrade -1

migrate-history: ## Показать историю миграций
	alembic history --verbose

db-reset: ## Сбросить БД (ОПАСНО!)
	alembic downgrade base
	alembic upgrade head

# ==================== ЗАПУСК ====================

run: ## Запустить dev сервер
	uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

run-prod: ## Запустить production сервер
	uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4

# ==================== DOCKER ====================

docker-build: ## Собрать Docker образ
	docker build -t service-name:latest -f docker/Dockerfile .

docker-run: ## Запустить в Docker
	docker run -p 8000:8000 --env-file .env service-name:latest

docker-compose-up: ## Поднять docker-compose
	docker-compose -f docker/docker-compose.yml up -d

docker-compose-down: ## Остановить docker-compose
	docker-compose -f docker/docker-compose.yml down

docker-compose-logs: ## Логи docker-compose
	docker-compose -f docker/docker-compose.yml logs -f

# ==================== УТИЛИТЫ ====================

clean: ## Очистить кэши и временные файлы
	find . -type d -name __pycache__ -exec rm -rf {} + 2>/dev/null || true
	find . -type d -name .pytest_cache -exec rm -rf {} + 2>/dev/null || true
	find . -type d -name .mypy_cache -exec rm -rf {} + 2>/dev/null || true
	find . -type d -name .ruff_cache -exec rm -rf {} + 2>/dev/null || true
	find . -type d -name htmlcov -exec rm -rf {} + 2>/dev/null || true
	find . -type d -name reports -exec rm -rf {} + 2>/dev/null || true
	find . -type f -name .coverage -delete 2>/dev/null || true
	find . -type f -name "*.pyc" -delete 2>/dev/null || true

pre-commit: ## Запустить pre-commit на всех файлах
	pre-commit run --all-files

update-deps: ## Обновить зависимости
	pip install --upgrade pip
	pip install -e ".[dev]" --upgrade
	pre-commit autoupdate

# ==================== CI ====================

ci: format-check lint test ## Запустить все CI проверки
	@echo "$(GREEN)All CI checks passed!$(NC)"
```

---

## Приложение C: pyproject.toml

```toml
[build-system]
requires = ["setuptools>=61.0", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "service-name"
version = "1.0.0"
description = "Service description"
readme = "README.md"
requires-python = ">=3.12"
license = {text = "MIT"}
authors = [
    {name = "Team Name", email = "team@example.com"}
]
dependencies = [
    "fastapi>=0.109.0",
    "uvicorn[standard]>=0.27.0",
    "pydantic>=2.5.0",
    "pydantic-settings>=2.1.0",
    "sqlalchemy[asyncio]>=2.0.25",
    "asyncpg>=0.29.0",
    "alembic>=1.13.0",
    "redis>=5.0.0",
    "argon2-cffi>=23.1.0",
    "python-jose[cryptography]>=3.3.0",
    "httpx>=0.26.0",
    "structlog>=24.1.0",
    "prometheus-client>=0.19.0",
]

[project.optional-dependencies]
dev = [
    # Testing
    "pytest>=8.0.0",
    "pytest-asyncio>=0.23.0",
    "pytest-cov>=4.1.0",
    "coverage>=7.4.0",
    "factory-boy>=3.3.0",
    "faker>=22.0.0",
    # Linting & Formatting
    "ruff>=0.3.0",
    "mypy>=1.8.0",
    # Type stubs
    "types-redis>=4.6.0",
    # Pre-commit
    "pre-commit>=3.6.0",
    # Documentation
    "interrogate>=1.5.0",
    # Code quality
    "radon>=6.0.0",
]

[project.urls]
Documentation = "https://docs.example.com"
Repository = "https://github.com/org/repo"

[tool.setuptools.packages.find]
where = ["src"]

# ==================== PYTEST ====================
[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
addopts = [
    "-v",
    "--strict-markers",
    "--tb=short",
    "-ra",  # показать summary для всех кроме passed
]
markers = [
    "unit: Unit tests",
    "integration: Integration tests",
    "slow: Slow tests",
]
filterwarnings = [
    "ignore::DeprecationWarning",
]

# ==================== COVERAGE ====================
[tool.coverage.run]
source = ["src"]
branch = true
omit = [
    "*/tests/*",
    "*/__init__.py",
    "*/migrations/*",
]
parallel = true

[tool.coverage.report]
fail_under = 80
show_missing = true
skip_covered = true
exclude_lines = [
    "pragma: no cover",
    "if TYPE_CHECKING:",
    "raise NotImplementedError",
    "if __name__ == .__main__.:",
    "@abstractmethod",
]

[tool.coverage.html]
directory = "reports/coverage"

# ==================== RUFF ====================
[tool.ruff]
target-version = "py312"
line-length = 100
src = ["src", "tests"]
exclude = [
    ".git",
    ".mypy_cache",
    ".ruff_cache",
    ".venv",
    "venv",
    "__pycache__",
    "alembic/versions",
]

[tool.ruff.lint]
select = [
    "E", "W",     # pycodestyle
    "F",          # pyflakes
    "I",          # isort
    "B",          # flake8-bugbear
    "C4",         # flake8-comprehensions
    "UP",         # pyupgrade
    "SIM",        # flake8-simplify
    "PIE",        # flake8-pie
    "RUF",        # ruff-specific
    "S",          # flake8-bandit (security)
    "ANN",        # flake8-annotations
    "D",          # pydocstyle
    "ARG",        # flake8-unused-arguments
    "N",          # pep8-naming
    "ASYNC",      # flake8-async
    "PT",         # flake8-pytest-style
    "RET",        # flake8-return
    "DTZ",        # flake8-datetimez
    "PERF",       # perflint
]
ignore = [
    "E501",       # line too long
    "B008",       # function call in default argument
    "D100", "D104", "D106", "D107",  # missing docstrings
    "D203", "D213",  # docstring formatting conflicts
    "ANN101", "ANN102", "ANN401",  # self/cls/Any annotations
    "S101",       # assert (used in tests)
]

[tool.ruff.lint.per-file-ignores]
"tests/**/*.py" = ["S101", "ARG", "ANN", "D", "PLR2004"]
"alembic/**/*.py" = ["D", "ANN"]

[tool.ruff.lint.isort]
known-first-party = ["app"]
section-order = ["future", "standard-library", "third-party", "first-party", "local-folder"]

[tool.ruff.lint.pydocstyle]
convention = "google"

[tool.ruff.lint.pylint]
max-args = 7
max-branches = 12
max-statements = 50

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
docstring-code-format = true

# ==================== MYPY ====================
[tool.mypy]
python_version = "3.12"
strict = true
warn_return_any = true
warn_unused_ignores = true
warn_redundant_casts = true
disallow_untyped_defs = true
disallow_incomplete_defs = true
check_untyped_defs = true
no_implicit_optional = true
plugins = [
    "pydantic.mypy",
    "sqlalchemy.ext.mypy.plugin",
]

[[tool.mypy.overrides]]
module = ["redis.*", "uvicorn.*"]
ignore_missing_imports = true

[[tool.mypy.overrides]]
module = "tests.*"
disallow_untyped_defs = false

# ==================== INTERROGATE ====================
[tool.interrogate]
ignore-init-method = true
ignore-init-module = true
ignore-magic = true
ignore-semiprivate = false
ignore-private = false
ignore-module = false
fail-under = 80
exclude = ["tests", "alembic"]
verbose = 1
color = true
```

---

## Приложение D: .env.example

```bash
# Application
APP_NAME=user-service
DEBUG=false

# Database (async)
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/dbname

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your-secret-key-minimum-32-characters-long
JWT_ALGORITHM=HS256
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=15
JWT_REFRESH_TOKEN_EXPIRE_DAYS=7

# Logging
LOG_LEVEL=INFO
```

---

## Приложение E: docker-compose.yml

```yaml
# docker/docker-compose.yml
version: "3.8"

services:
  app:
    build:
      context: ..
      dockerfile: docker/Dockerfile
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql+asyncpg://postgres:postgres@db:5432/app
      - REDIS_URL=redis://redis:6379
      - JWT_SECRET=dev-secret-key-minimum-32-characters
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

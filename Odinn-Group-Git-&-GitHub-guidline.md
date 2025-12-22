# Стандарт работы с Git и GitHub

> Правила ведения репозиториев, ветвления, коммитов и релизов

**Версия:** 1.0  
**Дата:** Декабрь 2024

---

## Содержание

1. [Философия](#1-философия)
2. [Стратегия ветвления](#2-стратегия-ветвления)
3. [Именование веток](#3-именование-веток)
4. [Коммиты](#4-коммиты)
5. [Merge Requests](#5-merge-requests)
6. [Релизный процесс](#6-релизный-процесс)
7. [Hotfix-процесс](#7-hotfix-процесс)
8. [Работа с AI-инструментами](#8-работа-с-ai-инструментами)
9. [Защита веток](#9-защита-веток)
10. [Чек-листы](#10-чек-листы)

---

## 1. Философия

### 1.1. Принципы

- **Чистая история main** — каждый коммит в main осмысленный и атомарный
- **Короткоживущие ветки** — feature branch живёт максимум 5-7 дней
- **Частые интеграции** — мержим в main как можно раньше
- **Автоматизация** — CI/CD проверяет всё, что можно проверить
- **Равенство инструментов** — неважно, написан код вручную или с помощью AI

### 1.2. Что мы хотим достичь

| Цель | Как достигаем |
|------|---------------|
| Стабильный production | Защищённый main, обязательные проверки |
| Чистая история | Squash merge, conventional commits |
| Быстрый delivery | Короткие ветки, частые релизы |
| Качество кода | Code review, автоматические проверки |
| Комфорт всех разработчиков | Единые правила для всех инструментов |

---

## 2. Стратегия ветвления

### 2.1. Обзор

Используем **Simplified GitFlow** — облегчённую версию GitFlow без долгоживущей ветки develop:

```
main (production)
│
├─── feature/* ──────┐
├─── fix/* ──────────┼──► Merge Request ──► main
├─── refactor/* ─────┘
│
├─── release/X.Y.0 ──────► стабилизация ──► tag vX.Y.0 ──► merge в main
│    └─── fix/* (только баги релиза)
│
└─── hotfix/* ──────► срочный фикс ──► tag vX.Y.Z ──► merge в main
```

### 2.2. Типы веток

#### main

Основная ветка с production-кодом.

- **Защищена** — прямые коммиты запрещены
- **Всегда deployable** — любой коммит можно задеплоить
- **Источник истины** — все ветки создаются от main

#### feature/* , fix/* , refactor/* , docs/* , chore/*

Рабочие ветки разработчиков.

- **Создаются от main** — всегда от актуального состояния
- **Короткоживущие** — максимум 5-7 дней
- **Один человек** — ветка принадлежит одному разработчику
- **Удаляются после merge** — автоматически

#### release/*

Ветка подготовки релиза.

- **Создаётся от main** — когда набрался scope релиза
- **Только фиксы** — новые фичи запрещены (feature freeze)
- **Живёт до релиза** — обычно 1-5 дней
- **Мержится в main** — с созданием тега

#### hotfix/*

Срочное исправление production.

- **Создаётся от main** — от текущего production
- **Минимальные изменения** — только критический фикс
- **Ускоренный review** — но всё равно обязателен
- **Мержится в main И release** — если release существует

### 2.3. Жизненный цикл feature-ветки

```
┌─────────────────────────────────────────────────────────────────────┐
│  1. CREATE                                                          │
│     git checkout main                                               │
│     git pull origin main                                            │
│     git checkout -b feature/PROJ-123-user-authentication            │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  2. DEVELOP                                                         │
│     # Работа над задачей                                            │
│     # Любое количество коммитов                                     │
│     # Рекомендуется: осмысленные промежуточные коммиты              │
│     git commit -m "feat(auth): add JWT token generation"            │
│     git commit -m "feat(auth): add login endpoint"                  │
│     git commit -m "test(auth): add unit tests for auth service"     │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  3. SYNC (перед созданием MR)                                       │
│     git fetch origin                                                │
│     git rebase origin/main                                          │
│     # Решить конфликты если есть                                    │
│     git push --force-with-lease                                     │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  4. MERGE REQUEST                                                   │
│     # Создать MR в GitHub/GitLab                                    │
│     # Заполнить описание по шаблону                                 │
│     # Назначить ревьюверов                                          │
│     # Дождаться прохождения CI                                      │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  5. REVIEW & MERGE                                                  │
│     # Code review                                                   │
│     # Исправления по замечаниям                                     │
│     # SQUASH MERGE в main                                           │
│     # Ветка удаляется автоматически                                 │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3. Именование веток

### 3.1. Формат

```
<type>/<task-id>-<short-description>
```

| Компонент | Описание | Пример |
|-----------|----------|--------|
| `type` | Тип изменения | `feature`, `fix`, `refactor` |
| `task-id` | ID задачи в трекере | `PROJ-123`, `#456` |
| `short-description` | Краткое описание (kebab-case) | `user-authentication` |

### 3.2. Типы веток

| Тип | Когда использовать | Пример |
|-----|-------------------|--------|
| `feature/` | Новая функциональность | `feature/PROJ-123-oauth-google` |
| `fix/` | Исправление бага | `fix/PROJ-124-login-redirect` |
| `refactor/` | Рефакторинг без изменения поведения | `refactor/PROJ-125-extract-auth-service` |
| `docs/` | Только документация | `docs/PROJ-126-api-documentation` |
| `chore/` | Инфраструктура, зависимости, CI | `chore/PROJ-127-upgrade-node` |
| `release/` | Подготовка релиза | `release/1.2.0` |
| `hotfix/` | Срочный фикс production | `hotfix/PROJ-128-critical-auth-bypass` |

### 3.3. Правила

```
✓ feature/PROJ-123-user-auth           # Хорошо
✓ fix/PROJ-124-null-pointer            # Хорошо  
✓ feature/123-short-name               # Допустимо (без префикса проекта)

✗ feature/UserAuthentication           # Плохо: PascalCase
✗ PROJ-123-user-auth                   # Плохо: нет типа
✗ feature/user-auth                    # Плохо: нет task-id
✗ feature/PROJ-123                     # Плохо: нет описания
✗ feature/PROJ-123-implement-user-authentication-with-jwt-tokens-and-refresh-mechanism
                                       # Плохо: слишком длинное
```

### 3.4. Максимальная длина

- Имя ветки: **не более 50 символов**
- Описание: **не более 30 символов** (3-5 слов)

---

## 4. Коммиты

### 4.1. Conventional Commits

Используем стандарт [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### 4.2. Типы коммитов

| Тип | Описание | Влияние на версию |
|-----|----------|-------------------|
| `feat` | Новая функциональность | MINOR (1.X.0) |
| `fix` | Исправление бага | PATCH (1.0.X) |
| `docs` | Только документация | — |
| `style` | Форматирование, без изменения логики | — |
| `refactor` | Рефакторинг без изменения поведения | — |
| `test` | Добавление или изменение тестов | — |
| `chore` | Изменения в сборке, CI, зависимостях | — |
| `perf` | Улучшение производительности | PATCH |
| `revert` | Откат предыдущего коммита | — |

**Breaking Changes:**

```
feat(api)!: change authentication endpoint

BREAKING CHANGE: /auth/login now requires email instead of username
```

Восклицательный знак `!` или футер `BREAKING CHANGE:` указывает на несовместимые изменения (MAJOR версия).

### 4.3. Scope (область)

Scope указывает на модуль или компонент:

```
feat(auth): add JWT refresh token rotation
fix(users): handle duplicate email error
refactor(orders): extract pricing calculation
test(payments): add integration tests
chore(deps): upgrade fastify to 4.25.0
```

Допустимые scopes определяются для каждого проекта, например:
- `auth`, `users`, `orders`, `payments` — бизнес-модули
- `api`, `db`, `cache` — инфраструктура
- `deps`, `ci`, `docker` — DevOps

### 4.4. Описание (description)

- **Императив** — "add feature", не "added feature"
- **Lowercase** — начинается с маленькой буквы
- **Без точки** — в конце точка не ставится
- **До 50 символов** — кратко и ясно

```
✓ feat(auth): add password reset functionality
✓ fix(api): handle null response from payment gateway

✗ feat(auth): Added password reset functionality.   # Плохо: past tense, точка
✗ fix(api): Fix                                     # Плохо: неинформативно
✗ feat(auth): Add password reset functionality with email verification and token expiration
                                                    # Плохо: слишком длинно
```

### 4.5. Body (тело)

Опционально, для сложных изменений:

```
fix(orders): prevent negative quantities in cart

The cart was allowing negative quantities when users
rapidly clicked the decrease button. Added validation
on both frontend and backend.

Closes #234
```

### 4.6. Footer (футер)

```
feat(api): add bulk user import endpoint

Refs: PROJ-567
Co-authored-by: Name <email@example.com>
Reviewed-by: Name <email@example.com>
```

### 4.7. Примеры хороших коммитов

```
feat(auth): implement OAuth2 Google authentication

fix(users): return 404 instead of 500 for missing user

refactor(orders): extract discount calculation to separate service

test(payments): add e2e tests for refund flow

docs(api): update authentication section in OpenAPI spec

chore(deps): upgrade typescript to 5.3.0

perf(search): add database index for email lookups

revert: feat(notifications): add push notifications

This reverts commit abc1234 due to iOS compatibility issues.
```

### 4.8. Автоматизация (commitlint)

```yaml
# .commitlintrc.yml
extends:
  - '@commitlint/config-conventional'
rules:
  type-enum:
    - 2
    - always
    - [feat, fix, docs, style, refactor, test, chore, perf, revert]
  scope-enum:
    - 2
    - always
    - [auth, users, orders, payments, api, db, cache, deps, ci, docker]
  subject-max-length:
    - 2
    - always
    - 50
  body-max-line-length:
    - 2
    - always
    - 72
```

---

## 5. Merge Requests

### 5.1. Требования к MR

| Требование | Обязательность | Описание |
|------------|----------------|----------|
| CI Pipeline | ✅ Обязательно | Все проверки должны пройти |
| Code Review | ✅ Обязательно | Минимум 1 approve (2 для критичного кода) |
| Up-to-date | ✅ Обязательно | Ветка синхронизирована с main |
| Описание | ✅ Обязательно | Заполнено по шаблону |
| Linked Task | ✅ Обязательно | Привязана задача из трекера |
| Tests | ✅ Обязательно | Покрытие не уменьшилось |
| Self-review | 🔶 Рекомендуется | Автор проверил свой код |

### 5.2. Шаблон описания MR

```markdown
## Описание

[Краткое описание что делает этот MR]

## Тип изменения

- [ ] ✨ Новая функциональность (feature)
- [ ] 🐛 Исправление бага (fix)
- [ ] ♻️ Рефакторинг (refactor)
- [ ] 📝 Документация (docs)
- [ ] 🔧 Инфраструктура (chore)

## Связанные задачи

- Closes #123
- Refs #456

## Изменения

- Добавлен endpoint POST /api/v1/users
- Реализована валидация email
- Добавлены unit-тесты

## Скриншоты (если применимо)

[Скриншоты UI изменений]

## Чек-лист

- [ ] Код соответствует стандартам проекта
- [ ] Добавлены/обновлены тесты
- [ ] Документация обновлена
- [ ] Self-review выполнен
- [ ] Нет console.log / print / debug кода

## Как тестировать

1. Перейти на /login
2. Ввести email и пароль
3. Убедиться, что редирект работает
```

### 5.3. Стратегия merge

**Всегда используем Squash Merge:**

```
# В feature-ветке может быть много коммитов:
abc1234 feat(auth): initial implementation
def5678 fix typo
ghi9012 wip
jkl3456 fix tests
mno7890 address review comments

# После squash merge в main — один коммит:
xyz9999 feat(auth): implement JWT authentication (#123)
```

**Почему squash:**
- Чистая история в main
- Один коммит = один MR = одна задача
- Упрощает откат (revert одного коммита)
- Нивелирует разницу между стилями работы (AI vs manual)

**Сообщение squash-коммита:**

```
<type>(<scope>): <description> (#<mr-number>)

[optional: краткое описание из MR]

Co-authored-by: ...
```

### 5.4. Code Review Guidelines

#### Для автора MR:

1. **Self-review** — пройдись по своему коду перед запросом review
2. **Маленькие MR** — до 400 строк изменений, идеально до 200
3. **Контекст** — объясни что и зачем в описании
4. **Тесты** — покажи что код работает
5. **Реагируй быстро** — отвечай на комментарии в тот же день

#### Для ревьювера:

1. **Своевременность** — начни review в течение 4 часов (рабочего времени)
2. **Конструктивность** — предлагай решения, не только критикуй
3. **Приоритеты** — отделяй blocking issues от suggestions
4. **Уважение** — комментируй код, не человека

```markdown
# Хорошие комментарии:

🔴 [Blocking] Здесь возможен SQL injection. Предлагаю использовать 
   параметризованный запрос: `query($1, [userId])`

🟡 [Suggestion] Можно упростить с помощью optional chaining:
   `user?.profile?.avatar`

🟢 [Nitpick] Опечатка в комментарии: "autentication" → "authentication"

💡 [Question] Почему выбран этот подход? Рассматривал ли альтернативу X?

# Плохие комментарии:

❌ "Это неправильно"
❌ "Почему так?"
❌ "Переделай"
```

### 5.5. Правила approve

| Тип изменения | Требуется approves | Кто может approve |
|---------------|-------------------|-------------------|
| Feature | 1 | Любой разработчик |
| Критичный код (auth, payments) | 2 | Senior + любой |
| Инфраструктура (CI, Docker) | 1 | DevOps или Senior |
| Hotfix | 1 | Senior или Lead (ускоренный процесс) |

---

## 6. Релизный процесс

### 6.1. Версионирование (SemVer)

Используем [Semantic Versioning](https://semver.org/):

```
MAJOR.MINOR.PATCH

1.0.0 → 1.0.1 (patch: баг-фикс)
1.0.1 → 1.1.0 (minor: новая функциональность, обратно совместима)
1.1.0 → 2.0.0 (major: breaking changes)
```

**Pre-release версии:**

```
1.2.0-alpha.1   # Альфа-версия
1.2.0-beta.1    # Бета-версия  
1.2.0-rc.1      # Release candidate
1.2.0           # Финальный релиз
```

### 6.2. Релизный цикл

```
┌─────────────────────────────────────────────────────────────────────┐
│  DEVELOPMENT PHASE                                                  │
│                                                                     │
│  main ←── feature/* (обычная разработка)                            │
│                                                                     │
│  Критерий перехода: все запланированные фичи в main                 │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  RELEASE BRANCH CREATION                                            │
│                                                                     │
│  git checkout main                                                  │
│  git checkout -b release/1.2.0                                      │
│  # Обновить версию в package.json / pyproject.toml                  │
│  git commit -m "chore(release): bump version to 1.2.0"              │
│                                                                     │
│  ⚠️  FEATURE FREEZE: новые фичи в main, не в release                │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  STABILIZATION PHASE                                                │
│                                                                     │
│  release/1.2.0 ←── fix/* (только баг-фиксы)                         │
│                                                                     │
│  Параллельно: main ←── feature/* (следующий релиз)                  │
│                                                                     │
│  Длительность: 1-5 дней (зависит от сложности)                      │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  CODE FREEZE & FINAL TESTING                                        │
│                                                                     │
│  ⚠️  CODE FREEZE: никаких изменений кроме критичных                 │
│                                                                     │
│  • Регрессионное тестирование                                       │
│  • Smoke tests на staging                                           │
│  • Финальный review                                                 │
│                                                                     │
│  Длительность: 1-2 дня                                              │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  RELEASE                                                            │
│                                                                     │
│  1. Merge release/1.2.0 → main                                      │
│  2. Создать тег: git tag -a v1.2.0 -m "Release 1.2.0"               │
│  3. Push: git push origin main --tags                               │
│  4. CI/CD автоматически деплоит в production                        │
│  5. Создать GitHub Release с changelog                              │
│  6. Удалить ветку release/1.2.0                                     │
│                                                                     │
│  ⚠️  Если фиксы из release нужны в main — cherry-pick               │
└─────────────────────────────────────────────────────────────────────┘
```

### 6.3. Changelog

Ведём CHANGELOG.md по формату [Keep a Changelog](https://keepachangelog.com/):

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- OAuth2 Google authentication (#234)

### Fixed
- Login redirect loop on Safari (#245)

## [1.2.0] - 2024-12-15

### Added
- JWT refresh token rotation (#123)
- Password reset via email (#124)
- Rate limiting for auth endpoints (#125)

### Changed
- Improved error messages for validation (#130)

### Fixed
- Memory leak in WebSocket connections (#128)
- Incorrect timezone in user profiles (#129)

### Security
- Updated dependencies to fix CVE-2024-1234 (#131)

## [1.1.0] - 2024-11-01
...
```

### 6.4. Автоматизация релизов

Рекомендуется использовать инструменты:

- **semantic-release** — автоматическое определение версии по коммитам
- **release-please** — Google's release automation
- **standard-version** — генерация changelog и версии

---

## 7. Hotfix-процесс

### 7.1. Когда нужен hotfix

- 🔴 **Критичный баг в production** — система недоступна, data loss, security breach
- 🔴 **Блокер для пользователей** — основной flow не работает
- 🟡 **Серьёзный баг** — важная функция сломана (можно подождать до следующего релиза если не критично)

### 7.2. Процесс

```
┌─────────────────────────────────────────────────────────────────────┐
│  1. ASSESS                                                          │
│                                                                     │
│  • Определить критичность                                           │
│  • Уведомить команду (Slack/Teams)                                  │
│  • Назначить ответственного                                         │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  2. CREATE HOTFIX BRANCH                                            │
│                                                                     │
│  git checkout main                                                  │
│  git pull origin main                                               │
│  git checkout -b hotfix/PROJ-999-critical-auth-bypass               │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  3. FIX & TEST                                                      │
│                                                                     │
│  • Минимальные изменения — только фикс                              │
│  • Добавить тест, воспроизводящий баг                               │
│  • Локальное тестирование                                           │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  4. EXPEDITED REVIEW                                                │
│                                                                     │
│  • MR с пометкой 🔴 HOTFIX                                          │
│  • Ускоренный review (Senior/Lead)                                  │
│  • CI должен пройти (но можно параллельно с review)                 │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  5. MERGE & RELEASE                                                 │
│                                                                     │
│  • Squash merge в main                                              │
│  • Создать тег с patch-версией: v1.2.1                              │
│  • Deploy в production                                              │
│  • Если есть release/* — cherry-pick туда                           │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  6. POST-MORTEM                                                     │
│                                                                     │
│  • Обновить CHANGELOG                                               │
│  • Документировать в incident log                                   │
│  • Провести разбор (для серьёзных инцидентов)                       │
└─────────────────────────────────────────────────────────────────────┘
```

### 7.3. Сроки для hotfix

| Критичность | Время на фикс | Время на review |
|-------------|---------------|-----------------|
| 🔴 Critical (система лежит) | До 2 часов | 30 минут |
| 🟠 High (major feature сломана) | До 4 часов | 1 час |
| 🟡 Medium (workaround есть) | До 1 дня | 2 часа |

---

## 8. Работа с AI-инструментами

### 8.1. Поддерживаемые инструменты

Стандарт не ограничивает выбор инструментов разработки. Допустимо использовать:

- **Традиционная разработка** — IDE (VS Code, IntelliJ, etc.)
- **AI-ассистенты в IDE** — GitHub Copilot, Cursor, Codeium
- **AI-агенты** — Claude Code, Aider, Replit Agent
- **Облачные IDE** — Replit, Gitpod, GitHub Codespaces

### 8.2. Правила для всех инструментов

Независимо от используемого инструмента:

| Правило | Применимость |
|---------|--------------|
| Squash merge в main | Все (нивелирует разницу в стилях коммитов) |
| Итоговый коммит по Conventional Commits | Все |
| CI должен пройти | Все |
| Code review обязателен | Все |
| Тесты должны быть | Все |

### 8.3. Рекомендации для AI-разработки

#### Структура работы

```
1. Создать feature-ветку (как обычно)
2. Работать с AI-агентом в этой ветке
   - AI может создавать много коммитов — это нормально
   - Промежуточные коммиты не обязаны следовать conventional commits
3. Перед MR:
   - Проверить сгенерированный код
   - Убедиться, что тесты проходят
   - Rebase на main
4. При squash merge — написать правильное сообщение
```

#### Что проверять в AI-сгенерированном коде

```markdown
## Чек-лист review AI-кода

### Безопасность
- [ ] Нет hardcoded secrets
- [ ] SQL-запросы параметризованы
- [ ] Входные данные валидируются
- [ ] Нет очевидных уязвимостей

### Качество
- [ ] Код соответствует архитектуре проекта
- [ ] Нет дублирования существующего кода
- [ ] Используются существующие утилиты/хелперы
- [ ] Нет избыточной сложности

### Зависимости
- [ ] Не добавлены лишние зависимости
- [ ] Новые зависимости проверены (актуальность, лицензия, безопасность)

### Тесты
- [ ] Тесты реально проверяют логику (не просто "для галочки")
- [ ] Покрыты edge cases

### Документация
- [ ] Публичный API задокументирован
- [ ] Сложная логика имеет комментарии
```

### 8.4. Атрибуция AI-сгенерированного кода

Рекомендуется (не обязательно) указывать использование AI в футере коммита:

```
feat(auth): implement password strength validation

Added password validation with configurable rules:
- Minimum length
- Required character types
- Common password check

AI-assisted: Claude Code
Reviewed-by: developer@example.com
```

### 8.5. Конфликты стилей

**Проблема:** AI и разные разработчики могут использовать разные стили.

**Решение:** 
- Форматирование автоматизировано (Prettier, Ruff, Spotless)
- Pre-commit hooks приводят код к единому стилю
- CI проверяет форматирование
- При squash merge стиль промежуточных коммитов не важен

---

## 9. Защита веток

### 9.1. Настройки для main

```yaml
# GitHub Branch Protection Rules

branches:
  main:
    protection:
      required_pull_request_reviews:
        required_approving_review_count: 1
        dismiss_stale_reviews: true
        require_code_owner_reviews: true  # для критичных путей

      required_status_checks:
        strict: true  # требует актуальности с main
        contexts:
          - lint
          - test
          - build
          - security-scan

      required_linear_history: true  # только squash/rebase
      
      allow_force_pushes: false
      allow_deletions: false
      
      restrictions:
        users: []
        teams: [maintainers]  # кто может merge
```

### 9.2. CODEOWNERS

```
# .github/CODEOWNERS

# Глобальные владельцы (review на все изменения)
* @team-leads

# Критичный код — требуется review от security team
/src/modules/auth/     @security-team @team-leads
/src/modules/payments/ @security-team @team-leads

# Инфраструктура
/.github/              @devops-team
/docker/               @devops-team
Dockerfile             @devops-team

# Документация
/docs/                 @tech-writers @team-leads
*.md                   @tech-writers
```

### 9.3. Права доступа

| Роль | Права |
|------|-------|
| Developer | Push в feature/*, создание MR |
| Senior Developer | + Approve MR, merge в main |
| Team Lead | + Merge в release/*, создание hotfix |
| Maintainer | + Управление настройками репозитория |

---

## 10. Чек-листы

### 10.1. Перед созданием ветки

- [ ] Задача есть в трекере и назначена на меня
- [ ] Понятен scope задачи
- [ ] Локальный main актуален (`git pull origin main`)
- [ ] Имя ветки соответствует формату

### 10.2. Перед созданием MR

- [ ] Код работает локально
- [ ] Тесты проходят (`npm test` / `pytest`)
- [ ] Линтер не ругается (`npm run lint` / `ruff check`)
- [ ] Ветка синхронизирована с main (`git rebase origin/main`)
- [ ] Self-review выполнен
- [ ] Описание MR заполнено по шаблону
- [ ] Задача привязана к MR

### 10.3. Code Review

- [ ] CI pipeline прошёл
- [ ] Код соответствует архитектуре
- [ ] Нет очевидных багов и security issues
- [ ] Тесты адекватные (не для галочки)
- [ ] Нет закомментированного кода
- [ ] Нет console.log / print / debug

### 10.4. Перед релизом

- [ ] Все запланированные MR смержены
- [ ] Release branch создан
- [ ] Версия обновлена (package.json / pyproject.toml)
- [ ] CHANGELOG обновлён
- [ ] Feature freeze объявлен команде
- [ ] Regression тестирование пройдено
- [ ] Staging протестирован

### 10.5. Hotfix

- [ ] Критичность подтверждена
- [ ] Команда уведомлена
- [ ] Ветка создана от main
- [ ] Изменения минимальны
- [ ] Тест на баг добавлен
- [ ] Ускоренный review пройден
- [ ] После деплоя проблема решена
- [ ] Cherry-pick в release (если нужно)
- [ ] CHANGELOG обновлён

---

## Приложение A: Настройка Git

### Глобальная конфигурация

```bash
# Идентификация
git config --global user.name "Your Name"
git config --global user.email "your.email@company.com"

# Настройки по умолчанию
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global fetch.prune true
git config --global diff.colorMoved zebra

# Полезные алиасы
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --decorate"
git config --global alias.sync "!git fetch origin && git rebase origin/main"
```

### Шаблон коммита

```bash
# Создать файл ~/.gitmessage
# feat(scope): description
#
# [body]
#
# [footer]
# Closes #123
# Co-authored-by: Name <email>

git config --global commit.template ~/.gitmessage
```

---

## Приложение B: Полезные команды

```bash
# === Ежедневная работа ===

# Начать новую задачу
git checkout main
git pull origin main
git checkout -b feature/PROJ-123-description

# Синхронизация с main (перед MR)
git fetch origin
git rebase origin/main

# Push с перезаписью (после rebase)
git push --force-with-lease

# === Исправление ошибок ===

# Изменить последний коммит
git commit --amend

# Отменить последний коммит (сохранив изменения)
git reset --soft HEAD~1

# Отменить изменения в файле
git checkout -- filename

# === Работа с ветками ===

# Удалить локальные ветки, удалённые на сервере
git fetch --prune
git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -d

# Список веток, смерженных в main
git branch --merged main

# === История ===

# Красивый лог
git log --oneline --graph --decorate -20

# Кто менял файл
git log --follow -p -- filename

# Найти коммит по сообщению
git log --grep="keyword"

# === Релизы ===

# Создать тег
git tag -a v1.2.0 -m "Release 1.2.0"
git push origin v1.2.0

# Список тегов
git tag -l "v1.*"
```

---

## Приложение C: GitHub Actions для проверки

```yaml
# .github/workflows/pr-checks.yml
name: PR Checks

on:
  pull_request:
    branches: [main]

jobs:
  commitlint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: wagoid/commitlint-github-action@v5

  branch-name:
    runs-on: ubuntu-latest
    steps:
      - name: Check branch name
        run: |
          BRANCH_NAME="${{ github.head_ref }}"
          PATTERN="^(feature|fix|refactor|docs|chore|hotfix|release)/[A-Z]+-[0-9]+-[a-z0-9-]+$|^(release|hotfix)/[0-9]+\.[0-9]+\.[0-9]+.*$"
          
          if [[ ! "$BRANCH_NAME" =~ $PATTERN ]]; then
            echo "❌ Branch name '$BRANCH_NAME' doesn't match pattern"
            echo "Expected: <type>/<TASK-ID>-<description>"
            echo "Example: feature/PROJ-123-user-authentication"
            exit 1
          fi
          
          echo "✅ Branch name is valid"

  pr-title:
    runs-on: ubuntu-latest
    steps:
      - name: Check PR title
        run: |
          TITLE="${{ github.event.pull_request.title }}"
          PATTERN="^(feat|fix|docs|style|refactor|test|chore|perf|revert)(\(.+\))?: .{1,50}$"
          
          if [[ ! "$TITLE" =~ $PATTERN ]]; then
            echo "❌ PR title doesn't follow Conventional Commits"
            echo "Expected: <type>(scope): description"
            echo "Example: feat(auth): add JWT authentication"
            exit 1
          fi
          
          echo "✅ PR title is valid"
```

---

## Changelog документа

### v1.0.0 (Декабрь 2024)

- Начальная версия стандарта
- Определена стратегия ветвления (Simplified GitFlow)
- Стандартизированы commit messages (Conventional Commits)
- Описан релизный процесс и hotfix-процедура
- Добавлены рекомендации для AI-инструментов

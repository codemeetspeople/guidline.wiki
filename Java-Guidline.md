# Стандарт архитектуры Java Web-сервисов

> Требования к архитектуре, структуре и качеству кода для Java-сервисов

**Версия:** 1.0  
**Дата:** Декабрь 2024  
**Статус:** Дополнение к основному архитектурному стандарту

---

## 1. Область применения

Данный стандарт применяется к Java-сервисам и дополняет универсальный [Архитектурный стандарт разработки сервисов](https://github.com/codemeetspeople/guidline/wiki/Odinn-Group-Development-Guidlines). Все принципы базового стандарта обязательны; здесь описана специфика реализации на Java.

### 1.1. Когда использовать Java

| Рекомендуется | Не рекомендуется |
|---------------|------------------|
| Высоконагруженные сервисы (1000+ RPS) | MVP и прототипы |
| Сложная бизнес-логика, DDD | Простые CRUD-сервисы |
| Интеграция с enterprise-системами | Serverless / FaaS |
| Долгосрочные проекты (5+ лет) | Маленькие команды без Java-экспертизы |
| Команда с опытом Java/Spring | Data Science / ML пайплайны |

---

## 2. Технологический стек

### 2.1. Обязательные технологии

| Компонент | Технология | Версия | Обоснование |
|-----------|------------|--------|-------------|
| Язык | **Java** | 21 LTS | Virtual Threads, Pattern Matching, Records |
| Фреймворк | **Spring Boot** | 3.2+ | Зрелость, экосистема, автоконфигурация |
| Web | **Spring WebMVC** или **WebFlux** | — | WebMVC для Virtual Threads, WebFlux для reactive |
| ORM | **Spring Data JPA + Hibernate** | 6.x | Стандарт де-факто |
| Миграции | **Flyway** | 10.x | Простота, Spring Boot интеграция |
| Валидация | **Jakarta Validation (Bean Validation)** | 3.0 | Стандарт, интеграция со Spring |
| СУБД | **PostgreSQL** | 15+ | Согласно базовому стандарту |
| Кэш | **Redis (Lettuce)** | 7+ | Согласно базовому стандарту |
| Сборка | **Gradle (Kotlin DSL)** или **Maven** | 8.x / 3.9+ | Gradle предпочтителен |
| Тестирование | **JUnit 5 + Mockito + Testcontainers** | — | Стандарт для Java |
| Логирование | **SLF4J + Logback** | — | Встроено в Spring Boot |
| Метрики | **Micrometer + Prometheus** | — | Spring Boot Actuator |

### 2.2. Дополнительные библиотеки

| Библиотека | Назначение |
|------------|------------|
| **Lombok** | Сокращение boilerplate (опционально, предпочтительны records) |
| **MapStruct** | Маппинг между DTO и Entity |
| **springdoc-openapi** | Генерация OpenAPI документации |
| **jjwt** | Работа с JWT токенами |
| **Argon2-jvm** | Хэширование паролей |
| **Testcontainers** | Интеграционные тесты с реальной БД |

### 2.3. Версия Java и важные фичи

```java
// Records — вместо Lombok @Data для DTO
public record UserResponse(
    String id,
    String email,
    String name,
    Instant createdAt
) {}

// Pattern Matching — вместо instanceof + cast
if (obj instanceof User user) {
    processUser(user);
}

// Virtual Threads — простая высоконагруженность (Spring Boot 3.2+)
spring.threads.virtual.enabled=true

// Sealed Classes — ограниченная иерархия
public sealed interface PaymentResult 
    permits PaymentSuccess, PaymentFailure {}
```

---

## 3. Структура проекта

```
service-name/
├── src/
│   ├── main/
│   │   ├── java/com/company/servicename/
│   │   │   ├── Application.java              # Точка входа
│   │   │   ├── config/                       # Конфигурация
│   │   │   │   ├── SecurityConfig.java
│   │   │   │   ├── JpaConfig.java
│   │   │   │   └── RedisConfig.java
│   │   │   │
│   │   │   ├── module/                       # Бизнес-модули
│   │   │   │   ├── auth/
│   │   │   │   │   ├── AuthController.java
│   │   │   │   │   ├── AuthService.java
│   │   │   │   │   └── dto/
│   │   │   │   │       ├── LoginRequest.java
│   │   │   │   │       └── TokenResponse.java
│   │   │   │   │
│   │   │   │   └── user/
│   │   │   │       ├── UserController.java
│   │   │   │       ├── UserService.java
│   │   │   │       ├── UserRepository.java
│   │   │   │       ├── User.java             # Entity
│   │   │   │       └── dto/
│   │   │   │           ├── UserResponse.java
│   │   │   │           └── CreateUserRequest.java
│   │   │   │
│   │   │   ├── common/
│   │   │   │   ├── exception/
│   │   │   │   │   ├── ApiException.java
│   │   │   │   │   ├── NotFoundException.java
│   │   │   │   │   └── GlobalExceptionHandler.java
│   │   │   │   ├── security/
│   │   │   │   └── util/
│   │   │   │
│   │   │   └── health/
│   │   │       └── HealthController.java
│   │   │
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       ├── application-prod.yml
│   │       └── db/migration/                 # Flyway
│   │           ├── V1__create_users.sql
│   │           └── V2__add_user_role.sql
│   │
│   └── test/
│       └── java/com/company/servicename/
│           ├── module/
│           │   ├── auth/
│           │   │   └── AuthServiceTest.java
│           │   └── user/
│           │       ├── UserServiceTest.java
│           │       └── UserControllerIntegrationTest.java
│           ├── TestApplication.java
│           └── IntegrationTestBase.java
│
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── docs/
├── build.gradle.kts                          # или pom.xml
└── README.md
```

---

## 4. Примеры реализации

### 4.1. Entity

```java
// src/main/java/com/company/servicename/module/user/User.java
package com.company.servicename.module.user;

import jakarta.persistence.*;
import java.time.Instant;
import java.util.UUID;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(name = "password_hash", nullable = false)
    private String passwordHash;

    private String name;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    @Column(name = "updated_at", nullable = false)
    private Instant updatedAt;

    @PrePersist
    protected void onCreate() {
        createdAt = updatedAt = Instant.now();
    }

    @PreUpdate
    protected void onUpdate() {
        updatedAt = Instant.now();
    }

    // Getters and setters (или Lombok @Getter @Setter)
}
```

### 4.2. DTO (Records)

```java
// src/main/java/com/company/servicename/module/user/dto/UserResponse.java
package com.company.servicename.module.user.dto;

import java.time.Instant;

public record UserResponse(
    String id,
    String email,
    String name,
    Instant createdAt
) {
    public static UserResponse from(User user) {
        return new UserResponse(
            user.getId().toString(),
            user.getEmail(),
            user.getName(),
            user.getCreatedAt()
        );
    }
}
```

```java
// src/main/java/com/company/servicename/module/user/dto/CreateUserRequest.java
package com.company.servicename.module.user.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public record CreateUserRequest(
    @NotBlank @Email 
    String email,
    
    @NotBlank @Size(min = 8, max = 100) 
    String password,
    
    String name
) {}
```

### 4.3. Repository

```java
// src/main/java/com/company/servicename/module/user/UserRepository.java
package com.company.servicename.module.user;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;
import java.util.Optional;
import java.util.UUID;

@Repository
public interface UserRepository extends JpaRepository<User, UUID> {
    
    Optional<User> findByEmail(String email);
    
    boolean existsByEmail(String email);
}
```

### 4.4. Service

```java
// src/main/java/com/company/servicename/module/user/UserService.java
package com.company.servicename.module.user;

import com.company.servicename.common.exception.ConflictException;
import com.company.servicename.common.exception.NotFoundException;
import com.company.servicename.module.user.dto.CreateUserRequest;
import com.company.servicename.module.user.dto.UserResponse;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Service
@Transactional(readOnly = true)
public class UserService {

    private static final Logger log = LoggerFactory.getLogger(UserService.class);
    
    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public UserService(UserRepository userRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    public UserResponse getById(UUID id) {
        return userRepository.findById(id)
            .map(UserResponse::from)
            .orElseThrow(() -> new NotFoundException("User not found"));
    }

    public UserResponse getByEmail(String email) {
        return userRepository.findByEmail(email)
            .map(UserResponse::from)
            .orElseThrow(() -> new NotFoundException("User not found"));
    }

    @Transactional
    public UserResponse create(CreateUserRequest request) {
        if (userRepository.existsByEmail(request.email())) {
            throw new ConflictException("Email already registered");
        }

        var user = new User();
        user.setEmail(request.email());
        user.setPasswordHash(passwordEncoder.encode(request.password()));
        user.setName(request.name());

        user = userRepository.save(user);
        log.info("User created: {}", user.getId());

        return UserResponse.from(user);
    }
}
```

### 4.5. Controller

```java
// src/main/java/com/company/servicename/module/user/UserController.java
package com.company.servicename.module.user;

import com.company.servicename.module.user.dto.CreateUserRequest;
import com.company.servicename.module.user.dto.UserResponse;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;
import java.util.UUID;

@RestController
@RequestMapping("/api/v1/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public UserResponse getById(@PathVariable UUID id) {
        return userService.getById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public UserResponse create(@Valid @RequestBody CreateUserRequest request) {
        return userService.create(request);
    }
}
```

### 4.6. Exception Handling

```java
// src/main/java/com/company/servicename/common/exception/ApiException.java
package com.company.servicename.common.exception;

import org.springframework.http.HttpStatus;

public abstract class ApiException extends RuntimeException {
    
    private final HttpStatus status;
    private final String code;

    protected ApiException(String message, HttpStatus status, String code) {
        super(message);
        this.status = status;
        this.code = code;
    }

    public HttpStatus getStatus() { return status; }
    public String getCode() { return code; }
}

// NotFoundException.java
public class NotFoundException extends ApiException {
    public NotFoundException(String message) {
        super(message, HttpStatus.NOT_FOUND, "NOT_FOUND");
    }
}

// ConflictException.java
public class ConflictException extends ApiException {
    public ConflictException(String message) {
        super(message, HttpStatus.CONFLICT, "CONFLICT");
    }
}

// UnauthorizedException.java
public class UnauthorizedException extends ApiException {
    public UnauthorizedException(String message) {
        super(message, HttpStatus.UNAUTHORIZED, "UNAUTHORIZED");
    }
}
```

```java
// src/main/java/com/company/servicename/common/exception/GlobalExceptionHandler.java
package com.company.servicename.common.exception;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import java.util.List;

@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    public record ErrorResponse(String code, String message, List<FieldError> details) {}
    public record FieldError(String field, String message) {}

    @ExceptionHandler(ApiException.class)
    public ResponseEntity<ErrorResponse> handleApiException(ApiException ex) {
        var response = new ErrorResponse(ex.getCode(), ex.getMessage(), null);
        return ResponseEntity.status(ex.getStatus()).body(response);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        var details = ex.getBindingResult().getFieldErrors().stream()
            .map(e -> new FieldError(e.getField(), e.getDefaultMessage()))
            .toList();
        
        var response = new ErrorResponse("VALIDATION_ERROR", "Validation failed", details);
        return ResponseEntity.badRequest().body(response);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleUnexpected(Exception ex) {
        log.error("Unexpected error", ex);
        var response = new ErrorResponse("INTERNAL_ERROR", "Internal server error", null);
        return ResponseEntity.internalServerError().body(response);
    }
}
```

### 4.7. Health Check

```java
// src/main/java/com/company/servicename/health/HealthController.java
package com.company.servicename.health;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import java.util.Map;

@RestController
@RequestMapping("/health")
public class HealthController {

    @GetMapping("/live")
    public Map<String, String> liveness() {
        return Map.of("status", "ok");
    }

    @GetMapping("/ready")
    public Map<String, String> readiness() {
        // Spring Boot Actuator автоматически проверяет БД и Redis
        return Map.of("status", "ok");
    }
}
```

---

## 5. Конфигурация

### 5.1. application.yml

```yaml
# src/main/resources/application.yml
spring:
  application:
    name: service-name
  
  threads:
    virtual:
      enabled: true  # Virtual Threads (Java 21+)
  
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:app}
    username: ${DB_USER:postgres}
    password: ${DB_PASSWORD:postgres}
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
      connection-timeout: 30000
  
  jpa:
    hibernate:
      ddl-auto: validate  # Миграции через Flyway
    open-in-view: false   # Отключаем антипаттерн
    properties:
      hibernate:
        format_sql: true
        jdbc:
          time_zone: UTC
  
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
  
  flyway:
    enabled: true
    locations: classpath:db/migration

server:
  port: ${PORT:8080}
  shutdown: graceful

management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics
  endpoint:
    health:
      show-details: when_authorized

logging:
  pattern:
    console: '{"time":"%d{ISO8601}","level":"%level","logger":"%logger","msg":"%msg"}%n'
  level:
    root: INFO
    com.company.servicename: DEBUG
    org.hibernate.SQL: DEBUG

app:
  jwt:
    secret: ${JWT_SECRET}
    access-token-expiration: 15m
    refresh-token-expiration: 7d
```

### 5.2. build.gradle.kts

```kotlin
// build.gradle.kts
plugins {
    java
    id("org.springframework.boot") version "3.2.1"
    id("io.spring.dependency-management") version "1.1.4"
}

group = "com.company"
version = "1.0.0"

java {
    sourceCompatibility = JavaVersion.VERSION_21
}

repositories {
    mavenCentral()
}

dependencies {
    // Spring Boot
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    implementation("org.springframework.boot:spring-boot-starter-data-redis")
    implementation("org.springframework.boot:spring-boot-starter-validation")
    implementation("org.springframework.boot:spring-boot-starter-security")
    implementation("org.springframework.boot:spring-boot-starter-actuator")
    
    // Database
    runtimeOnly("org.postgresql:postgresql")
    implementation("org.flywaydb:flyway-core")
    
    // JWT
    implementation("io.jsonwebtoken:jjwt-api:0.12.3")
    runtimeOnly("io.jsonwebtoken:jjwt-impl:0.12.3")
    runtimeOnly("io.jsonwebtoken:jjwt-jackson:0.12.3")
    
    // Monitoring
    implementation("io.micrometer:micrometer-registry-prometheus")
    
    // OpenAPI
    implementation("org.springdoc:springdoc-openapi-starter-webmvc-ui:2.3.0")
    
    // Lombok (опционально)
    compileOnly("org.projectlombok:lombok")
    annotationProcessor("org.projectlombok:lombok")
    
    // Testing
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("org.springframework.security:spring-security-test")
    testImplementation("org.testcontainers:junit-jupiter")
    testImplementation("org.testcontainers:postgresql")
}

tasks.withType<Test> {
    useJUnitPlatform()
}
```

---

## 6. Тестирование

### 6.1. Unit Test

```java
// src/test/java/com/company/servicename/module/user/UserServiceTest.java
package com.company.servicename.module.user;

import com.company.servicename.common.exception.ConflictException;
import com.company.servicename.common.exception.NotFoundException;
import com.company.servicename.module.user.dto.CreateUserRequest;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.security.crypto.password.PasswordEncoder;
import java.util.Optional;
import java.util.UUID;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;
    
    @Mock
    private PasswordEncoder passwordEncoder;

    private UserService userService;

    @BeforeEach
    void setUp() {
        userService = new UserService(userRepository, passwordEncoder);
    }

    @Nested
    @DisplayName("getById")
    class GetById {

        @Test
        @DisplayName("should return user when found")
        void shouldReturnUserWhenFound() {
            // Arrange
            var userId = UUID.randomUUID();
            var user = createUser(userId, "test@example.com");
            when(userRepository.findById(userId)).thenReturn(Optional.of(user));

            // Act
            var result = userService.getById(userId);

            // Assert
            assertThat(result.id()).isEqualTo(userId.toString());
            assertThat(result.email()).isEqualTo("test@example.com");
        }

        @Test
        @DisplayName("should throw NotFoundException when user not found")
        void shouldThrowWhenNotFound() {
            // Arrange
            var userId = UUID.randomUUID();
            when(userRepository.findById(userId)).thenReturn(Optional.empty());

            // Act & Assert
            assertThatThrownBy(() -> userService.getById(userId))
                .isInstanceOf(NotFoundException.class)
                .hasMessage("User not found");
        }
    }

    @Nested
    @DisplayName("create")
    class Create {

        @Test
        @DisplayName("should create user successfully")
        void shouldCreateUser() {
            // Arrange
            var request = new CreateUserRequest("new@example.com", "password123", "John");
            when(userRepository.existsByEmail(request.email())).thenReturn(false);
            when(passwordEncoder.encode(request.password())).thenReturn("hashed");
            when(userRepository.save(any())).thenAnswer(inv -> {
                User user = inv.getArgument(0);
                user.setId(UUID.randomUUID());
                return user;
            });

            // Act
            var result = userService.create(request);

            // Assert
            assertThat(result.email()).isEqualTo("new@example.com");
            verify(userRepository).save(any(User.class));
        }

        @Test
        @DisplayName("should throw ConflictException when email exists")
        void shouldThrowWhenEmailExists() {
            // Arrange
            var request = new CreateUserRequest("existing@example.com", "password", "John");
            when(userRepository.existsByEmail(request.email())).thenReturn(true);

            // Act & Assert
            assertThatThrownBy(() -> userService.create(request))
                .isInstanceOf(ConflictException.class)
                .hasMessage("Email already registered");
            
            verify(userRepository, never()).save(any());
        }
    }

    private User createUser(UUID id, String email) {
        var user = new User();
        user.setId(id);
        user.setEmail(email);
        user.setName("Test User");
        return user;
    }
}
```

### 6.2. Integration Test

```java
// src/test/java/com/company/servicename/module/user/UserControllerIntegrationTest.java
package com.company.servicename.module.user;

import com.company.servicename.IntegrationTestBase;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

class UserControllerIntegrationTest extends IntegrationTestBase {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private UserRepository userRepository;

    @Test
    void shouldCreateUser() throws Exception {
        var request = """
            {
                "email": "new@example.com",
                "password": "SecurePass123",
                "name": "John Doe"
            }
            """;

        mockMvc.perform(post("/api/v1/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(request))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.email").value("new@example.com"))
            .andExpect(jsonPath("$.name").value("John Doe"))
            .andExpect(jsonPath("$.id").exists());
    }

    @Test
    void shouldReturnBadRequestForInvalidEmail() throws Exception {
        var request = """
            {
                "email": "not-an-email",
                "password": "password123"
            }
            """;

        mockMvc.perform(post("/api/v1/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(request))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.code").value("VALIDATION_ERROR"));
    }
}
```

### 6.3. Integration Test Base

```java
// src/test/java/com/company/servicename/IntegrationTestBase.java
package com.company.servicename;

import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.containers.GenericContainer;
import org.testcontainers.junit.jupiter.Testcontainers;

@SpringBootTest
@AutoConfigureMockMvc
@Testcontainers
public abstract class IntegrationTestBase {

    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine");
    
    static GenericContainer<?> redis = new GenericContainer<>("redis:7-alpine")
        .withExposedPorts(6379);

    static {
        postgres.start();
        redis.start();
    }

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
        registry.add("spring.data.redis.host", redis::getHost);
        registry.add("spring.data.redis.port", () -> redis.getMappedPort(6379));
    }
}
```

---

## 7. Качество кода

### 7.1. Checkstyle

```xml
<!-- checkstyle.xml -->
<?xml version="1.0"?>
<!DOCTYPE module PUBLIC
    "-//Checkstyle//DTD Checkstyle Configuration 1.3//EN"
    "https://checkstyle.org/dtds/configuration_1_3.dtd">

<module name="Checker">
    <module name="TreeWalker">
        <!-- Naming -->
        <module name="TypeName"/>
        <module name="MethodName"/>
        <module name="ParameterName"/>
        <module name="LocalVariableName"/>
        <module name="ConstantName"/>
        
        <!-- Complexity -->
        <module name="CyclomaticComplexity">
            <property name="max" value="10"/>
        </module>
        <module name="MethodLength">
            <property name="max" value="50"/>
        </module>
        <module name="ParameterNumber">
            <property name="max" value="5"/>
        </module>
        
        <!-- Code style -->
        <module name="NeedBraces"/>
        <module name="OneStatementPerLine"/>
    </module>
    
    <module name="FileLength">
        <property name="max" value="500"/>
    </module>
</module>
```

### 7.2. Spotless (форматирование)

```kotlin
// build.gradle.kts
plugins {
    id("com.diffplug.spotless") version "6.23.3"
}

spotless {
    java {
        googleJavaFormat()
        removeUnusedImports()
        trimTrailingWhitespace()
        endWithNewline()
    }
}
```

### 7.3. Метрики качества

| Метрика | Порог | Инструмент |
|---------|-------|------------|
| Test Coverage | ≥ 80% | JaCoCo |
| Cyclomatic Complexity | ≤ 10 | Checkstyle |
| Method Length | ≤ 50 lines | Checkstyle |
| File Length | ≤ 500 lines | Checkstyle |
| Parameters | ≤ 5 | Checkstyle |
| Duplication | ≤ 3% | SonarQube |

---

## 8. CI/CD

### 8.1. GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'
          cache: gradle
      
      - name: Grant execute permission for gradlew
        run: chmod +x gradlew
      
      - name: Check formatting
        run: ./gradlew spotlessCheck
      
      - name: Run Checkstyle
        run: ./gradlew checkstyleMain checkstyleTest
      
      - name: Build and Test
        run: ./gradlew build
      
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          files: build/reports/jacoco/test/jacocoTestReport.xml

  docker:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Docker image
        run: docker build -t service-name:${{ github.sha }} .
```

### 8.2. Dockerfile

```dockerfile
# docker/Dockerfile
FROM eclipse-temurin:21-jdk-alpine AS builder

WORKDIR /app
COPY gradle gradle
COPY gradlew build.gradle.kts settings.gradle.kts ./
COPY src src

RUN ./gradlew bootJar --no-daemon

# Production image
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

RUN addgroup -g 1000 app && adduser -u 1000 -G app -D app
USER app

COPY --from=builder /app/build/libs/*.jar app.jar

ENV JAVA_OPTS="-XX:+UseZGC -XX:+ZGenerational -Xmx512m"

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s \
    CMD wget -q --spider http://localhost:8080/health/live || exit 1

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

---

## 9. Чек-лист соответствия

- [ ] Java 21 LTS, Spring Boot 3.2+
- [ ] Структура проекта соответствует стандарту
- [ ] Records для DTO, Entity для JPA
- [ ] Валидация через Jakarta Validation
- [ ] Миграции через Flyway
- [ ] Глобальная обработка исключений
- [ ] Покрытие тестами ≥ 80%
- [ ] Testcontainers для integration-тестов
- [ ] Health endpoints (`/health/live`, `/health/ready`)
- [ ] Actuator + Prometheus метрики
- [ ] Virtual Threads включены
- [ ] JSON логирование
- [ ] Graceful shutdown
- [ ] OpenAPI документация
- [ ] Checkstyle + Spotless настроены
- [ ] Docker multi-stage build

---

## Приложение: Сравнение со стеком Node.js/Python

| Аспект | Java/Spring | Node.js/Fastify | Python/FastAPI |
|--------|-------------|-----------------|----------------|
| Производительность | Высокая (после прогрева) | Высокая | Средняя |
| Время старта | 5-15s (50ms с GraalVM) | < 1s | 1-2s |
| Потребление RAM | 200-500 MB | 50-150 MB | 50-100 MB |
| Типизация | Строгая (compile-time) | TypeScript (compile-time) | mypy (opt-in) |
| Экосистема | Очень зрелая | Зрелая | Растущая |
| Кривая обучения | Крутая | Средняя | Пологая |
| Boilerplate | Много | Средне | Мало |
| IDE поддержка | Отличная | Хорошая | Хорошая |

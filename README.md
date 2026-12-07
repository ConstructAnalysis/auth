# Auth Service

Микросервис аутентификации проекта Analysis. Он регистрирует пользователей, проверяет учетные данные при входе и выдает JWT-токены. Данные пользователей хранятся в PostgreSQL, миграции базы применяются Liquibase при запуске.

## Стек

- Java 17
- Spring Boot 3.4.3: Web, Security, Data JPA
- PostgreSQL
- Liquibase
- JWT (JJWT 0.11.5, алгоритм HS256)
- Gradle
- Springdoc OpenAPI / Swagger UI

## Запуск локально через Gradle

Для запуска необходимы Java 17 и доступный PostgreSQL.

По умолчанию приложение подключается к базе `auth_analysis_db` на `localhost:5432` с пользователем `postgres` и паролем `root`. Перед запуском создайте базу и убедитесь, что учетные данные совпадают с настройками ниже. При необходимости их можно переопределить переменными окружения.

Из каталога `auth` запустите приложение:

```bash
./gradlew bootRun
```

В Windows используйте:

```bat
gradlew.bat bootRun
```

При старте Liquibase автоматически применит миграции. Сервис будет доступен на `http://localhost:8080`.

## Переменные окружения

Переменные можно задать перед запуском. Если переменная не задана, используется значение по умолчанию из `application.properties`.

| Переменная | Значение по умолчанию | Назначение |
| --- | --- | --- |
| `DB_URL` | `jdbc:postgresql://localhost:5432/auth_analysis_db` | JDBC URL базы данных |
| `DB_USERNAME` | `postgres` | Пользователь PostgreSQL |
| `DB_PASSWORD` | `root` | Пароль PostgreSQL |
| `JWT_SECRET` | `myDefaultSecretKeyForLocalTests1234567890` | Секрет подписи JWT |
| `JWT_EXPIRATION` | `86400000` | Срок жизни токена в миллисекундах (24 часа) |

Пример запуска с заданными переменными в Linux или macOS:

```bash
export DB_URL=jdbc:postgresql://localhost:5432/auth_analysis_db
export DB_USERNAME=postgres
export DB_PASSWORD=root
export JWT_SECRET='replace-with-a-secret-of-at-least-32-bytes'
export JWT_EXPIRATION=86400000

./gradlew bootRun
```

Для production задайте собственный `JWT_SECRET` длиной не менее 32 байт и надежные учетные данные базы. Не используйте значения по умолчанию вне локальной разработки.

## API

Базовый путь: `/api/auth`. Регистрация и вход не требуют предварительной аутентификации. При успешном запросе оба метода возвращают JWT в поле `token`.

### Регистрация

`POST /api/auth/register`

Тело запроса:

```json
{
  "username": "alice",
  "password": "strong-password",
  "email": "alice@example.com"
}
```

### Вход

`POST /api/auth/login`

Тело запроса:

```json
{
  "username": "alice",
  "password": "strong-password"
}
```

Пример успешного ответа:

```json
{
  "token": "<jwt>"
}
```

Пароли пользователей сохраняются в виде BCrypt-хеша.

## Документация API

Swagger UI доступен по адресу:

`http://localhost:8080/swagger-ui/index.html`

OpenAPI-документ:

`http://localhost:8080/v3/api-docs`

## Запуск тестов

Из каталога `auth` запустите все тесты модуля:

```bash
./gradlew test
```

Чтобы сначала очистить результаты предыдущей сборки:

```bash
./gradlew clean test
```

В Windows используйте:

```bat
gradlew.bat test
```

Тест с `@SpringBootTest` запускает контекст приложения, поэтому PostgreSQL должен быть запущен и доступен с параметрами, заданными в переменных окружения или `application.properties`.

## Docker

В модуле есть `Dockerfile` для сборки образа приложения. Dockerfile сам по себе не запускает PostgreSQL — для запуска контейнера нужна доступная база данных, адрес которой передается через `DB_URL`.

Из каталога `auth` соберите образ:

```bash
docker build -t auth-service .
```

Сборка Docker-образа не запускает тесты: в Dockerfile сборка Gradle выполняется с `-x test`. Тесты запускаются отдельно командой `./gradlew test`.
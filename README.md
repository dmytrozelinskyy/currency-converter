# Currency Converter

A Spring Boot web app that converts amounts between currencies using live exchange rates from the [Frankfurter](https://frankfurter.dev) API, keeps a history of conversions in PostgreSQL and documents its API with Swagger.

![Converter](docs/images/converter.jpg)

## Features
- Convert an amount between any two supported currencies
- List of every currency the provider supports, with search
- Conversion history, newest first, with paging
- Input validation and consistent JSON error responses
- Interactive API docs (Swagger UI)
- One-command setup with Docker Compose

## Screenshots

| Currencies | History |
| --- | --- |
| ![Currencies](docs/images/currencies.png) | ![History](docs/images/history.png) |

![Swagger UI](docs/images/swagger.png)

![CI](https://github.com/dmytrozelinskyy/currency-converter/actions/workflows/ci.yml/badge.svg)
## Tech Stack

- Java 21, Spring Boot 4 (Web MVC, Data JPA, Security, Validation)
- PostgreSQL 17 with Flyway migrations
- springdoc-openapi (Swagger UI)
- Docker and Docker Compose
- JUnit 5, Mockito, MockMvc, Testcontainers
- Plain HTML, CSS and JavaScript frontend (no framework)

## Run it 

Just Docker. Nothing else has to be installed.

```bash
git clone https://github.com/dmytrozelinskyy/currency-converter.git
cd currency-converter
cp .env.example .env
docker compose up --build
```

Then open: 
- App: http://localhost:8080
- Swagger UI: http://localhost:8080/swagger-ui.html

Stop with `docker compose down`. Your history is kept in a Docker volume; `docker compose down -v` deletes it.

### Run from an IDE

```bash
docker compose up -d db
./gradlew bootRun
```

The app reads `.env` when it runs from the project folder.

## API

| Method | Path | Description |
|---|---|---|
| GET | `/api/convert?from=USD&to=EUR&amount=100` | Convert an amount |
| GET | `/api/currencies` | List supported currencies |
| GET | `/api/history?page=0&size=20` | Past conversions, newest first | 

Example:

```bash
curl "http://localhost:8080/api/convert?from=USD&to=EUR&amount=100"
# result = 92.35
```

Errors use the problem-detail format:

```json
{
  "title": "Invalid request",
  "status": 400,
  "detail": "One or more request parameters are invalid.",
  "errors": {"from": "must be a 3-letter currency code, e.g USD" }
}
```

| Case | Status |
|---|---|
| Invalid or missing input | 400 | 
| Unsupported currency | 400 | 
| Rate provider down or time out | 503 | 
| Unexpected error | 500 | 

500 and 503 responses return generic messages; details are only written to the log. 

## Tests

```bash
./gradlew test
```

Docker must be running, because database tests use a real PostgreSQL container (Testcontainers). The suite covers:

- unit tests for the conversion and history services
- the exchange-rate client against a mocked HTTP server
- controller tests for validation and error responses
- repository tests on PostgreSQL
- end-to-end tests: a conversion is stored in history, failures store nothing, and the security rules hold

## Design notes

- **History never breaks a conversion.** If saving fails, the error is logged and the converted amount is still returned.
- **The currency list is cached for 24 hours**, and the last known list is served if the provider is down. The cache uses an injected `Clock`, so expiry is unit-tested.
- **Schema changes go through Flyway**, and Hibernate only validates the schema (`ddl-auto: validate`).
- **Provider failures are translated** into domain exceptions, and a configured timeout applies to every call. 
- **Credentials come from environment variables**; no real secrets are in the repository. 

## Project structure

```
src/main/java/.../currencyconverter
    client/        -> Frankfurter HTTP client
    config/        -> security, OpenAPI, RestClient, Clock
    controller/    -> REST endpoints
    dto/           -> response objects
    exception/     -> domain exceptions and global handler
    model/         -> JPA entities
    repositories/  -> Spring Data repositories
    service/       -> conversion, history, currency list
src/main/resources
    db/migration/  -> Flyway SQL migrations
    static/        -> HTML, CSS, JavaScript
```







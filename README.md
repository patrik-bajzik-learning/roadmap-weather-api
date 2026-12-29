# Weather API - Alternative Implementation

This branch preserves the alternative implementation of
the Weather API project developed by Zortik, a friend
and mentor of the original project author.

The implementation shares its initial development history
with the main branch but introduces a different approach
to application configuration, service responsibilities,
response mapping, and exception handling.

**Original assignment:**
[Weather API Wrapper Service](https://roadmap.sh/projects/weather-api-wrapper-service)

**Original implementation:**
[main branch](../../tree/main)

## Features

- Weather information retrieval through Visual Crossing.
- Redis caching with a ten-minute expiration time.
- Per-IP rate limiting of five requests per minute.
- Typed identification of the weather data source.
- Cache refresh attempts when cached JSON is invalid.
- Dedicated configuration properties.
- External API error mapping.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java 21 | Application development |
| Spring Boot 3.5.0 | Backend framework |
| Spring Data Redis | Cache access |
| Redis | Temporary data storage |
| Jackson | JSON deserialization |
| RestTemplate | External HTTP requests |
| Lombok | Reduction of boilerplate code |
| Gradle 8.14.2 | Build and dependency management |

## Architectural Differences

Compared with the main implementation, this branch:

- Uses YAML-based application configuration.
- Encapsulates external API configuration in
  `WeatherConfigProperties`.
- Returns weather data and a typed resource source
  from the service layer.
- Constructs HTTP responses in the controller.
- Uses a dedicated `ErrorMapperService`.
- Attempts to refresh invalid cached JSON.
- Maps selected upstream HTTP errors to API responses.

## Project Structure

```text
config/
  properties/     Typed application configuration

controller/       REST endpoints
enums/            Weather resource source
exception/        External API exceptions
model/            Weather and error response models
service/          Weather retrieval, caching, rate limiting,
                  and error mapping
```

## Configuration

| Variable | Purpose | Default |
| --- | --- | --- |
| WEATHER_API_KEY | Visual Crossing API key | Required |
| WEATHER_BASE_URL | External API base URL | Visual Crossing |
| REDIS_HOST | Redis hostname | localhost |
| REDIS_PORT | Redis port | 6379 |
| SERVER_PORT | Application port | 8080 |

Unlike the main branch, this implementation does not
include an application Dockerfile or Compose configuration.

## Local Development

Requirements:

- Java Development Kit (JDK) 21
- Redis
- Visual Crossing Weather API key

Start Redis locally:

```bash
docker run --name redis-weather-api \
  -p 127.0.0.1:6379:6379 \
  -d redis
```

Provide an API key:

```bash
read -rsp "Weather API key: " WEATHER_API_KEY
echo
export WEATHER_API_KEY
```

Start the application:

```bash
bash ./gradlew bootRun
```

## API Usage

```bash
curl --get http://localhost:8080/weather \
  --data-urlencode "location=Bratislava"
```

The endpoint and core weather response are shared with
the original implementation.

## Build and Tests

Build the executable application:

```bash
bash ./gradlew bootJar
```

Run the application context test using a placeholder
API key:

```bash
WEATHER_API_KEY=test-placeholder bash ./gradlew test
```

The original test suite contains a Spring Boot context
loading test rather than functional API tests.

## Known Limitations

- External API URL construction and input validation
  remain limited.
- External HTTP timeouts are not explicitly configured.
- Rate limiting uses in-memory counters.
- Exception details may expose upstream information.
- Redis is required for weather retrieval.
- No comprehensive caching or API integration tests
  are included.

## Project Status

This branch preserves the original alternative
implementation for historical and educational purposes.

Its Git history remains separate from the main branch.
No attempt has been made to merge the implementations
or modernize their dependencies.

## Authors

- Zortik - alternative implementation and mentorship.
- [Patrik Bajzik](https://github.com/patrik-bajzik)
  - original project and shared development history.

# Weather API

A Spring Boot weather API wrapper developed as part of
the Roadmap.sh backend learning path.

The application retrieves weather information from the
Visual Crossing Weather API, caches responses in Redis,
and applies per-IP request rate limiting.

**Original assignment:**
[Weather API Wrapper Service](https://roadmap.sh/projects/weather-api-wrapper-service)

## Historical Implementations

This repository preserves two implementations of the
same learning project.

| Branch | Description |
| --- | --- |
| `main` | Original implementation by Patrik Bajzik |
| [`zortik`](../../tree/zortik) | Alternative implementation by a friend and mentor |

The branches share a common development history but
contain different architectural approaches.

Both implementations are intentionally preserved
as separate branches without merging their histories.

## Features

- Retrieve weather information for a specified location.
- Integrate with the Visual Crossing Weather API.
- Cache external API responses using Redis.
- Apply a cache expiration time of ten minutes.
- Identify whether a response originated from the API
  or the cache.
- Limit requests to five per minute per client IP address.
- Return selected weather information through a REST API.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java 21 | Application development |
| Spring Boot 3.5.0 | Backend framework |
| Spring MVC | REST API |
| Spring Data Redis | Cache access |
| Redis | Temporary weather data storage |
| RestTemplate | External HTTP requests |
| Jackson | JSON deserialization |
| Lombok | Reduction of boilerplate code |
| Gradle 8.14.2 | Build and dependency management |
| Docker Compose | Containerized execution on main |

## Architecture

```text
HTTP request
     |
     v
WeatherController
     |
     +-- RateLimiterService
     |
     v
WeatherService
     |
     +-- Redis cache
     |
     +-- Visual Crossing Weather API
     |
     v
Weather response
```

Cached responses expire after ten minutes.

The rate limiter maintains request counters in memory
and resets them every sixty seconds.

## Implementation Comparison

| Aspect | main | zortik |
| --- | --- | --- |
| Configuration | Properties and @Value | YAML and ConfigurationProperties |
| Error handling | Global exception handler | Dedicated error mapper |
| Response source | String | Enum |
| Service return type | HTTP response | Weather data and source |
| Invalid cached JSON | Error response | External API refresh attempt |
| Docker configuration | Included | Not included |

The alternative implementation demonstrates a different
separation of configuration, service logic, response
mapping, and exception handling.

## Prerequisites

For local execution:

- Java Development Kit (JDK) 21
- Redis
- Visual Crossing Weather API key

For containerized execution on the main branch:

- Docker
- Docker Compose
- Visual Crossing Weather API key

The Gradle Wrapper is included in both branches.

## Configuration

Obtain an API key from the weather data provider:

https://www.visualcrossing.com/

The application reads the API key from the
`WEATHER_API_KEY` environment variable.

Never commit a real API key to version control.

### Environment Variables

| Variable | Purpose | Default |
| --- | --- | --- |
| WEATHER_API_KEY | External API authentication | Required |
| REDIS_HOST | Redis hostname | localhost |
| REDIS_PORT | Redis port | 6379 |

The main implementation listens on port 8080.

## Running with Docker Compose

This section applies to the main branch.

Create a local `.env` file:

```dotenv
WEATHER_API_KEY=replace_with_your_api_key
```

Start the application and Redis:

```bash
docker compose up -d --build
```

Stop the containers:

```bash
docker compose down
```

## Local Development

Start a local Redis container:

```bash
docker run --name redis-weather-api \
  -p 127.0.0.1:6379:6379 \
  -d redis
```

Provide the API key to the application environment:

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

The application exposes the following endpoint:

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/weather?location=Bratislava` | Retrieve weather |

Example request:

```bash
curl --get http://localhost:8080/weather \
  --data-urlencode "location=Bratislava"
```

The response contains the data source and selected
weather information, including:

- Address and description.
- Current temperature.
- Observation time.
- Feels-like temperature.
- Humidity.

Temperature units follow the external API configuration.

Requests exceeding the rate limit receive
HTTP 429 Too Many Requests and a Retry-After header.

## Build and Tests

Build the application:

```bash
bash ./gradlew clean build
```

Run the test task:

```bash
bash ./gradlew test
```

The original application context test is disabled
on the main branch.

The zortik branch includes an enabled context test.
Neither branch provides a comprehensive functional
test suite for caching, rate limiting, or external
API requests.

## Known Limitations

- Location validation and URL construction are limited.
- External HTTP timeouts are not explicitly configured.
- External API keys may appear in exception details.
- Rate limiting is local to each application instance.
- Cache access requires a running Redis instance.
- The original Redis image tag is not pinned.
- The original Compose configuration exposes Redis
  without an authentication configuration.
- Dependency versions are preserved without upgrades.
- The application is not intended for public production use.

## Project Status

This project was developed as a backend learning exercise
in 2025.

Both historical implementations and their Git histories
have been recovered from the original backend monorepo.

The project is archived and is no longer actively maintained.

## Authors

- [Patrik Bajzik](https://github.com/patrik-bajzik)
  - Original implementation.
- Zortik
  - Alternative implementation and mentorship.

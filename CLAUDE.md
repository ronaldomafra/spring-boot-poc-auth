# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a proof-of-concept authentication system built with Kotlin + Spring Boot, designed as a foundation for future projects following reactive programming patterns. The project follows the study guide outlined in `guia.md`.

**Technology Stack:**
- Backend: Kotlin + Spring Boot (targeting WebFlux)
- Database: PostgreSQL (with R2DBC for reactive data access)
- Authentication: JWT tokens
- Frontend: Vue.js (planned)
- External Integration: OpenRouter LLM API
- Async Processing: Workers and background tasks

## Build System & Commands

This project uses Gradle with Kotlin DSL:

- **Build**: `./gradlew build`
- **Run application**: `./gradlew bootRun`
- **Run tests**: `./gradlew test`
- **Clean**: `./gradlew clean`

## Project Structure

- **Main package**: `br.com.rmf.poc.auth.poc.auth`
- **Source**: `src/main/kotlin/br/com/rmf/poc/auth/poc/auth/`
- **Tests**: `src/test/kotlin/br/com/rmf/poc/auth/poc/auth/`
- **Resources**: `src/main/resources/`

## Development Plan

Based on `guia.md`, the project will be developed in these phases:

1. **WebFlux Basics**: Start with reactive `@RestController` endpoints returning `Mono<>` and `Flux<>`
2. **Database Integration**: PostgreSQL with R2DBC for reactive persistence using `ReactiveCrudRepository`
3. **JWT Authentication**: Spring Security WebFlux with `/register`, `/login`, and protected `/dashboard` endpoints
4. **Async Workers**: Background processing using `Flux.interval` for periodic tasks
5. **Frontend**: Vue.js 3 application consuming the reactive API
6. **LLM Integration**: OpenRouter API integration via WebClient for chat functionality

## Key Dependencies to Add

The current `build.gradle.kts` only has basic Spring Boot starter. Based on the study guide, these dependencies will be needed:

- `spring-boot-starter-webflux`
- `spring-boot-starter-security`
- `spring-boot-starter-data-r2dbc`
- PostgreSQL R2DBC driver
- JWT handling libraries

## Architecture Notes

- **Reactive Programming**: All database operations and HTTP calls should use reactive types (`Mono<>`, `Flux<>`)
- **WebClient**: Use Spring's WebClient for external API calls (OpenRouter integration)
- **Security**: JWT-based authentication with Spring Security WebFlux filters
- **Testing**: Use `WebTestClient` for integration tests

## Configuration

- Application properties in `src/main/resources/application.properties`
- Database configuration will be added for PostgreSQL connection
- JWT secret and OpenRouter API key configuration needed
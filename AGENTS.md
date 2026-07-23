# AGENTS.md

## Repository structure
- This repository contains multiple microservices under `src/`.
- The Java checkout service lives at `src/checkoutservice`.
- Only part of the repository has been explored so far, mainly the checkout service module and nearby Gradle wrapper locations.

## Build and verification notes
- `src/checkoutservice` uses Gradle with Java 21 (`build.gradle` sets source and target compatibility to Java 21).
- The checkout service module does not include its own Gradle wrapper.
- An existing wrapper is available at `src/adservice/gradlew` and can target other Gradle modules with `-p`.
- In environments without a usable local JDK 21 compiler, the checkout service can be verified by building its Dockerfile: `docker build src/checkoutservice`.

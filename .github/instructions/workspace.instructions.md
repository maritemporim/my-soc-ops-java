---
description: Workspace overview, developer workflow, and key project conventions for the Soc Ops Java repo.
---

# Workspace Instructions

## Mandatory development checklist

- [ ] Run `./mvnw test` from `socops/`
- [ ] Run `./mvnw clean package` from `socops/`
- [ ] Start the app with `./mvnw spring-boot:run` and verify it serves on `http://127.0.0.1:8080`
- [ ] Keep all work inside `socops/` and use the Maven wrapper

## What this repo is

A Spring Boot + Thymeleaf social bingo app that generates an icebreaker board and serves it from `socops/src/main/resources/templates/game.html`.

## Key paths

- `socops/src/main/java/com/socops/SocOpsApplication.java`
- `socops/src/main/java/com/socops/web/BingoRestController.java`
- `socops/src/main/java/com/socops/service/BoardAssembler.java`
- `socops/src/main/resources/templates/game.html`
- `socops/src/main/resources/static/css/app.css`

## Best practices

- Keep backend changes in controller/service classes, frontend changes in `game.html` and `app.css`.
- Do not introduce a new frontend framework or extra build tooling unless explicitly required.
- Validate all changes with the Maven wrapper commands above.

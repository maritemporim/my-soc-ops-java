🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# Soc Ops

A playful Spring Boot social bingo experience for team mixers, workshops, and icebreaker sessions.

This repo is both a working app and a learning lab: build a live Java + Thymeleaf application, generate fun bingo prompts, and explore agent-powered development workflows.

---

## 🚀 Why Soc Ops?

- Turn in-person networking into a game.
- Generate a fresh bingo board of icebreaker prompts on every visit.
- Keep the app simple, accessible, and easy to run with the included Maven wrapper.
- Use the project as a hands-on workshop for design, code, and agent-led development.

---

## ✨ What’s inside

- `socops/src/main/java` — Java backend and controller code
- `socops/src/main/resources/templates/game.html` — Thymeleaf game UI
- `socops/src/main/resources/static/css/app.css` — visual styling and utilities
- `socops/src/main/java/com/socops/service/BoardAssembler.java` — board generation logic
- `socops/src/main/java/com/socops/data/IcebreakerPrompts.java` — prompt bank for the bingo game

---

## 🎯 Quick start

```bash
cd socops
./mvnw spring-boot:run
```

Then open:

`http://127.0.0.1:8080`

---

## 🧪 Build & test

```bash
cd socops
./mvnw clean package
./mvnw test
```

---

## 🧭 Workshop guide

Follow the built-in lab experience:

| Part | Focus |
|------|-------|
| [00](workshop/00-overview.md) | Overview & checklist |
| [01](workshop/01-setup.md) | Environment setup & context engineering |
| [02](workshop/02-design.md) | Design-first frontend |
| [03](workshop/03-quiz-master.md) | Quiz prompt customization |
| [04](workshop/04-multi-agent.md) | Multi-agent development |

> Start with `workshop/GUIDE.md` for the full step-by-step experience.

---

## 📌 Notes

- Always use the Maven wrapper in `socops/`.
- This repo is intended for rapid experimentation, so small design and workflow changes are welcome.
- Pushes to `main` deploy automatically to GitHub Pages.

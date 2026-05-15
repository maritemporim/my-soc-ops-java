# Copilot Instructions

This repository uses GitHub Copilot for assisted development. The instructions below help guide Copilot-generated content toward the project's design principles and expectations.

## Design Guide

- Keep UI designs warm, playful, and approachable.
- Favor skeuomorphic, tactile visual metaphors for game screens and controls.
- Use rounded shapes, soft shadows, and layered surfaces to create a sticker-like feel.
- Prioritize readability with strong contrast, generous spacing, and clear typography.
- Use the existing `app.css` utility classes where practical, and add new classes only when necessary.
- Keep interactions simple: buttons should feel pressable, cards should feel layered, and the board should feel like a physical sticker sheet.
- Respect the Soc Ops brand direction: social bingo game mechanics should stay light, friendly, and inviting.

## Development Best Practices

- Prefer small, focused changes over large refactors.
- Keep code consistent with existing Java, Thymeleaf, and CSS patterns.
- Add tests for new logic and verify UI changes with the running application.
- Document non-obvious design decisions in comments or repository documentation.

## Usage Notes

- When asked to extend the front end, update `socops/src/main/resources/templates/game.html` and `socops/src/main/resources/static/css/app.css`.
- When asked to improve backend behavior, update the code under `socops/src/main/java/com/socops/`.
- Keep the `socops/pom.xml` build configuration clean and avoid unnecessary dependency additions.

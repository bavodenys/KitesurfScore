# Coding Conventions for KiteScore

## 1. General Principles
- **Language:** Everything must be in English (variables, comments, documentation).
- **Architecture:** Feature-first structure in Flutter.
  - `lib/features/[feature_name]/ui`
  - `lib/features/[feature_name]/logic`
  - `lib/features/[feature_name]/data`
- **Clean Code:** Functions should do one thing. If a function is longer than 30 lines, split it.

## 2. Flutter / Dart Specifics
- **Naming:** `snake_case` for files and folders, `lowerCamelCase` for variables and functions, `UpperCamelCase` for classes.
- **State Management:** Use Riverpod `Providers`. Avoid `StatefulWidgets` where possible.
- **UI:** Keep business logic out of the `build()` methods. Move logic to a `Notifier` class.

## 3. AI Interaction Rules
- **Before Coding:** Always check `docs/DATABASE_SCHEMA.md` before writing a database query.
- **Comments:** Provide clear comments for the "Scoring Algorithm" logic so I can verify the physics.
- **Testing:** For every logic function (like the calculator), suggest a Unit Test.

## 4. Git Rules
- Commit messages should be descriptive (e.g., "feat: add weight input to profile screen" not "update").

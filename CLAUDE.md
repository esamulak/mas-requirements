# mas-requirements

## What it is

Business and technical requirements of the MAS application.

## Project structure

```
src/main/resources/requirements/
├── business-requirements.md                  # business requirements
└── technical-requirements.yaml               # technical requirements
```

## Rules

- Keep all business and technical requirements under `mas.requirements.<category>`.
- Never invent, remove or change requirements without asking.

## Key commands

```bash
./gradlew build
./gradlew publishToMavenLocal
```

## Git

- Commit messages follow `[<ticket>] <short description>`.
- Never commit without an approved commit message.
- Never push.

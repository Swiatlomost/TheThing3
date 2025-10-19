# 🧩 04-konfiguracja-cicd

[TASK]
Stworzenie i skonfigurowanie workflow CI/CD (np. GitHub Actions) dla projektu TheThing3.

[GOAL]
Repozytorium posiada workflow, który automatycznie uruchamia lint, testy i coverage po każdym commicie.

[FILES]
- .github/workflows/ci.yml

[CONSTRAINTS]
- Workflow zgodny z narzędziami projektu
- Automatyczne sprawdzanie na każdej gałęzi

[ACCEPTANCE TESTS]
1. Workflow uruchamia się po pushu/PR.
2. Wyniki lint i testów są widoczne w GitHub Actions.

[NOTES]
- Wzorzec z TheThing2/hello-world.

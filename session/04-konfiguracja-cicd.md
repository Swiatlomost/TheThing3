# 🧩 04-konfiguracja-cicd


[TASK]
Stworzenie i skonfigurowanie workflow CI/CD (np. GitHub Actions) dla projektu TheThing3, w tym automatyzacji buildów i testów dla Expo/EAS (jeśli dotyczy).


[GOAL]
Repozytorium posiada workflow, który automatycznie uruchamia lint, testy i coverage po każdym commicie oraz (jeśli dotyczy) builduje i testuje aplikację Expo/EAS.


[FILES]
- .github/workflows/ci.yml
- .github/workflows/expo-eas.yml (jeśli dotyczy)


[CONSTRAINTS]
- Workflow zgodny z narzędziami projektu
- Automatyczne sprawdzanie na każdej gałęzi
- Jeśli projekt zawiera Expo/EAS: workflow powinien uruchamiać testy, buildy i deployment dla Expo/EAS (profile development/preview/production)


[ACCEPTANCE TESTS]
1. Workflow uruchamia się po pushu/PR.
2. Wyniki lint i testów są widoczne w GitHub Actions.
3. (Jeśli dotyczy) Workflow uruchamia buildy Expo/EAS i raportuje status.
4. (Jeśli dotyczy) Workflow publikuje artefakty buildów Expo/EAS.


[NOTES]
- Wzorzec z TheThing2/hello-world oraz TheThing2/expo-app/.github/workflows.
- Przykłady workflow Expo/EAS dostępne w TheThing2.

# 🧩 01-konfiguracja-typescript

[TASK]
Stworzenie i skonfigurowanie pliku tsconfig.json dla projektu TheThing3.

[GOAL]
Projekt posiada poprawny plik tsconfig.json zgodny z wymaganiami (ESM, strict, paths, outDir, src/).

[FILES]

- tsconfig.json

[CONSTRAINTS]

- Node.js + TypeScript (ESM)
- Konfiguracja zgodna z Clean Architecture
- Brak zbędnych opcji

[ACCEPTANCE TESTS]

1. Kompilacja TypeScript działa (`tsc --noEmitErrors`).
2. Importy i ścieżki działają w src/.

[NOTES]

- Wzorzec z TheThing2/hello-world.

# 🧩 Przygotowanie narzędzi developerskich

[TASK]
Stworzenie i skonfigurowanie jednolitego zestawu narzędzi developerskich dla projektu TheThing3.

[GOAL]
W projekcie dostępne są: package.json z zależnościami (TypeScript, Jest, ESLint, Prettier, ts-node, nodemon), pliki konfiguracyjne (tsconfig.json, .eslintrc, .prettierrc, jest.config.js), a wszystkie narzędzia uruchamiają się poprawnie.

[FILES]
- package.json
- tsconfig.json
- .eslintrc
- .prettierrc
- jest.config.js
- scripts/

[CONSTRAINTS]
- Node.js + TypeScript (ESM)
- Wszystkie narzędzia muszą być uruchamialne przez npm scripts
- Konfiguracje muszą być zgodne z wymaganiami projektu (patrz README.md)
- Nie instalować zbędnych paczek
- Każda zmiana konfiguracyjna powinna być testowalna

[ACCEPTANCE TESTS]
1. `npm run lint` działa i sprawdza kod.
2. `npm test` uruchamia testy jednostkowe.
3. `npm run format` formatuje kod.
4. `npm run dev` uruchamia środowisko developerskie.
5. Wszystkie narzędzia działają na czystym klonie repozytorium.

[NOTES]
- Wzorce konfiguracyjne zgodne z TheThing2/hello-world.
- Możliwość łatwego rozszerzania o kolejne narzędzia.

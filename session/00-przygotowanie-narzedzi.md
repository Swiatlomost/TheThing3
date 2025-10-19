# 🧩 Przygotowanie narzędzi developerskich


[TASK]
Stworzenie i skonfigurowanie jednolitego zestawu narzędzi developerskich dla projektu TheThing3, w tym narzędzi do developmentu mobilnego (Expo CLI, EAS CLI).


[GOAL]
W projekcie dostępne są: package.json z zależnościami (TypeScript, Jest, ESLint, Prettier, ts-node, nodemon, Expo CLI, EAS CLI), pliki konfiguracyjne (tsconfig.json, .eslintrc, .prettierrc, jest.config.js, eas.json), a wszystkie narzędzia uruchamiają się poprawnie.


[FILES]
- package.json
- tsconfig.json
- .eslintrc
- .prettierrc
- jest.config.js
- eas.json
- scripts/


[CONSTRAINTS]
- Node.js + TypeScript (ESM)
- Expo CLI + EAS CLI (React Native workflow)
- Wszystkie narzędzia muszą być uruchamialne przez npm scripts
- Konfiguracje muszą być zgodne z wymaganiami projektu (patrz README.md)
- Nie instalować zbędnych paczek
- Każda zmiana konfiguracyjna powinna być testowalna


[ACCEPTANCE TESTS]
1. `npm run lint` działa i sprawdza kod.
2. `npm test` uruchamia testy jednostkowe.
3. `npm run format` formatuje kod.
4. `npm run dev` uruchamia środowisko developerskie.
5. `npx expo --version` i `npx eas --version` zwracają poprawne wersje.
6. `npx expo start` uruchamia serwer deweloperski Expo (jeśli dotyczy).
7. `npx eas build --help` wyświetla pomoc buildów EAS.
8. Wszystkie narzędzia działają na czystym klonie repozytorium.


[NOTES]
- Wzorce konfiguracyjne zgodne z TheThing2/hello-world oraz TheThing2/expo-app.
- Możliwość łatwego rozszerzania o kolejne narzędzia, w tym workflow mobilny Expo/EAS.

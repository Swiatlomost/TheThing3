# 🧠 MASTER_MEMORY.md — Pamięć trwała projektu TheThing3


### ⚙️ Środowisko

- **Node.js 20+**
- **TypeScript 5+**
- **ts-node / nodemon** – uruchamianie w dev mode
- **ESM modules (type: module)** – pełna obsługa import/export
- **Commander.js / Inquirer** – CLI interaktywne
- **OpenAI API / LangChain** – integracja z warstwą AI
- **fs-extra / path / dotenv** – operacje plikowe i konfiguracja
- **Jest / Vitest** – testy jednostkowe
- **ESLint + Prettier** – linting i styl
- **Chalk / Ora** – logi CLI z kolorami i spinnerami
- **Expo CLI / EAS CLI** – development, build i deployment aplikacji mobilnych (React Native)

---

### 🧩 Struktura katalogów

/src
├─ core/ # główna logika systemu
├─ agent/ # moduły AI i współpracy
├─ cli/ # interfejs wiersza poleceń (TheThing CLI)
├─ data/ # warstwa danych / plików
├─ utils/ # narzędzia i helpery
└─ hello-world/ # sandbox i testy koncepcyjne


---

### 🧱 Konwencje

- Format kodu: Prettier + ESLint (standard config)  
- Komentarze: tylko techniczne (JSDoc)  
- Branch naming: `feature/...`, `fix/...`, `refactor/...`  
- Commit style: Conventional Commits  
- Test coverage min. 90% (unit + e2e)

---

### 🏗️ Architektura i standardy jakości

- Stosuj Clean Architecture / MVVM: każda warstwa (types, services, hooks, components, screens) powinna być wyodrębniona i testowana osobno.
- Każda nowa funkcja lub moduł musi mieć testy jednostkowe i integracyjne (TDD).
- Wymagane pokrycie kodu: min. 90% dla services/types, min. 30% globalnie.
- W testach stosuj mocki dla zależności zewnętrznych (np. expo-sensors).
- Modularność i DRY: nie powielaj kodu, twórz reużywalne komponenty i serwisy.
- Przed commitem uruchamiaj `npm run test:coverage` i popraw błędy.

---

### 🔐 Zasady stałe

- Każda zmiana musi mieć test.  
- Agent nie pisze komentarzy poza kodem źródłowym.  
- Pamięć trwała (`MASTER_MEMORY.md`) jest nadrzędna względem sesji.  
- Eksperymenty trafiają do `/hello-world/`.  
- Dziennik (`DEV_JOURNAL.md`) nie jest źródłem danych operacyjnych.

---

### 🎯 Cele projektu

1. Zbudować modularny framework Node.js-AI.  
2. Umożliwić współpracę człowieka z agentem w modelu kontekstowym.  
3. Zapewnić pełny CLI + API + UI w przyszłych etapach.  
4. Utrzymać spójność stylu i refleksyjny rozwój kodu.

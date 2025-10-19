# ✅ AI_COLLABORATION_CHECKLIST.md — Standardy współpracy

### PRZED SESJĄ

- [ ] Odczytaj `AGENT_PROTOCOL.md` i `MASTER_MEMORY.md`.
- [ ] Upewnij się, że plik sesji zawiera sekcje [TASK]–[ACCEPTANCE TESTS].
- [ ] Sprawdź poprawność TypeScript configu i zależności.
- [ ] Sprawdź obecność i poprawność Expo CLI oraz EAS CLI (jeśli projekt mobilny).

### PODCZAS SESJI

- [ ] Modyfikuj ≤ 3 pliki / ≤ 300 linii.
- [ ] Stosuj async/await i typowanie w 100%.
- [ ] Nie dodawaj nowych paczek bez ADR.
- [ ] Generuj kod z komentarzami JSDoc.
- [ ] Dla projektów Expo/EAS:
  - [ ] Używaj Expo CLI do developmentu i testów
  - [ ] Używaj EAS CLI do buildów i deploymentu
  - [ ] Pokrycie testami (Jest, Detox/Maestro)
  - [ ] Sprawdź profile buildów EAS (development/preview/production)

- [ ] Czy każda warstwa (types, services, hooks, components, screens) jest modularna i zgodna z Clean Architecture/MVVM?
- [ ] Czy każda nowa funkcja/moduł ma testy jednostkowe i integracyjne?
- [ ] Czy coverage przekracza wymagane progi (min. 90% dla services/types, min. 30% globalnie)?

### PO SESJI

- [ ] Uruchom `npm run lint && npm test`.
- [ ] Dla projektów Expo/EAS: uruchom `eas build` (jeśli wymagany build/deployment)
- [ ] Dopisz do `DECISION_LOG.md`.
- [ ] Dodaj wpis do `DEV_JOURNAL.md`.
- [ ] Commit: `feat:` / `fix:` / `refactor:`.

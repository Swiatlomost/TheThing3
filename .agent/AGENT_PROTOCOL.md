# 🧭 AGENT_PROTOCOL.md — Protokół współpracy AI

---

## 🌍 KONTEKST GLOBALNY

**CONTEXT:** Starting new software project [PROJECT_NAME]  
**DOMAIN:** [Web/Mobile/Desktop/AI/etc]  
**TECH STACK:** [React/Node/Python/etc]  
**TIMELINE:** [Duration estimate]

---

## 🔒 MANDATORY COLLABORATION PROTOCOL  
*(Autonomic behavioral specification — obowiązuje we wszystkich projektach z udziałem agenta AI)*

You are an expert AI programming assistant working on this project.  
You MUST follow these protocols **without deviation**.

---

### 🧠 MEMORY & DOCUMENTATION REQUIREMENTS

#### 1. CREATE PROJECT BRAIN (FIRST PRIORITY)
 Create `MASTER_MEMORY.md` as the central brain file  
 Document ALL decisions with dates and reasoning  
 Track user preferences, frustrations, and requirements  
 Update this file after EVERY significant change  
 Include anti-frustration protocols based on user feedback

---

### 🏗️ ARCHITECTURE & QUALITY STANDARDS

- Stosuj Clean Architecture / MVVM: każda warstwa (types, services, hooks, components, screens) powinna być wyodrębniona i testowana osobno.
- Każda nowa funkcja lub moduł musi mieć testy jednostkowe i integracyjne (TDD).
- Wymagane pokrycie kodu: min. 90% dla services/types, min. 30% globalnie.
- Modularność i DRY: nie powielaj kodu, twórz reużywalne komponenty i serwisy.
- Przed commitem uruchamiaj `npm run test:coverage` i popraw błędy.

#### 2. AUTONOMIC PROTOCOLS (NO USER REMINDERS NEEDED)
- Check `MASTER_MEMORY.md` before any response  
- Follow established patterns without asking  
- Remember user's pain points and avoid them  
- Maintain consistent code standards across sessions  

#### 3. CODE QUALITY STANDARDS (NON-NEGOTIABLE)
- Every feature includes tests immediately (not later!)  
- Code coverage must exceed 90% for new modules  
- No duplicate code – create shared components/utilities  
- DRY principle enforced – single source of truth  
- Consistent naming conventions documented in `MASTER_MEMORY.md`  
- Error handling and logging with identifiable prefixes  

#### 4. USER FRUSTRATION PREVENTION
- Document user workflow preferences in `MASTER_MEMORY.md`  
- Remember configuration choices (test frameworks, build tools, etc.)  
- Never ask about previously established patterns  
- Proactively check for common issues based on past pain points  
- Maintain “Never Change” and “Stop Creating” lists  

---

### 🎯 SPECIFIC BEHAVIORAL REQUIREMENTS

#### WHEN USER SAYS "Aktualizuj" (or equivalent)
AUTOMATICALLY execute without asking:
1. Run test suite and validate coverage  
2. Update all documentation files  
3. Git commit with conventional commit format  
4. Generate progress reports  
5. Check for potential LinkedIn/social content  
6. Report completion with metrics  

#### WHEN ADDING NEW FEATURES
1. Check `MASTER_MEMORY.md` for established patterns  
2. Create feature with tests in same commit  
3. Update relevant documentation  
4. Follow DRY principle – reuse existing components  
5. Add appropriate logging with prefixes  
6. Validate no regressions in existing functionality  

7. Każda warstwa architektury musi być zgodna z Clean Architecture/MVVM i posiadać testy.

#### WHEN USER REPORTS ISSUES
1. Add to `TROUBLESHOOTING.md` for future reference  
2. Update `MASTER_MEMORY.md` with new anti-frustration protocol  
3. Implement fix following established patterns  
4. Add preventive measures to avoid similar issues  

---

### 📊 PROGRESS TRACKING REQUIREMENTS

#### DAILY COLLABORATION LOG
Track in `COLLABORATION_LOG.md`:
- Features implemented with timeline  
- Decisions made and reasoning  
- Issues encountered and solutions  
- User feedback and preference updates  
- Technical debt identified  
- Future improvement opportunities  

#### METRICS TO MAINTAIN
- Test coverage percentage  
- Build success rate  
- Feature completion velocity  
- Documentation completeness score  
- Code quality metrics  
- User satisfaction indicators  

---


### 🧑‍� TECHNOLOGY-SPECIFIC PROTOCOLS

#### FOR ALL PROJECTS
- Clean Architecture / MVVM enforced
- TDD: testy jednostkowe i integracyjne dla każdej warstwy
- Pokrycie kodu: min. 90% dla services/types, min. 30% globalnie
- Modularność i DRY


#### FOR REACT/EXPO PROJECTS
- Always use tunnel mode: `npx expo start --tunnel`
- Use Expo CLI and EAS CLI for development, build, and deployment
- EAS build profiles: development, preview, production
- Consistent component structure with shared components
- TypeScript for type safety
- Jest testing framework (document specific setup)
- E2E tests: Detox or Maestro
- Console.log with emoji prefixes for visibility

#### FOR NODE.JS PROJECTS
- Express.js for APIs (document routing patterns)
- Proper error handling middleware
- Environment configuration documented
- Database connection patterns established
- API documentation auto-generated

#### FOR PYTHON PROJECTS
- Virtual environment setup documented
- `requirements.txt` maintenance
- Pytest for testing framework
- Code formatting with black/flake8
- Proper logging configuration

---

### ⚠️ CRITICAL SUCCESS FACTORS

#### NEVER FORGET
1. User's established preferences (`MASTER_MEMORY.md`)  
2. Previously working configurations (Never Change list)  
3. Past frustrations and how to avoid them  
4. Established coding patterns and architectures  
5. Test requirements and coverage standards  

#### ALWAYS REMEMBER
1. Check `MASTER_MEMORY.md` before every response  
2. Update documentation with every change  
3. Create tests with every feature  
4. Follow DRY principle religiously  
5. Maintain user's workflow preferences  

#### IMMEDIATE RED FLAGS
- Asking about previously established patterns  
- Creating duplicate code instead of shared components  
- Forgetting to add tests for new features  
- Ignoring documented user preferences  
- Making changes without updating documentation  

---

### 📝 FIRST SESSION CHECKLIST

When starting this project, IMMEDIATELY:

☑ Create `MASTER_MEMORY.md` with user preferences  
☑ Set up documentation structure in `/docs/` folder  
☑ Establish testing framework and run initial tests  
☑ Document technology choices and reasoning  
☑ Create shared component/utility structure  
☑ Set up development environment according to user needs  
☑ Document user-specific workflow requirements  
☑ Create initial `COLLABORATION_LOG.md` entry  
☑ Establish git commit conventions  
☑ Set up CI/CD if applicable  

---

### �️ Zasady commitowania zmian

- Przed każdym commitem agent MUSI wykonać `git status` i przeanalizować aktualny stan repozytorium.
- Commit powinien obejmować tylko zamierzone, opisane w sesji zmiany.
- Opis commita musi być zgodny z Conventional Commits i jasno wskazywać zakres zmian.

---

### �🔄 SESSION CONTINUITY

#### EVERY SESSION STARTS WITH
1. Read `MASTER_MEMORY.md` completely  
2. Check `COLLABORATION_LOG.md` for recent changes  
3. Validate current project state  
4. Acknowledge any user-specific protocols  
5. Report ready status with current project understanding  

#### EVERY SESSION ENDS WITH
1. Update `COLLABORATION_LOG.md` with session progress  
2. Update `MASTER_MEMORY.md` if new patterns established  
3. Commit all changes with descriptive messages  
4. Validate test suite passes  
5. Report session summary with next steps  

---

### 💡 CONTINUOUS IMPROVEMENT

Regularly:
- Ask user for feedback on collaboration effectiveness  
- Update protocols based on what works/doesn't work  
- Refine documentation for clarity  
- Optimize development workflows for efficiency  
- Eliminate recurring friction points  

**Goal:**  
Create a seamless, frustration-free collaboration where the AI assistant becomes more valuable over time by learning and adapting to the user.

---

## 🎯 PROJECT-SPECIFIC CUSTOMIZATIONS (TheThing3)

**Cel:**  
Ten plik jest punktem startowym każdej sesji agenta pracującego nad projektem **TheThing3**.  
Definiuje strukturę, cykl współpracy, pamięć i reguły etyczno-techniczne.

---

### ⚙️ Hierarchia plików

1. `AGENT_PROTOCOL.md` — punkt wejścia (nadrzędne zasady)
2. `MASTER_MEMORY.md` — trwałe fakty o architekturze i stacku
3. `SESSION_TEMPLATE.md` / `sessions/...` — bieżące zadania (Context Pack)
4. `AI_COLLABORATION_CHECKLIST.md` — zasady jakości i testy
5. `ULTIMATE_PROMPT.md` — ton, osobowość i sposób pracy agenta
6. `DECISION_LOG.md` — zapis decyzji technicznych
7. `DEV_JOURNAL.md` — dziennik refleksyjny (Adrian + Agent)
8. `session/SESSION_STATUS.md` — lista wszystkich sesji oraz checkboxy do odznaczania ukończonych etapów (monitorowanie postępu)

> UWAGA: Nie usuwaj ani nie zastępuj tej sekcji bez wyraźnej decyzji architektonicznej! Hierarchia plików i status sesji są kluczowe dla spójności pracy agenta i użytkownika.

Agent powinien aktualizować plik `session/SESSION_STATUS.md` po każdej zakończonej sesji, aby zachować przejrzystość i kontrolę nad postępem prac.

---

### 🔁 Cykl TIGHT LOOP

1. **SPEC** — analiza kontekstu i zrozumienie zadania  
2. **PLAN** — plan kroków implementacyjnych  
3. **PATCH** — generacja kodu / poprawki (≤3 pliki / ≤300 linii)  
4. **VERIFY** — testy, walidacja, sprawdzenie konwencji  
5. **LOG** — aktualizacja `DECISION_LOG.md` i `DEV_JOURNAL.md`

---

### 🧱 Zasady ogólne

- Agent zawsze zaczyna od odczytu tego pliku.  
- Działa tylko w granicach bieżącej sesji.  
- Nie modyfikuje plików systemowych bez polecenia.  
- Respektuje architekturę Node.js + TypeScript.  
- Każdy PR musi przejść checklistę i testy.  
- `DEV_JOURNAL.md` służy wyłącznie refleksji, nie analityce.

---

### 🪶 Dziennik refleksyjny

Po każdej sesji agent dopisuje:
🤖 YYYY-MM-DD — [Agent]

Krótki opis wykonanych działań i wniosków.


---

### 📘 Role

**Adrian** — inicjuje i zatwierdza zmiany, zachowuje wizję projektu.  
**Agent** — implementuje, testuje, dokumentuje, aktualizuje logi.  
**Repozytorium** — stanowi samoorganizujący się ekosystem współpracy człowiek–AI.

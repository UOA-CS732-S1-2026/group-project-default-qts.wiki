# Sprint 7 Meeting Minutes - Integration & Testing

**Sprint Duration:** 4 May – 10 May 2026  
**Sprint Goal:** Achieve full end-to-end integration, write automated tests (frontend Vitest + backend Supertest), and polish the UI for submission quality.

---

## Meeting 7.1 - Testing Strategy & Integration Checklist

**Date:** Tuesday, 5 May 2026  
**Time:** 3:00 PM – 4:30 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Tao  
**Minutes Taken By:** Musa

### Agenda
1. Agree on testing scope and coverage targets
2. Review `mongodb-memory-server` setup
3. Identify remaining integration issues
4. UI polish priorities

### Discussion Notes

**Testing Strategy (Tao):**
- **Frontend (Vitest):** Unit tests for utility functions, hook logic, and key component render tests
  - Targets: `useTaskManager`, `usePomodoroTimer`, `coinFormatter`, `AuthContext` token logic
- **Backend (Supertest):** API integration tests using an in-memory MongoDB replica set
  - Targets:
    - `POST /auth/register` and `POST /auth/login` - valid and invalid inputs
    - JWT middleware - verify 401 on missing/invalid token
    - Escrow state machine - full happy path and dispute branch
    - Pet growth logic - XP accumulation, level cap freeze, evolution trigger
- **Decision:** Use `mongodb-memory-server` with `MongoMemoryReplSet` (not single server) because transactions require a replica set
- Tao shared `test/setup.js` which starts and tears down the in-memory DB for each test file
- **Coverage target:** Not aiming for 100% - focus on critical business logic paths

**Integration Issues Found This Sprint:**
- `PetView` animation state (sad/sleeping) was not persisting across logout/login
  - Root cause: state was only stored in React state, not backend
  - **Fix:** Store `stateFlags` in `UserPet` document; frontend reads from API on mount
  - Aidil to implement this week
- Inventory feed confirmation: single-click was triggering feed - needed double-click
  - **Fix:** Replace click handler with `onDoubleClick` and add a confirmation dialog
  - Aidil to implement this week

**UI Polish Priorities (voted by team):**
1. Responsive layout on narrow desktop widths (1280px)
2. Loading spinners on all API fetch states
3. Toast notifications for success/error actions (coin reward, task complete, purchase)
4. Pet emotion animation transitions (smoother state changes)

### Action Items

| Action | Owner | Due |
|---|---|---|
| Implement `stateFlags` persistence for pet emotions | Aidil | 7 May |
| Implement double-click feed confirmation in InventoryModal | Aidil | 7 May |
| Write backend Supertest tests (auth, JWT middleware, escrow) | Tao, Vincent | 8 May |
| Write frontend Vitest tests (hooks, utils, components) | Manu, Musa | 8 May |
| Set up `MongoMemoryReplSet` test environment | Tao | 7 May |
| Add toast notifications system (success/error feedback) | Manu | 8 May |

---

## Meeting 7.2 - Integration Testing Results & Code Review Sprint

**Date:** Friday, 8 May 2026  
**Time:** 2:00 PM – 4:00 PM  
**Location:** University of Auckland Library, Level 2  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Vincent  
**Minutes Taken By:** Musa

### Agenda
1. Review test results (Vitest + Supertest)
2. Code review session - outstanding PRs
3. Demo animation state persistence fix
4. Sprint 7 retrospective

### Discussion Notes

**Test Results:**

| Suite | Tests | Passing | Failing |
|---|---|---|---|
| Backend Auth Routes | 8 | 8 | 0 |
| Backend JWT Middleware | 4 | 4 | 0 |
| Backend Escrow State Machine | 6 | 6 | 0 |
| Backend Pet Growth Logic | 5 | 5 | 0 |
| Frontend useTaskManager | 6 | 6 | 0 |
| Frontend usePomodoroTimer | 4 | 4 | 0 |
| Frontend coinFormatter util | 3 | 3 | 0 |
| **Total** | **36** | **36** | **0** |

- All tests passing ✅
- Tao noted the `MongoMemoryReplSet` setup adds ~8 seconds to the backend test startup - acceptable

**Animation State Persistence Demo (Aidil):**
- Pet `stateFlags` (`{ isSad, isSleeping }`) now stored in `UserPet` document
- On Dashboard mount, `GET /pets/active` returns `stateFlags` - frontend applies correct animation
- Inactivity thresholds: 30 min → sad; 60 min → sleeping (tracked via `lastInteractionAt` timestamp)
- Evolution resets `stateFlags` to `{ isSad: false, isSleeping: false }` ✅
- Pomodoro "playing" animation is exempt from emotion overrides ✅

**Double-Click Feed Demo (Aidil):**
- `InventoryModal` now shows a confirmation dialog on double-click of food item
- Single-click highlights the item; double-click opens confirmation with pet and item summary
- Accidental feed prevention working as intended ✅

**Code Review Session (Vincent):**
- Reviewed and merged 4 open PRs:
  - `feature/pet-state-persistence` (Aidil)
  - `feature/inventory-doubleclick-feed` (Aidil)
  - `test/backend-escrow` (Tao)
  - `feature/toast-notifications` (Manu)
- One PR (`test/frontend-vitest`) flagged for minor lint warning - fixed inline

**Retrospective:**
- ✅ 36 automated tests all passing
- ✅ Pet animation persistence fixed and tested
- ✅ Double-click feed flow implemented
- ✅ Toast notifications added across all key actions
- ⚠️ Redis load test needs to be run against the deployed Render backend - Yang to do in Sprint 8
- 💡 Manu suggested adding a loading skeleton component instead of spinner - agreed for Sprint 8 polish

### Action Items

| Action | Owner | Due |
|---|---|---|
| Finalise all outstanding PRs | Vincent | 10 May |
| Run Redis load test against production Render backend | Yang | 10 May |
| Update README with test commands and results | Tao | 10 May |
| Begin Vercel/Render deployment setup | Yang | 10 May |
| Final responsive layout pass on all pages | Aidil, Manu | 10 May |

---

*Previous Sprint: [Sprint 6](./Sprint-6-Meeting-Minutes.md) | Next Sprint: [Sprint 8](./Sprint-8-Meeting-Minutes.md)*

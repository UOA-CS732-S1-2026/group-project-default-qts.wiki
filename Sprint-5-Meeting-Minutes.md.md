# Sprint 5 Meeting Minutes - Core Gameplay Loop

**Sprint Duration:** 20 April – 26 April 2026  
**Sprint Goal:** Complete the core gameplay loop - pet growth/evolution, Focus Mode (Pomodoro), and personal task management.

---

## Meeting 5.1 - Pet Growth & Focus Mode Planning

**Date:** Wednesday, 22 April 2026  
**Time:** 3:00 PM – 4:30 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Tao  
**Minutes Taken By:** Musa

### Agenda
1. Review pet growth/XP logic design
2. Plan Focus Mode (Pomodoro) feature
3. Plan personal task management (MyTask) UI and API
4. Discuss coin reward system

### Discussion Notes

**Pet Growth / XP Logic (Tao):**
- Each time user feeds pet, pet gains XP based on food item's `effectValue`
- XP fills a bar; at max XP, level increases (capped at 4 for Egg, 9 for Kid)
- Feeding applies growth/XP through `POST /api/pets/:id/feed`; evolution is manually triggered through `POST /api/pets/:id/evolve`.
- `POST /pets/evolve` triggers stage transition when user is at the cap level

**Focus Mode (Yang):**
- 25-minute Pomodoro timer in a full-screen Focus Mode page
- Pet visually moves across a horizontal progress track as time elapses (percentage-based position)
- On timer completion: trigger `POST /focus/complete` → awards 10 coins
- **Decision:** Break mode (5 min) is optional; leave it for a stretch goal
- Musa shared Figma sketch of Focus Mode - approved by team

**Personal Tasks / MyTask (Musa+ Vincent):**
- Simple CRUD: create task (title, dueDate, priority), mark complete, delete
- On complete: award small coin amount (configurable, default 5 coins)
- `TaskContext` to manage global task list; avoids prop-drilling
- **Decision:** Task completion coin reward handled in backend to prevent client-side tampering

**Coin Reward System(Vincent):**
- Feed pet: no coins (costs coins via store purchase)
- Complete personal task: +5 coins
- Complete Pomodoro session: +10 coins
- Complete community task: amount set by admin or P2P task creator

### Action Items

| Action | Owner | Due |
|---|---|---|
| Implement pet XP & level-up logic in `petController.js` | Tao | 23 Apr |
| Implement `POST /pets/evolve` with stage transition | Tao | 23 Apr |
| Build Focus Mode UI (progress track, timer, pet sprite) | Manu | 24 Apr |
| Build `POST /focus/complete` API (coin reward) | Yang | 24 Apr |
| Implement TaskContext and MyTask CRUD UI | Musa| 24 Apr |
| Implement personal task API routes | Vincent | 24 Apr |

---

## Meeting 5.2 - Sprint 5 Review & Animation Refinement

**Date:** Friday, 24 April 2026  
**Time:** 2:00 PM – 3:30 PM  
**Location:** University of Auckland Library, Level 2  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Manu  
**Minutes Taken By:** Musa

### Agenda
1. Sprint 5 demo - Focus Mode, Personal Tasks, Evolution
2. Pet animation state refinement discussion
3. Retrospective
4. Sprint 6 preview (Community Features)

### Discussion Notes

**Focus Mode Demo (Manu):**
- 25-minute countdown timer functional
- Pet sprite moves smoothly across the progress track
- On completion: coin balance updates without page reload (via context refetch)
- Team approved the design; minor feedback: add a subtle pulse animation to the pet sprite during focus

**Personal Tasks Demo (Musa+ Vincent):**
- Task list renders on Dashboard; can add, complete (with ✓), and delete tasks
- Coin balance updates on task complete - verified against backend
- **Issue:** Task due dates are not sorted - will add sort by `dueDate` in next sprint

**Evolution Demo (Aidil + Tao):**
- Evolution button appears on PetView when pet is at level cap
- Clicking triggers a confirmation modal, then calls `POST /pets/evolve`
- Pet image changes to next stage (Kid or Adult assets)
- **Issue:** After evolution, pet animation state was not resetting to `normal` - bug noted

**Animation State Discussion (Aidil):**
- Current animation states: `idle`, `eating`, `playing`, `sleeping`, `sad`
- Removed `resting` and `greeting` states (unused)
- Added `cracked-egg` animation for evolution transition
- **Decision:** Emotion states (sad, sleeping) should persist across login/logout - tracked via backend flag

**Retrospective:**
- ✅ Focus Mode fully functional with coin reward
- ✅ Personal task CRUD integrated end-to-end
- ⚠️ Pet animation state reset on evolution is a bug - assigned to Aidil
- ⚠️ Task list sorting not implemented - deferred to Sprint 6

### Action Items

| Action | Owner | Due |
|---|---|---|
| Fix pet animation state reset on evolution | Aidil| 26 Apr |
| Add pulse animation to pet during Focus Mode | Aidil | 26 Apr |
| Add sort by dueDate to task list | Manu | 26 Apr |
| Research P2P task escrow model design | Yang | 26 Apr |
| Plan community task page layout | Musa | 26 Apr |

---

*Previous Sprint: [Sprint 4](./Sprint-4-Meeting-Minutes.md) | Next Sprint: [Sprint 6](./Sprint-6-Meeting-Minutes.md)*

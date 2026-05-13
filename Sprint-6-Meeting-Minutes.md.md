# Sprint 6 Meeting Minutes - Community Features

**Sprint Duration:** 27 April – 3 May 2026  
**Sprint Goal:** Deliver the community task system (SystemTask + P2P with escrow + dispute), and integrate Redis caching for performance.

---

## Meeting 6.1 - P2P Escrow Design Review

**Date:** Tuesday, 28 April 2026  
**Time:** 3:00 PM – 4:30 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Yang  
**Minutes Taken By:** Musa

### Agenda
1. Walk through P2P Task + Escrow design
2. Review SystemTask API scope
3. Discuss dispute workflow
4. Redis caching strategy

### Discussion Notes

**P2P Task & Escrow (Musa):**
- When a user creates a P2P task, coins are automatically locked in a `TaskEscrow` record
- Escrow states: `pending → assigned → completed → released` (and `disputed` branch)
- On task creator approval of completion: coins transfer from escrow to assignee
- On dispute: both parties see a "disputed" status; admin can resolve via admin panel
- **Schema:**
  - `P2PTask`: `{ creator, assignee, title, description, rewardCoins, status, escrowId }`
  - `TaskEscrow`: `{ taskId, lockedCoins, status, createdAt }`
- **Decision:** Use a Mongoose transaction to atomically deduct coins from creator AND create escrow record
- Tao raised: what if creator has insufficient coins? → Pre-check balance before transaction; return 400 if insufficient

**SystemTask (Musa):**
- Admin-created tasks with fixed coin rewards and a deadline
- Any user can "apply" (join) a system task; on admin approval, coins released
- Simple state machine: `open → applied → approved`

**Dispute Workflow (Musa + Vincent):**
- Either party can raise dispute within 24 hours of task marked complete
- Admin sees dispute queue in admin panel (future stretch feature)
- For MVP: admin can call `POST /admin/disputes/:id/resolve` directly

**Redis Caching Strategy (Aidil):**
- Target endpoints for caching:
  1. `GET /dashboard/aggregate` (heavy DB join)
  2. `GET /pets/active` (frequent poll)
  3. `GET /store/items` (rarely changes)
  4. `GET /inventory` (changes on purchase/use)
- Cache invalidation strategy: on write operations to any of these, flush the relevant cache key
- TTL: 60 seconds for aggregate, 30 seconds for pet, 300 seconds for store items

### Action Items

| Action | Owner | Due |
|---|---|---|
| Implement `SystemTask` and `P2PTask` Mongoose models | Vincent| 30 Apr |
| Implement `TaskEscrow` Mongoose model | Vincent | 30 Apr |
| Implement SystemTask API (CRUD + apply workflow) | Vincent | 30 Apr |
| Implement P2P Task API (create with escrow, apply, complete, dispute) | Vincent | 30 Apr |
| Research Redis client setup for Node.js (`ioredis`) | Aidil| 29 Apr |
| Begin Community Task page UI design | Musa | 30 Apr |

---

## Meeting 6.2 - Community Features Demo & Caching Benchmark

**Date:** Friday, 1 May 2026  
**Time:** 2:00 PM – 4:00 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Yang  
**Minutes Taken By:** Musa

### Agenda
1. Demo P2P task and escrow flow
2. Demo SystemTask browsing
3. Redis caching implementation review
4. Retrospective and Sprint 7 preview

### Discussion Notes

**P2P Task Demo (Yang):**
- Created a P2P task as User A → coins deducted and held in `TaskEscrow`
- User B applied; User A approved → User B assigned
- User B marked complete; User A approved → coins released to User B ✅
- **Dispute path:** User A disputed after marking complete - task status set to `disputed`, escrow frozen ✅
- **Issue:** `POST /p2p-tasks/:id/dispute` was missing auth middleware - hotfix applied by Vincent

**SystemTask Demo (Yang):**
- Admin can create a SystemTask via `POST /admin/system-tasks`
- Users browse open tasks on Community page; can apply with one click
- Admin approves → coins awarded ✅

**Redis Caching (Yang):**
- `ioredis` client connected to Redis Cloud
- Dashboard aggregate endpoint: cache hit returning in ~8ms vs ~220ms uncached
- Store items cache: TTL 300s, invalidated on `POST /store/purchase`
- Load test results shared (see README for figures):
  - Without cache: 837 req/s, 1.16MB DB read
  - With Redis Cloud: 2k req/s, 2.5MB read (effective cache hit rate ~76%)
  - Local Docker Redis: 76k req/s (best case)

**Retrospective:**
- ✅ P2P escrow system fully functional (create, apply, complete, dispute)
- ✅ SystemTask browsing and application working
- ✅ Redis caching implemented on 4 key endpoints
- ⚠️ Missing auth middleware on one dispute route - caught in review; need stricter pre-merge checklist
- ⚠️ Community Task page UI is still basic - Musa to polish in Sprint 7

### Action Items

| Action | Owner | Due |
|---|---|---|
| Fix and document Redis cache invalidation patterns | Yang | 3 May |
| Polish Community Task page UI | Musa | 3 May |
| Create P2P task creation modal UI | Musa | 3 May |
| Add pre-merge checklist to PR template (auth middleware check) | Vincent | 3 May |
| Begin writing Supertest API tests | Tao | 3 May |

---

*Previous Sprint: [Sprint 5](./Sprint-5-Meeting-Minutes.md) | Next Sprint: [Sprint 7](./Sprint-7-Meeting-Minutes.md)*

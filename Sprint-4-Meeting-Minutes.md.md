# Sprint 4 Meeting Minutes - Pet, Store & Inventory

**Sprint Duration:** 13 April – 19 April 2026  
**Sprint Goal:** Deliver the complete pet adoption, store purchase, and inventory feeding loop - fully integrated between frontend and backend.

---

## Meeting 4.1 - Backend Model Review

**Date:** Tuesday, 14 April 2026  
**Time:** 3:00 PM – 4:15 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Tao  
**Minutes Taken By:** Musa

### Agenda
1. Review Mongoose model designs
2. Discuss store purchase atomicity (Mongoose sessions/transactions)
3. Align on API response shapes for frontend consumption
4. Pet evolution threshold discussion

### Discussion Notes

- **Tao** walked through the four new Mongoose schemas:
  - `PetSpecies` - species metadata, stage definitions, XP thresholds per stage
  - `UserPet` - user ↔ pet instance (activeXP, level, currentStage, stateFlags)
  - `StoreItem` - item metadata (name, type, price, effect value, image key)
  - `UserInventory` - user ↔ item collection (itemId, quantity)
- **Discussion:** Store purchase must be atomic - deduct coins AND add item in a single operation or neither
  - **Decision:** Use **Mongoose sessions and transactions** via `withTransaction()`
  - Vincent offered to review Tao's implementation for correctness
- **API response shapes agreed:**
  - Pet endpoints return a flat object: `{ petId, species, stage, level, xp, maxXp, imageKey, stateFlags }`
  - Store endpoints return: `{ items: [...] }` for GET, `{ newCoinBalance, updatedInventory }` for POST
- **Pet evolution thresholds:** Level 4 → evolution from Egg to Kid; Level 9 → Kid to Adult
  - Growth "freezes" at cap; user must manually trigger evolution
  - Yang asked how this is communicated to the user - **Decision:** badge/button appears on PetView card when evolution is available

### Action Items

| Action | Owner | Due |
|---|---|---|
| Implement Pet API routes (adopt, fetch active, feed) | Tao | 16 Apr |
| Implement Store API routes (fetch all, purchase with transaction) | Tao | 16 Apr |
| Implement Inventory API routes (fetch, use item) | Tao | 16 Apr |
| Review Mongoose transaction implementation | Vincent | 17 Apr |
| Begin PetView animation component with Framer Motion | Aidil | 16 Apr |

---

## Meeting 4.2 - Frontend Integration & Evolution Demo

**Date:** Thursday, 17 April 2026  
**Time:** 4:00 PM – 5:30 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Aidil  
**Minutes Taken By:** Musa

### Agenda
1. Demo Pet, Store, Inventory UI components
2. Integration testing: frontend → backend
3. Discuss pet animation states
4. Sprint 4 retrospective

### Discussion Notes

**Demo by Aidil:**
- `PetView` component renders animated pet image using Framer Motion
  - Animation states defined: `idle`, `eating`, `playing`, `sleeping`, `sad`
  - Pet image changes based on `species + stage + state` lookup key
- `StoreModal` shows item grid with price tags; clicking an item opens a purchase confirmation dialog
- `InventoryModal` shows owned items; Aidil noted the current "Feed" button design - **raised question:** should feeding require a confirmation step?
  - **Decision:** Replace single-click feed button with double-click to feed (reduces accidental feeds) - to be implemented in a later sprint
- Tao demoed all three API groups working in Insomnia; Mongoose transaction verified with Vincent
- **Integration issue found:** Frontend `services/petService.js` was sending wrong endpoint path (`/pet/active` vs `/pets/active`)
  - Fixed immediately during meeting

**Retrospective:**
- ✅ All Mongoose models and API routes completed on time
- ✅ PetView, StoreModal, InventoryModal UI components built
- ⚠️ Integration testing revealed two endpoint path mismatches - agreed to add a shared `constants/apiRoutes.js` file to avoid future drift
- 💡 Yang suggested starting Redis caching research this sprint as a stretch goal

### Action Items

| Action | Owner | Due |
|---|---|---|
| Create `constants/apiRoutes.js` with all endpoint paths | Vincent | 18 Apr |
| Integrate PetView + StoreModal + InventoryModal into Dashboard | Manu, Aidil | 19 Apr |
| Wire pet adoption flow (species selection → first pet) | Aidil, Tao | 19 Apr |
| Research Redis integration options for later sprint | Yang | 19 Apr |

---

*Previous Sprint: [Sprint 3](./Sprint-3-Meeting-Minutes.md) | Next Sprint: [Sprint 5](./Sprint-5-Meeting-Minutes.md)*

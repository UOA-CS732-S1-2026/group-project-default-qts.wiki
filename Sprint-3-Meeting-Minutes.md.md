# Sprint 3 Meeting Minutes - Auth & Core Dashboard MVP

**Sprint Duration:** 6 April - 12 April 2026  
**Sprint Goal:** Deliver working user authentication (register/login/JWT), a protected Dashboard layout, and the User Profile page.

---

## Meeting 3.1 - Auth Progress Check

**Date:** Tuesday, 7 April 2026  
**Time:** 3:00 PM - 4:00 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Vincent  
**Minutes Taken By:** Musa

### Agenda
1. Review auth backend progress
2. Demo backend endpoints with Postman/Insomnia
3. Discuss AuthContext design
4. Seeder script status

### Discussion Notes

- **Vincent** demoed working `/api/auth/register` and `/api/auth/login` endpoints via Insomnia
  - User schema includes: `email`, `password` (bcrypt hashed), `coins` (default 50), `role` (user/admin)
  - JWT signed with `JWT_SECRET` from `.env`, 7-day expiry
  - JWT middleware (`authMiddleware.js`) protects all non-auth routes
- **Manu** shared design for `AuthContext`:
  - Stores `user`, `token` in state + `localStorage`
  - Exposes `login()`, `logout()`, `isAuthenticated` boolean
  - Axios interceptor auto-attaches `Authorization: Bearer <token>` header on every request
  - 401 responses auto-trigger logout and redirect to `/login`
- **Tao** confirmed seeder script outline:
  - 6 NZ-native pet species (Kiwi, Kea, Tuatara, Weta, Pukeko, Fantail)
  - Each species has Egg / Kid / Adult stages with corresponding XP thresholds
- **Aidil** raised concern about consistent button and card styles across pages - agreed to define reusable `.btn`, `.card`, `.modal-overlay` classes in global CSS

### Action Items

| Action | Owner | Due |
|---|---|---|
| Build Login & Register page UI components | Manu | 9 Apr |
| Implement AuthContext and wire to App.jsx | Manu | 9 Apr |
| Build `/api/user/profile` GET & PUT routes | Vincent | 9 Apr |
| Complete pet species seeder (`npm run seed`) | Tao | 9 Apr |
| Draft Dashboard layout with sidebar and stats bar | Manu | 10 Apr |

---

## Meeting 3.2 - Sprint 3 Review & Frontend Integration

**Date:** Friday, 10 April 2026  
**Time:** 2:00 PM – 3:30 PM  
**Location:** University of Auckland Library, Level 2  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Manu  
**Minutes Taken By:** Musa

### Agenda
1. Demo auth flow end-to-end (frontend + backend)
2. Review Dashboard layout
3. Discuss Sprint 4 scope (Pet, Store, Inventory)
4. Retrospective: what went well, what needs improvement

### Discussion Notes

**Demo:**
- Manu demonstrated complete register → login → dashboard navigation flow
- JWT stored in `localStorage`; protected routes redirect unauthenticated users to `/login`
- Dashboard layout visible: sidebar with nav links, top stats bar (coin balance, pet level)
- Profile page accessible from sidebar - Vincent's PUT endpoint working for username update

**Retrospective:**
- ✅ Auth backend & JWT middleware delivered on time
- ✅ AuthContext and Axios interceptor working well
- ⚠️ Dashboard layout is a placeholder - pet view component not yet built
- ⚠️ `npm run seed` must be run manually before any pet adoption; need to document this in README
- 💡 Aidil suggested moving all colour/font tokens to CSS custom properties (`:root`) rather than repeated inline values - **agreed**

**Sprint 4 Planning:**
- Tao to build all pet, store, and inventory Mongoose models and API routes
- Aidil to build all corresponding UI components (PetView, StoreModal, InventoryModal)
- Manu and Aidil to integrate these into Dashboard by end of sprint
- Goal: a user should be able to adopt a pet, buy food from the store, and feed it

### Action Items

| Action | Owner | Due |
|---|---|---|
| Move all tokens to CSS `:root` custom properties | Aidil | 12 Apr |
| Document `npm run seed` requirement in README | Manu | 12 Apr |
| Create Mongoose models for PetSpecies, UserPet, StoreItem, UserInventory | Tao | 12 Apr |
| Sketch PetView and StoreModal component designs | Aidil | 12 Apr |

---

*Previous Sprint: [Sprint 2](./Sprint-2-Meeting-Minutes.md) | Next Sprint: [Sprint 4](./Sprint-4-Meeting-Minutes.md)*

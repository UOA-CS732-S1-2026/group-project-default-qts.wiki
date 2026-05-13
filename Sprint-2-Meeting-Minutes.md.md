# Sprint 2 Meeting Minutes — Project Skeleton & Environment Setup

**Sprint Duration:** 30 March – 5 April 2026  
**Sprint Goal:** Bootstrap both frontend and backend projects, establish shared development environment, and define the folder/component architecture.

---

## Meeting 2.1 — Environment Setup Sync

**Date:** Tuesday, 31 March 2026  
**Time:** 3:00 PM – 4:00 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Vincent  
**Minutes Taken By:** Musa

### Agenda
1. Confirm each member has Node.js and Git configured correctly
2. Walk through the bootstrapped repo structure
3. Agree on shared coding conventions (ESLint, Prettier)
4. Discuss folder structure for frontend and backend

### Discussion Notes

- Manu confirmed the **React + Vite** project was bootstrapped and pushed to `main`
- Vincent confirmed the **Express** server scaffold was pushed with a working `app.js` and health-check route `/api/health`
- Tao confirmed MongoDB Atlas cluster is running; `.env.example` committed (no secrets)
- Discussed folder structure for frontend:
  - `src/components/` — reusable UI components
  - `src/pages/` — top-level page components
  - `src/context/` — React Context providers (Auth, Tasks, Pomodoro)
  - `src/hooks/` — custom hooks
  - `src/services/` — API fetch wrappers
  - `src/utils/` — helper functions
- **Decision:** Use **CSS Modules** alongside global CSS design tokens; avoid Tailwind
- Agreed to use **Axios** in the frontend for API calls
- **Issue raised:** Aidil noted that Framer Motion version must be pinned to avoid breaking changes — agreed to use `framer-motion@11`

### Action Items

| Action | Owner | Due |
|---|---|---|
| Push `.env.example` for backend and frontend | Yang | 1 Apr |
| Configure ESLint + Prettier in both frontend and backend | Vincent | 1 Apr |
| Implement React Router with page stubs (Landing, Dashboard, Profile, Focus) | Manu, Musa | 3 Apr |
| Build global CSS design system (colours, fonts, spacing tokens) | Aidil | 3 Apr |

---

## Meeting 2.2 — Sprint 2 Review & Sprint 3 Planning

**Date:** Thursday, 2 April 2026  
**Time:** 4:00 PM – 5:00 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Manu  
**Minutes Taken By:** Musa

### Agenda
1. Sprint 2 progress check
2. Demo of current repo state
3. Sprint 3 planning (auth + dashboard MVP)
4. Identify dependencies & risks

### Discussion Notes

**Sprint 2 Progress:**
- ✅ Vite React app bootstrapped with React Router — Manu
- ✅ Express server with health check route — Vincent
- ✅ MongoDB connection via Mongoose with `.env` config — Tao
- ✅ Page stubs created (Landing, Dashboard, Profile, Focus) — Manu, Musa
- ✅ Global CSS design tokens committed (warm earthy palette inspired by NZ native fauna) — Aidil
- 🔄 ESLint config still in progress — Vincent (will complete today)

**Sprint 3 Planning:**
- Priority: get login/register working end-to-end before anything else
- Vincent to own the entire auth backend (User model, `/auth/register`, `/auth/login`, JWT middleware)
- Manu to build Login/Register UI, AuthContext, and the Dashboard layout
- Musa to build User Profile page UI
- Tao to write seeder scripts for pet species and store items

**Risks identified:**
- JWT token expiry handling on frontend — Manu to add an Axios interceptor for 401 errors
- Need to decide password hashing library: agreed on **bcrypt** (not bcryptjs, for Node.js native bindings)

### Action Items

| Action | Owner | Due |
|---|---|---|
| Complete ESLint configuration | Vincent | 3 Apr |
| Begin User Mongoose model | Vincent | 5 Apr |
| Sketch Login/Register page designs | Manu | 5 Apr |
| Write seeder script outline (pet species list) | Tao | 5 Apr |

---

*Previous Sprint: [Sprint 1](./Sprint-1-Meeting-Minutes.md) | Next Sprint: [Sprint 3](./Sprint-3-Meeting-Minutes.md)*

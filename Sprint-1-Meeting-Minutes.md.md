# Sprint 1 Meeting Minutes - Planning & Scope Definition

**Sprint Duration:** 23 March - 29 March 2026  
**Sprint Goal:** Align on project scope, finalise tech stack, set up project infrastructure, and define frontend/backend working groups.

---

## Meeting 1.1 - Project Kickoff

**Date:** Tuesday, 24 March 2026  
**Time:** 3:00 PM - 4:00 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Vincent  
**Minutes Taken By:** Musa

### Agenda
1. Introduction & team formation
2. Brainstorm project idea
3. Agree on core concept
4. Preliminary tech stack discussion

### Discussion Notes

- Team introduced themselves and discussed background experience (React, Node.js, MongoDB)
- Brainstormed multiple ideas: recipe sharing app, study buddy tool, and a gamified task manager
- **Decision:** Proceed with a gamified productivity app with virtual pets - working name "GrowFriend"
- Core idea: users earn coins by completing tasks and Focus Mode sessions, spend coins on store items, and use those items to grow and evolve virtual pets.
- Discussed whether to use Next.js or Vite+React - opted for **React + Vite** for simpler setup and faster HMR
- **Decision:** Backend will use **Node.js + Express + MongoDB Atlas** with JWT-based auth

### Action Items

| Action | Owner | Due |
|---|---|---|
| Set up GitHub repository with branch protection rules | Vincent | 25 Mar |
| Draft initial project proposal document | All (async) | 27 Mar |
| Research Framer Motion for pet animations | Aidil | 26 Mar |
| Research MongoDB Atlas free tier limits | Tao | 26 Mar |

---

## Meeting 1.2 - Scope Finalisation & Role Assignment

**Date:** Friday, 27 March 2026  
**Time:** 2:00 PM - 3:30 PM  
**Location:** University of Auckland Library 
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Manu  
**Minutes Taken By:** Musa

### Agenda
1. Review initial wireframe sketches
2. Finalise feature scope for the prototype
3. Assign team roles and sprint ownership
4. Establish meeting cadence

### Discussion Notes

- Manu and Aidil shared rough sketches of Landing page, Dashboard, and Pet View
- **Features agreed for MVP:**
  - User registration & login (JWT)
  - Dashboard with pet view, coin balance, task list
  - Personal tasks (CRUD)
  - Pet adoption, feeding, and evolution (Egg → Kid → Adult)
  - Focus Mode (Pomodoro timer with pet animation)
  - Virtual store & inventory
  - Community tasks (SystemTask & P2P)
- **Stretch goals:** Redis caching, dispute system
- Development responsibilities were grouped into a Frontend Group and a Backend Group, while integration, testing, and final bug fixing remained shared responsibilities.
- **Decision:** Two meetings per week - mid-week check-in (Tue/Wed) and end-of-week review (Thu/Fri)
- The team agreed to organise development work into a Frontend Group and a Backend Group, with shared responsibility for integration, testing, and final bug fixing.

### Action Items

| Action | Owner | Due |
|---|---|---|
| Create GitHub Projects board with sprint columns | Vincent | 28 Mar |
| Set up MongoDB Atlas cluster & share connection string template | Yang, Tao | 29 Mar |
| Begin wireframe refinement for Landing & Dashboard | Manu, Aidil, Yang | 29 Mar |
| Draft README outline with team info and tech stack | Manu | 29 Mar |
| Write Sprint 1 meeting minutes to Wiki | Musa | 29 Mar |

---

*Next Sprint: [Sprint 2 - Project Skeleton & Environment Setup](./Sprint-2-Meeting-Minutes.md)*

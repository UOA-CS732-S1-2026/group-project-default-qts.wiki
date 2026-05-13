# Sprint 2 Meeting Minutes - Project Skeleton & Environment Setup

**Sprint Duration:** 30 March - 5 April 2026  
**Sprint Goal:** Bootstrap the frontend and backend projects, establish the shared development environment, and define the initial folder and integration structure.

---

## Meeting 2.1 - Environment Setup Sync

**Date:** Tuesday, 31 March 2026  
**Time:** 3:00 PM - 4:00 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Vincent  
**Minutes Taken By:** Musa

### Agenda
1. Confirm each member has Node.js and Git configured correctly
2. Walk through the initial repository structure
3. Agree on shared coding conventions
4. Discuss frontend and backend folder structure

### Discussion Notes

- The team confirmed that all members could clone the repository and run the project locally.
- The **Frontend Group** confirmed that the React + Vite project had been bootstrapped.
- The **Backend Group** confirmed that the Express backend scaffold had been created with an initial server entry file and basic health-check route.
- MongoDB Atlas setup was discussed, including the use of `.env` files for local configuration.
- The team agreed that `.env.example` files should be committed, but real secrets should never be pushed to GitHub.
- Discussed initial frontend folder structure:
  - `src/components/` - reusable UI components
  - `src/pages/` - top-level page components
  - `src/context/` - React Context providers
  - `src/hooks/` - custom hooks
  - `src/services/` - API request wrappers
  - `src/utils/` - helper functions
- Discussed initial backend folder structure:
  - `controllers/` - request handling logic
  - `routes/` - Express route definitions
  - `models/` - Mongoose schemas and models
  - `middleware/` - authentication and error handling middleware
  - `config/` - database and environment configuration
- **Decision:** Use React Router for page navigation.
- **Decision:** Use Axios or shared API service functions for frontend-backend requests.
- **Decision:** Use global CSS design tokens and component-level CSS files to keep styling consistent.
- **Decision:** Avoid Tailwind to reduce setup complexity and keep the visual style consistent across the team.

### Action Items

| Action | Owner | Due |
|---|---|---|
| Push `.env.example` files for frontend and backend | Backend Group | 1 Apr |
| Configure basic linting and formatting rules | Backend Group | 1 Apr |
| Implement React Router with page stubs for Landing, Dashboard, Profile, and Focus | Frontend Group | 3 Apr |
| Build initial global CSS design tokens for colours, fonts, and spacing | Frontend Group | 3 Apr |
| Confirm MongoDB Atlas connection works locally | Backend Group | 3 Apr |

---

## Meeting 2.2 - Sprint 2 Review & Sprint 3 Planning

**Date:** Thursday, 2 April 2026  
**Time:** 4:00 PM - 5:00 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Manu  
**Minutes Taken By:** Musa

### Agenda
1. Review Sprint 2 progress
2. Demo the current repository state
3. Plan Sprint 3 auth and dashboard work
4. Identify dependencies and risks

### Discussion Notes

**Sprint 2 Progress:**
- React + Vite frontend was successfully bootstrapped.
- React Router page stubs were created for the main planned pages.
- Express backend scaffold was created with a basic server entry point.
- MongoDB Atlas connection was tested through Mongoose using local environment variables.
- `.env.example` files were prepared to document required environment variables.
- Initial frontend and backend folder structures were agreed.
- Global CSS design tokens were started for consistent colours, spacing, and layout.

**Sprint 3 Planning:**
- Priority for Sprint 3 is to make login/register work end-to-end.
- Backend Group will focus on:
  - User model
  - Register/login routes
  - JWT authentication middleware
  - Basic user/profile route
- Frontend Group will focus on:
  - Login and Register pages
  - AuthContext or equivalent auth state handling
  - Protected route behaviour
  - Initial Dashboard layout
- Seed data planning was discussed for pet species and store items, because later pet adoption and store flows depend on stable starter data.

**Risks Identified:**
- JWT token handling needs to be consistent between frontend and backend.
- Environment variables may cause local setup issues if not documented clearly.
- Frontend may initially rely on mock data until backend endpoints are available.
- Pet species and store item seed data must be created before Sprint 4 integration.

### Action Items

| Action | Owner | Due |
|---|---|---|
| Complete basic linting/formatting setup | Vincent | 3 Apr |
| Begin User Mongoose model and auth route planning | Backend Group | 5 Apr |
| Sketch Login/Register page designs | Frontend Group | 5 Apr |
| Draft seed data structure for pet species and store items | Backend Group | 5 Apr |
| Prepare Sprint 3 task list for auth and dashboard integration | All members | 5 Apr |

---

*Previous Sprint: [Sprint 1](./Sprint-1-Meeting-Minutes.md) | Next Sprint: [Sprint 3](./Sprint-3-Meeting-Minutes.md)*
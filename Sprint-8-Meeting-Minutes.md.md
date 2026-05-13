# Sprint 8 Meeting Minutes - Deployment & Final Polish

**Sprint Duration:** 11 May - 17 May 2026  
**Sprint Goal:** Deploy the full application to production (Vercel + Render), complete final UI polish, finalise documentation, and prepare the project for submission.

---

## Meeting 8.1 - Deployment Setup & Pre-Submission Checklist

**Date:** Tuesday, 12 May 2026  
**Time:** 3:00 PM - 4:30 PM  
**Location:** Discord Voice Channel  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** Yang  
**Minutes Taken By:** Musa

### Agenda
1. Walk through Vercel and Render deployment plans
2. Environment variable audit
3. Final bug list review
4. Documentation and submission checklist

### Discussion Notes

**Deployment Plan (Yang):**
- **Frontend → Vercel:**
  - Connect GitHub repo to Vercel; set root directory to `frontend/`
  - Build command: `npm run build`; output directory: `dist/`
  - Environment variable: `VITE_API_BASE_URL=https://growfriend-api.onrender.com`
- **Backend → Render:**
  - New Web Service on Render; root directory `backend/`
  - Start command: `node app.js`
  - Environment variables: `MONGO_URI`, `JWT_SECRET`, `REDIS_URL`, `PORT=5001`
  - Free tier: spins down after 15 min inactivity (~30s cold start)
- **Redis Cloud:**
  - Already provisioned in Sprint 6; `REDIS_URL` pointing to Redis Cloud instance in production

**Environment Variable Audit:**
- All secrets confirmed in Render and Vercel dashboards - no secrets in codebase
- `.env.example` files up to date for both frontend and backend
- `npm run seed` must be run once against the production Atlas DB - Yang to run after Render deploy

**Final Bug List:**
| Bug | Severity | Owner | Status |
|---|---|---|---|
| Pet state resets to `normal` on page hard refresh | Medium | Aidil | ✅ Fixed |
| Coin balance sometimes shows stale value after Pomodoro | Low | Manu | ✅ Fixed |
| P2P task list doesn't paginate (performance for large sets) | Low | Yang | ✅ Fixed |
| Mobile layout issue | Low | Tao | ✅ Fixed |

**Submission Checklist Reviewed:**
- ✅ Working deployed app (Vercel + Render)
- ✅ README with setup instructions, features, tech stack, team
- ✅ Wiki with meeting minutes and task breakdown
- ✅ Automated tests with passing results
- ✅ Git history showing contributions from all 6 members
- 🔄 Final README polish

### Action Items

| Action | Owner | Due |
|---|---|---|
| Deploy frontend to Vercel | Yang | 13 May |
| Deploy backend to Render | Yang | 13 May |
| Run `npm run seed` against production MongoDB Atlas | Yang | 13 May |
| Fix pet state hard refresh bug | Aidil | 14 May |
| Fix coin balance stale value after Pomodoro | Manu | 14 May |
| Fix mobile layout at 768px breakpoint | Aidil | 14 May |
| Final README update (add load test results, deployment links) | Manu | 14 May |
| Record demo video | All | 15 May |
| Finalise Wiki (all meeting minutes) | Musa | 15 May |

---

## Meeting 8.2 - Final Review & Project Submission

**Date:** Thursday, 15 May 2026  
**Time:** 3:00 PM – 5:00 PM  
**Location:** University of Auckland Library, Level 2  
**Attendees:** Musa, Aidil, Manu, Yang, Vincent, Tao  
**Facilitator:** All (open discussion)  
**Minutes Taken By:** Musa

### Agenda
1. Confirm deployed app is fully functional
2. Final demo walkthrough
3. Review README and Wiki completeness
4. Project retrospective
5. Any remaining action items

### Discussion Notes

**Deployment Confirmation:**
- **Frontend:** https://growfriend-project.vercel.app/ - live and accessible ✅
- **Backend:** https://growfriend-api.onrender.com/ - live (free tier cold start ~30s) ✅
- `npm run seed` run successfully on production Atlas - all pet species and store items seeded ✅
- All environment variables confirmed correct in both platforms ✅

**Final Demo Walkthrough:**
- Yang walked through the full user journey on the live deployed app:
  1. Register new user → login ✅
  2. Adopt first pet (Kiwi, Egg stage) ✅
  3. Browse store → buy food (Mongoose transaction debits coins) ✅
  4. Open inventory → double-click food → confirmation dialog → feed pet ✅
  5. Pet gains XP and levels up ✅
  6. Start 25-minute Focus Mode → pet moves across track → session complete → 10 coins awarded ✅
  7. Create a personal task → mark complete → coins awarded ✅
  8. Browse community system tasks → apply → admin approves ✅
  9. Create a P2P task (coins locked in escrow) → another user applies and completes → coins released ✅
  10. Pet hits evolution cap (Level 4) → evolution modal → pet evolves to Kid stage ✅

**README & Wiki Review:**
- Manu walked through README sections - all links, commands, and feature descriptions verified
- Musa confirmed all 8 sprint meeting minutes committed to `Wiki/` folder
- Task breakdown document covers all sprints and assignees

**Final Bug Status:**
| Bug | Status |
|---|---|
| Pet state hard refresh bug | ✅ Fixed |
| Coin balance stale after Pomodoro | ✅ Fixed |
| Mobile layout issue | ✅ Fixed |
| P2P task pagination | ✅ Fixed |

**Final Retrospective - What We Learned:**

| Category | Notes |
|---|---|
| 💡 Technical | Mongoose transactions are essential for any financial-like operation; Redis caching provided significant throughput improvements |
| 💡 React | Context + custom hooks pattern scaled well across 6 team members without state management conflicts |
| 💡 Collaboration | Two meetings per week kept the team aligned; the PR review process caught several auth bugs early |
| ⚠️ Challenges | Free-tier Render cold starts are noticeable; Redis Cloud free tier has request limits |
| 🌟 Proud of | The escrow dispute system is far beyond a typical student prototype; the pet animation system adds genuine delight |

**Team Recognition:**
- All 6 members contributed meaningfully to both frontend and backend layers
- Git commit history reflects distributed, consistent contributions throughout the 8-week sprint cycle

### Final Bug Fixes and Polish Based on Recent Commits

| Area | Issue / Improvement | Evidence from Commit History | Status |
|---|---|---|---|
| Inventory UI | Inventory modal rendering issue on iOS / narrow screens | `fix ios rendering wrong inventory`, PR #113 / #114 | Fixed |
| Inventory CSS cleanup | Removed obsolete `InventoryModalOldOne.css` after replacement CSS was confirmed | PR #115 | Fixed |
| Random egg unlock rule | Prevented users from purchasing a new random egg before having a max-level / growth-ready pet | PR #109, `Fix the issue that user should not purchase new egg before one max-level-growthpoint pet` | Fixed |
| Dashboard shortcuts | Adjusted tooltip appearance for store/inventory dashboard icons | `adjust the tooltip for dashboard shortcuts` | Fixed |
| Redis documentation | Redis setup instructions and README documentation refined | `minor change in the redis setup`, `added redis instructions` | Updated |
| Tests | Added more tests after frontend bug fixes | `Added more tests for the updated frontend after bug fix` | Updated |

---

**🎉 GrowFriend v1.0.0 submitted. Well done, Team DefaultQTs!**

---

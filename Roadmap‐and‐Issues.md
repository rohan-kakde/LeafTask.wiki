# LeafTask — Roadmap & Issue Execution Plan

Personal study and build tracker mapping out the backlog bugs, enhancements, and milestones for **LeafTask** beyond `v1.0.0`.

---

## Phase 1: Backlog Bugs (Database & Auth Consistency)

1. **Move Academic Trackers Out of `localStorage` into SQLite**
   - Timetable, attendance, exam targets, and club events currently rely on browser `localStorage` rather than `DataBase/leaf.db`.
   - Plan: Add corresponding SQLite tables and REST endpoints so state persists reliably across browsers and sessions.

2. **Persist Password Changes in SQLite (`users` table)**
   - Password updates currently write to `localStorage` instead of updating the `users` table in `leaf.db`.
   - Plan: Add an endpoint that updates the user's password in SQLite so authentication state stays in sync.

---

## Phase 2: Security, Config & Task Workflows

- **Hash Passwords:** Replace plaintext credential storage with hashed passwords (`crypto.scryptSync` / `timingSafeEqual` or `bcrypt`) during registration and login.
- **Configurable Port & `API_BASE`:** Support `process.env.PORT || 3000` in `Backend/server.js` and keep `API_BASE` in `Frontend/script.js` easy to configure in one spot.
- **Task Editing & Date Filters:** Add a `PUT /api/tasks/:id` route and UI controls to edit existing tasks, plus `Due Today` and `Overdue` filter options.

---

## Phase 3: Student Utilities & Polish

- **75% Attendance Calculator:** Show how many consecutive classes are needed to reach `75%` attendance when below threshold (and optionally how many can be missed when at or above `75%`).
- **JSON Export / Import:** Allow downloading and restoring a `.json` backup of tasks and academic tracker records.
- **Visual Documentation:** Add UI screenshots to `README.md` so visitors can preview the workspace immediately.

---

## Links
- Back to [[Home]]
- See [[API-and-Database]]
- See [[Frontend-and-UI-Notes]]
- See [[Debugging-Log]]
# LeafTask — Frontend & UI Notes

Personal study notes on how `Frontend/main.html`, `Frontend/script.js`, and `Frontend/style.css` work together in **LeafTask**, along with browser behavior and planned fixes.

---

## Frontend File Responsibilities

- **`Frontend/main.html`**: Defines the page structure, onboarding/intro overlay, login/register view, task board controls, and modals/sections for student tools.
- **`Frontend/script.js`**: Handles client state, DOM selection/rendering, `fetch()` calls to `http://localhost:3000/api`, priority estimation logic, and temporary `localStorage` state.
- **`Frontend/style.css`**: Controls themes (Night/Day mode), card borders (Rainbow/Lime), layout spacing, and visual states.

---

## How Browser Execution Works Here

1. **Serve Over HTTP, Not `file://`:** Opening via VS Code Live Server (or a local HTTP server) avoids `file://` origin quirks and lets `fetch()` communicate cleanly with Express on port `3000`.
2. **Hard Refresh After JS Edits:** Press `Ctrl + F5` in the browser so cached `script.js` files don't hide recent fixes.
3. **Client State vs. Database:**
   - **Backed by SQLite (`leaf.db`)**: User registration/login and tasks (`GET`, `POST`, `PATCH`, `DELETE`).
   - **Currently in `localStorage`**: Timetable entries, attendance records, exam targets, club events, and password-change fallback keys—tracked as backlog bugs to migrate to SQLite.

---

## Key Frontend Lessons Learned

- **Check API Response Keys:** When `POST /api/tasks` returns the created task object, `script.js` can prepend it directly and re-render without missing properties (`id`, `title`, `priority`, `done`).
- **Keep Event Handlers Synced with State:** Update the underlying data array/state first, then call the render function so UI badges, filters, and completion states stay consistent.
- **Separate UI Styling from Logic:** Keep theme toggles and visual states in `style.css` / class toggles rather than hardcoding raw style strings everywhere.

---

## Links
- Back to [[Home]]
- See [[API-and-Database]] for endpoints and SQLite tables
# LeafTask — Debugging & Troubleshooting Log

Personal log of the main issues encountered while wiring **LeafTask** (`Frontend/`, `Backend/`, and `DataBase/leaf.db`) and how each one was resolved.

---

## 1. Backend Not Running / Wrong Folder
- **Symptom:** `fetch()` requests to `http://localhost:3000/api/...` failed or `npm start` threw path errors.
- **Root Cause:** Either the server process was stopped/not started yet, or `npm start` was run outside `Backend/`.
- **Fix:** Always run `npm install` and `npm start` inside `Backend/` and keep that terminal window open while testing.

## 2. Port Mismatch Between Frontend and Backend
- **Symptom:** Requests failed or hit the wrong origin when serving the frontend via VS Code Live Server (e.g., `:5500`) while the Express API ran on `:3000`.
- **Root Cause:** The static server port and the backend API port are separate processes.
- **Fix:** Point `API_BASE` in `Frontend/script.js` explicitly to `http://localhost:3000/api` and enable `cors()` in `Backend/server.js`.

## 3. Stale Frontend Script After Edits
- **Symptom:** Code changes in `Frontend/script.js` did not show up immediately in the browser.
- **Root Cause:** Browser caching of static JS files.
- **Fix:** Do a hard refresh (`Ctrl + F5`) after updating frontend files.

## 4. Missing Fields After Creating a Task
- **Symptom:** Newly created tasks did not render properly right away.
- **Root Cause:** Response shape from `POST /api/tasks` did not immediately match all fields expected by `render()`.
- **Fix:** Return the full created task record (`id`, `title`, `priority`, `done`) from `POST /api/tasks` and update client state cleanly before calling `render()`.

## 5. Keeping `node_modules` Out of Git
- **Symptom:** `Backend/node_modules/` contains thousands of files that slow down manual web uploads and bloat repositories.
- **Root Cause:** Dependencies should be installed locally rather than committed to version control.
- **Fix:** Keep `Backend/node_modules/` locally so `npm start` works, exclude it from Git uploads/commits, and restore packages on any machine using `npm install` inside `Backend/`.

---

## Links
- Back to [[Home]]
- See [[API-and-Database]]
- See [[Frontend-and-UI-Notes]]
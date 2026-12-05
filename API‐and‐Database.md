# LeafTask — API & SQLite Database Guide

This page documents the REST endpoints, request/response flow, and SQLite (`DataBase/leaf.db`) structure behind **LeafTask**.

---

## Database Layer (`DataBase/leaf.db` & `DataBase/data.sql`)

LeafTask uses **SQLite** for relational persistence alongside `DataBase/data.sql` for schema reference.

### Core Tables
- **`users`**: Stores registered student accounts (`id`, `username`, `password`, etc.).
- **`tasks`**: Stores tasks linked to users (`id`, `username`, `title`, `priority`, `done`, `dueDate`, `notes`, etc.).

### How Client and Database Interact
1. The browser UI in `Frontend/script.js` sends JSON requests to `http://localhost:3000/api/...` using `fetch()`.
2. `Backend/server.js` validates inputs, runs parameterized SQLite queries against `DataBase/leaf.db`, and returns JSON responses.
3. `Frontend/script.js` updates local UI state and re-renders the task list so changes survive page reloads (`F5`).

---

## REST API Endpoints (`http://localhost:3000/api`)

| Method | Route | Purpose |
| :--- | :--- | :--- |
| `POST` | `/api/register` | Register a new user account in SQLite |
| `POST` | `/api/login` | Authenticate an existing user |
| `GET` | `/api/tasks/:username` | Retrieve tasks belonging to `username` |
| `POST` | `/api/tasks` | Create a new task and return the saved record |
| `PATCH` | `/api/tasks/:id/toggle` | Toggle a task's completion (`done`) state |
| `DELETE` | `/api/tasks/:id` | Remove a task by ID |

---

## Common Integration Gotchas

- **Backend not running:** Ensure `npm start` was executed inside `Backend/` so port `3000` is listening before testing in the browser.
- **Cross-origin requests:** When opening `Frontend/main.html` from a local dev server port (such as `:5500`), keep `API_BASE` set to `http://localhost:3000/api` and `cors()` enabled on Express.
- **Response fields:** Always return complete task fields from `POST /api/tasks` so `render()` displays priority badges and states immediately.

---

## Related Pages
- Return to [[Home]] for repository setup and overview.
# LeafTask Wiki

Welcome to the documentation hub for **LeafTask**, a full-stack task manager and student productivity planner built with **HTML, CSS, and JavaScript**, **Node.js / Express**, and **SQLite**.

---

## Overview

LeafTask combines a student-focused task workspace with practical campus utilities:
- **Task Management:** Create, search, filter, complete, and delete tasks with keyword- and deadline-aware priority suggestions.
- **Student Utilities:** Exam countdown, weekly timetable, subject attendance tracker (`<75%` alert indicators), and club events.
- **Full-Stack Architecture:** Browser UI (`Frontend/`) communicating over HTTP/JSON with an Express REST API (`Backend/`) backed by SQLite (`DataBase/leaf.db`).

---

## Repository Structure

```text
LeafTask/
├── Backend/
│   ├── server.js         # Express API routes and SQLite connection (port 3000)
│   ├── package.json      # Dependencies (express, cors, sqlite3)
│   └── package-lock.json # Locked dependency versions
├── DataBase/
│   ├── leaf.db           # SQLite database file
│   └── data.sql          # SQL schema / reference
└── Frontend/
    ├── main.html         # Application markup, modals, and intro overlay
    ├── script.js         # Client state, DOM rendering, and API calls
    └── style.css         # Themes, layout, and card styling
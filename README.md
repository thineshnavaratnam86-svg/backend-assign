# backend-assign

# User Count Webserver

A simple full-stack web assignment built with **Node.js**, **Express**, **HTML**, **CSS**, and **JavaScript**. It serves a centered dashboard card from a `public` folder and connects the frontend to backend JSON endpoints.

## Features

- **Static File Serving:** Serves `index.html`, `style.css`, and `script.js` from the `public/` directory via `express.static("public")`.
- **Dynamic Frontend Fetch:** `script.js` calls `/user-count` on load, updates `#count` with the returned number, and displays `"Error"` if the request fails.
- JSON API Routes:
  - `GET /user-count` — Returns `{ "count": 15 }`.
  - `GET /about` — Returns a short description of the assignment.
  - `GET /status` — Confirms the server is running.
  - `GET /time` — Returns the current local time string (`new Date().toLocaleTimeString()`).

## Project Structure

```text
├── public/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── server.js
└── README.md

```

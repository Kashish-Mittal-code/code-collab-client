# Real-Time Code Collaboration Platform

**Duration:** Jan 2025 – Feb 2025  
**Technologies:** ReactJS, Node.js, Firebase, MongoDB

A non‑AI web-based platform for **real-time code collaboration** and sharing.  
- Multi-user editing with Firebase Realtime Database  
- Syntax highlighting (CodeMirror)  
- Version control (snapshots stored in MongoDB)  
- Comment threads on code

---

## Monorepo Layout

```
code-collab-platform/
  client/   # React + Vite frontend, CodeMirror editor, Firebase RTDB sync
  server/   # Node + Express API for comments & version history (MongoDB)
```

---

## Quick Start

### 1) Firebase (Realtime Database)
1. Create a Firebase project → enable **Realtime Database** in test mode.
2. Enable **Authentication → Sign-in method → Anonymous**.
3. Copy your Firebase Web App config and paste it into `client/src/services/firebase.js`.

### 2) MongoDB
- Create a **MongoDB Atlas** cluster and get a connection string.
- Put it in `server/.env` (see `.env.example`).

### 3) Run Locally

In one terminal:
```bash
cd server
npm install
npm run dev
```

In another terminal:
```bash
cd client
npm install
npm run dev
```

- Server runs on `http://localhost:4000`
- Client runs on `http://localhost:5173` (Vite default)

### 4) Deploy (fastest path)
- **Frontend (client)**: Deploy to **Vercel** or **Netlify** (build command: `npm run build`, output: `dist`).
- **Backend (server)**: Deploy to **Render**, **Railway**, or **Fly.io**. Provide `MONGODB_URI` env var.

Once deployed, you can share links like:
- Frontend: `https://<your-username>.vercel.app`
- Backend API: `https://<your-service>.onrender.com`

> Tip: In production, set `VITE_API_BASE` (in client) to your server URL.

---

## Screenshots (suggested)
- Editor with multiple cursors and live updates
- Comment panel with threads
- Version list with timestamps

---

## Scripts

**client**
- `npm run dev` — start Vite dev server
- `npm run build` — production build
- `npm run preview` — preview production build

**server**
- `npm run dev` — start with nodemon
- `npm start` — start server

---

## Features Checklist
- [x] Real-time collaborative editing (Firebase RTDB)
- [x] Syntax highlighting (CodeMirror)
- [x] Anonymous auth (Firebase)
- [x] Comment threads (MongoDB)
- [x] Version snapshots (MongoDB)
- [ ] Presence/active users (optional enhancement)
- [ ] Per-document permissions (optional)
- [ ] Multi-language syntax choose (optional)

---

## Notes
- This project is intentionally **non‑AI**. It relies on client-side editor + Firebase synchronization + a simple Express API for comments and versions.
- You may extend with JWT auth or Firebase Auth providers later.

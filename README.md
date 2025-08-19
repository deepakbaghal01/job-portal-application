# Job Portal (React + Express)

Quick start:

1) Install dependencies

Windows PowerShell may block npm scripts. Prefer CMD for installs:

```
cd "New folder"
cmd /c "cd server && npm i"
cmd /c "cd client && npm i"
```

2) Run the backend

```
cmd /c "cd server && npm run dev"
```

API base: `http://localhost:5000`

3) Run the frontend

```
cmd /c "cd client && npm run dev"
```

If needed, set API base via `.env` in `client`:

```
VITE_API_BASE=http://localhost:5000
```

Features:
- User: view jobs, apply to a job
- Admin: add job, delete job
- Data stored in JSON files under `server/data/` (swap to MongoDB later if desired)



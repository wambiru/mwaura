```markdown
# SACCO Portal — Runnable Starter

This repository contains a runnable starter for a SACCO/Small-group savings portal (meetings, savings, penalties, loans, reports). It is designed to be easy to start locally and production-ready concepts are included.

Quick start (local, Docker)
1. Copy backend/.env.example → backend/.env and edit values (set a strong JWT_SECRET and change ADMIN_PASSWORD).
2. docker compose up --build
3. Frontend: http://localhost:3000
   Backend API: http://localhost:4000
4. Seeded Super Admin:
   - Email: admin@local
   - Password: Passw0rd!
   Change the password right away.

Notes
- Local DB: SQLite (file stored in ./data/db.sqlite). For production, switch to PostgreSQL and update DATABASE_URL.
- To run migrations manually: docker compose exec backend node src/migrate.js
- To re-seed admin: docker compose exec backend node src/seed.js

Security
- Replace JWT_SECRET in backend/.env before exposing to the internet.
- Replace default admin password and create additional admin users.
- Do not commit .env with real secrets.

If you want, I can:
- Add SMS/email configuration and enable notifications.
- Harden authentication (password reset flows, TOTP).
- Add more UI pages and detailed loan amortization logic.
```

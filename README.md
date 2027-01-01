# Day 24 · Task 1 — Student Attendance Portal (State Persistence Local Storage)

Production-ready **Student Attendance Portal** app handling **60,000 records**.

## Run in One Command
```bash
npm start
```
Then open `http://localhost:3045`.

## Measured Performance
- **Test Suite (`npm test`, 2 tests including 60,000 records):** `917.2 ms`

## Security & CI
- Hardened `server.js` headers (`nosniff`, `DENY`), XSS query checks, and GitHub Actions CI (`.github/workflows/ci.yml`).

# UniHub Backend

Node.js + Express + TypeScript + SQLite backend for UniHub university activity portal.

## Setup

```bash
npm install
npm run dev
```

Server runs on http://localhost:3001

## Demo Accounts (password: password123)

| Email | Role |
|-------|------|
| student@unihub.sa | Student |
| leader@unihub.sa | Club Leader |
| admin@unihub.sa | Student Affairs Admin |
| venue@unihub.sa | Venue Officer |
| deputy@unihub.sa | Club Deputy |
| head@unihub.sa | Committee Head |

## API Endpoints

- POST /api/auth/login
- POST /api/auth/register
- GET  /api/auth/me
- GET/POST /api/events
- GET  /api/events/:id
- POST /api/events/:id/register
- PATCH /api/events/:id/status
- GET/POST /api/clubs
- POST /api/clubs/:id/join
- DELETE /api/clubs/:id/leave
- GET/POST /api/requests
- PATCH /api/requests/:id
- GET/POST /api/certificates
- GET /api/notifications
- PATCH /api/notifications/:id/read
- GET/PATCH /api/profile
- GET /api/profile/my-events
- GET /api/profile/my-clubs
- GET /api/admin/stats

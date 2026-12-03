# LeadFlow CRM — FUTURE_FS_02

A full-stack Client Lead Management System (Mini CRM) for Future Interns Full Stack Web Development Task 2.

## Task 2 features
- Lead listing with name, email, source, phone and company.
- Lead status updates: New, Contacted and Converted.
- Notes and follow-ups for every lead, including an optional due date.
- Secure admin sign-in and protected lead API routes.
- Create, read, update and delete leads.
- Search and status filters with a responsive dashboard.

## Stack
React + Vite, Node.js + Express, MongoDB + Mongoose, JWT + bcrypt.

## Run locally
1. Install Node.js 20+ and make a MongoDB database available.
2. Run `npm install` and `npm install --prefix server` from the project root.
3. Copy `server/.env.example` to `server/.env` and set MONGODB_URI, JWT_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD_HASH and CLIENT_ORIGIN.
4. Generate a bcrypt password hash with: `node -e "require('bcryptjs').hash('ChooseYourPassword',12).then(console.log)"`.
5. Run `npm run dev`. Frontend: http://localhost:5173. API health: http://localhost:5000/api/health.

Never commit real passwords, JWT secrets or environment files. Use a private database and HTTPS deployment for real client information.

## API
- POST /api/auth/login
- GET /api/leads
- POST /api/leads
- PUT /api/leads/:id
- DELETE /api/leads/:id
- POST /api/leads/:id/note
- POST /api/leads/:id/followups

All lead endpoints require a Bearer token.

## Deployment
Deploy the Express API and Vite frontend separately. Set CLIENT_ORIGIN on the API to the deployed frontend origin and VITE_API_URL at frontend build time to the API origin. Configure MongoDB Atlas and test login, lead CRUD, status changes, notes and follow-ups before sharing the live demo.

This is an internship learning project, not a fully audited production CRM. Add backups, audit logs, account management and a privacy policy before using real customer data.

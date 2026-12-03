# LeadFlow CRM deployment checklist

## 1. MongoDB Atlas
- Create a MongoDB Atlas cluster and database named `leadflow`.
- Create a database user with a strong password.
- Allow network access only from the backend host where possible. Avoid leaving unrestricted access enabled after setup.
- Copy the application connection URI and store it only as the backend environment variable `MONGODB_URI`.

## 2. Create the admin password hash
From the project root, run:

```bash
npm install --prefix server
node -e "require('./server/node_modules/bcryptjs').hash('YOUR-STRONG-PASSWORD', 12).then(console.log)"
```

Store the generated hash as `ADMIN_PASSWORD_HASH`. Set `ADMIN_EMAIL` to the admin email and set `JWT_SECRET` to a long, random secret. Never put the plain password or secrets in source files or GitHub.

## 3. Deploy the API
- Deploy the `server` directory as a Node.js service.
- Build/start command: `npm install && npm start` (run with the server directory as root).
- Set `PORT` using the host's provided port.
- Set `MONGODB_URI`, `JWT_SECRET`, `JWT_EXPIRES_IN=8h`, `ADMIN_EMAIL`, `ADMIN_PASSWORD_HASH`, and `CLIENT_ORIGIN` (the frontend's exact HTTPS origin).
- Verify `https://YOUR-API-HOST/api/health` returns JSON with status `ok`.

## 4. Deploy the frontend
- Deploy the repository root as a static Vite site.
- Build command: `npm install && npm run build`.
- Publish directory: `dist`.
- Set build environment variable `VITE_API_URL` to the API origin, with no trailing slash.
- Set the API's `CLIENT_ORIGIN` to the frontend's exact origin and redeploy the API.

## 5. Smoke test
- Sign in with the configured admin email and password.
- Create a test lead, edit it, change its status, add a note and a follow-up, search/filter it, then delete it.
- Confirm refresh retains saved leads and sign-out returns to the login screen.
- Remove test data before sharing a public demo.

## Security notes
This is an internship project, not a fully audited CRM. Use HTTPS, strong unique credentials, least-privilege database access and backups. Do not store real sensitive customer information until access controls, audit logging, privacy disclosures and retention rules have been reviewed.

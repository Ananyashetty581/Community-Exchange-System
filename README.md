# SkillShare — Windows setup
1. Install Node.js LTS (nodejs.org) and MongoDB Community Server (mongodb.com/try/download/community). During MongoDB installation select Install MongoDB as a Service. Alternatively use a MongoDB Atlas connection string.
2. Extract the ZIP and open SkillShare in VS Code.
3. In terminal 1 run:
   cd backend
   npm install
   Copy-Item .env.example .env
   Edit .env: set a long random JWT_SECRET and change the admin password. Keep the local MONGO_URI if using local MongoDB.
   npm start
4. In terminal 2 run:
   cd frontend
   npm install
   npm run dev -- --port 5173 --strictPort
5. Open http://localhost:5173. Register two accounts with different emails. Set a location in each profile and save. Create a listing with one account and request it with the other. Accept the request and confirm completion from both accounts. Test messages, reviews, wallet and community posts. Use separate browser profiles or an incognito window for two accounts.
6. Admin login uses the ADMIN_EMAIL and ADMIN_PASSWORD from backend/.env on first startup. Change these before startup; changing them later does not change an existing account.

## Troubleshooting
- ECONNREFUSED 27017: start MongoDB service (Windows Services), or check Atlas URI/network access.
- Failed to fetch: ensure backend runs on port 5000 and frontend on localhost:5173.
- Location search requires internet and Nominatim availability; GPS requires browser permission and a secure context (localhost works). Choose a neighbourhood for privacy. GPS is rounded in stored listings.
- Map tiles require internet. Distances are straight-line, not driving distances.

## Scope and verification
This is a local educational prototype. Backend JavaScript syntax checked; dependency installation, frontend build, database integration and live geocoding not verified in the authoring environment. No sample data is inserted except configured admin. Credits are earned recognition points only, not spendable. Assistant is a static rule-based guide. Admin can view users and remove listings/resolve reports, not suspend accounts. Profile photo API exists but no upload UI. Matching is a simple text match, not a two-way recommendation engine. No email verification or password reset. Credit completion uses an atomic status transition but credit writes are not a database transaction; production use requires transaction support and additional security testing. Do not deploy publicly without security review, rate limiting and privacy improvements.

## Viva
React renders the UI; fetch sends HTTP requests to Express; Mongoose persists documents in MongoDB. bcrypt hashes passwords; JWT identifies the authenticated user. Socket.IO sends update events to the recipient, who reloads messages/notifications. Haversine computes straight-line distance from coordinates. Exchange states are pending, accepted, rejected, completed. Both participants must confirm completion. Admin routes check role on the server.

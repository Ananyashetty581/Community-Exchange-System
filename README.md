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




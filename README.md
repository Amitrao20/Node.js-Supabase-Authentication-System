🚀 Node.js + Supabase Authentication System

A simple and secure backend authentication system built using Node.js, Express, and Supabase.
This project demonstrates how modern authentication flows work in real-world applications.

📌 Features
🔐 User Registration API
🔑 User Login API
🛡 Password Hashing using bcrypt
🎟 JWT Token Authentication
📡 Supabase Database Integration
🧪 API Testing with Postman
📁 Clean Express Routing Structure
🏗 Tech Stack
Node.js
Express.js
Supabase (PostgreSQL)
bcrypt
JSON Web Token (JWT)
dotenv
📂 Project Structure
supabase-auth/
│── server.js
│── .env
│── routes/
│     └── auth.js
│── package.json
⚙️ Setup Instructions
1️⃣ Clone Repository
git clone https://github.com/your-username/supabase-auth.git
cd supabase-auth
2️⃣ Install Dependencies
npm install
3️⃣ Setup Environment Variables

Create .env file:

SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your_supabase_secret_key
JWT_SECRET=your_jwt_secret
4️⃣ Run Server
node server.js

Server will run on:

http://localhost:3000
📡 API Endpoints
🔐 Register User
POST /auth/register

Body:

{
  "email": "test@gmail.com",
  "password": "123456"
}
🔑 Login User
POST /auth/login

Body:

{
  "email": "test@gmail.com",
  "password": "123456"
}
🧪 Test Database
GET /test-db
🔐 Authentication Flow
User → Register → Password Hash → Supabase DB
User → Login → Verify Password → JWT Token
Protected Routes → Verify JWT → Access Granted
📚 What I Learned
Backend authentication flow
Secure password handling with bcrypt
JWT-based authentication system
Supabase database integration
API structure using Express.js
🚀 Future Improvements
Refresh Token System
Role-Based Access Control (Admin/User)
OAuth Login (Google/GitHub)
Input validation & security hardening
Production deployment
👨‍💻 Author

Amit Rao
Learning backend development with Node.js, Supabase & modern APIs.

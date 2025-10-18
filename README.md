# 🧩 SmartTaskor – AI-Powered Task & Productivity Manager

> “Your Smart Assistant to Plan, Track, and Achieve More.”

SmartTaskor is an **AI-powered productivity manager** built using the **MERN Stack (MongoDB, Express, React, Node.js)**.  
It helps users organize their tasks, set priorities, get AI suggestions, and manage their daily productivity efficiently — all in one sleek interface.

---

## 🚀 Tech Stack

| Layer | Technology |
|-------|-------------|
| Frontend | React (Vite) + Tailwind CSS |
| Backend | Node.js + Express.js |
| Database | MongoDB (Mongoose) |
| Authentication | JWT + bcryptjs |
| AI Features | OpenAI API *(to be integrated in later episodes)* |

---

## 🧱 Project Timeline (Episode by Episode)

### 🎬 **Episode 1: The Beginning – Frontend Setup**
- Initialized the project using **React + Vite**.
- Installed and configured **Tailwind CSS**.
- Created the basic project folder structure.
- Built the initial **landing page setup** for SmartTaskor.

> _Outcome:_ Frontend environment ready for development with Tailwind styling working perfectly.

---

### ⚙️ **Episode 2: The Awakening – Backend Setup**
- Created a separate `server/` folder.
- Initialized **Node.js + Express** backend.
- Connected backend to **MongoDB Atlas** using **Mongoose**.
- Configured `.env` file for environment variables.
- Added **CORS**, **dotenv**, and tested with a root route (`/`).

> _Outcome:_ Backend server successfully connected to MongoDB and running on port 5000.

---

### 🧩 **Episode 3: Birth of Identity – User Authentication**
- Created a **User model** with `name`, `email`, and `password`.
- Used **bcryptjs** to securely hash passwords.
- Built **Signup & Login REST APIs**.
- Implemented **JWT-based authentication** with secret key from `.env`.
- Tested all APIs using **Postman**.

> _Outcome:_ Secure authentication system ready — users can register and log in successfully.

---

## 🧠 Upcoming Episodes

**Episode 4:** The Connection – Linking Frontend with Backend (API integration, Login UI, Token handling)  
**Episode 5:** The Productivity Mind – Task model & CRUD APIs  
**Episode 6:** The AI Brain – OpenAI integration for smart task suggestions  

---

## 🛠️ How to Run Locally

```bash
# Clone the repo
git clone https://github.com/<your-username>/smarttaskor.git
cd smarttaskor

# Backend setup
cd server
npm install
npm run dev

# Frontend setup
cd ../client
npm install
npm run dev

# 🎓 College Management System

<p align="center">
  🚀 A Modern Full-Stack College Management System
</p>

<p align="center">
  👨‍🎓 Student Management • 🔐 Authentication • 📝 Complaint Management
</p>

<p align="center">
  🌐 <a href="https://clg-managment-eosin.vercel.app">Live Website</a> •
  ⚙️ <a href="https://clg-managment.onrender.com">Backend API</a> •
  💻 <a href="https://github.com/Abhishekkryadav12/clg_managment">GitHub Repository</a>
</p>

---

## 🚀 Tech Stack

### 🎨 Frontend
- ⚛️ React
- 📘 TypeScript
- ⚡ Vite
- 🎨 CSS

### ⚙️ Backend
- 🟢 Node.js
- 🚂 Express.js
- 🔑 JWT Authentication
- 🔗 REST API

### 🗄️ Database & Deployment
- 🍃 MongoDB Atlas
- ▲ Vercel
- ☁️ Render
- 🐙 GitHub

---

## ✨ Features

| Icon | Feature | Description |
|---|---|---|
| 👨‍🎓 | Student Registration | Register student information |
| 🔐 | Authentication | Secure login and authentication |
| 📚 | Student Management | Manage student information |
| 📝 | Complaint Management | Submit and manage college complaints |
| 🔗 | REST API | Frontend and backend integration |
| ☁️ | Cloud Database | MongoDB Atlas integration |
| 📱 | Responsive UI | Responsive user interface |
| 🛡️ | Security | Environment-based configuration |

---

## 📂 Project Structure

```text
clg_managment/
│
├── 📁 backend/
│   ├── 📁 models/
│   ├── 📁 routes/
│   ├── 📁 middleware/
│   ├── 📄 index.js
│   └── 📄 package.json
│
├── 📁 frontend/
│   ├── 📁 src/
│   ├── 📁 public/
│   └── 📄 package.json
│
├── 📄 .gitignore
└── 📄 README.md
```

---

## 🛠️ Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/Abhishekkryadav12/clg_managment.git
cd clg_managment
```

### 2️⃣ Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file:

```env
PORT=10000
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_secure_jwt_secret
FRONTEND_URL=http://localhost:3000
```

Start backend:

```bash
npm start
```

### 3️⃣ Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Create a frontend `.env` file:

```env
VITE_API_URL=http://localhost:10000
```

Start frontend:

```bash
npm run dev
```

---

## 🌍 Live Deployment

| Service | Platform | Link |
|---|---|---|
| 🎨 Frontend | Vercel | [Visit Website](https://clg-managment-eosin.vercel.app) |
| ⚙️ Backend | Render | [Backend API](https://clg-managment.onrender.com) |
| 🗄️ Database | MongoDB Atlas | Cloud Database |

---

## 🔍 API Health Check

Check whether the backend is running:

```http
GET /api/health
```

🔗 [Check Backend Status](https://clg-managment.onrender.com/api/health)

---

## 🔒 Security

- 🔐 Never commit `.env` files.
- 🛡️ Keep MongoDB credentials private.
- 🔑 Use strong JWT secrets.
- 🚫 Never expose API keys or passwords publicly.
- 📄 Use `.env.example` for configuration templates.

---

## 👨‍💻 Author

**Abhishek Kumar Yadav**

- 🐙 GitHub: [@Abhishekkryadav12](https://github.com/Abhishekkryadav12)
- 💻 Project: [College Management System](https://github.com/Abhishekkryadav12/clg_managment)

---

## ⭐ Support

If you like this project, please consider giving it a ⭐ on GitHub!

<p align="center">
  Made with ❤️ by Abhishek Kumar Yadav
</p>

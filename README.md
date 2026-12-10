# 🎓 College Management System

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/College-Management-blue?style=for-the-badge&logo=googleclassroom](https://img.shields.io/badge/College-Management-blue?style=for-the-badge\&logo=googleclassroom)" />
&#x20; \<img src="[https://img.shields.io/badge/Status-Live-success?style=for-the-badge](https://img.shields.io/badge/Status-Live-success?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/License-Educational-orange?style=for-the-badge](https://img.shields.io/badge/License-Educational-orange?style=for-the-badge)" />
\</p>

\<p align="center">
&#x20; A modern full-stack College Management System built to simplify student registration, authentication, and college complaint management.
\</p>

\<p align="center">
&#x20; 🌐 \<a href="[https://clg-managment-eosin.vercel.app](https://clg-managment-eosin.vercel.app)">Live Website\</a> •
&#x20; ⚙️ \<a href="[https://clg-managment.onrender.com](https://clg-managment.onrender.com)">Backend API\</a> •
&#x20; 💻 \<a href="[https://github.com/Abhishekkryadav12/clg_managment](https://github.com/Abhishekkryadav12/clg_managment)">GitHub Repository\</a>
\</p>

---

## 🚀 Tech Stack

### 🎨 Frontend

\<p>
&#x20; \<img src="[https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB](https://img.shields.io/badge/React-20232A?style=for-the-badge\&logo=react\&logoColor=61DAFB)" />
&#x20; \<img src="[https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge\&logo=typescript\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge\&logo=vite\&logoColor=white)" />
\</p>

### ⚙️ Backend

\<p>
&#x20; \<img src="[https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white](https://img.shields.io/badge/Node.js-339933?style=for-the-badge\&logo=nodedotjs\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white](https://img.shields.io/badge/Express.js-000000?style=for-the-badge\&logo=express\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white](https://img.shields.io/badge/JWT-000000?style=for-the-badge\&logo=jsonwebtokens\&logoColor=white)" />
\</p>

### 🗄️ Database & Deployment

\<p>
&#x20; \<img src="[https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge\&logo=mongodb\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white](https://img.shields.io/badge/Vercel-000000?style=for-the-badge\&logo=vercel\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge\&logo=render\&logoColor=black)" />
&#x20; \<img src="[https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white](https://img.shields.io/badge/GitHub-181717?style=for-the-badge\&logo=github\&logoColor=white)" />
\</p>

---

## ✨ Features

| Icon  | Feature              | Description                          |
| ----- | -------------------- | ------------------------------------ |
| 👨‍🎓 | Student Registration | Register student information         |
| 🔐    | Authentication       | Secure login and authentication      |
| 📚    | Student Management   | Manage student information           |
| 📝    | Complaint Management | Submit and manage college complaints |
| 🔗    | REST API             | Frontend and backend integration     |
| ☁️    | Cloud Database       | MongoDB Atlas integration            |
| 📱    | Responsive UI        | Responsive user interface            |
| 🛡️   | Security             | Environment-based configuration      |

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

Create a `.env` file and configure:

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

Create frontend `.env`:

```env
VITE_API_URL=http://localhost:10000
```

Start frontend:

```bash
npm run dev
```

---

## 🌍 Live Deployment

| Service      | Platform      | Link                                                    |
| ------------ | ------------- | ------------------------------------------------------- |
| 🎨 Frontend  | Vercel        | [Visit Website](https://clg-managment-eosin.vercel.app) |
| ⚙️ Backend   | Render        | [Backend API](https://clg-managment.onrender.com)       |
| 🗄️ Database | MongoDB Atlas | Cloud Database                                          |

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

\<p align="center">   \<img src="[https://img.shields.io/badge/Developer-Abhishek%20Kumar%20Yadav-blue?style=for-the-badge&logo=github](https://img.shields.io/badge/Developer-Abhishek%20Kumar%20Yadav-blue?style=for-the-badge\&logo=github)" /> \</p>

\<p align="center">   \<a href="[https://github.com/Abhishekkryadav12](https://github.com/Abhishekkryadav12)">     \<img src="[https://img.shields.io/badge/GitHub-Abhishekkryadav12-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Abhishekkryadav12-181717?style=for-the-badge\&logo=github)" />   \</a> \</p>

---

## ⭐ Support

If you like this project, please consider giving it a ⭐ on GitHub!

\<p align="center">
&#x20; Made with ❤️ by Abhishek Kumar Yadav
\</p>


This project is built as part of **Joineazy Internship Task 2**.  
It is a complete **MERN stack web application** that enables **Admin (Professor)** and **Students** to manage **assignments, groups, and submissions** in a modern, responsive interface.

---

## 🚀 Live Demo

- 🌐 **Live Link**: https://joinetask2.netlify.app/
- 🎥 **Demo Video**: https://drive.google.com/file/d/1kOETTRljyfAKVd1DUIEpW9ioFAHn2lby/view?usp=sharing

---

## 🧠 Project Overview

### 👨‍🏫 Admin Features
- Create, update, and manage assignments.
- View submission analytics per assignment.
- Manage and view all student groups.
- Each admin only sees their own assignments and submission stats.

### 🎓 Student Features
- Register, login, and view assigned work.
- Create or join a group.
- View assignments shared with them.
- Confirm submission for each assignment.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | React.js (Vite), Tailwind CSS, React Router DOM, React Icons, Toastify |
| **Backend** | Node.js, Express.js, MongoDB, JWT Authentication |
| **Database** | MongoDB Atlas |
| **Hosting** | Render (Backend), Netlify (Frontend) |

---

## 🗂️ Folder Structure



Joineazy-FullStack-Task2/
├── backend/
│   ├── server.js
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── .env.example
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
└── README.md



## ⚙️ Setup Instructions

### 🔹 Clone the Repository

git clone https://github.com/<your-username>/Joineazy-FullStack-Task2.git
cd Joineazy-FullStack-Task2


### 🔹 Backend Setup


cd backend
npm install


Create a `.env` file:


PORT=5000
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_secret_key


Run the backend:

npm run dev


Your backend will run on [http://localhost:5000](http://localhost:5000)

---

### 🔹 Frontend Setup


cd frontend
npm install


Run the frontend:


npm run dev


Your frontend will run on [http://localhost:5173](http://localhost:5173)

---

## 🔐 Authentication

* JWT-based authentication system.
* Role-based authorization (Admin/Student).
* Tokens are stored in `localStorage` for session persistence.

---

## 📊 Features Summary

| Module               | Description                                   |
| -------------------- | --------------------------------------------- |
| **Authentication**   | Login, Register, JWT auth                     |
| **Group Management** | Students create and manage groups             |
| **Assignments**      | Admins create and manage tasks                |
| **Submissions**      | Students confirm submissions                  |
| **Analytics**        | Admins track total submissions per assignment |

---

## 🧑‍💻 Author

**Md Azizul**
MERN Stack Developer | AI & IoT Enthusiast
📧 Email:  mdazizul8741@gmail.com
🔗 GitHub: [https://github.com/Azizul-11](https://github.com/Azizul-11)


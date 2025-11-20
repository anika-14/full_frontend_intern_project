# 🚀 Frontend Developer Intern Assignment  
A complete full-stack web application built with **Next.js**, **Node.js/Express**, and **MongoDB**, featuring secure authentication and a functional dashboard with CRUD operations.

---

## 🌟 Features

### 🔐 Authentication
- User **Register / Login**
- **JWT-based authentication**
- **Password hashing (bcrypt)**
- Protected routes on frontend + backend

### 🖥️ Frontend (Next.js)
- React + Next.js 14 App Router
- TailwindCSS responsive UI
- Login & Register pages
- Fully protected Dashboard
- Notes CRUD (Create + View)
- Axios API integration
- LocalStorage JWT handling

### ⚙️ Backend (Node.js + Express)
- JWT-secured APIs
- Authentication with bcrypt
- Notes CRUD (User-linked)
- MongoDB with Mongoose
- Input validation & error handling

---

## 📁 Project Structure

project/
│
├── backend/
│ ├── config/db.js
│ ├── models/User.js
│ ├── models/Note.js
│ ├── routes/auth.js
│ ├── routes/notes.js
│ ├── middleware/auth.js
│ └── server.js
│
└── frontend/
├── app/
│ ├── login/page.js
│ ├── register/page.js
│ └── dashboard/page.js
├── components/
├── styles/
└── package.json




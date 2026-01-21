# Employee Management System

A full-stack **Employee Management System** built using **React + Vite** for the frontend and **Node.js, Express, and MongoDB** for the backend. This project provides a clean and scalable architecture to manage employee records and organizational workflows.

---

## 🛠 Tech Stack

### Frontend

* React
* Vite
* JavaScript
* CSS

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose

---

## 📁 Project Structure

```
Employee-Management-System/
│
├── frontend/        # React + Vite frontend
├── server/          # Express + MongoDB backend
│       └── userSeed.js
└── README.md
```

---

## ⚙️ Prerequisites

Make sure you have the following installed:

* Node.js (v16+ recommended)
* npm or yarn
* MongoDB (local or cloud)
* Git

---

## 🔐 Environment Variables

Create a `.env` file inside the **server** folder and add the following variables:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

> ⚠️ Ensure MongoDB is running before starting the backend server.

---

## 🚀 Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone <repository-url>
cd emp_mgmt_sys
```

### 2️⃣ Install Dependencies

Install dependencies in **both frontend and backend folders**.

```bash
cd frontend
npm install
```

```bash
cd ../backend
npm install
```

---

## 🧩 Database Seeding (Required)

Before running the application, seed the initial users.

```bash
cd server
node userSeed.js
```

or

```bash
nodemon userSeed.js
```

---

## ▶️ Running the Application

Run backend and frontend in **separate terminals**.

### Backend (Server Folder)

```bash
npm start
```

### Frontend

```bash
npm run dev
```

---

## 🌐 Access

* Frontend: `http://localhost:5173`
* Backend API: `http://localhost:5000`

---

## 🖼 Screenshots

screenshots of the application :

```
/screenshots
  ├── Screenshot (57).png
  ├── employee-list.png
  └── login.png
```

Example:

![Dashboard](screenshots/Screenshot(57).png)
![Employees](screenshots/Screenshot(58).png)
![Department](screenshots/Screenshot(59).png)
![Leave](screenshots/Screenshot(60).png)
![Dashboard](screenshots/Screenshot(61).png)
![Dashboard](screenshots/Screenshot(62).png)

---


**Employee Management System** – Full-stack web application using React, Vite, Express, and MongoDB. Features modular frontend-backend architecture, database seeding, environment-based configuration, and scalable API design.

---

## 📄 License

MIT License

---

## 👤 Author

Developed by **[Sthitapragnya Das]**

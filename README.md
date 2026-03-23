# 🔐 Full Stack Authentication App
A full stack authentication application built with **React.js**, **Node.js**, **Express**, and **MySQL**.
This project demonstrates secure user authentication using **JWT tokens** and **HTTP-only cookies**.

---

## 🚀 Features
- ✅ User Registration with validation
- ✅ User Login with JWT authentication
- ✅ Secure HTTP-only cookie session management
- ✅ Password hashing with bcrypt
- ✅ Password strength checker (Level 1, Level 2, Level 3)
- ✅ Duplicate username and email detection
- ✅ Protected routes (Home page requires login)
- ✅ Logout with cookie clearing
- ✅ Clean and responsive UI with Tailwind CSS
- ✅ CORS configured for secure cross-origin requests

---

## 🛠️ Tech Stack
### Frontend
| Technology | Purpose |
|---|---|
| React.js | UI framework |
| Axios | HTTP requests |
| React Router DOM | Page navigation |
| Tailwind CSS | Styling |

### Backend
| Technology | Purpose |
|---|---|
| Node.js | Runtime environment |
| Express.js | Web framework |
| MySQL | Database |
| bcryptjs | Password hashing |
| jsonwebtoken | JWT token generation |
| cookie-parser | Cookie handling |
| cors | Cross origin requests |
| dotenv | Environment variables |

---

## 📁 Project Structure
```
fullstack-auth-app/
├── src/
│   └── pages/
│       ├── Register.jsx
│       ├── Login.jsx
│       └── Home.jsx
├── server/
│   ├── index.js
│   ├── db.js
│   └── .env         ← not pushed to GitHub
├── package.json
└── README.md
```

---

## ⚙️ How to Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/nandakishorebuild/fullstack-auth-app.git
cd fullstack-auth-app
```

### 2. Install frontend dependencies
```bash
npm install
```

### 3. Install backend dependencies
```bash
cd server
npm install
```

### 4. Setup MySQL Database
Open MySQL Workbench and run:
```sql
CREATE DATABASE auth_db;
USE auth_db;
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(255) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 5. Create `.env` file inside `server` folder
```
JWT_SECRET=your_jwt_secret
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=auth_db
```

### 6. Run backend
```bash
cd server
node index.js
```

### 7. Run frontend
```bash
cd ..
npm run dev
```

### 8. Open browser
```
http://localhost:5173
```

---

## 🔒 Security Features
- Passwords are **never stored as plain text** — hashed using bcrypt
- JWT tokens stored in **HTTP-only cookies** — cannot be accessed by JavaScript
- **Duplicate detection** — prevents same username or email registering twice
- **Password strength validation** — weak passwords blocked before submission
- **Protected routes** — Home page redirects to login if no valid token

---

## 📸 Pages

### Register Page
- Username, Email, Password fields
- Real-time password strength indicator
- Error messages for validation

### Login Page
- Username and Password fields
- Error messages for wrong credentials

### Home Page
- Shows logged in username
- Logout button clears session

---

## 👨‍💻 Author
**Nanda Kishore**
Fresher | Full Stack Developer
GitHub: [@nandakishorebuild](https://github.com/nandakishorebuild)

---

## 📝 License
This project is open source and available under the [MIT License](LICENSE).

---

Only these 3 things were changed:
- **Clone URL** → `https://github.com/nandakishorebuild/fullstack-auth-app.git`
- **Folder name** → `fullstack-auth-app`
- **Author GitHub** → `[@nandakishorebuild](https://github.com/nandakishorebuild)`

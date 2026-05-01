# Qatar Foundation — Admin Portal Backend

This project implements the backend for the Qatar Foundation Admin Portal using Flask.
The frontend UI was pre-provided and remains unchanged as per the task requirements.

---

## 🚀 Tech Stack

* Python
* Flask
* Flask-SQLAlchemy
* Flask-JWT-Extended
* Flask-Bcrypt
* SQLite

---

## 📌 Features Implemented

### 🔐 Authentication

#### Admin Signup

* Full name, email, password, confirm password required
* Email validation and uniqueness enforced
* Password must be at least 8 characters
* Password confirmation must match

#### Admin Login

* Login using email and password
* Generic error message for invalid credentials
* JWT-based authentication
* "Remember Me" support for extended session

#### Forgot Password

* Always returns same success message
* Reset link generated and logged in backend
* Token expires after 1 hour

---

### 📊 Opportunity Management

#### View Opportunities

* Fetch all opportunities created by logged-in admin
* No hardcoded data
* Empty state handled

#### Add Opportunity

* Required fields validation
* Linked to logged-in admin
* Saved in database

#### Edit Opportunity

* Pre-filled form with existing data
* Updates only selected record

#### Delete Opportunity

* Deletes opportunity permanently
* Only owner can delete

#### Data Persistence

* Data stored in database
* Available after logout/login
* Isolated per admin

---

## 📁 Project Structure

backend/
│── app.py
│── models.py
│── config.py
│── extensions.py
│── requirements.txt
│── database.db

---

## ⚙️ Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/Neerajvs32/Test1.git
cd Test1/backend
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run Server

```bash
python app.py
```

Server will run at:
http://localhost:5000

---

## 🔗 API Endpoints

| Method | Endpoint                | Description           |
| ------ | ----------------------- | --------------------- |
| POST   | /signup                 | Register admin        |
| POST   | /login                  | Login admin           |
| POST   | /forgot-password        | Request reset link    |
| POST   | /reset-password/<token> | Reset password        |
| GET    | /opportunities          | Get all opportunities |
| POST   | /opportunities          | Create opportunity    |
| PUT    | /opportunities/<id>     | Update opportunity    |
| DELETE | /opportunities/<id>     | Delete opportunity    |

---

## 🔑 Authentication

All protected routes require JWT token:

Authorization: Bearer <token>

---

## 🧪 Testing Flow

1. Signup a new admin
2. Login
3. Create opportunities
4. Logout and login again
5. Verify data persistence

---

## ⚠️ Important Notes

* Frontend UI is not modified
* Backend is fully API-driven
* No hardcoded data used
* Each admin can only access their own data

---

## ✅ Submission Status

✔ All user stories implemented
✔ Backend fully functional
✔ Database integrated
✔ Authentication secured

---

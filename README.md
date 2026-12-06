# 🎓 SmartEdPro: Integrated Smart Education Management System

A web-based platform that brings an institution's academic and administrative work into one place, with separate dashboards for **Admin**, **Staff/Teachers** and **Students**.

## 📌 About

Colleges often manage attendance, results, leave and feedback through registers, Excel sheets and disconnected tools. This leads to duplicate data, delays and poor transparency.

SmartEdPro replaces that with one centralized system. Every user logs in with role-based access and sees only what their role needs.

## ✨ Features

### 🛠️ Admin
- Add, edit and delete students and staff
- Manage courses, subjects and academic sessions
- Allocate subjects to staff
- Monitor attendance
- Approve or reject leave requests
- Review feedback from students and staff
- Dashboard with charts and summaries

### 👩‍🏫 Staff / Teachers
- Take and update student attendance
- Add student results (internal and external marks)
- Apply for leave
- Send feedback to the HOD / admin
- Update own profile

### 🎒 Students
- View subject-wise attendance
- View results
- Apply for leave and track its status
- Submit feedback or queries
- Update own profile

### 🔐 General
- Secure login with session-based authentication
- Role-based access control
- Input validation (unique email and username checks, marks range, required fields)
- Responsive interface

## 🧰 Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Python |
| Backend | Django |
| Frontend | HTML, CSS, JavaScript (AJAX) |
| Database | SQLite |

## 🏗️ Architecture

Three-tier: browser client → Django application (views, authentication, attendance and result modules) → relational database.

## 🚀 Run Locally

```bash
# 1. Clone the repo
git clone https://github.com/rasnahusna/SmartEdPro.git
cd SmartEdPro

# 2. Create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Mac / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create the database tables
python manage.py makemigrations
python manage.py migrate

# 5. Create an admin account
python manage.py createsuperuser

# 6. Start the server
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser and log in with the admin account you created.

## 📂 Project Structure

```
SmartEdPro/
├── manage.py
├── requirements.txt
├── run.bat
├── static/                      # CSS, JS and admin static files
├── student_management_app/      # Main Django app (views, models, templates)
├── student_management_system/   # Project settings and URLs
├── SCREENS.docx                 # Application screenshots
├── UML.docx                     # UML diagrams
└── INTEGRATED SMART EDUCATION MANAGEMENT SYSTEM *.docx   # Abstract and full documentation
```

## 📄 Documentation

The repo includes the project abstract, full documentation, UML diagrams and screen designs as `.docx` files in the main folder.

## 👩‍💻 Author
**Shaik Husna**,
BSc (HONOURS) Physical Science & Computer Science

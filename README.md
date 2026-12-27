# 🎓 Student Management System

A RESTful API built using Django and Django REST Framework to manage student records efficiently. It supports Create, Read, Update, and Delete (CRUD) operations with MySQL database integration.

## 📌 Project Overview

The Student Management System is a backend application designed to manage student information through RESTful API endpoints. It uses Django REST Framework's ModelViewSet to perform CRUD operations and a MySQL database to store student records.

## ✨ Features

- Create new student records
- Retrieve all student records
- Retrieve an individual student by ID
- Update existing student information
- Partially update student details
- Delete student records
- Unique email constraint
- RESTful API architecture
- MySQL database integration
- Environment-based configuration for sensitive credentials

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Django | Backend framework |
| Django REST Framework | REST API development |
| MySQL | Relational database |
| mysqlclient | MySQL database connectivity |
| python-dotenv | Environment variable management |

## 📂 Project Structure

```text
student_crud/
├── manage.py
├── requirements.txt
├── .gitignore
├── student_crud/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── studentsApi/
    ├── migrations/
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py
    ├── serializers.py
    ├── tests.py
    ├── urls.py
    └── views.py
```

## 🗃️ Student Data Model

The `StudentEntity` model contains the following fields:

| Field | Data Type | Constraints |
|---|---|---|
| id | Integer | Primary key, automatically generated |
| name | String | Maximum 100 characters |
| email | Email | Unique |
| course | String | Maximum 100 characters |
| age | Integer | Student age |

## 🌐 API Endpoints

**Base URL (local development):**

```text
http://127.0.0.1:8000/api/studentApi/
```

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/studentApi/` | Retrieve all students |
| POST | `/api/studentApi/` | Create a new student |
| GET | `/api/studentApi/{id}/` | Retrieve a student by ID |
| PUT | `/api/studentApi/{id}/` | Update a student |
| PATCH | `/api/studentApi/{id}/` | Partially update a student |
| DELETE | `/api/studentApi/{id}/` | Delete a student |

## 📝 Sample JSON Request

```json
{
    "name": "Sample Student",
    "email": "student@example.com",
    "course": "Artificial Intelligence and Machine Learning",
    "age": 20
}
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/shravanisawant24-byte/student_management_system.git
cd student_management_system
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure MySQL database

Create a MySQL database named `studentdb` or use another database name in your environment configuration.

### 5. Configure environment variables

Create a `.env` file in the root directory:

```env
SECRET_KEY=your_django_secret_key
DEBUG=True
DB_NAME=studentdb
DB_USER=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_HOST=localhost
DB_PORT=3306
```

Replace the placeholder values with your own local development credentials. Never commit your `.env` file.

### 6. Apply migrations

```bash
python manage.py migrate
```

### 7. Run the development server

```bash
python manage.py runserver
```

Open the API in your browser:

```text
http://127.0.0.1:8000/api/studentApi/
```

## 🔒 Security

Sensitive database credentials and the Django secret key are stored using environment variables. The `.env` file is excluded from version control through `.gitignore`.

For local development only, enable `DEBUG=True`. Disable debug mode and configure appropriate hosts before deployment.

## 📚 Learning Outcomes

- Understanding REST API architecture
- Implementing CRUD operations using Django REST Framework
- Working with models and serializers
- Using ModelViewSet and routers
- Integrating Django with MySQL
- Managing sensitive configuration using environment variables
- Using Git and GitHub for version control

---

**Built using Python, Django REST Framework and MySQL.**

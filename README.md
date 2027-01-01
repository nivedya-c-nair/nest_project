# 🎓 Student Feedback Portal

A web-based application developed using Django that allows students to submit feedback about different college facilities and services.

## 📌 Project Overview

The Student Feedback Portal provides students with a simple platform to share their opinions, suggestions and concerns. Submitted feedback is stored in a database and can be managed through Django's built-in administration panel.

## ✨ Features

- Student feedback submission.
- Four feedback categories:
  - Academic
  - Library
  - Hostel
  - Cafeteria
- Form validation using Django ModelForm.
- Automatic database storage of submitted feedback.
- Submission success confirmation page.
- About and Contact pages.
- Django administration panel for managing feedback records.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Django | Backend framework |
| SQLite | Database |
| HTML | Page structure |
| CSS | Styling |

## 📂 Project Structure

```text
nest_project/
│
├── feedback/
│   ├── migrations/
│   ├── templates/
│   ├── admin.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── nest_project/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── manage.py
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/nivedya-c-nair/nest_project.git
```

### 2. Navigate to the Django project folder

```bash
cd nest_project/nest_project
```

### 3. Install dependencies

```bash
python -m pip install django python-dotenv
```

### 4. Configure environment variables

Generate a new Django secret key:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Create a `.env` file in the same folder as `manage.py` and add:

```env
SECRET_KEY=your_generated_secret_key
```

Never upload your actual `.env` file to GitHub.

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Start the development server

```bash
python manage.py runserver
```

### 7. Open the application

Visit:

http://127.0.0.1:8000/

## 👩‍💻 Author

**Nivedya**

BTech Computer Science and Engineering Student.

# 🎓 Student Feedback Portal

A web-based application developed using Django that allows students to submit feedback about different college facilities and services.

## 📌 Project Overview

The Student Feedback Portal provides students with a platform to share their opinions and suggestions by selecting a feedback category and submitting their comments.

Submitted feedback is stored in an SQLite database and can be managed through Django's administration panel.

## ✨ Features

- Student feedback submission.
- Four feedback categories:
  - Academic
  - Library
  - Hostel
  - Cafeteria
- Form validation using Django ModelForm.
- Automatic database storage.
- Submission success confirmation.
- About and Contact pages.
- Django administration panel for managing feedback records.

## 🛠️ Technologies Used

- Python
- Django
- SQLite
- HTML
- CSS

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
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/nivedya-c-nair/nest_project.git
```

### 2. Navigate to the Django project directory

```bash
cd nest_project/nest_project
```

### 3. Install dependencies

```bash
python -m pip install django python-dotenv
```

### 4. Configure environment variables

Generate a Django secret key:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Create a `.env` file in the same directory as `manage.py`.

Add your generated key:

```env
SECRET_KEY=your_generated_secret_key
```

Never upload your `.env` file to GitHub.

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Run the development server

```bash
python manage.py runserver
```

### 7. Open the application

Visit:

http://127.0.0.1:8000/

## 👩‍💻 Author

**Nivedya**

BTech Computer Science and Engineering Student.

## 📸 Screenshots

### Homepage

![Student Feedback Portal Homepage](screenshots/homepage.png)

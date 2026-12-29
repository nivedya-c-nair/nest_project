# Student Feedback Portal

A web-based application developed using Django that allows students to submit feedback, suggestions, and complaints through a simple and user-friendly interface.

## Overview

The Student Feedback Portal provides a platform for students to share their feedback by selecting a feedback category and submitting their comments.

## Features

- Student feedback submission
- Feedback categorization
- Form validation
- Success confirmation after submission
- Responsive user interface
- Django backend
- SQLite database integration

## Technologies Used

- Python
- Django
- HTML
- CSS
- SQLite

## Project Structure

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
├── db.sqlite3
├── manage.py
└── README.md
```

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/nivedya-c-nair/nest_project.git
```

2. Navigate to the project directory:

```bash
cd nest_project
```

3. Install Django:

```bash
python -m pip install django
```

4. Apply database migrations:

```bash
python manage.py migrate
```

5. Start the development server:

```bash
python manage.py runserver
```

6. Open your browser and visit:

```text
http://127.0.0.1:8000/
```

## Author

Nivedya

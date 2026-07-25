# Loan Management System

## Overview

The Loan Management System is a web application developed using Django that simplifies the process of applying for, approving, and managing loans. It provides separate functionalities for users and administrators, making loan processing organized and efficient.

---

## Features

### User Module
- User Registration
- User Login
- Apply for Loan
- Loan Status Tracking
- EMI Calculator
- EMI Payment
- Payment History
- EMI Status

### Admin Module
- Admin Login
- Admin Dashboard
- View All Loan Applications
- Approve Loans
- Reject Loans
- Manage Loan Records

---

## Technologies Used

- Python
- Django
- MySQL
- HTML5
- CSS3
- JavaScript

---

## Project Structure

```
Loan Management System
│
├── loan_app/
├── templates/
├── static/
├── manage.py
├── requirements.txt
└── README.md
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/loan-management-system.git
```

### Navigate to the project

```bash
cd loan-management-system
```

### Create a virtual environment

```bash
python -m venv venv
```

### Activate virtual environment

Windows

```bash
venv\Scripts\activate
```

Linux / macOS

```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Apply migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Run the server

```bash
python manage.py runserver
```

Open:

```
http://127.0.0.1:8000/
```

---

## Future Improvements

- Email notifications
- Online payment gateway integration
- Loan reports in PDF format
- Dashboard analytics
- User profile management

---

## Author

**Omkar Badiger**

Python Full Stack Developer

---

## License

This project is developed for learning and educational purposes.

## TDD Kata: Sweet Shop Management System

A full-stack Sweet Shop Management System built using Django REST Framework and React, following Test-Driven Development (TDD) principles.
The system allows admins to manage sweets and inventory, while users can browse and purchase sweets with secure JWT authentication.

# Tech Stack

Frontend: React, Bootstrap, CSS
Backend: Django, Django REST Framework, JWT Authentication
Database: SQLite / PostgreSQL
Admin UI: Jazzmin (Django Admin Interface)

# Features
- Admin

- Add, update, and delete sweets with images, categories, prices, and stock

- Automatic inventory updates after each purchase

- Low-stock and out-of-stock notifications

- View complete purchase history

- Role-based access control

- Secure JWT-protected admin APIs

- Automatic total price calculation

# User

- Browse and search sweets

- View price, category, and availability

- Purchase sweets with real-time stock updates

# Responsive UI

- Secure login and registration using JWT

- Test-Driven Development

- Core business logic implemented using TDD

- Tests cover models, serializers, and views

- Ensures clean, maintainable, and reliable code

## Setup
# Backend
- cd backend_sweet
- pip install -r requirements.txt
- python manage.py makemigrations
- python manage.py migrate
- python manage.py runserver
- Working URL : http://127.0.0.1:8000/admin/

# Frontend
- cd sweet_frontend
- npm install
- npm start



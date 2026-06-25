# Healthcare Backend API

A backend system for a healthcare application built with Django, Django REST Framework, PostgreSQL, and JWT authentication.

## Tech Stack
- Python / Django 6
- Django REST Framework
- PostgreSQL (Neon hosted)
- JWT Authentication (djangorestframework-simplejwt)

## Setup Instructions

1. Clone the repo
2. Create a virtual environment and activate it:
python -m venv venv
venv\Scripts\activate
3. Install dependencies:
pip install -r requirements.txt
4. Create a .env file in the root directory with these values:
   SECRET_KEY=your-secret-key
   DEBUG=True
   DATABASE_URL=your-postgresql-connection-string
5. Run migrations:
python manage.py migrate
6. Start the server:
python manage.py runserver
## API Endpoints

### Authentication
- POST /api/auth/register/ — Register a new user
- POST /api/auth/login/ — Login and get JWT token

### Patients (Authenticated)
- POST /api/patients/ — Add a new patient
- GET /api/patients/ — Get all patients created by logged-in user
- GET /api/patients/<id>/ — Get a specific patient
- PUT /api/patients/<id>/ — Update a patient
- DELETE /api/patients/<id>/ — Delete a patient

### Doctors (Authenticated)
- POST /api/doctors/ — Add a new doctor
- GET /api/doctors/ — Get all doctors
- GET /api/doctors/<id>/ — Get a specific doctor
- PUT /api/doctors/<id>/ — Update a doctor
- DELETE /api/doctors/<id>/ — Delete a doctor

### Patient-Doctor Mappings (Authenticated)
- POST /api/mappings/ — Assign a doctor to a patient
- GET /api/mappings/ — Get all mappings
- GET /api/mappings/<patient_id>/ — Get all doctors for a patient
- DELETE /api/mappings/<id>/ — Remove a mapping

## Authentication

All endpoints except register and login require a Bearer token:
   Authorization: Bearer <access_token>
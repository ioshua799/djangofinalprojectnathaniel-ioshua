# Clinic Appointment System

A Django web application for managing clinic appointments, patients, and doctors.

## Project Overview

This project implements a simple clinic scheduling system with three integrated Django apps:

- `patients`: central app for patient records
- `doctors`: supporting app for medical staff details
- `appointments`: transactional app linking patients and doctors with scheduling and status tracking

The app includes full CRUD operations, authentication, search, filtering, and a Bootstrap-based UI.

## Key Features

- Full CRUD for Patients, Doctors, and Appointments
- Search patients and doctors by name, specialty, or email
- Filter appointments by status: Scheduled, Completed, Cancelled, No Show
- User login/logout with protected views
- Bootstrap 5 responsive UI
- Admin registration of all models
- SQLite database for local development

## Installation

1. Open the project directory:
   ```bash
   cd C:\Users\jared\OneDrive\Desktop\BrizuelaFinalDjangoProject
   ```
2. Create and activate a Python virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Create database migrations:
   ```bash
   python manage.py migrate
   ```
5. Create a superuser account:
   ```bash
   python manage.py createsuperuser
   ```
6. Start the development server:
   ```bash
   python manage.py runserver
   ```
7. Open the app in your browser:
   ```
   http://127.0.0.1:8000/
   ```

## Usage

- Login with your admin or superuser account.
- Manage patients under the Patients section.
- Manage doctors under the Doctors section.
- Schedule and update appointments under the Appointments section.
- Use search boxes to find patients or doctors quickly.
- Use appointment status buttons to filter by status.

## Models

### Patient
- `first_name`
- `last_name`
- `date_of_birth`
- `phone`
- `email`
- `address`

### Doctor
- `first_name`
- `last_name`
- `specialty`
- `phone`
- `email`
- `license_number`

### Appointment
- `patient` (ForeignKey)
- `doctor` (ForeignKey)
- `date_time`
- `status` (`scheduled`, `completed`, `cancelled`, `no_show`)
- `notes`
- `created_at`

## Project Structure

- `clinic_appointment/`: project settings, URL config, shared templates
- `patients/`: patient CRUD, forms, templates, URL routing
- `doctors/`: doctor CRUD, forms, templates, URL routing
- `appointments/`: appointment CRUD, forms, templates, URL routing
- `requirements.txt`: Python dependencies
- `README.md`: project documentation

## Notes

- The current login view uses Django built-in auth with a custom login template.
- Appointment scheduling uses datetime-local input for easy date/time selection.
- Pagination and search help keep large result sets maintainable.

## Thank You

Thanks for reviewing this Clinic Appointment System project. If you'd like, I can also add deployment instructions or sample data to the repository.

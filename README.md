# ParkZone - Vehicle Parking System

A multi-user web application to manage 4-wheeler parking lots and vehicle reservations with role-based access for administrators and users.

---

## Project Overview

This application allows administrators to create and manage parking lots and users to book available parking spots. Each lot has a custom rate, and spot allocation is automatic based on availability.

### Core Features

- **Admin (Superuser)**
  - Root access (no registration required).
  - Create, edit, or delete parking lots.
  - View status of all parking spots and parked vehicles.
  - View all registered users.
  - View detailed history of past parking reservations.

- **User**  
  - Register and login securely.
  - View available lots.
  - Reserve a spot (auto-assigned).
  - Release a spot when done.
  - View personal parking history.

### Extra Functionality

- Form validation (HTML5 + backend).
- Structured RESTful API using `Flask-RESTful`.
- Authentication & session management using `Flask-Login`.
- **Search Functionality** to quickly find relevant records.
- Responsive UI with **Bootstrap** and custom styling.

---

## Installation & Setup

- **Clone the Repository:**
   ```bash
   git clone https://github.com/ommakadia5/parkzone-vehicle-parking-system.git
   cd parkzone-vehicle-parking-system

- **Create and Activate a Virtual Environment:**
   ```bash
   python -m venv venv
   venv\Scripts\activate

- **Install Dependencies:**
    ```bash
    pip install -r requirements.txt

- **Create the Database:**
    ```bash
    cd models
    python create_db.py
    cd ..

- **Run the Application:**
    ```bash
    python app.py

- **Visit:**
    ```bash
    http://127.0.0.1:5000

---

## Author

> This project was independently designed and developed by [**Om Makadia**](https://github.com/ommakadia5).

---
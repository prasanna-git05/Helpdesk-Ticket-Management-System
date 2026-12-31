# Helpdesk Ticket Management System

A backend application built using Python, FastAPI, and MySQL to manage helpdesk support tickets with secure JWT authentication.

## Features

- User Registration
- User Login
- Secure Password Hashing using Argon2
- JWT Token Authentication
- Create Support Tickets
- View All Tickets
- View Ticket by ID
- Update Ticket Details
- Delete Tickets
- User-wise Ticket Ownership
- Users can access only their own tickets
- Ownership-based authorization for viewing, updating, and deleting tickets
- Input Validation
- REST API Documentation using Swagger UI

## Technologies Used

- Python 3.11
- FastAPI
- MySQL
- SQLAlchemy
- Pydantic
- JWT Authentication
- Argon2 Password Hashing
- Swagger UI
- Uvicorn
- Visual Studio Code

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /register | Register a new user |
| POST | /login | Login and generate JWT token |
| GET | /tickets | Get all tickets belonging to the logged-in user |
| POST | /tickets | Create a new ticket |
| GET | /tickets/{ticket_id} | Get ticket by ID |
| PUT | /tickets/{ticket_id} | Update ticket |
| DELETE | /tickets/{ticket_id} | Delete ticket |

**Note:** All ticket endpoints require JWT Bearer authentication.

## Installation and Setup

### Requirements

- Python 3.11
- MySQL
- MySQL Workbench

### Run the Project

1. Clone the repository

   git clone YOUR_GITHUB_REPOSITORY_URL

2. Navigate to project folder

   cd Helpdesk_Ticket_System

3. Create virtual environment

   python -m venv venv

4. Activate virtual environment

   venv\Scripts\activate

5. Install dependencies

   pip install -r requirements.txt

6. Configure environment variables

   Create a `.env` file and add your DATABASE_URL and SECRET_KEY.

7. Start the server

   uvicorn app.main:app --reload

### Open Swagger Documentation
http://127.0.0.1:8001/docs

## Database

The project uses MySQL as the database and SQLAlchemy ORM for database operations.

### Database Setup

1. Open MySQL Workbench.
2. Create a database using:

   CREATE DATABASE helpdesk_db;

3. Configure the database connection details in the `.env` file.
4. Database tables are created automatically when the application starts.

## Authentication

- JWT tokens are used for secure user authentication.
- Argon2 is used for secure password hashing.
- Protected API endpoints require a valid JWT Bearer token.
- Each user can access only their own tickets.

## Testing

- Tested user registration and login using Swagger UI.
- Tested JWT authentication for protected endpoints.
- Tested ticket creation, retrieval, updating, and deletion.
- Verified user-wise ticket ownership and access restrictions.
- Tested input validation and error responses.

## Project Structure

Helpdesk_Ticket_System/
│
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   └── test_db.py
│
├── .gitignore
├── README.md
└── requirements.txt




GitHub: [prasanna-git05](https://github.com/prasanna-git05)

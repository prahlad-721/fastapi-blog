## FastAPI Blog

A simple blog application built with FastAPI, featuring user authentication and per-user post management.

## Features
User signup and login with JWT-based authentication
Password hashing (Argon2 via pwdlib)
Each user can create, view, and manage their own posts
Account settings — update username, email, and profile picture
Server-rendered pages using Jinja2 templates
Async SQLite database via SQLAlchemy + aiosqlite
Tech Stack
Backend: FastAPI, SQLAlchemy (async), SQLModel, Pydantic
Auth: JWT (PyJWT), Argon2 password hashing (pwdlib, argon2-cffi)
Database: SQLite (aiosqlite)
Templating: Jinja2
Server: Uvicorn
## Project Structure
fastblog-api/
├── main.py            # App entry point
├── auth.py            # Authentication logic
├── config.py          # App configuration
├── database.py        # Database engine/session setup
├── models.py           # SQLAlchemy models
├── schemas.py          # Pydantic schemas
├── routers/
│   ├── posts.py        # Post-related routes
│   └── users.py         # User-related routes
├── static/              # CSS, JS, icons
├── templates/            # Jinja2 HTML templates
└── requirements.txt
## Setup
Clone the repo
bash
   git clone https://github.com/prahlad-721/fastapi-blog.git
   cd fastapi-blog
Create a virtual environment
bash
   python -m venv venv
   venv\Scripts\activate   # Windows
   source venv/bin/activate  # macOS/Linux
Install dependencies
bash
   pip install -r requirements.txt
Set up environment variables Create a .env file in the project root with your own values, e.g.:
   SECRET_KEY=your-secret-key-here
   ALGORITHM=HS256
   ACCESS_TOKEN_EXPIRE_MINUTES=30
Run the app
bash
   uvicorn main:app --reload

The app will be available at http://127.0.0.1:8000

## Usage
Sign up for a new account or log in
Create new posts from the "New Post" button
Visit account settings to update your profile
License

This project is for learning purposes.
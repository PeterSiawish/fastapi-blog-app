# FastAPI Learning Blog App

A small full-stack web application built with FastAPI, SQLAlchemy, and Jinja2 templates. The project demonstrates a simple blog-style experience with user registration, authentication, post creation, and account management.

## What was built

This project was created as a learning-focused FastAPI application that combines:

- A server-rendered frontend using HTML templates
- A REST-style API for users and posts
- JWT-based authentication
- Async SQLAlchemy with SQLite
- Static file hosting for CSS, JavaScript, and uploaded profile images

## Features

- User registration and login
- JWT-based authentication for protected routes
- Create, read, update, and delete posts
- Post ownership checks so users can only manage their own content
- User profile/account pages
- Responsive templates with shared layout and styling
- Async database access using SQLAlchemy

## Tech stack

- Python 3.11+
- FastAPI
- Uvicorn
- SQLAlchemy
- Async SQLite via aiosqlite
- Pydantic and Pydantic Settings
- Jinja2 Templates
- PyJWT
- pwdlib

## Project structure

```text
.
├── auth.py              # JWT and authentication helpers
├── config.py            # Application settings
├── database.py          # Async database engine and session handling
├── main.py              # FastAPI app entry point and template routes
├── models.py            # SQLAlchemy models for users and posts
├── schemas.py           # Pydantic schemas for request/response validation
├── routers/             # API routers for users and posts
├── static/              # CSS, JS, icons, and static assets
├── templates/           # HTML templates for the web UI
└── media/               # Uploaded media files
```

## How it was built

The app was built as a FastAPI learning project with a modular structure:

1. FastAPI handles the web app and API routes.
2. SQLAlchemy models define the database schema for users and posts.
3. Jinja2 templates render the user-facing pages.
4. JWT authentication is used for protected operations.
5. Async database sessions are used throughout the application for modern async support.

## Prerequisites

- Python 3.11 or newer
- pip

## Getting started

### 1. Clone the repository

```bash
git clone <repository-url>
cd fastapi-learning
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Create an environment file

Create a `.env` file in the project root with the following values:

```env
SECRET_KEY=replace-this-with-a-long-random-secret
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

### 5. Run the application

```bash
fastapi run main.py
```

Then open your browser at:

- http://0.0.0.0:8000
- http://0.0.0.0:8000/docs

## Database behavior

The application uses SQLite and will create the database file automatically on startup when the app initializes.

## API overview

The app exposes API routes under:

- `/api/users`
- `/api/posts`

Examples include:

- `POST /api/users` for registration
- `POST /api/users/token` for login
- `GET /api/posts` for listing posts
- `POST /api/posts` for creating a post

## License

This project is for learning purposes and is not intended for production use without additional hardening and security review.

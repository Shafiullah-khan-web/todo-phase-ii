# Todo App - Full Stack Web Application

## Overview
A modern multi-user todo application with authentication, built with Next.js, FastAPI, and Neon PostgreSQL.

## Tech Stack
- **Frontend**: Next.js 14, TypeScript, Tailwind CSS
- **Backend**: Python FastAPI
- **Database**: Neon Serverless PostgreSQL
- **Authentication**: Better Auth with JWT
- **ORM**: SQLModel

## Features
- User authentication (sign up/sign in)
- Create, read, update, and delete tasks
- Mark tasks as complete/incomplete
- User isolation (each user sees only their own tasks)
- Responsive UI

## Setup Instructions

### Prerequisites
- Node.js 18+
- Python 3.9+
- Docker (for containerized deployment)

### 1. Clone the Repository
```bash
git clone <repository-url>
cd hackathon-todo
```

### 2. Set up Backend (FastAPI)

#### Install Dependencies
```bash
cd backend
pip install -r requirements.txt
```

#### Configure Environment Variables
Create a `.env` file in the `backend` directory with the following variables:

```env
# Database Configuration - Get this from your Neon dashboard
DATABASE_URL=postgresql://<username>:<password>@ep-<connection-string>.us-east-1.aws.neon.tech/<database_name>?sslmode=require

# Better Auth Secret - Generate a strong secret key
BETTER_AUTH_SECRET=your_very_long_and_random_secret_key_here
```

#### Run the Backend
```bash
cd backend
uvicorn main:app --reload --port 8000
```

### 3. Set up Frontend (Next.js)

#### Install Dependencies
```bash
cd frontend
npm install
```

#### Configure Environment Variables
Create a `.env.local` file in the `frontend` directory:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
BETTER_AUTH_SECRET=your_same_secret_key_as_backend
```

#### Run the Frontend
```bash
cd frontend
npm run dev
```

### 4. Using Docker (Alternative)
To run the entire application with Docker:

```bash
docker-compose up --build
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/{user_id}/tasks` | Get all tasks for a user |
| POST | `/api/{user_id}/tasks` | Create a new task |
| GET | `/api/{user_id}/tasks/{id}` | Get a specific task |
| PUT | `/api/{user_id}/tasks/{id}` | Update a task |
| DELETE | `/api/{user_id}/tasks/{id}` | Delete a task |
| PATCH | `/api/{user_id}/tasks/{id}/complete` | Toggle task completion |

All endpoints require a valid JWT token in the `Authorization: Bearer <token>` header.

## Setting up Neon PostgreSQL

1. Go to [Neon](https://neon.tech/) and create an account
2. Create a new project
3. Copy the connection string from the project dashboard
4. Replace the `DATABASE_URL` in your `.env` file with the Neon connection string
5. The database tables will be created automatically when you start the application

## Development Workflow
1. Make changes to backend: `cd backend && uvicorn main:app --reload`
2. Make changes to frontend: `cd frontend && npm run dev`
3. Test the application at `http://localhost:3000`

## Commands
- Frontend: `cd frontend && npm run dev`
- Backend: `cd backend && uvicorn main:app --reload`
- Both: `docker-compose up --build`

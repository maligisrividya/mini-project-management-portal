# Mini Project Management Portal

TaskForge is a full-stack mini project management portal built with React, Tailwind CSS, Axios, Node.js, Express, MongoDB, and Mongoose. It includes task creation, dashboard statistics, search, status filtering, pagination, loading skeletons, empty states, dark mode, and consistent API responses.

## Project Structure

```text
project-root/
+-- backend/
|   +-- config/
|   +-- controllers/
|   +-- models/
|   +-- routes/
+-- frontend/
    +-- src/
        +-- components/
        +-- pages/
        +-- services/
```

## Setup Steps

```bash
git clone https://github.com/your-username/mini-project-management-portal.git
cd mini-project-management-portal
```

Install backend dependencies:

```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

Backend `.env` example:

```env
MONGO_URI=mongodb://127.0.0.1:27017/mini_project_management
PORT=5000
```

Install frontend dependencies in a second terminal:

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

Frontend `.env` example:

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

Open the frontend URL printed by Vite, usually `http://localhost:5173`.

## API Documentation

All API responses follow this format:

```json
{
  "success": true,
  "message": "Readable response message.",
  "data": {}
}
```

Errors follow this format:

```json
{
  "success": false,
  "message": "Readable error message."
}
```

### GET `/api/tasks`

Fetch tasks with optional search, status filter, pagination, and newest-first sorting.

Query parameters:

```text
status=Pending | In Progress | Completed | All
search=dashboard
page=1
limit=6
```

Example response:

```json
{
  "success": true,
  "message": "Tasks fetched successfully.",
  "data": [
    {
      "_id": "6676cbd7edc34f1c9b82f142",
      "title": "Build Login Page",
      "description": "Create a responsive login page for the application.",
      "status": "Pending",
      "created_at": "2026-06-20T09:00:00.000Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 6,
    "total": 1,
    "totalPages": 1
  }
}
```

### POST `/api/tasks`

Create a task.

Request:

```json
{
  "title": "Build Login Page",
  "description": "Create a responsive login page for the application.",
  "status": "Pending"
}
```

Response:

```json
{
  "success": true,
  "message": "Task created successfully.",
  "data": {
    "_id": "6676cbd7edc34f1c9b82f142",
    "title": "Build Login Page",
    "description": "Create a responsive login page for the application.",
    "status": "Pending",
    "created_at": "2026-06-20T09:00:00.000Z"
  }
}
```

### PUT `/api/tasks/:id`

Update a task status.

Request:

```json
{
  "status": "Completed"
}
```

Response:

```json
{
  "success": true,
  "message": "Task updated successfully.",
  "data": {
    "_id": "6676cbd7edc34f1c9b82f142",
    "title": "Build Login Page",
    "description": "Create a responsive login page for the application.",
    "status": "Completed",
    "created_at": "2026-06-20T09:00:00.000Z"
  }
}
```

### DELETE `/api/tasks/:id`

Delete a task.

Response:

```json
{
  "success": true,
  "message": "Task deleted successfully.",
  "data": {
    "id": "6676cbd7edc34f1c9b82f142"
  }
}
```

### GET `/api/tasks/stats`

Fetch dashboard statistics.

Response:

```json
{
  "success": true,
  "message": "Task statistics fetched successfully.",
  "data": {
    "totalTasks": 12,
    "pendingTasks": 5,
    "completedTasks": 4
  }
}
```

## Assumptions

- MongoDB is running locally or a valid Atlas connection string is provided through `MONGO_URI`.
- The frontend uses Vite for a fast React development setup.
- Task status values are limited to `Pending`, `In Progress`, and `Completed`.
- The dashboard sorts tasks by `created_at` descending by default.

## Git Commit History

```text
Initial project setup
Configured Express server and MongoDB connection
Implemented task model, validation, and MVC controllers
Added REST routes with centralized error handling
Created React dashboard with task cards and statistics
Added search, status filter, pagination, and skeleton loading
Implemented add task form with real-time validation
Added dark mode and responsive Tailwind styling
Documented setup steps and API usage
```

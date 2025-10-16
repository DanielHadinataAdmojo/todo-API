# To-Do List API

A simple REST API for managing to-do tasks built with Node.js, Express, and MongoDB.

## Features

- Create, read, update, and delete tasks
- Task status: pending or done
- Input validation and error handling

## Installation

1. Clone the repository
2. Install dependencies: `npm install`
3. Set up MongoDB:
   - **Local MongoDB**: Install MongoDB Community Server from https://www.mongodb.com/try/download/community and start it.
   - **Cloud MongoDB**: Use MongoDB Atlas (https://www.mongodb.com/atlas) and get your connection string.
4. Create a `.env` file with your MongoDB URI (optional, defaults to local):
   ```
   MONGODB_URI=mongodb://localhost:27017/todo-api
   PORT=3000
   ```
5. Run the server: `npm start` or `npm run dev` for development

## API Endpoints

### GET /tasks
Get all tasks.

**Response:**
```json
[
  {
    "_id": "task_id",
    "title": "Task title",
    "description": "Task description",
    "status": "pending",
    "createdAt": "2023-01-01T00:00:00.000Z",
    "updatedAt": "2023-01-01T00:00:00.000Z"
  }
]
```

### GET /tasks/:id
Get a single task by ID.

**Response:**
```json
{
  "_id": "task_id",
  "title": "Task title",
  "description": "Task description",
  "status": "pending",
  "createdAt": "2023-01-01T00:00:00.000Z",
  "updatedAt": "2023-01-01T00:00:00.000Z"
}
```

### POST /tasks
Create a new task.

**Request Body:**
```json
{
  "title": "Task title",
  "description": "Task description",
  "status": "pending"
}
```

**Response:**
```json
{
  "_id": "task_id",
  "title": "Task title",
  "description": "Task description",
  "status": "pending",
  "createdAt": "2023-01-01T00:00:00.000Z",
  "updatedAt": "2023-01-01T00:00:00.000Z"
}
```

### PUT /tasks/:id
Update a task.

**Request Body:**
```json
{
  "title": "Updated title",
  "description": "Updated description",
  "status": "done"
}
```

**Response:**
```json
{
  "_id": "task_id",
  "title": "Updated title",
  "description": "Updated description",
  "status": "done",
  "createdAt": "2023-01-01T00:00:00.000Z",
  "updatedAt": "2023-01-01T00:00:00.000Z"
}
```

### DELETE /tasks/:id
Delete a task.

**Response:**
```json
{
  "message": "Task deleted"
}
```

## Validation

- Title is required
- Status must be 'pending' or 'done' if provided

## Error Handling

- 400: Bad Request (validation errors)
- 404: Not Found (task not found)
- 500: Internal Server Error

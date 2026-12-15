# Task Management System – Milestone 3

## Project Description
The Task Management System is a REST API developed using Node.js, Express.js, and MongoDB. It helps users create, manage, update, delete, and track tasks efficiently.

## Technologies Used
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- JavaScript
- Postman

## Features
- Create a new task
- Get all tasks
- Get a task by ID
- Update task details
- Delete a task
- Filter tasks by status and priority
- Search tasks by title
- Sort tasks
- View task statistics
- MongoDB database integration

## Project Structure
```text
task-management-system/
│
├── config/
│   └── db.js
├── controllers/
│   └── taskController.js
├── middleware/
│   └── errorMiddleware.js
├── models/
│   └── taskModel.js
├── routes/
│   └── taskRoutes.js
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

## Installation and Setup

1. Clone the repository:
```bash
git clone https://github.com/Vyshnavi-0409/task-management-system.git
```

2. Open the project folder:
```bash
cd task-management-system
```

3. Install dependencies:
```bash
npm install
```

4. Create a `.env` file in the root folder:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

5. Start the server:
```bash
npm run dev
```

Server runs at:
`http://localhost:5000`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/tasks` | Create a task |
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/:id` | Get task by ID |
| PATCH | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |
| GET | `/api/tasks/stats` | Get task statistics |

## Task Fields
- Title
- Description
- Status (Pending, In Progress, Completed)
- Priority (Low, Medium, High)
- Due Date

## Testing
All API endpoints were tested using Postman.

## Project Information
**Project:** Task Management System  
**Program:** SheBuilds  
**Milestone:** 3

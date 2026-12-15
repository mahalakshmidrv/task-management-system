# Task Management System 🚀

A RESTful Task Management API built using **Node.js, Express.js, MongoDB, and Mongoose**. This application helps users efficiently create, manage, track, and organize tasks through a structured REST API.

## 📌 Project Overview

The Task Management System provides a backend solution for managing daily tasks with features such as task creation, updating, deletion, status tracking, priority filtering, searching, and pagination.

It is designed with a modular folder structure, input validation, and error handling to make the application organized and maintainable.

## ✨ Features

- **Create Tasks** – Add new tasks with relevant details.
- **Read Tasks** – Retrieve task information.
- **Update Tasks** – Modify existing task details.
- **Delete Tasks** – Remove tasks when they are no longer needed.
- **Task Status Management** – Track tasks based on their status.
- **Priority Filtering** – Filter tasks according to priority.
- **Title-Based Search** – Search tasks using their titles.
- **Sorting** – Organize tasks based on supported sorting options.
- **Pagination** – Retrieve tasks in manageable pages.
- **Overdue Task Tracking** – Identify overdue tasks.
- **Task Statistics** – Get an overview of task information.
- **Input Validation** – Validate incoming request data.
- **Error Handling** – Handle API errors appropriately.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object modeling |
| Postman | API testing |
| JavaScript | Programming language |

## 📂 Project Structure

```text
task-management-system/
│
├── config/
│   └── Database configuration
│
├── controllers/
│   └── Task controller logic
│
├── middleware/
│   └── Middleware functions
│
├── models/
│   └── Task schema and model
│
├── postman/
│   └── API testing resources
│
├── routes/
│   └── API route definitions
│
├── .env.example
├── .gitignore
├── package.json
├── README.md
└── server.js
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Node.js
- MongoDB
- npm
- Postman (for API testing)

### 1. Clone the Repository

```bash
git clone https://github.com/mahalakshmidrv/task-management-system.git
```

### 2. Navigate to the Project Folder

```bash
cd task-management-system
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory using `.env.example` as a reference.

Add your MongoDB connection details and other required configuration values using the variable names specified in `.env.example`.

**Important:** Never upload your actual `.env` file or database credentials to GitHub.

### 5. Start the Application

Check the available scripts in `package.json`:

```bash
npm run
```

Run the appropriate start script defined in your project.

## 🔗 API Documentation

The application provides RESTful API endpoints for managing tasks.

The API supports:

- Creating tasks
- Retrieving tasks
- Updating tasks
- Deleting tasks
- Filtering tasks by status and priority
- Searching tasks by title
- Sorting and pagination
- Tracking overdue tasks
- Viewing task statistics

Refer to the `routes/` folder for route definitions and the `postman/` folder for available API testing resources.

## 🧪 Testing

API testing can be performed using **Postman**.

Testing covers:

- Successful API requests
- Task creation and modification
- Task deletion
- Search and filtering
- Sorting and pagination
- Invalid input handling
- Error responses

## 🔐 Security and Validation

The project includes:

- Request data validation
- Error handling
- Environment-based configuration
- Separation of application logic into modules

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Building RESTful APIs using Node.js and Express.js.
- Integrating MongoDB with Mongoose.
- Implementing CRUD operations.
- Designing modular backend applications.
- Working with API filtering, sorting, and pagination.
- Testing APIs using Postman.
- Managing environment variables and application errors.

## 🤖 AI Usage Note

AI tools were used as development assistance for understanding concepts, debugging, and improving implementation. The project was reviewed and worked on as part of the development process.

## 👩‍💻 Author

**Mahalakshmi**

Artificial Intelligence and Data Science Student

GitHub: [@mahalakshmidrv](https://github.com/mahalakshmidrv)

---

⭐ If you find this project useful, consider giving it a star!

**Thank you for visiting this repository!*
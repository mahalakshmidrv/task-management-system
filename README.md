# Task Management System

A complete RESTful API for creating, managing, tracking, and organizing tasks efficiently. Built using **Node.js, Express.js, MongoDB, and Mongoose**.

## 🚀 Features

- Full CRUD operations (Create, Read, Update, Delete)
- Filter tasks by status, priority, and category
- Search tasks by title
- Sort tasks by latest, oldest, and due date
- Pagination support
- Task summary and statistics
- Overdue task tracking
- Request validation and Mongoose schema validation
- Centralized error handling (400, 404, and 500 status codes)
- Postman collection with CRUD operations and error examples

## 🛠️ Technologies Used

- Node.js
- Express.js
- MongoDB
- Mongoose
- Postman
- dotenv

## 📋 Requirements

Make sure you have the following installed:

- Node.js 18 or later
- npm
- MongoDB Community Server or MongoDB Atlas

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/kenciajeraldin0203-glitch/task-management-system.git
```

**2. Navigate to the project folder**

```bash
cd task-management-system
```

**3. Install dependencies**

```bash
npm install
```

**4. Create an environment file**

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

**5. Configure environment variables**

Add the following configuration to your `.env` file:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/task_management
```

You can replace the MongoDB URI with your MongoDB Atlas connection string.

**6. Start the development server**

```bash
npm run dev
```

The API will run at:

`http://localhost:5000`

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Health check |
| POST | `/api/tasks` | Create a task |
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/:id` | Get a specific task |
| PATCH | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |
| GET | `/api/tasks/stats` | Get task statistics |
| GET | `/api/tasks/overdue` | Get unfinished overdue tasks |

## 🔍 Query Parameters

The API supports the following query parameters:

| Parameter | Description | Supported Values |
|---|---|---|
| `status` | Filter by task status | Pending, In Progress, Completed |
| `priority` | Filter by priority | Low, Medium, High |
| `category` | Filter by category | Personal, Work, Study, Other |
| `search` | Search by task title | Any text |
| `sort` | Sort tasks | latest, oldest, dueDate, -dueDate |
| `page` | Page number | Positive integer |
| `limit` | Records per page | 1–100 |

**Example request:**

```http
GET /api/tasks?status=Pending&priority=High&sort=dueDate&page=1&limit=10
```

## 📝 Create Task Example

**POST** `/api/tasks`

Request Body:

```json
{
  "title": "Complete Node.js Assignment",
  "description": "Build and test a REST API using Express",
  "status": "Pending",
  "priority": "High",
  "category": "Study",
  "dueDate": "2026-12-20"
}
```

## 🧪 API Testing with Postman

The project includes a Postman collection for testing API functionality.

**Steps:**

1. Open Postman.
2. Click Import.
3. Select `postman/Task_Management_API.postman_collection.json`.
4. Import the collection.
5. Execute the API requests and verify the responses.

The collection includes:
- CRUD operations
- Filtering and searching
- Sorting and pagination
- Task statistics
- Overdue task retrieval
- Error handling examples

## 📁 Project Structure

```text
task-management-system/
│
├── config/              # MongoDB connection
├── controllers/         # Request handlers
├── middleware/          # Validation and error handling
├── models/              # Mongoose task schema
├── routes/              # Express API routes
├── postman/             # Postman collection
│
├── db.js                # Database configuration
├── server.js            # Application entry point
├── .env.example         # Environment variables template
├── package.json         # Project dependencies
└── README.md            # Project documentation
```

## ☁️ Deployment

The API can be deployed using MongoDB Atlas and Render.

**Deployment Steps:**

1. Create a MongoDB Atlas cluster.
2. Create a database user.
3. Configure network access according to your deployment requirements.
4. Add the MongoDB Atlas connection string to the `MONGO_URI` environment variable.
5. Create a new Web Service on Render.
6. Configure the following settings:

| Setting | Value |
|---|---|
| Build Command | `npm install` |
| Start Command | `npm start` |
| Environment | `NODE_ENV=production` |
| Database | `MONGO_URI` |

After deployment, update the live API URL in this documentation and the Postman `baseUrl` variable.

## 🤖 AI Usage

AI assistance was used to scaffold and review the project, improve validation and error handling, and prepare project documentation. The implementation should be reviewed and tested locally before submission or deployment.

## 👩‍💻 Author

**Mahalakshmi**

GitHub: [@kenciajeraldin0203-glitch](https://github.com/kenciajeraldin0203-glitch)

---

⭐ If you find this project useful, consider giving the repository a star!

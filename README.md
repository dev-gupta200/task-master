# Task Master

A full-stack task management application built with the MERN stack (MongoDB, Express, React, Node.js) using TypeScript.

## Features

- **User Authentication**: JWT-based authentication with secure login and registration
- **Task Management**: Create, read, update, and delete tasks
- **Task Status**: Mark tasks as complete or incomplete
- **Responsive UI**: Modern, clean interface built with React and Tailwind CSS
- **Type Safety**: Full TypeScript support on both frontend and backend

## Tech Stack

### Backend
- **Node.js** with **Express**
- **TypeScript**
- **MongoDB** with Mongoose
- **JWT** for authentication
- **bcryptjs** for password hashing
- **express-validator** for input validation

### Frontend
- **React 18** with **TypeScript**
- **Vite** for fast development and building
- **Tailwind CSS** for styling
- **React Router** for navigation
- **Axios** for API requests
- **Context API** for state management

## Prerequisites

Before running this application, make sure you have the following installed:

- **Node.js** (v18 or higher)
- **npm** or **yarn**
- **MongoDB** (running locally on default port 27017)

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd task-master
```

### 2. Set up the Backend

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory (or use the provided `.env.example`):

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/taskmaster
JWT_SECRET=your_jwt_secret_key_change_this_in_production
NODE_ENV=development
```

### 3. Set up the Frontend

```bash
cd ../frontend
npm install
```

## Running the Application

### Start MongoDB

Make sure MongoDB is running on your local machine:

```bash
# On macOS with Homebrew
brew services start mongodb-community

# On Linux
sudo systemctl start mongod

# Or run MongoDB manually
mongod
```

### Start the Backend Server

```bash
cd backend
npm run dev
```

The backend server will start on `http://localhost:5000`

### Start the Frontend Development Server

In a new terminal:

```bash
cd frontend
npm run dev
```

The frontend will start on `http://localhost:3000`

## API Endpoints

### Authentication

- `POST /api/auth/register` - Register a new user
  - Body: `{ name, email, password }`

- `POST /api/auth/login` - Login user
  - Body: `{ email, password }`

### Tasks (Protected Routes - Requires JWT Token)

- `GET /api/tasks` - Get all tasks for authenticated user
- `GET /api/tasks/:id` - Get a specific task
- `POST /api/tasks` - Create a new task
  - Body: `{ title, description? }`
- `PUT /api/tasks/:id` - Update a task
  - Body: `{ title?, description?, completed? }`
- `DELETE /api/tasks/:id` - Delete a task

## Project Structure

```
task-master/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── db.ts
│   │   ├── middleware/
│   │   │   └── auth.ts
│   │   ├── models/
│   │   │   ├── User.ts
│   │   │   └── Task.ts
│   │   ├── routes/
│   │   │   ├── auth.ts
│   │   │   └── tasks.ts
│   │   ├── types/
│   │   │   └── express.d.ts
│   │   └── server.ts
│   ├── package.json
│   ├── tsconfig.json
│   └── .env
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   └── ProtectedRoute.tsx
│   │   ├── context/
│   │   │   └── AuthContext.tsx
│   │   ├── pages/
│   │   │   ├── Login.tsx
│   │   │   ├── Register.tsx
│   │   │   └── Dashboard.tsx
│   │   ├── services/
│   │   │   └── api.ts
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   └── postcss.config.js
└── README.md
```

## Usage

1. **Register**: Create a new account with your name, email, and password
2. **Login**: Sign in with your credentials
3. **Dashboard**: View all your tasks
4. **Add Task**: Click "Add New Task" button to create a new task
5. **Edit Task**: Click "Edit" button on any task to modify it
6. **Complete Task**: Check the checkbox to mark a task as complete
7. **Delete Task**: Click "Delete" button to remove a task
8. **Logout**: Click "Logout" to sign out

## Building for Production

### Backend

```bash
cd backend
npm run build
npm start
```

### Frontend

```bash
cd frontend
npm run build
```

The built files will be in the `frontend/dist` directory.

## Security Notes

- Change the `JWT_SECRET` in production to a strong, random string
- Never commit `.env` files to version control
- Use HTTPS in production
- **Rate limiting is enabled** for API endpoints:
  - Auth routes (login/register): 5 requests per 15 minutes per IP (prevents brute-force attacks)
  - Task routes: 100 requests per 15 minutes per IP
- Add input sanitization for enhanced security

## License

ISC

## Contributing

Feel free to submit issues and pull requests.

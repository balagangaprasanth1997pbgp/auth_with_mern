# Simple MERN Auth System

This is a simple authentication system built using the MERN stack (MongoDB, Express, React, Node.js). 

## Features
- **JSON Web Tokens (JWT)** for secure, stateless authentication.
- **Bcrypt** for hashing user passwords securely.
- **Three Pages**:
  - `Signup`: Register a new account.
  - `Login`: Authenticate an existing user.
  - `Home`: A protected dashboard shown only after successful login.
- **Protected Routes**: Attempts to access the Home page without authenticating correctly redirect back to the Login page.
- **Bootstrap 5**: Used for a clean and responsive user interface layout.

## Setup Instructions

### Backend (Server)
1. Navigate to the `Server` directory.
2. Run `npm install` to install dependencies (`express`, `mongoose`, `cors`, `dotenv`, `bcrypt`, `jsonwebtoken`).
3. Set your MongoDB connection string in `.env` inside the `Server` directory.
4. Run `node index.js` (or use `nodemon`) to start the backend on port 3001.

### Frontend (react_frontend)
1. Navigate to the `react_frontend` directory.
2. Run `npm install` to install React and Vite dependencies, along with `react-router-dom`, `axios`, and `bootstrap`.
3. Run `npm run dev` to start the development server.

## Technologies Used
- React (Vite)
- Express & Node.js
- MongoDB & Mongoose
- Bootstrap
- Axios
- BCrypt
- JWT

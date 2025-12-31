# Mini User Management System

## Overview
The Mini User Management System is a full-stack web application that allows users to register, log in, and manage their profiles. It features role-based access control, allowing different functionalities based on user roles. The application is built using Node.js and Express for the backend, React with Hooks for the frontend, and MongoDB Atlas or PostgreSQL for the database.

## Tech Stack
- **Frontend:** React, React Router, Axios
- **Backend:** Node.js, Express
- **Database:** MongoDB Atlas or PostgreSQL
- **Authentication:** JWT (JSON Web Tokens)
- **Styling:** CSS

## Features
- User registration and login
- Profile management
- Role-based access control
- Error handling and validation
- Responsive design

## Setup Instructions

### Prerequisites
- Node.js and npm installed
- MongoDB Atlas account or PostgreSQL setup
- Docker (optional)

### Backend Setup
1. Navigate to the `server` directory:
   ```
   cd server
   ```
2. Install dependencies:
   ```
   npm install
   ```
3. Create a `.env` file based on the `.env.example` template and configure your database connection.
4. Start the server:
   ```
   npm start
   ```

### Frontend Setup
1. Navigate to the `client` directory:
   ```
   cd client
   ```
2. Install dependencies:
   ```
   npm install
   ```
3. Start the React application:
   ```
   npm start
   ```

### Docker Setup
1. Navigate to the `docker` directory:
   ```
   cd docker
   ```
2. Build and run the Docker containers:
   ```
   docker-compose up --build
   ```

## Environment Variables
- `DATABASE_URL`: Connection string for MongoDB Atlas or PostgreSQL
- `JWT_SECRET`: Secret key for JWT authentication
- `PORT`: Port number for the server (default: 5000)

## Deployment Instructions
To deploy the application, you can use platforms like Heroku, Vercel, or DigitalOcean. Ensure that your environment variables are set correctly in the production environment.

## API Documentation
- **POST /api/users/register**: Register a new user
- **POST /api/users/login**: Authenticate a user and return a JWT
- **GET /api/users/profile**: Get the authenticated user's profile
- **PUT /api/users/profile**: Update the authenticated user's profile

## License
This project is licensed under the MIT License.
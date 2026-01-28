# Library Management System

A comprehensive Library Management System built with Node.js, Express, and MongoDB.

## Features

### Admin Module
- Login/Signup functionality
- Add, edit, and delete books
- View all books and their availability
- Manage student accounts
- View borrow/return history
- Dashboard with statistics

### Student Module
- Login/Signup functionality
- Browse available books
- Borrow books
- Return books
- View borrowed books history
- Personal profile management

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file based on `.env.example` and add your MongoDB URI:
   ```
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_secret_key
   PORT=3000
   ```

4. Start the server:
   ```bash
   npm start
   ```
   
   For development with auto-reload:
   ```bash
   npm run dev
   ```

5. Open your browser and navigate to `http://localhost:3000`

## Default Admin Credentials
- Email: admin@library.com
- Password: admin123

## Technology Stack
- Node.js
- Express.js
- MongoDB
- JWT Authentication
- HTML/CSS/JavaScript

## Project Structure
```
Library/
├── server.js           # Main server file
├── models/            # Database models
├── routes/            # API routes
├── middleware/        # Authentication middleware
├── public/            # Static files (HTML, CSS, JS)
└── .env              # Environment variables
```

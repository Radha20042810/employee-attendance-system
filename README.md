# Employee Attendance Management System

## Project Description
This is a backend REST API developed using Node.js, Express.js, and MongoDB.
It allows employee registration, login, and attendance marking securely using JWT authentication.

## Features
- Employee Registration
- Employee Login
- JWT Authentication
- Mark Attendance (Present / Absent)
- View Attendance Records

## Technologies Used
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT (jsonwebtoken)
- bcryptjs

## Folder Structure
backend/
│
├── config/
├── controllers/
├── middleware/
├── models/
├── routes/
├── server.js
├── package.json

## How to Run

1. Install dependencies
   npm install

2. Create .env file with:
   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_secret_key

3. Run the server
   node server.js

## Author
Radhamani D

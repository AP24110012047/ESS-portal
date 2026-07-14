# ESS Portal

A modern Employee Self-Service (ESS) Portal designed to simplify HR operations by providing employees, HR personnel, and administrators with a centralized platform to manage attendance, leave requests, payroll, performance tracking, training, and notifications.

---

## Overview

The Employee Self-Service (ESS) Portal is a full-stack web application that streamlines organizational HR processes. It enables employees to access and manage their personal information while allowing HR and administrators to efficiently monitor workforce activities.

The system provides secure authentication, role-based access control, attendance management, leave approval workflows, payroll management, employee performance tracking, training modules, and notification services through a user-friendly interface.

---

## Features

### Employee Module

- Secure Login & Authentication
- Employee Dashboard
- Profile Management
- Attendance Tracking
- Leave Application
- Payroll Details
- Performance Records
- Training Programs
- Notifications

### HR Module

- Employee Management
- Attendance Monitoring
- Leave Approval
- Payroll Management
- Performance Evaluation
- Training Management
- Notification Management

### Admin Module

- User Management
- Role Management
- System Administration
- Dashboard Analytics

---

## Tech Stack

### Frontend

- React.js
- CSS
- JavaScript
- Axios

### Backend

- Node.js
- Express.js

### Database

- MongoDB
- Mongoose

### Authentication

- JSON Web Tokens (JWT)

---

## Project Structure

```
ESS-Portal
│
├── client
│   ├── src
│   ├── public
│   └── package.json
│
├── server
│   ├── config
│   ├── controllers
│   ├── middleware
│   ├── models
│   ├── routes
│   ├── utils
│   ├── server.js
│   └── package.json
│
└── README.md
```

---

## Installation

### Clone Repository

```bash
git clone <https://github.com/AP24110012047/ESS-portal.git>
```

### Client Setup

```bash
cd client
npm install
npm start
```

### Server Setup

```bash
cd server
npm install
npm start
```

---

## Environment Variables

Create a `.env` file inside the `server` folder.

Example:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

---

## API Endpoints

### Authentication

```
POST /api/auth/login
POST /api/auth/register
```

### Employee

```
GET /api/employee
PUT /api/employee
```

### Attendance

```
GET /api/attendance
POST /api/attendance
```

### Leave

```
GET /api/leaves
POST /api/leaves
PUT /api/leaves/:id
```

### Payroll

```
GET /api/payroll
```

### Performance

```
GET /api/performance
```

### Training

```
GET /api/training
```

### Notifications

```
GET /api/notifications
```

---

## Security Features

- JWT Authentication
- Password Encryption
- Protected Routes
- Role-Based Authorization
- Secure API Access

---

## Future Enhancements

- QR Code Attendance
- Biometric Integration
- AI-Based Analytics
- Email Notifications
- SMS Notifications
- Mobile Application
- Chatbot Support
- Document Management
- Multi-Organization Support

---

## Prerequisites

- Node.js
- npm
- MongoDB
- Git

---

## Getting Started

1. Install Node.js.
2. Install MongoDB or configure MongoDB Atlas.
3. Configure the `.env` file.
4. Install dependencies.
5. Start the backend server.
6. Start the frontend.
7. Open the application in your browser.

---

## Author

**Chereddy Jyothsna Lahari**

---

## License

This repository is intended for educational and learning purposes.
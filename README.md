# Full Stack Starter

A simple full-stack boilerplate demonstrating a modern web architecture using **Next.js for the frontend** and **Node.js with Express for the backend**.

This project serves as a minimal starting point for building scalable full-stack applications with clear separation between client and server layers.

---

## Architecture Overview

The application is divided into two main services:

Frontend (Next.js)

Responsible for the user interface and client-side rendering.

Backend (Express)

Handles API routes, business logic, and data processing.

Frontend communicates with backend through REST API requests.

---

## Project Structure
```
full-stack-starter
├── frontend # Next.js application
├── backend # Express.js API server
└── README.md
```

---

## Tech Stack

Frontend
- Next.js
- React

Backend
- Node.js
- Express.js

---

## Running the Project

### Start Backend

cd backend

npm install

npm start

Backend runs on:
http://localhost:3000


---

### Start Frontendcd frontend

npm install

npm run dev


Frontend runs on: http://localhost:3001


---

## Example API Endpoint


GET /api/health


Response:


{
    "status": "Server running"
}


---

## Purpose

This repository demonstrates a simple full-stack project structure separating frontend and backend services, making it easier to scale applications and maintain clean architecture.

It can be used as a starting point for building production-ready web applications.

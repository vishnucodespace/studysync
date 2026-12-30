# StudySync

StudySync is a full-stack student collaboration platform that brings academic communication, resources, events, and group activity into one interface.

## Features

- Account registration, authentication, and user profiles
- Posts, comments, likes, and notifications
- Study groups, direct messages, and search
- Event calendar and RSVP workflows
- Resource library and uploads
- Job listings and application interactions

## Technology stack

React, Vite, Material UI, FullCalendar, Axios, Node.js, Express, MongoDB, Mongoose, bcryptjs, JWT, and Multer.

## Local development

Prerequisites: Node.js, npm, and a MongoDB instance.

```bash
git clone https://github.com/vishnucodespace/studysync.git
cd studysync/studysync
npm install
cd backend
npm install
```

Create a private `backend/.env` with your own values:

```dotenv
MONGO_URI=<your-mongodb-connection-string>
JWT_SECRET=<a-long-random-secret>
PORT=5174
```

Start the API from `backend/` using `node server.js`. In a separate terminal, enter the nested `studysync/` application folder and run `npm run dev`. The Vite proxy is configured to connect to the local API on port 5174.

## Project structure

```text
studysync/
  src/
    components/    Reusable interactions and UI
    contexts/      Authentication state
    pages/         Feature screens
    utils/         Client API integration
  backend/
    config/        Database configuration
    middleware/    Authentication
    models/        MongoDB models
    routes/        API endpoints
```

# Task Management Application

A full-stack task management application built with Next.js 16, Express, and MongoDB.

## Features

- **User Authentication**: Sign up and sign in with email and password
- **Task Management**: Create, read, update, and delete tasks
- **Light/Dark Theme**: Toggle between light and dark modes
- **Role-based Access**: Admin and normal user roles
- **Pagination**: Browse tasks with pagination support
- **Responsive Design**: Mobile-friendly UI
- **Modern UI**: Built with shadcn/ui

## Project Structure

```
.
├── app/
│   ├── auth/
│   │   ├── signin/
│   │   └── signup/
│   ├── dashboard/
│   │   ├── [id]/
│   │   └── new-task/
│   └── globals.css
├── components/
│   ├── ui/
│   ├── navbar.tsx
│   ├── task-list.tsx
│   ├── task-form.tsx
│   └── theme-provider.tsx
├── lib/
│   └── api.ts
└── public/

backend/
├── models/
│   ├── User.js
│   └── Task.js
├── routes/
│   ├── auth.js
│   └── tasks.js
├── middleware/
│   └── auth.js
├── server.js
├── package.json
└── .env.example
```

---

## Getting Started

### Backend Setup

```bash
cd backend
npm install
```

Create `.env`:

```
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
FRONTEND_URL=http://localhost:3000
```

Start server:

```bash
npm run dev
```

### Frontend Setup

```bash
cd frontend
npm install
```

Create `.env.local`:

```
NEXT_PUBLIC_API_URL=http://localhost:5000
```

Start frontend:

```bash
npm run dev
```

---

## API Endpoints

### Auth

- `POST /api/auth/signup`
- `POST /api/auth/signin`

### Tasks

- `GET /api/tasks`
- `GET /api/tasks/:id`
- `POST /api/tasks`
- `PUT /api/tasks/:id`
- `DELETE /api/tasks/:id`

---

## Deployment

### Frontend → Vercel

### Backend → Railway / Render

---

## Theme Switching

Supports light/dark mode and saves preference to localStorage.

---

## Stack

### Frontend

- Next.js 16
- React 19
- Tailwind CSS 4
- shadcn/ui

### Backend

- Express.js
- MongoDB (Mongoose)
- JWT
- bcryptjs

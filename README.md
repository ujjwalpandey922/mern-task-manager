# Task Management Application

A full-stack task management application built with Next.js 16, Express, and MongoDB.

## Features

- **User Authentication**: Sign up and sign in with email and password
- **Task Management**: Create, read, update, and delete tasks
- **Light/Dark Theme**: Toggle between light and dark modes
- **Role-based Access**: Admin and normal user roles
- **Pagination**: Browse tasks with pagination support
- **Responsive Design**: Mobile-friendly interface
- **Modern UI**: Built with shadcn/ui components

## Project Structure

\`\`\`
.
├── app/ # Next.js app directory
│ ├── auth/ # Authentication pages
│ │ ├── signin/
│ │ └── signup/
│ ├── dashboard/ # Dashboard pages
│ │ ├── [id]/ # Edit task page
│ │ └── new-task/ # Create task page
│ └── globals.css # Global styles
├── components/ # React components
│ ├── ui/ # shadcn/ui components
│ ├── navbar.tsx # Navigation bar
│ ├── task-list.tsx # Task list component
│ ├── task-form.tsx # Task form component
│ └── theme-provider.tsx # Theme provider
├── lib/ # Utility functions
│ └── api.ts # API client
└── public/ # Static files

backend/
├── models/ # MongoDB schemas
│ ├── User.js
│ └── Task.js
├── routes/ # API routes
│ ├── auth.js # Authentication routes
│ └── tasks.js # Task routes
├── middleware/ # Express middleware
│ └── auth.js # Authentication middleware
├── server.js # Express server
├── package.json
└── .env.example
\`\`\`

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB Atlas account or local MongoDB
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
   \`\`\`bash
   cd backend
   \`\`\`

2. Install dependencies:
   \`\`\`bash
   npm install
   \`\`\`

3. Create `.env` file from `.env.example` and configure:
   \`\`\`
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_secret_key
   PORT=5000
   FRONTEND_URL=http://localhost:3000
   \`\`\`

4. Start the backend:
   \`\`\`bash
   npm run dev
   \`\`\`

### Frontend Setup

1. Navigate to the frontend directory:
   \`\`\`bash
   cd frontend
   \`\`\`

2. Install dependencies:
   \`\`\`bash
   npm install
   \`\`\`

3. Create `.env.local` file:
   \`\`\`
   NEXT_PUBLIC_API_URL=http://localhost:5000
   \`\`\`

4. Start the frontend:
   \`\`\`bash
   npm run dev
   \`\`\`

Visit `http://localhost:3000` in your browser.

## API Endpoints

### Authentication

- `POST /api/auth/signup` - Create a new account
- `POST /api/auth/signin` - Sign in to existing account

### Tasks

- `GET /api/tasks` - Get user's tasks with pagination
- `GET /api/tasks/:id` - Get a specific task
- `POST /api/tasks` - Create a new task
- `PUT /api/tasks/:id` - Update a task
- `DELETE /api/tasks/:id` - Delete a task (admin or task owner)

## User Roles

- **User**: Can create, read, update, and delete their own tasks
- **Admin**: Can delete any task and access all tasks

## Deployment

### Frontend (Vercel)

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Set environment variables in Vercel dashboard
4. Deploy

### Backend (Railway/Render)

1. Push backend code to GitHub
2. Connect to Railway or Render
3. Set environment variables
4. Deploy

## Theme Switching

The application supports light and dark modes. The theme preference is saved to localStorage and respects system preferences on first visit.

## Technologies Used

### Frontend

- Next.js 16
- React 19
- Tailwind CSS 4
- shadcn/ui
- Lucide React Icons

### Backend

- Express.js
- MongoDB with Mongoose
- JWT for authentication
- bcryptjs for password hashing

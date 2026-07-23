<h1 align="center">📝 MERN MyNote ✨</h1>

<p align="center">
  A modern, responsive, full-stack note-taking application built with the MERN stack (MongoDB, Express, React, Node.js).
</p>

## ✨ Features

- **Create, Read, Update, Delete (CRUD):** Fully functional note management.
- **Modern UI:** Designed with Tailwind CSS and DaisyUI for a beautiful, responsive user interface.
- **Rate Limiting:** Integrated with Upstash Redis to prevent API abuse and manage traffic.
- **Toast Notifications:** Real-time feedback using React Hot Toast.
- **Icons:** Beautiful iconography with Lucide React.
- **Fast Development:** Frontend powered by Vite.

## 🛠️ Tech Stack

### Frontend
- **React (v19)** with **Vite**
- **React Router (v7)** for seamless navigation
- **Tailwind CSS** & **DaisyUI** for styling
- **Axios** for API requests
- **Lucide React** for icons
- **React Hot Toast** for notifications

### Backend
- **Node.js** & **Express**
- **MongoDB** with **Mongoose** for data modeling
- **Upstash Redis** & **@upstash/ratelimit** for rate limiting
- **dotenv** for environment variables
- **CORS** for cross-origin requests

## 📂 Project Structure

```text
MERN - MyNote App/
├── backend/
│   ├── src/
│   │   ├── config/       # Database and other configurations
│   │   ├── controllers/  # API route controllers
│   │   ├── middleware/   # Custom middlewares (e.g., rate limiter)
│   │   ├── models/       # Mongoose schemas (e.g., Note.js)
│   │   ├── routes/       # Express API routes
│   │   └── server.js     # Entry point for backend
│   └── package.json
├── frontend/
│   ├── public/           # Static assets
│   ├── src/
│   │   ├── components/   # Reusable UI components (Navbar, NoteCard, RateLimitedUI, etc.)
│   │   ├── lib/          # Utilities
│   │   ├── pages/        # Application pages (HomePage, CreatePage, NoteDetailPage)
│   │   ├── App.jsx       # Main React component setup & routing
│   │   ├── index.css     # Global styles
│   │   └── main.jsx      # Entry point for frontend
│   ├── tailwind.config.js# Tailwind CSS configuration
│   ├── vite.config.js    # Vite configuration
│   └── package.json
└── package.json          # Root package for executing root scripts
```

## 🚀 Getting Started

### Prerequisites
- Node.js installed on your machine
- A MongoDB cluster or local instance (URI)
- An Upstash Redis account (for rate limiting capabilities)

### 1. Install Dependencies

You can quickly install dependencies for both the frontend and backend from the root directory by running:

```bash
npm run build
```

*(Alternatively, you can navigate to the `/backend` and `/frontend` directories separately and run `npm install` in each).*

### 2. Environment Variables Setup

Create a `.env` file in the `backend/` directory and configure the following variables:

```env
# MongoDB Connection String
MONGO_URI=<your_mongo_uri>

# Upstash Redis Configuration (Required for Rate Limiting)
UPSTASH_REDIS_REST_URL=<your_redis_rest_url>
UPSTASH_REDIS_REST_TOKEN=<your_redis_rest_token>

# Environment
NODE_ENV=development
```

### 3. Run the Application

To run the application during development, you will need to start both the backend server and the frontend development server.

**Start the Backend:**
Open a terminal, navigate to the backend, and start the development server:
```bash
cd backend
npm run dev
```

**Start the Frontend:**
Open another terminal, navigate to the frontend, and start Vite:
```bash
cd frontend
npm run dev
```

The frontend will typically run on `http://localhost:5173` and communicate with the backend. 
# MyNote

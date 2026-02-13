# PLANORA - MERN Stack To-Do Application

PLANORA is a modern, responsive Task Management application built with the MERN stack (MongoDB, Express, React, Node.js). It features real-time updates, drag-and-drop organization, AI task suggestions, and a calendar view.

## Features

- **Authentication**: Secure JWT-based login and registration.
- **Task Management**: CRUD operations, prioritization, due dates, sorting.
- **Drag-and-Drop**: Easily reorder tasks.
- **Real-time Sync**: Updates reflect instantly across devices using Socket.io.
- **Calendar View**: Visualize tasks on a monthly/weekly calendar.
- **AI Suggestions**: Get task breakdown suggestions using OpenAI (requires API Key).
- **Responsive Design**: Built with Tailwind CSS for mobile and desktop.

## Prerequisites

- Node.js (v14+)
- MongoDB (Local or Atlas)

## Setup Instructions

### 1. Backend Setup

1.  Navigate to the `server` directory:
    ```bash
    cd server
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Configure Environment Variables:
    - Rename `.env.example` to `.env`.
    - Update `MONGODB_URI` with your connection string.
    - Add your `OPENAI_API_KEY` if you want AI features.
    ```env
    PORT=5000
    MONGODB_URI=mongodb://localhost:27017/planora
    JWT_SECRET=your_jwt_secret_key_here
    OPENAI_API_KEY=your_openai_api_key_here
    ```
4.  Start the server:
    ```bash
    npm run dev
    ```
    The server will run on `http://localhost:5000`.

### 2. Frontend Setup

1.  Open a new terminal and navigate to the `client` directory:
    ```bash
    cd client
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Start the development server:
    ```bash
    npm run dev
    ```
    The application will be available at `http://localhost:5173`.

## Architecture

- **Backend**: Node.js, Express, Mongoose, Socket.io, OpenAI SDK.
- **Frontend**: React (Vite), Tailwind CSS, React Router, Axios, React Beautiful DnD, FullCalendar.

## Usage

1.  Register a new account.
2.  Create tasks from the Dashboard.
3.  Drag tasks to reorder them in the list view.
4.  Switch to Calendar view to see tasks by date.
5.  Use the "AI Suggest" button in the task form to get subtask ideas.

## License

MIT

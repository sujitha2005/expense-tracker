# Expense Tracker App Setup Guide

Follow these steps to get the backend and frontend running on your local machine.

## Prerequisites
- **Node.js**: Install from [nodejs.org](https://nodejs.org/)
- **MongoDB**: Ensure MongoDB is installed and running locally on `mongodb://localhost:27017/`

## Step 1: Backend Setup

1. **Navigate to the backend directory:**
   ```powershell
   cd backend
   ```

2. **Install dependencies:**
   ```powershell
   npm install
   ```

3. **Configure Environment Variables:**
   Create a folder named `config` inside `backend` (if it doesn't exist), and then create a file named `config.env` inside that folder.
   Add the following lines to `backend/config/config.env`:
   ```env
   MONGO_URL=mongodb://localhost:27017/expense_tracker
   PORT=5000
   ```

4. **Start the backend server:**
   ```powershell
   npm run dev
   ```
   *The backend will be running at http://localhost:5000*

## Step 2: Frontend Setup

1. **Open a NEW terminal and navigate to the frontend directory:**
   ```powershell
   cd frontend
   ```

2. **Install dependencies:**
   ```powershell
   npm install
   ```

3. **Start the frontend application:**
   ```powershell
   npm start
   ```
   *The app will automatically open at http://localhost:3000*

## Note on API Connection
In the current project state, the frontend is configured to talk to `http://localhost:5000`. This is set in `frontend/src/utils/ApiRequest.js`.

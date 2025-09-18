# MERN App

This is a simple MERN stack Note application demonstrating Node.js, Express, MongoDB, and optionally React.

## Features

* CRUD operations for notes
* Data persistence with MongoDB
* Modular Express routes and controllers
* Ready for React frontend integration

## Prerequisites

* Node.js and npm installed: [https://nodejs.org/en/download](https://nodejs.org/en/download)
* MongoDB installed locally or use a MongoDB Atlas cluster

## Installation

1. Clone the repository:

2. Install backend dependencies:

```bash
cd backend
npm install express dotenv mongoose    
```

3. Create a `.env` file in the backend folder:

```
PORT=5001
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/notes
```

4. Start MongoDB if using local installation:

```bash
mongod
```

## Running the Server

```bash
npm run dev
```

* Server runs on `http://localhost:5001`

## API Endpoints

* **GET** `/api/notes` - Get all notes
* **POST** `/api/notes` - Create a new note
* **PUT** `/api/notes/:id` - Update a note by ID
* **DELETE** `/api/notes/:id` - Delete a note by ID

### Sample POST Body

```json
{
  "title": "My First Note",
  "content": "This is my first note"
}
```

## File Structure

```
backend/
 ├─ config/db.js         
 ├─ controllers/notesController.js  
 ├─ models/Note.js        
 ├─ routes/notesRouter.js 
 ├─ server.js            
 └─ package.json
```

## Notes

* Use Postman or cURL to test API endpoints.
* Data persists in MongoDB after server restarts.
* Optional: Integrate React frontend and Dockerize the app.

## Github Repo link
https://github.com/P-GIRIDHARAN/MERN_Project
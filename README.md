# Notes Management API

A simple backend REST API for managing notes, built with Node.js, Express, and MongoDB.

## Features
- Create a new note
- Get all notes
- Get a single note by ID
- Update a note
- Delete a note

## Tech Stack
- Node.js
- Express.js
- MongoDB (Atlas)
- Mongoose

## Setup Instructions
1. Clone this repository
2. Run `npm install` to install dependencies
3. Create a `.env` file in the root directory with:
4. Run `node server.js` to start the server
5. Server runs on `http://localhost:5000`

## API Endpoints

| Method | Endpoint           | Description           |
|--------|--------------------|------------------------|
| POST   | /api/notes         | Create a new note      |
| GET    | /api/notes         | Get all notes          |
| GET    | /api/notes/:id     | Get a single note      |
| PUT    | /api/notes/:id     | Update a note          |
| DELETE | /api/notes/:id     | Delete a note          |

## Note Schema
```json
{
  "title": "String (required)",
  "content": "String (required)",
  "createdAt": "Date (auto-generated)",
  "updatedAt": "Date (auto-generated)"
}
```
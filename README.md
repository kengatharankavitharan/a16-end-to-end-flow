
# A16 – End-to-End Flow

## Student Registration System

**Name:** Kengatharan Kavitharan  
**Institute:** UKI Kilinochchi

## About This Project

This is a simple Student Registration System.

Students can enter their name, email, and course.
The system saves the details in MongoDB Atlas.
It also shows the saved students on the website.

This project helps me understand how the front end,
back end, and database work together.

## Technologies Used

- HTML – Web page structure
- CSS – Web page design
- JavaScript – Send and display data
- Node.js – Run the back end
- Express.js – Create APIs
- Mongoose – Work with MongoDB
- MongoDB Atlas – Store student data
- Postman – Test the APIs

## How to Run

1. Install Node.js version 22 or later.
2. Open the project in VS Code.
3. Open the backend folder.
4. Run `npm install`.
5. Copy `.env.example` to `.env`.
6. Add your own MongoDB Atlas connection string to `.env`.
7. Start the server:

   `node --env-file=.env server.js`

8. Open `frontend/index.html` in a browser.
9. Enter student details and click Save.

## API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | /api/status | Check server and database |
| POST | /api/students | Save a new student |
| GET | /api/students | Read all students |

**Server:** http://localhost:5000

## Data Flow Diagram

```text
Student Registration Form
          |
          v
    frontend/script.js
          |
          | POST /api/students
          v
    backend/server.js
          |
          v
  backend/models/Student.js
          |
          v
      MongoDB Atlas
          |
          | Saved Student Data
          v
    Express Server
          |
          | GET /api/students
          v
    frontend/script.js
          |
          v
   Saved Students List
```

## What I Learned

I learned how to connect a front end to a back end.
I learned how to use GET and POST requests.
I learned how to save and read data using MongoDB.
I also learned how to test APIs using Postman.

## Security

The `.env` file contains private database details.
It must not be uploaded to GitHub.
The `node_modules` folder is also ignored by Git.

## Author

Kengatharan Kavitharan
UKI Kilinochchi

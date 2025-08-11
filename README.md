# Fullstack Docker App

This is a full-stack application with React frontend, Express backend, and PostgreSQL database.

## Project Structure

```
fullstack-docker-app/
├── backend/
│   ├── app.js
│   ├── package.json
│   └── Dockerfile                  ✅ Complete
├── frontend/
│   ├── package.json
│   ├── src/
│   │   ├── App.js
│   │   └── index.js               ✅ Added
│   ├── public/
│   │   └── index.html             ✅ Added
│   └── Dockerfile                  ✅ Complete
├── db-data/                        # For database volume
├── docker-compose.yml              ✅ Complete
├── .env                            ✅ Complete with DB credentials
└── README.md
```

## Getting Started

This project is built progressively through three mini projects:

### Mini Project 1: Setup ✅ COMPLETE
- ✅ Basic project structure
- ✅ React frontend and Express backend code
- ✅ Git repository initialization
- ✅ Initial commit

### Mini Project 2: Dockerization ✅ COMPLETE
- ✅ Complete Dockerfiles for frontend and backend
- ✅ Docker Compose configuration with 3 services
- ✅ Container networking setup with depends_on
- ✅ Database persistence with volumes
- ✅ Environment variables configuration
- ✅ All services running successfully

### Mini Project 3: Persistence & Debugging ✅ COMPLETE
- ✅ Database volume persistence testing (stop/start containers)
- ✅ Container debugging techniques (docker logs, docker exec)
- ✅ Testing stop/start functionality works
- ✅ Verified app still works after container restarts

## Technologies Used
- React 18
- Express 4
- PostgreSQL 13
- Docker & Docker Compose

## How to Run

1. Make sure Docker and Docker Compose are installed
2. Navigate to the project directory
3. Run: `docker-compose up -d`
4. Access the app:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000/api
   - Database: localhost:5432

## Services
- **Frontend**: React development server on port 3000
- **Backend**: Express server on port 5000
- **Database**: PostgreSQL on port 5432

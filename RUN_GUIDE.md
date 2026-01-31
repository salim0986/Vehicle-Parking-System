# Vehicle Parking Management System - Complete Run Guide

This is a full-stack vehicle parking management web application that helps people find and book available parking spots.

## Tech Stack

- **Backend**: Flask (Python) with SQLite database
- **Frontend**: Vue 3 + Vite
- **Background Tasks**: Celery with Redis
- **Cache**: Redis

## Prerequisites

Before running the application, ensure you have the following installed:

1. **Python** (3.8 or higher) - for backend
2. **Node.js** and **pnpm** - for frontend
3. **Redis** - for Celery and caching

### Installing Redis (if not already installed)

```bash
# On Ubuntu/Debian
sudo apt update
sudo apt install redis-server
sudo systemctl start redis-server
sudo systemctl enable redis-server

# Verify Redis is running
redis-cli ping
# Should return: PONG
```

---

## Step-by-Step Instructions

### 1. Backend Setup

#### a. Navigate to backend directory
```bash
cd /mnt/Files/College/Mad2\ Project/vehicle_parking_v2/backend
```

#### b. Activate virtual environment
The project already has a `.venv` directory. Activate it:
```bash
source ../.venv/bin/activate
```

#### c. Install Python dependencies (if not already installed)
```bash
pip install -r requirements.txt
```

#### d. Start the Flask backend server
```bash
python app.py
```

The backend will run on **http://localhost:8080**

> **Note**: Keep this terminal open. The backend needs to stay running.

---

### 2. Celery Worker Setup (Background Tasks)

Celery is used for background tasks like sending emails, generating reports, etc.

#### a. Open a NEW terminal
```bash
cd /mnt/Files/College/Mad2\ Project/vehicle_parking_v2/backend
source ../.venv/bin/activate
```

#### b. Start the Celery worker
```bash
celery -A celery_worker.celery worker --loglevel=info
```

> **Note**: Keep this terminal open. The Celery worker needs to stay running.

---

### 3. Celery Beat Setup (Scheduled Tasks)

Celery Beat is used for periodic/scheduled background tasks.

#### a. Open ANOTHER NEW terminal
```bash
cd /mnt/Files/College/Mad2\ Project/vehicle_parking_v2/backend
source ../.venv/bin/activate
```

#### b. Start Celery Beat
```bash
celery -A celery_worker.celery beat --loglevel=info
```

> **Note**: Keep this terminal open. Celery Beat needs to stay running for scheduled tasks.

---

### 4. Frontend Setup

#### a. Open a NEW terminal
```bash
cd /mnt/Files/College/Mad2\ Project/vehicle_parking_v2/frontend
```

#### b. Install dependencies (if not already installed)
```bash
pnpm install
```

#### c. Start the development server
```bash
pnpm run dev
```

The frontend will run on **http://localhost:5173**

> **Note**: Keep this terminal open. The frontend development server needs to stay running.

---

## Accessing the Application

Once all services are running:

1. Open your web browser
2. Navigate to **http://localhost:5173**
3. The application should now be fully functional!

---

## Summary of Running Services

You should have **4 terminals** running simultaneously:

| Terminal | Service | Command | Port/URL |
|----------|---------|---------|----------|
| 1 | **Flask Backend** | `python app.py` | http://localhost:8080 |
| 2 | **Celery Worker** | `celery -A celery_worker.celery worker --loglevel=info` | N/A |
| 3 | **Celery Beat** | `celery -A celery_worker.celery beat --loglevel=info` | N/A |
| 4 | **Vue Frontend** | `pnpm run dev` | http://localhost:5173 |

---

## Quick Start Script (All-in-One)

If you want to start everything quickly (in the background), you can use this approach:

```bash
# Start Redis (if not running)
sudo systemctl start redis-server

# Terminal 1: Backend
cd /mnt/Files/College/Mad2\ Project/vehicle_parking_v2/backend
source ../.venv/bin/activate
python app.py &

# Terminal 2: Celery Worker
celery -A celery_worker.celery worker --loglevel=info &

# Terminal 3: Celery Beat
celery -A celery_worker.celery beat --loglevel=info &

# Terminal 4: Frontend
cd ../frontend
pnpm run dev
```

---

## Stopping the Application

To stop all services:

1. Press `Ctrl+C` in each terminal
2. To stop Redis:
   ```bash
   sudo systemctl stop redis-server
   ```

---

## Troubleshooting

### Redis Connection Errors
If you see errors about Redis connection:
```bash
# Check if Redis is running
sudo systemctl status redis-server

# Start Redis if stopped
sudo systemctl start redis-server
```

### Port Already in Use
If port 8080 or 5173 is already in use:
- Kill the process using that port
- Or modify the port in respective config files

### Database Issues
If you encounter database errors:
```bash
# Delete the database and let it recreate
rm backend/app.sqlite3

# Restart the backend server
python app.py
```

### Missing Dependencies
```bash
# Backend
cd backend
source ../.venv/bin/activate
pip install -r requirements.txt

# Frontend
cd frontend
pnpm install
```

---

## Additional Information

- **Admin Account**: An admin account is automatically created when you first run the backend (check `controllers/admin.py` for credentials)
- **Database**: SQLite database is stored at `backend/app.sqlite3`
- **Exports**: Any exported files are stored in `backend/exports/`
- **API Base URL**: The backend API is accessible at `http://localhost:8080`

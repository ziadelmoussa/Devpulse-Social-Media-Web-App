README
 · MD
# DevPulse
 
DevPulse is a full-stack, single-page social feed application designed for developers to share project updates, engage with posts, and explore user profiles. Built with a decoupled architecture featuring a Django REST Framework backend and a React (Vite) frontend.
 
---
 
## Features
 
- **Authentication & Security:** User registration, login, token-based session persistence, and backend permission checks (`403 Forbidden`).
- **Full CRUD Operations:** Authenticated users can create, edit, and delete their own posts. Unauthenticated users have read-only access.
- **Many-to-Many Relationships:** Post like toggling with live-updating counters and user-state tracking (`is_liked`).
- **Profile Filtering:** Click an `@username` to see that user’s posts without a page reload.
- **Dark Mode UI:** Custom CSS interface built with CSS variables and Flexbox alignment.
- **Automated Test Suite:** Django backend unit tests covering the feed, post creation, ownership permissions, and likes.
 
---
 
## Tech Stack
 
- **Backend:** Python, Django, Django REST Framework, SQLite, Token Authentication
- **Frontend:** JavaScript (ES6+), React 19, Vite, CSS3
- **Testing:** Django Test Framework (`unittest`)
 
---
 
## Getting Started
 
### Prerequisites
- Python 3.12+
- Node.js 20.19+ or 22.12+, and npm
 
### Backend Setup (Django REST API)
 
1. Open a terminal in the project root (the folder containing `manage.py`).
2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run database migrations:
   ```bash
   python manage.py migrate
   ```
5. Run the development server:
   ```bash
   python manage.py runserver
   ```
   The API will be running at `http://127.0.0.1:8000/`.
 
---
 
### Frontend Setup (React / Vite)
 
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install npm packages:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.
 
---
 
## Running Tests
 
To run the backend unit test suite:
 
```bash
python manage.py test
```

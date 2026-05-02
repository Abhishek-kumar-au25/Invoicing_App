# InvoiceFlow - Full Stack (API + Web + Mobile)

InvoiceFlow is a full-stack invoicing platform with a FastAPI backend, a React web app, and a redesigned Flutter mobile app for Users/Admin/Super Admin.

**Projects**

- `backend` - FastAPI + PostgreSQL API
- `frontend/Web` - React + Vite web app
- `frontend/app` - Flutter mobile app

**Quick Start (Docker)**

1. Install Docker Desktop.
2. From the repo root, start the stack.

```bash
docker compose up --build
```

3. Run database migrations.

```bash
docker compose exec backend alembic upgrade head
```

4. Open the apps.

- Web: `http://localhost:5173`
- API docs: `http://localhost:8000/docs`

**Mobile App (Flutter)**

1. Install Flutter 3.35+.
2. Install dependencies.

```bash
cd frontend/app
flutter pub get
```

3. Run the app with the API base URL.

```bash
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000
```

Use the correct host depending on where you run:

- Android emulator: `http://10.0.2.2:8000`
- iOS simulator: `http://localhost:8000`
- Physical device: `http://<your-lan-ip>:8000`

**Credentials**

- Super Admin: `abhiirai5@gmail.com` / `@Abhi@2708`
- Admin: `admin@admin.com` / `P@ssword1`
- User: sign up in the app

**Local Backend (No Docker)**

1. Create and activate a virtual environment.
2. Install backend dependencies.

```bash
pip install -r backend/requirements.txt
```

3. Ensure `backend/.env` has a valid `DATABASE_URL` and `SECRET_KEY`.
4. Run migrations.

```bash
alembic -c backend/alembic.ini upgrade head
```

5. Start the API.

```bash
uvicorn backend.app.main:app --reload --port 8000
```

**Notes**

- The mobile app uses the same Admin/Super Admin credentials as the web app for quick access.
- The API base URL for Flutter is passed using `--dart-define` and defaults to `http://localhost:8000`.
"# Invoicing_App" 

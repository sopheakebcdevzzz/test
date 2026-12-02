# Face Recognition Attendance System

A full-stack attendance application that combines YOLO face detection, InsightFace ArcFace embeddings, FastAPI, React, and Supabase.

## Features

- Manage subjects and students
- Upload and associate student images
- Build a subject-specific face embedding database
- Recognize faces from a webcam or IP camera stream
- Automatically mark attendance once per student per subject per day
- View, filter, export, and delete attendance records
- Track face-database processing progress

## Architecture

```text
React/Vite frontend
        |
        | REST API and Supabase client
        v
FastAPI backend
        |
        +--> Supabase (students, subjects, images, attendance)
        |
        +--> YOLO face detector
        +--> InsightFace/ArcFace embeddings
        +--> .npy face databases
```

The frontend manages CRUD operations and live video display. The backend:

1. Downloads student images for a subject.
2. Crops detected faces with YOLO.
3. Generates normalized ArcFace embeddings.
4. Saves the database as `face_databases/face_db_subject_<subject_id>.npy`.
5. Uses those embeddings for live recognition and attendance marking.

## Project Structure

```text
full-stack/
├── backend-gpu/
│   ├── main.py
│   ├── requirements.txt
│   ├── .env.example
│   ├── yolov8n-face-lindevs.pt
│   ├── app/
│   │   ├── routers/
│   │   ├── services/
│   │   ├── routes.py
│   │   └── utils.py
│   ├── face_databases/
│   ├── tmp_raw/
│   └── tmp_yolo/
└── frontend/
    ├── src/
    ├── public/
    ├── package.json
    └── .env.example
```

## Requirements

### Backend

- Python 3.10 or newer
- NVIDIA GPU with a compatible CUDA environment
- A Supabase project
- YOLO face model file in `backend-gpu/yolov8n-face-lindevs.pt`

### Frontend

- Node.js 18 or newer
- npm

## Supabase Setup

Create tables for:

- `subjects`
- `students`
- `student_subject`
- `student_images`
- `attendance`

Required relationships and common fields:

- `subjects(id, name, deleted)`
- `students(id, name, deleted)`
- `student_subject(student_id, subject_id)`
- `student_images(id, student_id, image_url, deleted)`
- `attendance(id, student_id, subject_id, subject_name, timestamp, date, status)`

The frontend also needs access to the Supabase Storage bucket from which `student_images.image_url` values are loaded.

## Backend Setup

```bash
cd backend-gpu
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Edit `.env`:

```env
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=your-service-role-key
```

Start the API:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

API documentation is available at:

- Swagger UI: `http://localhost:8000/docs`
- OpenAPI JSON: `http://localhost:8000/openapi.json`

## Frontend Setup

```bash
cd frontend
npm ci
cp .env.example .env
npm run dev
```

Edit `.env`:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_DEFAULT_KEY=your-public-anon-or-publishable-key
```

The Vite development server normally runs at `http://localhost:5173`.

## API Overview

| Area | Endpoints |
|---|---|
| System | `GET /health` |
| Subjects | `GET/POST /subjects`, `PUT/DELETE /subjects/{subject_id}` |
| Students | `GET/POST /students`, `PUT/DELETE /students/{student_id}` |
| Student images | `GET /student-images/{student_id}`, `POST /student-images/`, `DELETE /student-images/{image_id}` |
| Student-subject links | `POST/DELETE /student-subject`, `GET /student-subject/subject/{subject_id}`, `GET /student-subject/student/{student_id}` |
| Face database | `POST /students/update-face-db/subject/{subject_id}`, `GET /students/update-face-db/progress/{subject_id}`, `GET /students/feature-db-count/{subject_id}` |
| Live recognition | `GET /video_feed_webcam/{subject_id}`, `GET /video_feed_ip/{ip}/{subject_id}` |
| Recognition | `POST /recognize/` |
| Attendance | `GET/POST/DELETE /attendance`, `GET /attendance/today`, `POST /attendance/reset` |

The live-recognition stream marks recognized faces as present when the similarity score is above `0.6`. The embedding matching threshold is configured in `app/services/face_database.py`.

## Recognition Workflow

1. Add a subject.
2. Add students and assign them to the subject.
3. Upload student images.
4. Start the face-database update for the subject.
5. Open the live-recognition page.
6. Select the subject and camera source.
7. Verify recognized attendance records.

## Validation

Backend syntax:

```bash
cd backend-gpu
python3 -m compileall -q app main.py
```

Frontend build:

```bash
cd frontend
npm ci
npm run build
```

Frontend lint:

```bash
cd frontend
npm run lint
```

## Security

- Never commit `.env` files or service-role keys.
- Use the Supabase service-role key only in the backend.
- Use a publishable/anon key in the browser frontend.
- Configure CORS for the production frontend origin instead of using `allow_origins=["*"]`.
- Restrict Supabase Storage and database policies according to the application's users.

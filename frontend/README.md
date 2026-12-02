# Face Recognition Attendance Frontend

React and Vite frontend for the face recognition attendance system.

## Setup

```bash
npm ci
cp .env.example .env
npm run dev
```

Configure `.env`:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_DEFAULT_KEY=your-public-anon-or-publishable-key
```

The frontend expects the FastAPI backend at `http://localhost:8000`.

## Scripts

- `npm run dev` - start the Vite development server
- `npm run build` - create a production build
- `npm run preview` - preview the production build
- `npm run lint` - run ESLint

## Pages

- `/` - project welcome page
- `/students` - student management
- `/classes` - subject management
- `/live` - webcam/IP-camera recognition and live attendance
- `/attendance` - attendance records and reports

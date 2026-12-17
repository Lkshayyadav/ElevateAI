# ElevateAI — AI Interview Preparation Platform

ElevateAI reads a job description and your resume, then produces a full interview report for that specific role: the questions you will get, why the interviewer asks them, how to answer, where your skill gaps are, and a day-wise plan to close them.

**Live demo:** https://elevate-ai-zeta.vercel.app/
**API:** https://elevateai-w4gg.onrender.com (free tier, first request can take ~30s to wake)

---

## What it does

- Upload a resume (PDF) and paste a job description, plus an optional self-description.
- Gemini generates a structured report: match score, technical questions, behavioural questions, skill gaps with severity, and a day-by-day preparation plan.
- The output is enforced with a Zod schema converted to a JSON schema, so the model returns typed fields instead of free text.
- Each user keeps their own interview history; auth is a JWT in an httpOnly cookie, with a token blacklist for sign-out.
- Every report can also be rendered back out as a tailored resume PDF (Puppeteer), so the same data drives both preparation and the document you send.

---

## Stack

| Layer | Tech |
| :--- | :--- |
| Frontend | React 19, Vite, React Router, SCSS, Axios |
| Backend | Node.js, Express 5, MongoDB (Mongoose), JWT, bcrypt |
| AI | Google Gemini (`@google/genai`) with Zod-validated structured output |
| File handling | Multer upload, `pdf-parse` for resume text |
| Deploy | Vercel (frontend), Render (backend) |

---

## Repo layout

```
ElevateAI/
├── Backend/
│   ├── server.js                     # entry point
│   └── src/
│       ├── app.js                    # express app, CORS, routes
│       ├── config/database.js        # mongoose connection
│       ├── controller/               # auth + interview controllers
│       ├── middleware/               # auth guard, upload handling
│       ├── models/                   # user, interview report, token blacklist
│       ├── routes/                   # /api/auth, /api/interview
│       └── services/ai.service.js    # Gemini prompt + schema + parsing
└── Frontend/
    └── src/
        ├── features/auth/            # register, login, protected routes
        └── features/interview/       # landing, interview report UI
```

---

## Run it locally

### Backend

```bash
cd Backend
npm install
```

Create `Backend/.env`:

```env
MONGO_URI=mongodb+srv://...
JWT_SECRET=change-me
GOOGLE_GENAI_API_KEY=your-gemini-key
FRONTEND_URL=http://localhost:5173
```

```bash
npm start          # listens on :3000
```

### Frontend

```bash
cd Frontend
npm install
```

Create `Frontend/.env`:

```env
VITE_BACKEND_URL=http://localhost:3000
```

```bash
npm run dev        # http://localhost:5173
```

The backend allows only the origin in `FRONTEND_URL`, so set it to whatever the frontend runs on.

---

## API

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Create an account, sets the auth cookie |
| `POST` | `/api/auth/login` | Sign in, sets the auth cookie |
| `POST` | `/api/auth/logout` | Sign out and add the token to the blacklist |
| `GET` | `/api/auth/get-me` | Current user |
| `POST` | `/api/interview` | Generate a report from resume PDF (multipart field `resume`) + job description |
| `GET` | `/api/interview` | All reports for the signed-in user |
| `GET` | `/api/interview/report/:interviewId` | One report |
| `POST` | `/api/interview/resume/pdf/:interviewReportId` | Render a tailored resume PDF for a report (Puppeteer) |

---

## Notes

- The Gemini call uses a preview model; if it retires, update the model name in `Backend/src/services/ai.service.js`.
- There is no automated test suite yet. The AI service is the part that needs one most: schema validation and malformed-model-output handling.

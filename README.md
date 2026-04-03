# EduGrader — AI-Powered Student Writing Assessment Tool

EduGrader is a web application designed for teachers to evaluate student written works using artificial intelligence. The application supports CEFR language levels (A1–C2) and provides detailed per-student feedback with criterion-based scoring.

---

## Features

- **Grading Sessions** — Create named sessions for any subject or assignment, specifying the target CEFR language level (A1, A2, B1, B2, C1, C2) and a task description.
- **Custom Criteria** — Define your own grading criteria for each session (e.g. Grammar, Vocabulary, Coherence, Task Achievement).
- **Student Submissions** — Add multiple students to a session by pasting their written texts.
- **AI Analysis** — Trigger AI-powered evaluation (OpenAI GPT) for all students in a session simultaneously. Each submission is scored per criterion with comments, and the AI detects the actual language level of the student's work.
- **Detailed Feedback** — For each student, view:
  - Detected CEFR language level
  - Score and comment per criterion
  - Overall strengths
  - Areas for improvement
- **Summary Results Table** — A comparative table showing all students' scores side by side for quick overview.

---

## How to Use

1. **Open the application** in your browser.
2. **Create a new grading session** by clicking "Создать сессию" (Create Session).
   - Enter a session title, subject, target language level, and a brief task description.
   - Add one or more grading criteria (e.g. "Grammar", "Vocabulary").
3. **Add student submissions** inside the session by clicking "Добавить работу" (Add Work).
   - Enter the student's name and paste their written text.
4. **Run AI analysis** by clicking "Запустить анализ ИИ" (Run AI Analysis).
   - The application processes all submissions and streams results in real time.
5. **Review results** in the summary table or click on any student card to see their full detailed feedback.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React + Vite (TypeScript) |
| Backend | Express 5 (Node.js, TypeScript) |
| Database | PostgreSQL + Drizzle ORM |
| AI | OpenAI GPT via Replit AI Integrations |
| API | REST + Server-Sent Events (SSE) for streaming |
| Monorepo | pnpm workspaces |

---

## Project Structure

```
artifacts/
  grader/          # React frontend (UI, pages, components)
  api-server/      # Express backend (API routes, AI integration)
lib/
  db/              # Database schema and Drizzle client
  api-spec/        # OpenAPI specification
  api-client-react/# Generated React Query hooks
  api-zod/         # Generated Zod validation schemas
```

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/grader/sessions` | List all grading sessions |
| POST | `/api/grader/sessions` | Create a new session |
| GET | `/api/grader/sessions/:id` | Get session details with all submissions |
| DELETE | `/api/grader/sessions/:id` | Delete a session |
| POST | `/api/grader/sessions/:id/submissions` | Add a student submission |
| DELETE | `/api/grader/sessions/:id/submissions/:subId` | Remove a submission |
| GET | `/api/grader/sessions/:id/analyze` | Stream AI analysis results (SSE) |

---

## Database Schema

### `grading_sessions`
| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| title | text | Session name |
| subject | text | Subject (e.g. English) |
| languageLevel | text | Target CEFR level |
| taskDescription | text | Description of the written task |
| criteria | jsonb | Array of criterion names |
| createdAt | timestamp | Creation time |

### `student_submissions`
| Column | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| sessionId | UUID | Foreign key to grading_sessions |
| studentName | text | Student's name |
| text | text | Student's written work |
| analysis | jsonb | AI analysis result (nullable) |
| createdAt | timestamp | Creation time |

---

## Language

The application interface is fully in Russian, designed for Russian-speaking educators.

---

## Requirements

- Node.js 24+
- pnpm
- PostgreSQL database (provided automatically in Replit)
- OpenAI access via Replit AI Integrations (no user API key required)

---

## Running Locally (Replit)

The project runs automatically in Replit via configured workflows:

- **Frontend**: `pnpm --filter @workspace/grader run dev`
- **Backend**: `pnpm --filter @workspace/api-server run dev`

Database migrations are applied with:

```bash
pnpm --filter @workspace/db run push
```

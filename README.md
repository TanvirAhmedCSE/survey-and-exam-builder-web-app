# Survey & Exam Builder · [Live Demo](https://surveyandexambuilderapp.vercel.app)

A full-stack form builder with two modes: **Survey** (collect responses and see charts) and **Exam** (answer keys, marks, deadlines and late penalties). Creators build a form, publish it on a public link, and review responses, analytics and marks. Respondents need no account.

> The UI calls the second mode **Exam**. The API calls it **Question** (`isQuestion`, `?type=question`).

## Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Frontend Routes](#frontend-routes)
- [API Reference](#api-reference)
- [Data Model](#data-model)
- [Limits](#limits)
- [Security](#security)
- [Deployment](#deployment)
- [Notes](#notes)

## Features

### Form builder
- 10 question types: multiple choice, checkboxes, dropdown, short answer, paragraph, star rating, linear scale, date, time and file upload
- Drag and drop reordering (mouse, touch and keyboard)
- Conditional questions based on an earlier answer
- Required questions, descriptions, and up to 3 images per question
- Optional start time, deadline and rules
- Custom link name, publish, unpublish and duplicate

### Exam mode

| Marking mode (API value) | What happens |
|---|---|
| Manual Marking (`manual`) | The creator marks each response |
| Track Marks and Reveal (`reveal`) | Auto-marked; the respondent sees the total after submitting |
| Track Marks and Do Not Reveal (`hidden`) | Auto-marked; only the creator sees the marks |

- 0 to 10 extra minutes after the deadline, with an optional percentage deducted per late minute
- Name and ID fields that carry no marks and feed the merit list
- "Mark as Checked" locks the marks of a response
- Merit list, marks distribution and question-wise analysis with hard questions highlighted
- Star rating and linear scale are not available in exams

### Responses and analytics
- Dashboard with totals, trends and recent activity
- Per-question charts and a sortable response table
- CSV export with marks

### Templates and accounts
- 13 designs, including a Custom template with your own header color and logo
- Registration with 6-digit email verification
- Forgot password, change password and change name

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 8, React Router 8, Recharts 3, dnd-kit, plain CSS |
| Backend | NestJS 12, TypeScript 6 |
| Database | PostgreSQL (Neon) with Prisma 7 (`@prisma/adapter-pg`) |
| Auth | JWT + Passport, bcrypt |
| Email | Brevo |
| File storage | Cloudinary |
| Validation | class-validator, class-transformer, server-side form validation |
| Rate limiting | @nestjs/throttler |

## Project Structure

```text
.
├── backend/
│   ├── prisma/                 # schema and migrations
│   ├── prisma.config.ts
│   └── src/
│       ├── auth/               # register, login, verification, JWT, custom theme
│       ├── surveys/            # CRUD, responses, marking, deadlines, export
│       ├── public/             # no-login respondent endpoints
│       ├── uploads/            # Cloudinary service and file rules
│       ├── mail/               # Brevo email service
│       └── prisma/             # PrismaService
└── frontend/
    └── src/
        ├── App.jsx             # routes
        ├── api.js              # API client and token handling
        ├── components/         # layout, question card and input, charts
        ├── pages/              # one file per screen
        └── utils/              # visibility, deadlines, templates, data hooks
```

## Getting Started

### Requirements

- Node.js 24 (22.22.3+ also works)
- A PostgreSQL database ([Neon](https://neon.tech) works well)
- A [Cloudinary](https://cloudinary.com) account
- A [Brevo](https://www.brevo.com) account with a verified sender

### 1. Backend

```bash
cd backend
npm install
cp .env.example .env      # Windows: copy .env.example .env
```

Fill in `.env`:

```dotenv
DATABASE_URL="postgresql://USER:PASSWORD@HOST-pooler/neondb?sslmode=require"
DIRECT_URL="postgresql://USER:PASSWORD@HOST/neondb?sslmode=require"

JWT_SECRET="<long random string>"
JWT_EXPIRES_IN="7d"

FRONTEND_URL="http://localhost:5173"
PORT=4000

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

BREVO_API_KEY=
BREVO_SENDER_EMAIL=
BREVO_SENDER_NAME=
```

| Variable | Description |
|---|---|
| `DATABASE_URL` | Pooled connection (host contains `-pooler`), used at runtime |
| `DIRECT_URL` | Direct connection, used by Prisma migrations |
| `JWT_SECRET` | Signs tokens and hashes codes |
| `JWT_EXPIRES_IN` | Token lifetime |
| `FRONTEND_URL` | Allowed CORS origins, comma-separated |
| `PORT` | Server port (default `4000`) |
| `CLOUDINARY_*` | Cloud name, API key and secret |
| `BREVO_*` | API key and verified sender |

Generate a secret with:

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

> Remove `channel_binding=require` from Neon connection strings and keep only `sslmode=require`.

Create the tables and start the server:

```bash
npx prisma migrate dev
npm run start:dev
```

The API runs at `http://localhost:4000/api`.

### 2. Frontend

In a second terminal:

```bash
cd frontend
npm install
cp .env.example .env      # Windows: copy .env.example .env
npm run dev
```

Open <http://localhost:5173>.

| Variable | Description | Default |
|---|---|---|
| `VITE_API_URL` | Backend base URL, including `/api` | `http://localhost:4000/api` |

The value is read at build time, so rebuild after changing it.

### Scripts

| App | Command | Purpose |
|---|---|---|
| Backend | `npm run start:dev` | Start with file watching |
| Backend | `npm run build` | Compile |
| Backend | `npm start` | Run the compiled build |
| Backend | `npm run start:render` | Apply migrations, then start |
| Backend | `npm run prisma:generate` | Regenerate the Prisma client |
| Backend | `npm run prisma:migrate` | Create and apply a development migration |
| Frontend | `npm run dev` | Start the development server |
| Frontend | `npm run build` | Production build in `dist/` |
| Frontend | `npm run preview` | Serve the production build locally |

## Frontend Routes

| Path | Screen | Login |
|---|---|:---:|
| `/login`, `/register` | Sign in and sign up | No |
| `/verify-email`, `/forgot-password` | Verification and recovery | No |
| `/s/:slug` | Public survey form | No |
| `/q/:slug` | Public exam form | No |
| `/templates/:id/preview` | Template preview (saving Custom needs login) | No |
| `/` | Dashboard | Yes |
| `/surveys` | My surveys and exams | Yes |
| `/surveys/new`, `/surveys/:id/edit` | Builder | Yes |
| `/surveys/:id/responses` | Responses | Yes |
| `/analytics` | Analytics | Yes |
| `/templates` | Template gallery | Yes |
| `/settings` | Account settings | Yes |

## API Reference

All routes are prefixed with `/api`. Protected routes need `Authorization: Bearer <token>`.

### Health and auth

| Method | Route | Auth | Description |
|---|---|:---:|---|
| GET | `/health` | No | Status check (not rate limited) |
| POST | `/auth/register` | No | Create account and send code |
| POST | `/auth/verify-email` | No | Verify code, returns a token |
| POST | `/auth/resend-code` | No | Resend verification code |
| POST | `/auth/login` | No | Returns `{ token, user }` |
| POST | `/auth/forgot-password` | No | Send reset code |
| POST | `/auth/reset-password` | No | Reset password with code |
| GET | `/auth/me` | Yes | Current user |
| PATCH | `/auth/profile` | Yes | Update name |
| PATCH | `/auth/password` | Yes | Change password |
| GET, PATCH | `/auth/custom-theme` | Yes | Read or save custom theme |

### Surveys (creator, all protected)

| Method | Route | Description |
|---|---|---|
| POST | `/surveys` | Create a form |
| GET | `/surveys` | List forms (`?type=question` for exams) |
| GET | `/surveys/:id` | Get a form |
| PATCH | `/surveys/:id` | Update a form |
| DELETE | `/surveys/:id` | Delete a form and its responses |
| PATCH | `/surveys/:id/publish` | Publish, optionally with a `slug` |
| PATCH | `/surveys/:id/unpublish` | Stop accepting responses |
| POST | `/surveys/:id/duplicate` | Copy as a draft |
| GET | `/surveys/:id/responses` | List responses |
| GET | `/surveys/:id/analytics` | Per-question summary |
| GET | `/surveys/:id/responses/export` | CSV (`?sort=latest\|oldest\|high\|low`) |
| DELETE | `/surveys/:id/responses/:responseId` | Delete a response |
| PATCH | `/surveys/:id/responses/:responseId/marks` | Set marks |
| PATCH | `/surveys/:id/responses/:responseId/checked` | Mark as checked |

### Respondents and uploads

| Method | Route | Auth | Description |
|---|---|:---:|---|
| GET | `/public/surveys/:slug` | No | Published form, without answer key |
| POST | `/public/surveys/:slug/upload` | No | Upload a file answer |
| POST | `/public/surveys/:slug/submit` | No | Submit answers |
| POST | `/uploads/image` | Yes | Upload a question or logo image (field `file`) |

### Example question object

```json
{
  "id": "q1",
  "type": "mcq",
  "label": "Capital of Bangladesh?",
  "required": true,
  "options": ["Dhaka", "Chattogram", "Khulna"],
  "marks": 2,
  "answer": "Dhaka"
}
```

## Data Model

- **User:** account, verification and reset-code fields, optional `customTheme`
- **Survey:** `title`, `questions` (JSON), `isQuestion`, `marking`, `slug`, `isPublished`, `startAt`, `deadline`, `graceMinutes`, `lateDeductPct`
- **Response:** `answers` and `marks` (JSON), `submittedAt`, late-submission snapshot fields, `checked`

## Limits

| Limit | Value |
|---|---|
| Upload size | 5 MB per file |
| Question images | JPEG, PNG, WebP, GIF |
| Respondent files | Images, PDF, Word, Excel, plain text |
| Questions per form | 100 |
| Text / paragraph answer | 2,000 / 5,000 characters |
| Global rate limit | 60 requests per minute per IP |
| Submit / respondent upload | 10 / 15 per minute |

## Security

- Verification and reset codes are HMAC-hashed, expire in 10 minutes, allow 5 attempts and have a resend cooldown
- "Forgot password" and "resend code" never reveal whether an email is registered
- Per-route rate limits
- The answer key is never sent to respondents
- Every submission is validated on the server, and hidden conditional answers are dropped
- Only files uploaded to the app's own Cloudinary account are accepted as answers
- CSV export is protected against formula injection and uses a UTF-8 BOM so Bangla opens correctly in Excel

## Deployment

The setup is Neon (database), Render (backend) and Vercel (frontend).

1. **Neon:** create a project and copy the pooled and direct connection strings.
2. **GitHub:** push the code, including `backend/prisma/migrations/`.
3. **Render:** create a Web Service with these settings:
   - Root directory: `backend`
   - Build command: `npm install --include-dev && npx prisma generate && npm run build && npx prisma migrate deploy`
   - Start command: `npm start`
   - Health check path: `/api/health`
   - Environment: all backend variables, plus `NODE_VERSION=24`
4. **Vercel:** import the repository with these settings:
   - Root directory: `frontend`
   - Node.js version: 22.x or 24.x
   - Environment: `VITE_API_URL=https://<your-backend>/api`
5. Add the Vercel URL to `FRONTEND_URL` on Render and redeploy, so CORS allows it.

`vercel.json` rewrites all paths to `index.html`, so page refresh works.

## Notes

- **Shared rules:** `utils/logic.js`, `utils/deadline.js` and the score calculation mirror the server. Change both sides together.
- **Time:** deadlines are stored in UTC, and the public endpoint returns `serverNow` to correct a wrong device clock.
- **Prisma 7:** `.env` is loaded through `prisma.config.ts`. The client is generated into `src/generated/prisma` and is not committed.
- **Analytics limits:** survey trends use the 20 most recent surveys with responses, and exam analytics use the 15 most recent published or answered exams.
- **Cold start:** the first load on a free server can take about a minute.
- **Default logo:** replace `DEFAULT_LOGO` in `frontend/src/utils/templates.js`.
- **Browser support:** Chrome / Edge 111+, Firefox 114+, Safari 16.4+.

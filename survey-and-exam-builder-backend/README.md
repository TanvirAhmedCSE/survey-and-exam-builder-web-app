# Survey & Question Builder: Backend

REST API for a form builder that works in two modes: **Survey** (collect responses and see charts) and **Question** (quizzes and exams with answer keys, marks, deadlines and late penalties). Creators build forms, publish them on a public link, and review responses, analytics and marks. Respondents need no account.

## Tech Stack

| Area | Technology |
|---|---|
| Framework | NestJS 12 |
| Language | TypeScript 6 |
| Database | PostgreSQL (Neon) |
| ORM | Prisma 7 with the `@prisma/adapter-pg` driver adapter |
| Auth | JWT + Passport, bcrypt password hashing |
| Email | Brevo transactional email API |
| File storage | Cloudinary |
| Validation | class-validator, class-transformer, plus server-side form validation |
| Rate limiting | @nestjs/throttler |

## Features

**Form builder**
- 10 question types: `mcq`, `checkbox`, `dropdown`, `text`, `paragraph`, `rating`, `scale`, `date`, `time`, `file`.
- Conditional questions (show a question based on an earlier answer), up to 100 questions and 3 images per question.
- "Not a question" fields (Name, ID) that carry no marks and feed the merit list.
- Theme templates and a per-user custom theme (color and logo).
- Duplicate, publish, unpublish, and a custom link name (slug).

**Question mode (quiz / exam)**
- Marking modes: `manual` (creator marks), `reveal` (auto-marked, score shown to the respondent after submit), `hidden` (auto-marked, creator only).
- Start time, deadline, extra (grace) minutes, and a percentage deducted per late minute.
- Per-response marks, "checked" flag, and a final score after late deduction.
- The answer key is never sent to respondents.

**Responses**
- Server-side validation of every submission: required fields, option checks, ranges, date/time format, file URLs, conditional logic (hidden answers are dropped).
- Per-question analytics (option counts, rating averages and distribution).
- CSV export with marks, sortable by latest, oldest, highest or lowest (spreadsheet formula-injection protected, UTF-8 BOM so Bangla text opens correctly in Excel).

**Security**
- Email verification and password reset with HMAC-hashed 6-digit codes, 10-minute expiry, 5-attempt limit and resend cooldown.
- Responses to "forgot password" and "resend code" never reveal whether an email is registered.
- Per-route rate limits, and only files uploaded to your own Cloudinary account are accepted as image or file answers.

## Limits

| Limit | Value |
|---|---|
| Upload size | 5 MB per file |
| Question images | JPEG, PNG, WebP, GIF |
| Respondent files | images, PDF, Word, Excel, plain text |
| Questions per form | 100 |
| Text answer / paragraph answer | 2,000 / 5,000 characters |
| Extra minutes after deadline | 0 to 10 |
| Global rate limit | 60 requests / minute / IP |
| Submit / respondent upload | 10 / 15 per minute |

## Project Structure

```
.
├── prisma/
│   ├── schema.prisma          # User, Survey, Response
│   └── migrations/
├── prisma.config.ts           # Prisma CLI config (migration URL)
└── src/
    ├── main.ts                # bootstrap, CORS, global prefix /api
    ├── app.module.ts
    ├── health.controller.ts
    ├── auth/                  # register, login, verification, JWT, custom theme
    ├── surveys/               # CRUD, publish, responses, marks, analytics, export
    │   ├── questions.util.ts  # form and answer validation
    │   ├── marking.util.ts    # auto-marking and totals
    │   └── deadline.util.ts   # open / late / closed logic
    ├── public/                # no-login endpoints for respondents
    ├── uploads/               # Cloudinary upload service and file rules
    ├── mail/                  # Brevo email service
    ├── prisma/                # PrismaService (pg adapter)
    └── generated/prisma/      # generated client (git-ignored)
```

## Getting Started

### Requirements

- Node.js 24 (22.22.3+ also works)
- A PostgreSQL database (a free [Neon](https://neon.tech) project works well)
- A [Cloudinary](https://cloudinary.com) account for image and file uploads
- A [Brevo](https://www.brevo.com) account for sending emails

### 1. Install

```bash
npm install
```

This also runs `prisma generate` (via `postinstall`).

### 2. Configure environment

Copy `.env.example` to `.env` and fill it in:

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
| `DATABASE_URL` | Pooled connection (host contains `-pooler`). Used by the app at runtime. |
| `DIRECT_URL` | Direct connection (no `-pooler`). Used by Prisma migrations. |
| `JWT_SECRET` | Secret for signing tokens and hashing codes. Generate with `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`. |
| `JWT_EXPIRES_IN` | Token lifetime, e.g. `7d`. |
| `FRONTEND_URL` | Allowed CORS origin(s), comma-separated (add your deployed frontend URL too). |
| `CLOUDINARY_*` | Cloud name, API key and secret. |
| `BREVO_*` | Brevo API key and a verified sender. |
| `PORT` | Server port (default `4000`). |

> Remove `channel_binding=require` from Neon connection strings; keep only `sslmode=require`.

### 3. Create the database tables

```bash
npx prisma migrate dev --name init
```

### 4. Run

```bash
npm run start:dev      # development, watch mode
npm run build          # compile
npm start              # run the compiled build
```

The API is served at `http://localhost:4000/api`.

## Scripts

| Script | Purpose |
|---|---|
| `npm run start:dev` | Start with file watching |
| `npm run build` | Compile with the Nest CLI |
| `npm start` | Run `dist/main` |
| `npm run start:render` | Apply migrations, then run `dist/main` |
| `npm run prisma:generate` | Regenerate the Prisma client |
| `npm run prisma:migrate` | Create and apply a migration in development |

## API Reference

All routes are prefixed with `/api`. Routes marked `[Auth]` need `Authorization: Bearer <token>`.

### Health

| Method | Route | Description |
|---|---|---|
| GET | `/health` | Status check for uptime monitors (not rate limited) |

### Auth

| Method | Route | Description |
|---|---|---|
| POST | `/auth/register` | Create account and send a verification code |
| POST | `/auth/verify-email` | Verify with the 6-digit code, returns a token |
| POST | `/auth/resend-code` | Resend the verification code |
| POST | `/auth/login` | Log in, returns `{ token, user }` |
| POST | `/auth/forgot-password` | Send a password reset code |
| POST | `/auth/reset-password` | Reset the password with the code |
| GET | `/auth/me` `[Auth]` | Current user |
| PATCH | `/auth/profile` `[Auth]` | Update name |
| PATCH | `/auth/password` `[Auth]` | Change password |
| GET / PATCH | `/auth/custom-theme` `[Auth]` | Read or save the custom theme (`color`, `logo`) |

### Surveys (creator)

| Method | Route | Description |
|---|---|---|
| POST | `/surveys` `[Auth]` | Create a survey or question form |
| GET | `/surveys` `[Auth]` | List forms (`?type=question` for question mode) |
| GET | `/surveys/:id` `[Auth]` | Get one form with its questions |
| PATCH | `/surveys/:id` `[Auth]` | Update title, questions, theme, schedule, marking |
| DELETE | `/surveys/:id` `[Auth]` | Delete a form and its responses |
| PATCH | `/surveys/:id/publish` `[Auth]` | Publish, optionally with a custom `slug` |
| PATCH | `/surveys/:id/unpublish` `[Auth]` | Stop accepting responses |
| POST | `/surveys/:id/duplicate` `[Auth]` | Copy as an unpublished draft |
| GET | `/surveys/:id/responses` `[Auth]` | All responses |
| GET | `/surveys/:id/analytics` `[Auth]` | Per-question summary for charts |
| GET | `/surveys/:id/responses/export` `[Auth]` | CSV (`?sort=latest\|oldest\|high\|low`) |
| DELETE | `/surveys/:id/responses/:responseId` `[Auth]` | Delete a response |
| PATCH | `/surveys/:id/responses/:responseId/marks` `[Auth]` | Set marks for a response |
| PATCH | `/surveys/:id/responses/:responseId/checked` `[Auth]` | Mark a response as checked |

### Respondents (no login)

| Method | Route | Description |
|---|---|---|
| GET | `/public/surveys/:slug` | Form for a published link (no answer key) |
| POST | `/public/surveys/:slug/upload` | Upload a file for a "file" question |
| POST | `/public/surveys/:slug/submit` | Submit answers |

### Uploads

| Method | Route | Description |
|---|---|---|
| POST | `/uploads/image` `[Auth]` | Upload a question or logo image (field `file`) |

Example question object:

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

- **User:** account, verification and reset-code fields, optional `customTheme`.
- **Survey:** title, `questions` (JSON), `isQuestion`, `marking`, `slug`, `isPublished`, `startAt`, `deadline`, `graceMinutes`, `lateDeductPct`.
- **Response:** `answers` and `marks` (JSON), `submittedAt`, late-submission snapshot fields, `checked`.

## Deployment (Render + Neon + Vercel)

1. Create a Neon project and copy both connection strings (pooled and direct).
2. Push the repo to GitHub, **including `prisma/migrations/`**.
3. On Render, create a **Web Service** from the repo:
   - **Build command:** `npm install --include-dev && npx prisma generate && npm run build && npx prisma migrate deploy`
   - **Start command:** `npm start`
   - **Health check path:** `/api/health`
   - **Environment:** every variable from the table above, plus `NODE_VERSION=24`.
4. After the frontend is deployed on Vercel, add its URL to `FRONTEND_URL` and redeploy (needed for CORS).

## Notes

- Prisma 7 does not read `.env` by itself; `prisma.config.ts` loads it through `dotenv`.
- The Prisma client is generated into `src/generated/prisma` and is not committed. Run `npx prisma generate` after changing the schema.
- Deadlines are stored in UTC; the public endpoint also returns `serverNow` so the browser can correct a wrong device clock.

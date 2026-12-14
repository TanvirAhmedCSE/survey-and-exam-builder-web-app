<div align="center">

# Survey & Exam Builder: Frontend

**Build surveys and exams, share one public link, and see the results live.**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-8-CA4245?logo=reactrouter&logoColor=white)
![Node](https://img.shields.io/badge/Node-%3E%3D22.22-339933?logo=nodedotjs&logoColor=white)

</div>

This is the web frontend. It needs the Survey Builder backend API to run.
Respondents never need an account.

---

## Features

### Builder
- **10 question types:** short answer, paragraph, multiple choice, checkboxes, dropdown, star rating, linear scale, date, time and file upload
- Drag and drop to reorder questions (mouse, touch and keyboard)
- **Conditional logic:** show a question only when an earlier answer is, or is not, a given value
- Required questions, descriptions, and up to 3 images per question
- Optional start time, deadline and rules
- Custom public link name, publish / unpublish, and duplicate

### Exam mode
Switch between **Survey** and **Exam** from the sidebar.

- **Three marking modes**

  | Mode | What happens |
  |---|---|
  | Manual Marking | You give marks after checking each response |
  | Track Marks and Reveal | Marked automatically, respondents see their total |
  | Track Marks and Do Not Reveal | Marked automatically, only you see the marks |

- Extra time of 1 to 10 minutes after the deadline, with optional marks deduction per late minute
- Name and ID fields that are not counted as questions
- "Mark as Checked" locks the marks of a response
- Merit list, marks distribution and question-wise analysis with hard questions highlighted
- Star rating and linear scale are not available in exams

### Responses and analytics
- Dashboard with totals, trends and recent activity
- Per-question charts and a sortable response table
- CSV export

### Templates
- 13 designs: Business, Economics, Science, Math, Health, Education, Technology, Nature and Custom
- The Custom template takes your own header color and logo

### Account
- Register with a 6 digit email verification code
- Forgot password, change password and change name

---

## Tech stack

| Area | Library |
|---|---|
| UI | React 19 |
| Build tool | Vite 8 |
| Routing | React Router 8 (declarative mode) |
| Charts | Recharts 3 |
| Drag and drop | dnd-kit |
| Styling | Plain CSS, one file (`src/styles.css`) |

---

## Getting started

### Requirements
- Node.js **22.22.0** or newer
- The backend API running locally or deployed

### Install and run

```bash
npm install
cp .env.example .env      # Windows: copy .env.example .env
npm run dev
```

Open <http://localhost:5173>.

### Environment variable

| Name | Description | Default |
|---|---|---|
| `VITE_API_URL` | Backend base URL, including `/api` | `http://localhost:4000/api` |

The value is read at build time, so rebuild after changing it.

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Serve the production build locally |

---

## Project structure

```text
src/
├── main.jsx            # Entry point and providers
├── App.jsx             # Routes
├── api.js              # API client and token handling
├── auth.jsx            # Auth context
├── mode.jsx            # Survey / Exam mode context
├── styles.css          # All styles
├── components/         # Layout, question card and input, charts, icons
├── pages/              # One file per screen
└── utils/              # Visibility logic, deadlines, templates, data hooks
```

## Routes

| Path | Screen | Login needed |
|---|---|:---:|
| `/login`, `/register` | Sign in and sign up | No |
| `/verify-email`, `/forgot-password` | Account recovery and verification | No |
| `/s/:slug` | Public survey form | No |
| `/q/:slug` | Public exam form | No |
| `/templates/:id/preview` | Template preview | No (saving the Custom template needs login) |
| `/` | Dashboard | Yes |
| `/surveys` | My surveys / exams | Yes |
| `/surveys/new`, `/surveys/:id/edit` | Builder | Yes |
| `/surveys/:id/responses` | Responses | Yes |
| `/analytics` | Analytics | Yes |
| `/templates` | Template gallery | Yes |
| `/settings` | Account settings | Yes |

---

## Deployment (Vercel)

1. Import the repository into Vercel. It detects Vite automatically.
2. Set the Node.js version to **22.x** or **24.x**.
3. Add `VITE_API_URL` with your backend URL followed by `/api`.
4. Deploy. `vercel.json` already rewrites all paths to `index.html`, so page refresh works.

Make sure the backend allows requests from your frontend domain (CORS).

---

## Notes

- **Rules are shared with the backend.** `utils/logic.js` and `utils/deadline.js`, and the score calculation, mirror the server. Change both sides together.
- **Data limits:** survey trends use the 20 most recent surveys that have responses, and exam analytics use the 15 most recent published or answered exams.
- **First load on a free server** can take a minute while it wakes up.
- **Default logo:** replace the placeholder `DEFAULT_LOGO` in `utils/templates.js` with your own image link.
- **Browser support:** Chrome / Edge 111+, Firefox 114+, Safari 16.4+.

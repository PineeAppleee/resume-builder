# AI Resume Builder & Job Tracker

Full-stack web application for building resumes with optional LLM-assisted rewriting and tracking job applications on a Kanban board. Built with Next.js 16, React 19, TypeScript, MongoDB, and NextAuth.

## Features

### Resume Builder
- Multi-step form covering personal info, education, skills, projects, and experience.
- Live preview across multiple templates.
- AI writing suggestions via OpenRouter (`POST /api/ai/suggest`), with a local mock fallback when `OPENROUTER_API_KEY` is not configured.
- PDF export support.

### Job Tracker
- Drag-and-drop Kanban board (`@hello-pangea/dnd`) for managing application stages.

### Authentication
- NextAuth.js supporting Google, GitHub, and email/password credentials (hashed with `bcryptjs`).
- Protected `/dashboard` and `/tracker` routes via NextAuth middleware, with per-user ownership checks on resume and job API routes.

## Tech Stack

- **Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, Radix UI, Framer Motion
- **Backend:** Next.js Route Handlers
- **Database:** MongoDB (Mongoose)
- **Auth:** NextAuth.js v4
- **AI:** OpenRouter API (optional; falls back to mock output when no key is set)

## Getting Started

### Prerequisites
- Node.js 20+
- MongoDB connection string (Atlas or local)

### Setup

```bash
git clone https://github.com/PineeAppleee/resume-builder.git
cd resume-builder
npm install
```

Configure `.env.local` with `MONGODB_URI`, `NEXTAUTH_URL`, `NEXTAUTH_SECRET`, and optionally `OPENROUTER_API_KEY` (plus `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` or `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` if using OAuth), then start the dev server:

```bash
npm run dev
```

Open `http://localhost:3000`.

## License

MIT

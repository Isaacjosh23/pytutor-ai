# PyTutor AI

An interactive Python learning platform for secondary school students. Learners read a lesson, write and run real Python **in the browser**, take quizzes, and get help from an **AI tutor that guides them to the answer instead of giving it away**.

**Live demo:** [pytutor-ai-beta.vercel.app](https://pytutor-ai-beta.vercel.app)

---

## Why I built it

Beginners learn to code by writing code, but installing Python is often the first thing that stops them. PyTutor AI puts the lesson, a code editor, a Python runtime and a tutor side by side in one browser tab, with nothing to install.

## Features

- **Python runs in the browser**: code executes client-side with [Pyodide](https://pyodide.org) (Python compiled to WebAssembly), with stdout and errors shown in an output console.
- **VS Code-style editor**: built on Monaco, with syntax highlighting.
- **Socratic AI tutor**: Gemini 2.5 Flash is prompted to ask guiding questions and give hints rather than hand over full solutions.
- **Structured curriculum**: topics and lessons with a progress bar in the sidebar, and progress saved per user.
- **Quizzes**: multiple-choice questions and **coding questions graded automatically** by running the learner's code and comparing its output with the expected output. Includes results and a review screen.
- **Personal notes**: a notes tab for each lesson, saved to the learner's account.
- **Resizable workspace**: drag to resize the lesson, editor and chat panels.
- **Full authentication**: register, log in, forgot/reset password and protected routes.

## How it works

```
 ┌───────────────┬──────────────────────┬──────────────────┐
 │ Lesson panel  │ Code editor (Monaco) │ AI tutor chat    │
 │ lesson / notes│        │             │        │         │
 │ / quiz tabs   │        ▼             │        ▼         │
 │               │ Pyodide (WebAssembly)│ /api/chat →      │
 │               │ runs Python locally  │ Gemini 2.5 Flash │
 │               │        │             │ (Socratic prompt)│
 │               │        ▼             │                  │
 │               │ Output console       │                  │
 └───────────────┴──────────────────────┴──────────────────┘
          Progress and notes saved to Supabase per user
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Code execution | Pyodide (CPython on WebAssembly) |
| Editor | Monaco Editor (`@monaco-editor/react`) |
| AI | Google Gemini 2.5 Flash |
| State | Redux Toolkit (auth), React Context (curriculum, quiz, notes, chat) |
| Auth & database | Supabase |
| UI | Tailwind CSS v4, shadcn/ui (Radix), react-resizable-panels, react-markdown |
| Hosting | Vercel |

## Project structure

```
src/hooks/usePyodide.ts              # loads Pyodide once, runs code, captures stdout/stderr
src/components/editor/               # Monaco editor, run controls, output console
src/components/lesson/lesson-panel/  # lesson, notes and quiz tabs (MCQ + code questions)
src/components/chat/                 # AI tutor chat panel
src/app/api/chat/                    # Gemini endpoint with the tutoring system prompt
src/context/                         # curriculum, quiz, notes and chat state
src/lib/                             # lessons, topics, quiz data and output comparison
```

## Running it locally

```bash
git clone https://github.com/Isaacjosh23/pytutor-ai.git
cd pytutor-ai
npm install
```

Create a `.env.local` file:

```bash
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
GOOGLE_GENERATIVE_AI_API_KEY=
```

```bash
npm run dev   # http://localhost:3000
```

---

Built by **Ebhamen Joshua Isaac** · [GitHub](https://github.com/Isaacjosh23) · [LinkedIn](https://www.linkedin.com/in/joshua-ebhamen-4904aa344)

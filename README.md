# Ayeh Media Plus

A multimedia platform for reflection on the Holy Qur'an — featuring thematic commentary, connection with scholars, and Qur'anic competitions.

## Features

- **Qur'an & thematic commentary:** read the Mushaf with translation, *Tafsir al-Mizan* and *Nemooneh*, audio recitation by prominent reciters, and word-by-word analysis.
- **Community & reflection (Tadabbur):** posts, reflection notes, stories, and discussion around verses.
- **Live sessions (Live Streaming & WebRTC):** live exegesis sessions and answers to questions, with live chat.
- **Qur'anic AI assistant:** a smart guide for reflection, suggesting verses suited to the user's situation and concerns.
- **Competitions & campaigns:** join recitation contests and cast votes.
- **Study collections:** create and share custom categories of verses.

## Setup

1. Install dependencies with pnpm:
```bash
pnpm install
```

2. Create and sync the SQLite database:
```bash
pnpm exec prisma db push --schema=server/prisma/schema.prisma
```

3. Seed the initial data (admin user, scholars, selected verses, topics):
```bash
pnpm seed
```

## Running Locally

To run the frontend (port 5173) and backend (port 5000) together:

```bash
pnpm dev
```

- App URL in the browser: `http://localhost:5173`
- Default admin account:
  - Email: `admin@ayeh.media`
  - Password: `admin123`
- Default scholar account:
  - Email: `shomali@ayeh.media`
  - Password: `scholar123`

## Architecture & Rendering Patterns

- **Package Manager:** `pnpm` with an optimized hoisted layout.
- **Frontend:** Next.js 15 (App Router), React 19, Tailwind CSS, Radix UI, Lucide Icons, Socket.io-client.
  - **SSG (build-time static generation):** selected verses, topics list, Qur'an index.
  - **ISR (background incremental regeneration):** scholar pages (`revalidate: 1h`), collections (`revalidate: 30m`), verses (`revalidate: 1d`).
  - **SSR (dynamic server rendering):** homepage, community feed and live posts.
  - **CSR (client-side rendering):** live streaming & WebRTC, card studio, AI assistant, admin panel, authentication.
- **Backend:** Node.js, Express, Socket.io (WebRTC signaling & presence), Multer.
- **Database & ORM:** SQLite (`dev.db`) with Prisma ORM.
- **AI Integration:** support for OpenAI, Google Gemini, or a smart offline mode.

# Truth-Seeker — Faith Journey: Bible AI & Daily Devotional

A **Bible study app** with an AI Bible chat, daily devotionals, a journal and a community prayer wall.

## Features

- **Bible Chat** — ask questions and get compassionate, scripture-grounded answers (Gemini API)
- **Daily devotionals** — a fresh verse and reflection every day
- **Journal** — personal notes and reflections
- **Community Prayer Wall** — shared prayer requests
- **Dashboard** — daily verses, reading progress and quick access
- "Sage & Olive" aesthetic with smooth, app-like transitions

## Tech stack

- React 19 + Vite + TypeScript
- Tailwind CSS
- Firebase / Firestore (auth, journal, prayer wall) with strict security rules
- Google Gemini API (`@google/genai`) for the Bible chat
- React Router, `motion` for animations, `lucide-react` icons

## Run locally

**Prerequisites:** Node.js

```bash
npm install
```

Set your keys in `.env.local` (see `.env.example` — Gemini API key and Firebase config), then:

```bash
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## License

MIT — see [LICENSE](LICENSE).

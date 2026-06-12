# 🏏 GullyScore

**GullyScore** is a gully cricket scoring app built with React + Vite.

## Features

- Live match scoring with ball-by-ball tracking
- Team management (create, edit, delete teams & players)
- Full scorecard with batting & bowling stats
- Match history with search
- Tournament management with points table & NRR
- Dark / Light mode
- localStorage persistence

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later

### Install & Run

```bash
# Install dependencies
npm install

# Start the dev server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

## Project Structure

```
gullyscore/
├── index.html          # HTML entry point (loads fonts, sets meta)
├── vite.config.js      # Vite + React plugin config
├── package.json
└── src/
    ├── main.jsx        # React DOM root render
    └── App.jsx         # Full single-file app (all screens + styles)
```

## Tech Stack

- **React 18** — UI
- **Vite 5** — dev server & bundler
- **lucide-react** — icons
- **localStorage** — data persistence (no backend needed)

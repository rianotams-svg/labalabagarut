# Labalabagarut

A marketing site with an AI-powered product assistant. Built with TanStack Start and deployed on Netlify.

## Tech Stack

- **Framework:** TanStack Start (React 19, TanStack Router v1)
- **Build:** Vite 7
- **Styling:** Tailwind CSS 4
- **AI:** TanStack AI with multi-provider support (Anthropic, OpenAI, Gemini, Ollama)
- **Language:** TypeScript 5.7 (strict mode)
- **Deployment:** Netlify

## Getting Started

### Prerequisites

- Node.js v22+
- An AI provider API key (e.g. `ANTHROPIC_API_KEY`)

### Install dependencies

```bash
npm install
```

### Set environment variables

Create a `.env` file at the project root:

```env
ANTHROPIC_API_KEY=your_key_here
# or OPENAI_API_KEY, GEMINI_API_KEY, OLLAMA_BASE_URL
```

### Run locally

```bash
npm run dev
```

The app will be available at [http://localhost:3000](http://localhost:3000). When using Netlify features (functions, forms, etc.), use the Netlify CLI instead:

```bash
netlify dev
```

This starts a local server on port 8888 with full Netlify feature emulation.

### Build for production

```bash
npm run build
```

## Project Structure

```
src/
├── components/       # Shared UI components
├── data/             # Static data (product catalog)
├── lib/              # Hooks and AI tool definitions
├── routes/           # File-based routes (TanStack Router)
│   ├── __root.tsx    # Root layout
│   ├── index.tsx     # Home / marketing page
│   └── products/     # Product detail pages
├── store/            # Zustand global state
└── styles.css        # Global styles + Tailwind
```

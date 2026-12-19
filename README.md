# GARIB AI

**Your Intelligence. Your AI. Your Future.**

An AI chatbot website, founded by **Prantik Kushwaha**, built with a React frontend and a secure
Node/Express backend that proxies requests to Google's Gemini API — so the API key never touches
the browser.

## Project Structure

```
garib-ai/
├── client/          React (Vite) frontend
│   ├── src/
│   │   ├── pages/        Home, Chat, About, Features, Contact, Privacy, Terms
│   │   ├── components/   Navbar, Footer, Logo, ChatSidebar, ChatMessage
│   │   └── context/      Theme (dark/light) context
│   └── public/           robots.txt, sitemap.xml, favicon
└── server/          Node/Express backend
    ├── index.js          App entry, security middleware, rate limiting
    └── routes/chat.js     /api/chat → calls Gemini API securely
```

## 1. Get a Gemini API Key

Go to <https://aistudio.google.com/app/apikey> and create a free API key.

## 2. Set Up the Backend

```bash
cd server
npm install
cp .env.example .env
# open .env and paste your real GEMINI_API_KEY
npm run dev
```

The backend starts on `http://localhost:5000` and exposes:
- `GET /api/health` — health check
- `POST /api/chat` — chat endpoint, body: `{ "messages": [{ "role": "user", "content": "..." }] }`

## 3. Set Up the Frontend

In a second terminal:

```bash
cd client
npm install
npm run dev
```

Open `http://localhost:5173`. Vite proxies `/api/*` requests to the backend automatically in dev
(see `client/vite.config.js`).

## 4. Build for Production

```bash
cd client
npm run build
```

This outputs static files to `client/dist/`. Deploy:
- **Frontend**: any static host (Vercel, Netlify, Cloudflare Pages, S3+CloudFront, Nginx).
- **Backend**: any Node host (Render, Railway, Fly.io, a VPS with PM2, etc). Set the real
  `GEMINI_API_KEY` and `ALLOWED_ORIGINS` (your deployed frontend URL) as environment variables on
  that host — never commit `.env`.

Update `client/vite.config.js`'s proxy (dev only) and your production reverse proxy / hosting
config so that `/api/*` requests reach the deployed backend.

## 5. Before Going Live — Checklist

- [ ] Real `GEMINI_API_KEY` set as a server environment variable (never in frontend code)
- [ ] `ALLOWED_ORIGINS` on the backend restricted to your real domain(s)
- [ ] Update `https://your-domain.com` placeholders in `client/index.html`, `public/sitemap.xml`,
      and `public/robots.txt` to your real domain
- [ ] Wire the Contact page form to a real backend endpoint or email service (currently a local-only
      confirmation — see `client/src/pages/Contact.jsx`)
- [ ] Add a real Open Graph image at `client/public/og-image.png`
- [ ] Review rate limits in `server/index.js` for your expected traffic

## Features Implemented

- ChatGPT-style interface: sidebar with conversation history (persisted in `localStorage`), new
  chat, delete chat, user/AI bubbles, typing indicator, Enter-to-send, copy & regenerate response,
  clear conversation
- Markdown rendering with fenced, copyable code blocks
- Dark/light theme toggle (persisted)
- Hindi + English support (model system prompt instructs bilingual replies)
- Full marketing site: Home, Features, About, Contact, Privacy Policy, Terms and Conditions
- Founder section for Prantik Kushwaha
- SEO: per-page meta description/title, Open Graph/Twitter tags, `robots.txt`, `sitemap.xml`
- Security: Helmet headers, CORS allow-list, per-IP rate limiting on `/api/chat`, server-side-only
  API key, 30s request timeout, graceful error responses
- Responsive layout for mobile, tablet, and desktop

## Notes

This is a complete, runnable scaffold — not a static mockup. It requires Node.js and your own
Gemini API key to run the live AI responses (`npm install` could not be executed in the environment
that generated this project, so dependencies have not been pre-installed or tested end-to-end;
running `npm install` in both `client/` and `server/` is the first step on your machine).

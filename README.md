# Investment Tracker — Live Portfolio & Market Dashboard

Live demo: https://investment-tracker-next-app.vercel.app/dashboard  
Demo video: https://www.loom.com/share/6e04f3ca049c49228f9ea88526eea05f  
Contact: vishall.kandharee@gmail.com

One-line summary
A production-style Next.js + Supabase app that aggregates live market data and user portfolios into a real-time dashboard with authentication, persistent storage, and analytics.

Quick highlights
- Next.js (App Router) + TypeScript
- Supabase for auth & persistence
- Live market data integration and charts
- Deployed on Vercel (link above)

Screenshots & quick demo
(Images below are referenced from the main branch's assets so they'll render in this branch preview.)

![Dashboard (local/dev view)](https://raw.githubusercontent.com/VISHALLkandharee/Investment-Tracker-next-app/main/assets/Screenshot%20(318).png)

![Dashboard — homepage and summary metrics](https://raw.githubusercontent.com/VISHALLkandharee/Investment-Tracker-next-app/main/assets/Screenshot%20(319).png)

![Portfolio view — investments list and P/L](https://raw.githubusercontent.com/VISHALLkandharee/Investment-Tracker-next-app/main/assets/Screenshot%20(320).png)

Why this project matters (for employers)
- Demonstrates full-stack skills: frontend UX, server-side logic, and BaaS integration.
- Shows production thinking: deployment, environment configuration, and a UX-focused dashboard.
- Interview talking points: realtime updates, auth & session flows, persistence patterns, data normalization and rate-limiting.

Quick start (5–10 minutes)
1. Clone:
   git clone https://github.com/VISHALLkandharee/Investment-Tracker-next-app.git
   cd Investment-Tracker-next-app
2. Install & run:
   npm install
   cp .env.local.example .env.local   # or create .env.local with values below
   npm run dev
3. Open http://localhost:3000 or visit the live demo: https://investment-tracker-next-app.vercel.app/dashboard

Environment variables (examples)
```env
NEXT_PUBLIC_SUPABASE_URL=https://your-supabase-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key  # keep secret
NEXT_PUBLIC_MARKET_API_URL=https://market-api.example.com
NEXTAUTH_SECRET=your_nextauth_secret
```

Project structure (high level)
Investment-Tracker-next-app/
├── app/                  # Next.js App Router pages & layouts
├── components/           # UI and chart components
├── lib/                  # API clients & supabase helpers
├── public/ or assets/    # static images and screenshots
├── package.json
└── README.md

Implemented features (what to highlight in interviews / resume)
- Auth and session management (Supabase/NextAuth)
- Persistent portfolio storage and CRUD for portfolios & investments
- Live market price feed and portfolio valuation
- Portfolio analytics: total value, P&L, allocation breakdown
- Deployed on Vercel

Suggested README improvements (optional, I can add)
- Add a Vercel deploy badge at the top
- Add the Loom demo as an embedded link near the top for recruiter quick view
- Add a short "My role & impact" section with 3 resume-style bullets

Checklist (what to verify before merging)
- [ ] Images render correctly in README preview
- [ ] Demo link and Loom link open correctly
- [ ] Contact email correct
- [ ] No secrets in README

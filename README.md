# MEKONG English AI

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js%2015-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=black)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Live Demo:** https://mekong-english-aii.vercel.app/

## Overview

AI-powered English learning web platform tailored to local An Giang educational materials, built with TypeScript. Designed for secondary school learners, hospitality/tourism staff, and community learners, the platform turns everyday Mekong Delta contexts into guided, confidence-building speaking practice.

## Key Highlights

- **Localized Curriculum:** Lessons grounded in An Giang schools, floating markets, local cuisine, OCOP products, and regional landmarks (Tra Su, Sam Mountain, Chau Doc, Thoai Son).
- **Adaptive AI Scaffolding:** Three-tier speaking support (sentence frames -> keyword hints -> natural dialogue) that dynamically reduces assistance as learners progress.
- **Actionable Speaking Feedback:** Evaluates meaning, clarity, vocabulary, and grammar while surfacing 1–2 high-impact corrections per turn to prevent cognitive overload.
- **Offline-Resilient Study Flow:** Caches listening assets, visuals, and speaking recordings locally for school labs or unstable rural network connections.
- **Multi-Role Portals:** Dedicated views for learners (`/hoc`), school teachers (`/lop-hoc`), parents (`/phu-huynh`, with Decree 13/2023/ND-CP audio privacy controls), live speaking tutors (`/giang-vien`), and system admins (`/admin`).

## Tech Stack

- **Framework & Language:** Next.js 15 (App Router, React Server Components, Server Actions), React 19, TypeScript
- **Styling & UI:** Tailwind CSS, Lucide React
- **Database & Auth:** Prisma ORM (SQLite for local development, PostgreSQL-ready), JWT session cookies via `jose`, `bcryptjs`
- **Speech & AI:** Web Speech Recognition & Synthesis APIs, Google Gemini AI (`gemini-2.0-flash`) with deterministic offline fallback rules
- **Deployment:** Vercel-ready (`vercel.json`)

## Getting Started

### Prerequisites

- Node.js 18.18+ or 20.x
- `npm` or `pnpm`

### Local Development

```bash
# 1. Clone the repository
git clone https://github.com/ndkhanhit/mekong-english-ai.git
cd mekong-english-ai

# 2. Install dependencies
npm install

# 3. Configure environment variables
cp .env.example .env

# 4. Push Prisma schema and seed local sample data
npm run setup

# 5. Start the development server
npm run dev
```

Open `http://localhost:3000` in your browser.

### Available Scripts

```bash
npm run dev        # Start Next.js development server on port 3000
npm run typecheck  # Run TypeScript type checking (tsc --noEmit)
npm run lint       # Run Next.js ESLint checks
npm run build      # Build production bundle
npm start          # Start production server on port 3000
npm run db:push    # Push Prisma schema changes
npm run db:seed    # Seed database via prisma/seed.ts
npm run db:reset   # Reset database and re-seed sample data
```

---

Khánh Nguyễn | LinkedIn: https://www.linkedin.com/in/khanhnguyen-it/ | GitHub: https://github.com/ndkhanhit | Zalo/Phone: 0857 484 886

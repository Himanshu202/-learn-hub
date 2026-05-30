# LearnFlow - Next-Gen Learning Dashboard

A high-fidelity Student Dashboard prototype built with **Next.js App Router**, **Supabase**, **Tailwind CSS**, and **Framer Motion**. Features hardware-accelerated animations, zero layout shifts, and server-rendered data fetching.

## Architecture

### Server Components (RSC)
- **`app/page.tsx`** — Server Component that fetches course data directly from Supabase using `@supabase/ssr`. No client-side data fetching.
- **`app/layout.tsx`** — Root layout with dark mode configuration and semantic HTML structure.
- **`app/loading.tsx`** — Skeleton loader with subtle pulsing animation shown automatically by Next.js while Supabase data is being fetched.
- **`app/error.tsx`** — Error boundary for graceful error handling when database connection fails.

### Client Components
- **`app/components/Sidebar.tsx`** — Responsive navigation with Framer Motion `layoutId` animations for the active item highlight. Both desktop sidebar (`layoutId="activeNavDesktop"`) and mobile bottom nav (`layoutId="activeNavMobile"`) use shared layout animations that snap smoothly between items using spring physics.
- **`app/components/BentoGrid.tsx`** — Container with staggered entrance animations (`staggerChildren`). Each tile fades in while translating slightly upward on the Y-axis.
- **`app/components/HeroTile.tsx`** — Large greeting tile with daily learning streak indicator, gradient blobs, and grain texture.
- **`app/components/CourseTile.tsx`** — Dynamic course cards with hover scale effects, border glow, and grain texture. Icons are dynamically rendered from the `icon_name` database field using Lucide React.
- **`app/components/ActivityTile.tsx`** — Weekly activity contribution graph with spring-animated cells and tooltip interactions.
- **`app/components/ProgressBar.tsx`** — Animated progress bar that animates from 0% to the fetched progress value on initial load.
- **`app/components/GrainOverlay.tsx`** — Reusable SVG noise filter for subtle grain texture on cards.
- **`app/components/BentoSkeleton.tsx`** — Skeleton placeholders for loading states.

## Key Features

- **Zero Layout Shifts**: All animations use `transform` and `opacity` exclusively. No browser repaints or layout shifts on hover or entrance.
- **Spring Physics**: Every interactive animation uses Framer Motion spring physics (`type: "spring"`, `stiffness: 300`, `damping: 20`) for a natural, non-linear feel.
- **layoutId Animation**: Sidebar and mobile bottom navigation use `layoutId` so the active highlight physically snaps between items with spring physics. The bottom nav buttons are fully working for selecting items.
- **Semantic HTML**: Strictly uses `<nav>`, `<main>`, `<article>`, `<section>`. No div soup.
- **Responsive Design**:
  - **Desktop (>1024px)**: Full sidebar (240px) + 4-column Bento grid.
  - **Tablet (768px–1024px)**: Sidebar auto-collapses to icons only (64px) + 2-column Bento grid.
  - **Mobile (<768px)**: Sidebar becomes a bottom navigation bar + single-column vertical scrolling grid.
- **TypeScript**: Strict types for all Supabase data payloads via `types/index.ts`.

## Tech Stack

| Technology | Purpose |
|------------|---------|
| Next.js 14 (App Router) | Framework with Server Components |
| Supabase (@supabase/ssr) | PostgreSQL database + server-side auth |
| Tailwind CSS | Utility-first styling |
| Framer Motion | Hardware-accelerated animations |
| Lucide React | Icons |

## Setup Instructions

### 1. Clone & Install

```bash
git clone <your-repo-url>
cd learnhub-dashboard
npm install
```

### 2. Environment Variables

Copy `.env.example` to `.env.local` and fill in your Supabase credentials:

```bash
cp .env.example .env.local
```

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

### 3. Supabase Database Setup

1. Create a free project at [supabase.com](https://supabase.com).
2. Open the SQL Editor and run:

```sql
create table courses (
  id uuid default gen_random_uuid() primary key,
  title text not null,
  progress integer not null check (progress >= 0 and progress <= 100),
  icon_name text not null,
  created_at timestamp with time zone default now()
);

-- Seed data
insert into courses (title, progress, icon_name) values
  ('Advanced React Patterns', 75, 'Code2'),
  ('TypeScript Mastery', 45, 'FileType'),
  ('Node.js Fundamentals', 90, 'Server'),
  ('UI/UX Design Principles', 30, 'Palette');
```

3. Copy your Project URL and Anon Key from **Project Settings > API** into `.env.local`.

### 4. Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### 5. Deploy

Push to GitHub and deploy on [Vercel](https://vercel.com). Make sure to add the environment variables in Vercel's project settings.

## Project Structure

```
learnhub-dashboard/
├── app/
│   ├── components/
│   │   ├── Sidebar.tsx          # layoutId navigation (desktop + mobile)
│   │   ├── BentoGrid.tsx          # Staggered animations
│   │   ├── HeroTile.tsx           # Greeting + streak
│   │   ├── CourseTile.tsx         # Dynamic icon + progress
│   │   ├── ActivityTile.tsx       # Weekly activity chart
│   │   ├── ProgressBar.tsx        # Animated progress
│   │   ├── GrainOverlay.tsx      # Noise texture
│   │   └── BentoSkeleton.tsx      # Loading skeletons
│   ├── layout.tsx                 # Root layout
│   ├── page.tsx                   # Server Component (data fetch)
│   ├── loading.tsx                # Suspense fallback
│   ├── error.tsx                  # Error boundary
│   └── globals.css                # Tailwind + custom styles
├── lib/
│   └── supabase.ts                # Server client (@supabase/ssr)
├── types/
│   └── index.ts                   # TypeScript interfaces
├── .env.example                   # Required env vars
├── next.config.js
├── tailwind.config.ts
└── package.json
```

## Design Decisions

### Server/Client Split
All data fetching happens in `page.tsx` (Server Component). This eliminates client-side loading spinners, reduces JavaScript bundle size, and keeps Supabase credentials secure on the server. Only interactive UI pieces (sidebar, animations, hover states) are Client Components marked with `'use client'`.

### Animation Strategy
- **Entrance**: `staggerChildren` on the Bento grid container so tiles appear sequentially rather than all at once.
- **Hover**: `whileHover` with `scale` transform only — never changes layout properties like `width` or `margin`.
- **Navigation**: `layoutId` creates a shared layout animation where the active highlight physically moves between sidebar items and bottom nav items with spring physics. The bottom nav buttons are fully functional for selecting items.
- **Progress**: Bars animate via `motion.div` width from 0 to target, triggered after staggered entrance completes.

### Responsive Behavior
The sidebar uses a `sticky` positioning within the flex layout rather than `fixed`, eliminating the need for manual margin calculations. On tablet, a `useEffect` hook listens to `window.innerWidth` to auto-collapse the sidebar to icons-only. On mobile, the sidebar is completely hidden and replaced by a bottom navigation bar using the same `layoutId` animation system with working selection buttons.

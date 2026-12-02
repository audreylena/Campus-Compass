# Campus Compass

A mobile-first web app that helps University of North Texas students find their way around campus, organize their schedule, and spend less time figuring out how to navigate university life — and more time actually living it.

**Live demo:** [campus-compass-rho-liard.vercel.app](https://campus-compass-rho-liard.vercel.app/)

> **Project status:** In active development. Campus mapping, geolocation discovery, and PDF schedule parsing are built and deployed. A natural-language campus assistant is in progress. This README is careful to separate what's **built**, what's **in development**, and the **long-term vision** — nothing below is described as finished unless it actually runs in the codebase.

---

## Why I built this

I'm a Computer Engineering student at UNT, and Campus Compass started with a simple observation: universities aren't short on resources — students just can't easily find them.

Finding a classroom means opening a campus map. Checking your schedule means another platform. Discovering orgs, tutoring, research, or events means scanning emails, social media, and university sites, or just hearing about them secondhand. For new students, even figuring out where a building is or how long it takes to get there is frustrating.

The problem was never a lack of resources — it was that they're scattered across disconnected systems. I wanted one place that helps a student answer *"where am I, and how do I get where I need to go?"* — and, over time, something broader: a companion that understands the context of student life and helps you navigate both the physical campus and your academic experience.

I started narrow and practical — navigation and planning at UNT — because a real, working foundation matters more than a big unfinished vision.

---

## What's built today

### 🗺️ Interactive campus map
A full-screen Leaflet map covering **24 UNT locations across 7 categories** — academic buildings, dining, transportation, parking, study spaces, recreation, and health services. Supports real-time search, category filtering, and a detail sheet with hours plus a one-tap "Get Directions" deep link into Google Maps.

### 📍 "I'm Lost" — nearest-building discovery
Uses the browser Geolocation API to get the student's position, then ranks every campus location by distance with the **Haversine formula** and surfaces the three closest. Built specifically for new students who don't yet know building names or abbreviations.

### 📄 PDF schedule import
Students upload the weekly schedule PDF exported from myUNT. A server-side route extracts the text and a regex-based parser pulls out **course code, type, time, and room** for each class, turning a static PDF into a structured weekly planner — no manual retyping.

### 📅 Student planner
A color-coded weekly grid where classes can be added manually or populated from the PDF parser.

---

## In development

### 🤖 Campus assistant
A natural-language assistant built on an agent architecture rather than a plain chatbot: the model decides **which tools** to call (building search, schedule lookup), the application **executes those tools** against real campus data, and the model composes a grounded answer from the results. The goal is an assistant that admits when it doesn't have data instead of inventing campus facts. Tool-calling scaffolding exists in the codebase; the end-to-end loop is still being wired up.

---

## Long-term vision

Campus Compass began as a way to find your way around campus, but its larger purpose is to make university life easier to navigate, organize, and experience. Future directions I'm exploring:

- Context-aware help — knowing where your next class is, when to leave, and what's useful nearby in between.
- Discovery of events, organizations, and opportunities relevant to a student's interests.
- Real-time transit and campus data instead of manually curated information.
- Starting at UNT, learning from real student feedback, and exploring support for other universities.

These are goals, not shipped features.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     CLIENT (Browser)                          │
│  Next.js App Router · React 19 · TypeScript · Tailwind CSS 4  │
│                                                               │
│   Home          Map              Planner         Assistant    │
│   page.tsx      map/page.tsx     planner/page.tsx assistant/  │
│   (I'm Lost)    (Leaflet map)    (PDF upload)     (chat UI)    │
│      │              │                 │               │       │
│      │         Geolocation API   File upload          │       │
└──────┼──────────────┼─────────────────┼───────────────┼───────┘
       │              │                 │               │
       │ reads        │ reads           │ POST          │ POST
       ▼              ▼                 ▼               ▼
┌──────────────┐  ┌──────────┐  ┌──────────────────┐ ┌──────────────┐
│  lib/data.ts │  │ Leaflet  │  │ /api/parse-      │ │ /api/        │
│              │  │ + OSM    │  │   schedule       │ │  assistant   │
│ 24 buildings │  │ tiles    │  │  (Route Handler) │ │ (Route       │
│ 7 categories │  └──────────┘  │                  │ │  Handler)    │
│ Haversine    │                │  unpdf extract   │ │              │
│ distance     │                │  → lib/          │ │ lib/agent.ts │
└──────────────┘                │    parseSchedule │ │ (in dev)     │
                                │    (regex)       │ └──────────────┘
                                └──────────────────┘
```

### Tech stack

| Layer | Technology | Responsibility |
|-------|-----------|----------------|
| Framework | Next.js 16 (App Router, Turbopack) | Routing, server/client split, API route handlers |
| Language | TypeScript 5 | Type safety across UI, data, and parsing |
| UI | React 19 + Tailwind CSS 4 | Component rendering, sage-green design system |
| Icons | Lucide | Consistent iconography |
| Mapping | Leaflet.js + React-Leaflet + OpenStreetMap | Full-screen map, markers, user-location |
| Geolocation | Browser Geolocation API + Haversine (`lib/data.ts`) | "I'm Lost" nearest-building ranking |
| PDF parsing | `unpdf` + regex (`lib/parseSchedule.ts`), server-side | myUNT PDF → structured courses |
| AI assistant | Tool-calling agent loop (`lib/agent.ts`) — *in development* | Tool selection over campus data |
| Hosting | Vercel (auto-deploy on push to `main`) | CI/CD, edge delivery |

**Engineering decisions**
- **Separation of concerns** — React components stay presentational; data access and parsing live in `lib/`, and heavier work runs in typed Next.js API routes rather than in the browser.
- **Server-side parsing** — PDF processing happens in an API route, never client-side, keeping heavy work (and future secrets like an LLM key) off the client.
- **Deterministic logic where AI isn't needed** — distance ranking, search, and filtering are plain, testable functions; the model is reserved for language understanding, not for producing campus facts.
- **Reusable components** — the map, search bar, category filter, and detail sheet are prop-driven and composable.

---

## Project structure

```
app/
  page.tsx              Home dashboard
  map/page.tsx          Interactive map
  planner/page.tsx      Weekly planner + PDF import
  assistant/page.tsx    Campus assistant UI
  api/parse-schedule/   PDF parsing endpoint
components/             Map, search bar, filters, bottom sheet, navigation
lib/
  data.ts              Campus location data + Haversine helpers
  parseSchedule.ts     PDF-text → structured course parser
```

---

## Running locally

```bash
git clone https://github.com/audreylena/Campus-Compass.git
cd Campus-Compass
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The map, geolocation, PDF import, and planner run with no configuration.

---

## Honest limitations

- Campus location data is curated manually, not pulled from a live university API.
- The PDF parser infers day-of-week from how often a course appears in the export, which is a heuristic and not always correct for single-meeting classes.
- Planner data currently lives in session state and doesn't persist across reloads.
- The campus assistant is not yet functional end-to-end.

---

Built by Audrey Asu — a Computer Engineering student trying to make university life a little easier to navigate.

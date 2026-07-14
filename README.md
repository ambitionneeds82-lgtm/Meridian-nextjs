# Meridian — Flight Booking Web App

A production-quality flight booking frontend built with **Next.js (App Router)**, **TypeScript**,
and **Tailwind CSS v4**. Every page and flow described below is fully wired — there is no
placeholder or "implement later" screen.

Live design identity: a departure-board aesthetic (split-flap hero, monospace flight data,
navy/brass/sky-blue palette) instead of generic stock-photo travel-site styling.

## Tech stack

- Next.js 16 (App Router, file-based routing)
- TypeScript
- Tailwind CSS v4 (CSS-based `@theme` design tokens, class-based dark mode)
- Framer Motion (toasts, mobile menu, modals)
- lucide-react (icons)
- Context API for global state (no Redux needed at this scale)
- Mock REST-shaped API layer with simulated latency, error rate, and retry — see below

## Getting started

```bash
npm install
npm run dev       # http://localhost:3000
npm run build     # production build
npm run lint       # ESLint
```

No environment variables or backend are required — everything runs against the mock API layer
in `lib/api/`, persisted to `localStorage` / `sessionStorage` in the browser.

To try the full flow: **Register** an account (top right) → **search a flight** on the home
page → select a flight → fill passenger details → pick seats → pay with any method (validation
is real, no live payment processor is called) → see your confirmation → check **Dashboard →
My Bookings**.

## Folder structure

```
app/                     Next.js App Router pages (one folder per route)
  page.tsx                 Home
  flights/                 Search results (flights/page.tsx) + details (flights/[id]/page.tsx)
  login, register,
  forgot-password/         Auth pages
  book/                    Multi-step booking flow: passengers → seats → payment → confirmation
  dashboard/                Overview, bookings (My Bookings), profile — all protected routes
  contact, about, faq/     Static/marketing pages
  not-found.tsx            Custom 404
  layout.tsx               Root layout: fonts, providers, Navbar/Footer shell
  globals.css               Design tokens (colors, type scale), Tailwind v4 @theme config

components/               Reusable UI building blocks
  ui/                       Generic primitives: Button, Input, Dropdown, DatePicker,
                             AirportSelect, PassengerCounter, PriceRangeSlider, Modal,
                             Breadcrumb, Pagination
  Navbar, Footer, SearchForm, FlightCard, FilterSidebar, SeatMap, BookingCard,
  BookingProgress, SplitFlapBoard, AuthShell, DashboardShell

context/                  Context API providers (global state, no prop drilling)
  AuthContext.tsx           Current user, login/register/logout, session persistence
  BookingContext.tsx        In-progress booking draft carried across the multi-step flow
  ThemeContext.tsx          Light/dark mode toggle
  ToastContext.tsx          Toast notification queue

lib/
  types.ts                  Shared TypeScript types (Flight, Booking, User, etc.)
  utils.ts                  cn() class merging, currency/date formatters
  data/                     Mock datasets + deterministic flight/seat generators
    airports.ts, airlines.ts, flightGenerator.ts
  api/                      Mock REST-shaped service layer (see below)
    client.ts, auth.ts, flights.ts, bookings.ts

public/                   Static assets
```

## The mock API layer

`lib/api/client.ts` exports `simulateRequest()`, which wraps every mock endpoint with:
- realistic network latency (random delay per call)
- a configurable error rate, so loading/error/empty states are all real, reachable UI states
- `withRetry()` for exponential-backoff retry, used on flight search

`lib/api/flights.ts`, `auth.ts`, and `bookings.ts` expose functions shaped like a real REST
client (`searchFlights`, `login`, `createBooking`, `cancelBooking`, `getProfile`, …) so swapping
in a real backend later means replacing the function bodies, not the calling code.

Flights are generated deterministically: the same origin/destination/date/cabin always produces
the same fares and schedule (seeded PRNG in `flightGenerator.ts`), so prices don't flicker on
refresh, and search results are reproducible for demos and screenshots.

## Authentication

- Register/login issue a structurally valid mock JWT (`lib/api/auth.ts`) with header/payload/exp,
  decodable via `decodeMockJwt()` — the rest of the app treats it like a real bearer token.
- "Remember me" controls session lifetime (30 days vs. 4 hours), both persisted to `localStorage`.
- `/book/*` and `/dashboard/*` routes redirect unauthenticated visitors to `/login`, preserving
  a `redirect` query param back to where they were headed.
- Password strength meter and email/phone validation on the register form.

## Accessibility & performance notes

- Semantic landmarks (`header`, `nav`, `main`, `footer`), labelled form controls, `aria-live`
  toasts, `aria-expanded`/`aria-current` on interactive widgets, visible focus rings.
- Images are avoided in favor of CSS/SVG so there's nothing to lazy-load or optimize incorrectly;
  fonts are self-hosted via `@fontsource` (no external font-CDN request).
- Client components are scoped to interactive leaves; static pages (About, FAQ content, etc.)
  stay server-rendered where possible.

## What's next

This is the first of the four requested stacks. React (Vite), Angular, and a vanilla
HTML/CSS/JS version are the next milestones, reusing this design system and mock data layer.

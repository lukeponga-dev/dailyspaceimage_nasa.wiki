# Architecture

This page describes the internal architecture of the NASA Daily Space Image Viewer, including data flow, component responsibilities, caching strategy, and server/client boundaries.

---

## Overview

The application is built using the Next.js App Router and follows a server-first architecture. NASA APOD data is fetched on the server whenever possible to avoid exposing API keys and to ensure stable caching.

---

## Data Flow

1. User loads the page.
2. Server-side route handler (`app/api/apod.ts`) fetches APOD data from NASA.
3. Data is passed to React server components.
4. Client components handle UI interactions such as:
   - Opening the HD modal
   - Selecting dates
   - Triggering random image fetches
5. Cached responses reduce API calls and improve performance.

---

## Server Components

Server components handle:
- Fetching APOD data
- Caching responses
- Preparing props for client components

Key server-side files:
- `app/page.tsx`
- `app/api/apod.ts`
- `lib/fetchApod.ts`

---

## Client Components

Client components handle:
- User interactions
- Modal behavior
- Date selection
- Loading states

Key client-side files:
- `ApodHero.tsx`
- `ApodModal.tsx`
- `Gallery.tsx`
- `DatePicker.tsx`
- `Skeleton.tsx`

---

## Caching Strategy

The NASA APOD API is stable and updates once per day. The app uses:
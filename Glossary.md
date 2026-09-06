This page defines key terms used throughout the NASA Daily Space Image Viewer project. It provides clear explanations of technical concepts, API fields, UI terminology, and architectural vocabulary.

---

## APOD

Astronomy Picture of the Day.  
A daily astronomy image or video published by NASA since 1995.

---

## NASA APOD API

The official API used to retrieve APOD data.  
Provides fields such as `title`, `explanation`, `url`, `hdurl`, and `media_type`.

---

## HD Image

A high‑resolution version of the APOD image.  
Available only when NASA includes the `hdurl` field.

---

## Media Type

Indicates whether the APOD entry is an image or a video.

Values:
- `image`
- `video`

---

## Server Component

A Next.js component that runs on the server.  
Used for:
- Fetching APOD data  
- Caching responses  
- Preparing props for client components  

---

## Client Component

A React component that runs in the browser.  
Used for:
- Modal interactions  
- DatePicker input  
- Gallery click events  
- Loading states  

---

## Revalidation

Next.js caching mechanism that refreshes data after a set interval.  
The app uses:
`
revalidate: 86400
`
Which equals 24 hours.

---

## Skeleton Loader

A placeholder UI element shown while data is loading.  
Used to maintain layout stability and improve perceived performance.

---

## DatePicker

A client-side component that allows users to select historical APOD dates.  
Valid dates range from 1995‑06‑16 to today.

---

## Modal

A full-screen overlay used to display HD images.  
Supports:
- Progressive loading  
- Keyboard navigation  
- Fallbacks for missing HD images  

---

## Gallery

A grid of recent APOD entries.  
Displays thumbnails and supports click‑to‑view interactions.

---

## Fallback

A safe default used when NASA’s API returns missing or invalid fields.  
Examples:
- Using `url` when `hdurl` is missing  
- Displaying a message when APOD is a video  
- Showing skeletons during slow API responses  

---

## Rate Limit

A restriction imposed by NASA when too many API requests are made.  
The app avoids this through server-side caching.

---

## Environment Variable

A secure configuration value stored outside the codebase.  
The app uses:
- `NASA_API_KEY`

---

## Summary

This glossary defines the core terminology used throughout the project.  
It helps contributors and users understand the architecture, components, and API behavior more clearly.
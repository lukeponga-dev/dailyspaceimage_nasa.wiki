# Advanced Caching

This page explains the caching strategy used by the NASA Daily Space Image Viewer, including how Next.js revalidation works, how NASA APOD data is cached, and how the app remains fast and stable even when the NASA API is slow or unavailable.

---

## Overview

The NASA APOD API updates once per day.  
Because of this, the application uses a predictable caching strategy that:

- Reduces API calls
- Improves performance
- Prevents rate-limit errors
- Ensures stable production behavior
- Avoids exposing API keys client-side

Caching is handled entirely server-side using Next.js App Router features.

---

## Daily Revalidation

The APOD API only changes once every 24 hours.  
To match this, the app uses:
`
fetch(url, { next: { revalidate: 86400 } })
`

### Benefits
- Cached responses for 24 hours  
- Faster page loads  
- Fewer NASA API calls  
- Lower chance of rate limits  
- Stable behavior during NASA downtime  

---

## Server-Side Fetching

All APOD requests are made server-side:

- API key stays secure  
- Responses are cached automatically  
- Client components never directly call NASA  
- No duplicate requests from the browser  

This ensures consistent caching across all users.

---

## Static + Dynamic Rendering

The app uses a hybrid rendering model:

### Static Rendering
- The daily APOD is cached and reused
- Gallery thumbnails benefit from cached API responses

### Dynamic Rendering
- DatePicker requests fetch historical APODs
- Modal loads HD images dynamically
- Video APODs load embedded players dynamically

This balance keeps the app fast without sacrificing interactivity.

---

## Handling NASA API Downtime

If NASA’s API is offline:

- Cached data continues to serve users  
- Skeleton loaders remain stable  
- The UI shows a friendly fallback message  
- The app avoids crashing  

Cached responses act as a safety net.

---

## Avoiding Rate Limits

NASA’s API may rate-limit during heavy traffic.  
Caching prevents this by:

- Reducing repeated requests  
- Serving cached data to all users  
- Minimizing load during peak hours  

Even if thousands of users open the site, NASA receives only a few requests per day.

---

## Historical APOD Caching

Historical APODs fetched via DatePicker are also cached.

Example:
`
fetch(url, { next: { revalidate: 86400 } })
`

This means:
- Each historical date is cached for 24 hours  
- Repeated requests for the same date are fast  
- NASA API load is minimized  

---

## HD Image Caching

HD images (`hdurl`) are not cached by the app itself.  
They are served directly from NASA’s servers.

However:
- The modal loads them progressively  
- The browser caches them automatically  
- Reopening the modal is instant  

---

## Gallery Caching

The gallery uses cached APOD entries to avoid repeated NASA calls.

Benefits:
- Faster gallery load  
- Stable thumbnails  
- No API spikes  

---

## Summary

The advanced caching strategy ensures the app is:

- Fast  
- Stable  
- Predictable  
- API‑efficient  
- Safe for production  

Caching is one of the core reasons the NASA Daily Space Image Viewer performs reliably even when NASA’s API is slow or inconsistent.

The next page will cover design system and UI guidelines.
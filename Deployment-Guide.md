# Deployment Guide

This page explains how to deploy the NASA Daily Space Image Viewer, including environment configuration, build behavior, caching rules, and production considerations.

---

## Overview

The application is optimized for deployment on Vercel.  
It uses server-side data fetching, automatic caching, and environment variables to ensure stable and secure production behavior.

---

## Requirements

Before deploying, ensure you have:

- A NASA API key
- A Vercel account
- Environment variables configured
- The project connected to a GitHub repository

---

## Environment Variables

The application requires the following environment variable:

### `NASA_API_KEY`
Your NASA APOD API key.

Store this in Vercel:

1. Open your project in Vercel  
2. Go to **Settings → Environment Variables**  
3. Add:  
   - Name: `NASA_API_KEY`  
   - Value: your API key  
   - Environment: Production + Preview + Development

---

## Build Process

The project uses Next.js App Router.  
Vercel automatically handles:

- Server-side rendering
- Static optimization
- Image optimization
- Route handlers
- Caching and revalidation

No custom build steps are required.

---

## Caching Behavior

The APOD API updates once per day.  
The app uses Next.js revalidation:

`
fetch(url, { next: { revalidate: 86400 } })
`

This ensures:

- Cached responses for 24 hours  
- Reduced API calls  
- Faster page loads  
- Stable production behavior even if NASA’s API is slow

---

## Deployment Steps

### 1. Push your code to GitHub
Vercel will detect new commits automatically.

### 2. Import the repository into Vercel
Select your GitHub repo and create a new Vercel project.

### 3. Configure environment variables
Add `NASA_API_KEY`.

### 4. Trigger a deployment
Vercel will build and deploy automatically.

### 5. Verify production behavior
Check:

- APOD loads correctly  
- HD modal works  
- Date picker fetches historical APODs  
- Gallery loads recent entries  
- No API key leaks in client-side code  

---

## Production Considerations

### API Key Safety
The NASA API key is safe to use server-side.  
Never expose it in client components.

### Rate Limits
NASA’s API may rate-limit during heavy traffic.  
The caching strategy reduces this risk.

### Error Handling
Production handles:

- Invalid dates  
- Missing HD images  
- Video APODs  
- NASA downtime  
- Rate limits  

Fallbacks ensure the UI remains stable.

---

## Troubleshooting

### Build fails
Check:
- Environment variables  
- Node version (Vercel defaults are fine)  
- Missing dependencies  

### API returns errors
Verify:
- Correct API key  
- Valid date format  
- No future dates  

### Images not loading
Ensure:
- `url` and `hdurl` exist  
- Media type is `image`  
- Video APODs are handled separately  

---

## Summary

Deployment is straightforward with Vercel.  
The app uses server-side fetching, caching, and environment variables to ensure stable, secure, and fast production performance.

Additional pages will cover testing, error handling, and advanced caching.
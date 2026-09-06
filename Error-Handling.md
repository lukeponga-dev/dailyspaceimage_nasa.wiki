# Error Handling

This page documents how the NASA Daily Space Image Viewer handles errors from the NASA APOD API, invalid user input, missing media, and unexpected runtime conditions. The goal is to ensure the application remains stable and predictable even when external data is inconsistent.

---

## Overview

The NASA APOD API is generally reliable but can return:
- Invalid date errors
- Missing fields
- Rate limit errors
- Video entries without HD images
- Temporary downtime

The application includes structured error handling to manage these cases gracefully.

---

## Invalid Dates

The APOD API only supports dates starting from:
`
1995-06-16
`

The app validates dates in two places:

### Client-side (DatePicker)
- Prevents selecting dates before 1995-06-16
- Prevents selecting future dates
- Shows user-friendly error messages

### Server-side (fetchApod.ts)
- Rejects invalid dates
- Returns a normalized error response

---

## Missing HD Images

Some APOD entries do not include `hdurl`.

The modal handles this by:
- Falling back to `url`
- Displaying a message if HD is unavailable
- Avoiding broken image links

---

## Video APODs

When `media_type = "video"`:
- The hero component embeds the video player
- The modal is disabled
- The gallery uses a video thumbnail fallback

This prevents modal errors and broken HD links.

---

## NASA API Downtime

If NASA’s API is unreachable:
- The server returns a fallback error object
- The UI displays a friendly message
- Skeleton loaders remain visible to avoid layout shifts

This ensures the app does not crash.

---

## Rate Limits

NASA may return rate limit errors during heavy traffic.

The app mitigates this by:
- Using 24-hour caching
- Reducing repeated API calls
- Showing a clear error message when limits are exceeded

---

## Unexpected Response Shapes

NASA occasionally returns APOD entries missing fields such as:
- `explanation`
- `title`
- `hdurl`

The app normalizes these cases by:
- Providing fallback text
- Hiding UI elements that depend on missing fields
- Ensuring components do not crash

---

## Client-Side Errors

Client components include defensive checks for:
- Null or undefined props
- Missing media URLs
- Failed modal loads
- Invalid gallery entries

This prevents runtime exceptions.

---

## Server-Side Errors

Server components and route handlers:
- Wrap fetch calls in try/catch
- Normalize error responses
- Log failures during development
- Avoid exposing raw NASA error objects to the client

---

## Summary

The application is designed to remain stable even when NASA’s API returns inconsistent or invalid data.  
Error handling covers invalid dates, missing fields, video entries, rate limits, downtime, and unexpected response shapes.

The next page will cover testing strategies and validation workflows.
# API Reference

This page documents how the NASA Daily Space Image Viewer interacts with the NASA Astronomy Picture of the Day (APOD) API, including request structure, response fields, validation rules, and error handling.

---

## Overview

The application uses NASA’s APOD API to retrieve daily and historical astronomy images.  
All API calls are made server-side to avoid exposing the API key and to ensure stable caching.

---

Base URL

`
https://api.nasa.gov/planetary/apod
`

---

## Required Parameters

### `api_key`
Your NASA API key.  
Stored in environment variables and never exposed client-side.

### `date` (optional)
ISO date string (`YYYY-MM-DD`) for historical APOD entries.

### `hd` (optional)
Boolean flag (`true` or `false`) requesting the HD version of the image.

---

## Example Request

`
https://api.nasa.gov/planetary/apod?apikey=YOURKEY&date=2024-01-01&hd=true (api.nasa.gov in Bing)
`

---

## Response Fields

### `date`
The APOD date.

### `title`
Title of the astronomy image or video.

### `explanation`
NASA’s description of the APOD.

### `media_type`
Either:
- `image`
- `video`

### `url`
Standard-resolution image or video URL.

### `hdurl`
High-resolution image URL (only present for image APODs).

### `service_version`
API version identifier.

---

## Validation Rules

The APOD API enforces:

- Earliest valid date: `1995-06-16`
- Future dates are invalid
- Invalid dates return an error JSON
- `hdurl` may be missing for some entries

Your app mirrors these rules in the DatePicker and server-side validation.

---

## Error Responses

### Invalid Date
`
{
  "error": {
    "code": "INVALID_DATE",
    "message": "Date must be between Jun 16, 1995 and today."
  }
}
`

### Missing API Key
`
{
  "error": {
    "code": "APIKEYMISSING",
    "message": "No api_key was supplied."
  }
}
`

### Rate Limit
NASA may return:
`
{
  "error": {
    "code": "OVERRATELIMIT",
    "message": "You have exceeded your rate limit."
  }
}
`
---

## Server-Side Fetch Logic

The app uses a centralized utility:

`
lib/fetchApod.ts
`

Responsibilities:
- Build request URL
- Validate date
- Normalize NASA response
- Provide fallback values
- Apply caching

---

## Caching Strategy

The APOD API updates once per day.  
The app uses Next.js revalidation:

`
fetch(url, { next: { revalidate: 86400 } })
`

This ensures:
- Cached responses for 24 hours
- Reduced API calls
- Faster page loads

---

## Summary

This page provides a complete reference for how the application communicates with NASA’s APOD API.  
It supports daily, historical, and HD image requests with robust validation and error handling.

Additional pages will cover deployment, testing, and advanced caching.
`

---
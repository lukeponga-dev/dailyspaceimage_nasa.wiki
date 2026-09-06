# Testing

This page describes how to test the NASA Daily Space Image Viewer, including manual testing workflows, UI validation, API reliability checks, and recommended testing practices.

---

## Overview

The application does not require a complex automated test suite due to its simple architecture and reliance on a single external API.  
Testing focuses on:

- UI behavior  
- API response handling  
- Error states  
- Component stability  
- Date validation  
- Modal interactions  

---

## Manual Testing Workflow

### 1. Load the home page
Verify:
- APOD loads correctly
- Title, date, and explanation appear
- Skeleton loaders disappear once data is ready

### 2. Test the HD modal
Check:
- Modal opens
- HD image loads
- Download button works
- Modal closes via button and Escape key

### 3. Test video APODs
If the APOD is a video:
- Video player renders
- Modal is disabled
- No HD image errors occur

### 4. Test the DatePicker
Try:
- Valid dates
- Invalid dates (before 1995-06-16)
- Future dates
- Edge cases (leap years, month boundaries)

Expected behavior:
- Valid dates fetch correct APOD
- Invalid dates show friendly error messages

### 5. Test gallery behavior
Verify:
- Thumbnails load
- Clicking a thumbnail opens the correct APOD
- Skeletons appear during loading

---

## API Reliability Testing

### NASA API Online
Confirm:
- APOD loads normally
- HD image loads if available
- Explanation text is present

### NASA API Offline
Simulate by:
- Disconnecting network
- Using invalid API key

Expected behavior:
- Friendly error message
- No crashes
- Skeleton loaders remain stable

### Rate Limit Testing
Simulate by:
- Rapidly refreshing the page
- Using multiple date requests

Expected behavior:
- Clear rate limit message
- No broken UI

---

## Component Stability Testing

### ApodHero
- Handles missing fields
- Handles video entries
- Handles HD fallback

### ApodModal
- Handles missing `hdurl`
- Handles slow-loading images
- Handles Escape key

### Gallery
- Handles mixed media types
- Handles missing thumbnails
- Handles slow API responses

### DatePicker
- Rejects invalid dates
- Rejects future dates
- Displays clear validation messages

---

## Performance Testing

Check:
- Page load speed
- Image loading behavior
- Modal responsiveness
- Gallery rendering time

The caching strategy should ensure fast repeat loads.

---

## Deployment Testing

On Vercel:
- Confirm environment variables are correct
- Confirm server-side fetches work
- Confirm no API key leaks in client-side code
- Confirm production caching works (24-hour revalidation)

---

## Summary

Testing focuses on UI stability, API reliability, error handling, and predictable component behavior.  
The app should remain stable even when NASA’s API is slow, missing fields, or returning errors.

The next page will cover advanced caching strategies and optimization details.
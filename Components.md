# Components

This page documents all major components used in the NASA Daily Space Image Viewer.  
Each section explains the component’s purpose, responsibilities, props, and interaction patterns.

---

## Overview

The application uses a combination of server and client components.  
Server components handle data fetching and caching, while client components manage user interactions and dynamic UI behavior.

---

## ApodHero

### Purpose
Displays the daily APOD image along with title, date, and explanation.  
Acts as the main hero section of the application.

### Responsibilities
- Render the APOD image (standard resolution)
- Display metadata (title, date, explanation)
- Trigger the HD modal viewer
- Handle loading states via Skeleton components

### Notes
- Handles video APODs by embedding the video player
- Uses responsive Tailwind classes for layout

---

## ApodModal

### Purpose
Full-screen modal for viewing the HD version of the APOD image.

### Responsibilities
- Load HD image progressively
- Provide download button for HD image
- Support keyboard navigation (Escape to close)
- Blur-up loading for improved UX

### Notes
- Only rendered on client side
- Includes fallback if `hdurl` is missing

---

## Gallery

### Purpose
Displays a grid of recent APOD entries.

### Responsibilities
- Render multiple APOD thumbnails
- Provide responsive grid layout
- Handle loading states with Skeleton placeholders
- Allow users to click thumbnails to view details

### Notes
- Uses Tailwind grid utilities
- Supports mixed media types (image or video)

---

## DatePicker

### Purpose
Allows users to select a specific date to fetch a historical APOD.

### Responsibilities
- Validate date input
- Prevent dates before APOD launch (1995-06-16)
- Trigger fetch for selected date
- Provide user-friendly error messages

### Notes
- Client-side component
- Uses native HTML date input for simplicity

---

## Skeleton

### Purpose
Provides loading placeholders for hero and gallery components.

### Responsibilities
- Render animated gray blocks during data fetch
- Improve perceived performance
- Maintain layout stability while content loads

### Notes
- Tailwind-based skeleton styles
- Used across multiple components

---

## API Route Components

### `/app/api/apod.ts`
Server-side route handler for fetching APOD data.

### Responsibilities
- Validate query parameters
- Fetch APOD from NASA API
- Handle error cases
- Return normalized JSON response

---

## Shared Utilities

### `lib/fetchApod.ts`

### Purpose
Centralized APOD fetch logic used by server components.

### Responsibilities
- Build API request URL
- Apply caching options
- Normalize NASA API response
- Handle fallback cases

---

## Summary

This page outlines the core components that power the NASA Daily Space Image Viewer.  
Each component is designed to be modular, predictable, and easy to extend.

Additional pages will cover API reference, deployment, testing, and advanced caching.
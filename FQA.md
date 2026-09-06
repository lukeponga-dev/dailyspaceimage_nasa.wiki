# FAQ

This page answers common questions about the NASA Daily Space Image Viewer, covering usage, features, limitations, and troubleshooting topics.

---

## General Questions

### What is the NASA Daily Space Image Viewer?
A web application that displays NASA’s Astronomy Picture of the Day (APOD), including HD images, videos, explanations, and historical entries.

### Where does the data come from?
All data is fetched from NASA’s official APOD API.

### How often does the APOD update?
Once per day. NASA publishes a new APOD every 24 hours.

---

## Features

### Can I view HD images?
Yes. If NASA provides an `hdurl`, the modal displays the HD version.

### Can I browse older APODs?
Yes. Use the DatePicker to select any date back to 1995‑06‑16.

### Why do some APODs show a video instead of an image?
NASA occasionally publishes video entries. These are embedded directly in the hero section.

---

## Troubleshooting

### The APOD isn’t loading. What should I do?
Check:
- Internet connection  
- NASA API availability  
- Browser console for errors  

If NASA is down, cached data may still load.

### The HD image won’t load. Why?
Possible reasons:
- NASA didn’t provide an HD version  
- NASA’s servers are slow  
- Network issues  

The modal falls back to the standard image automatically.

### The DatePicker says my date is invalid.
Ensure:
- The date is not before 1995‑06‑16  
- The date is not in the future  
- The format is `YYYY-MM-DD`

### The gallery is empty.
Check:
- Browser console  
- Network stability  
- NASA API response shape  

---

## Technical Questions

### Does the app expose my NASA API key?
No. All API calls are made server-side.

### Why does the app load so quickly?
Because APOD responses are cached for 24 hours using Next.js revalidation.

### Why does the modal disable for videos?
Video APODs do not have HD images, so the modal is not applicable.

---

## Contribution Questions

### How can I report a bug?
Open a GitHub issue using the Bug Report template.

### How can I request a feature?
Use the Feature Request template.

### How can I contribute?
See the Contributing Guide page for full instructions.

---

## Security Questions

### How do I report a security issue?
Email privately:

`
hello@lukeponga.dev
`

Do not open public issues for security concerns.

---

## Summary

This FAQ covers the most common questions about using and understanding the NASA Daily Space Image Viewer. For deeper details, refer to the other wiki pages including architecture, components, deployment, and error handling.
# Changelog

This page documents notable updates, improvements, refactors, and fixes made to the NASA Daily Space Image Viewer. It provides a clear history of changes across versions and helps contributors understand how the project has evolved.

---

## Versioning Approach

The project uses simple semantic versioning:

- **MAJOR** – Breaking changes  
- **MINOR** – New features  
- **PATCH** – Bug fixes and small improvements  

Each entry includes a date and a summary of changes.

---

## v1.0.0 — Initial Release

**Date:** 2026-09-01

### Features
- Initial launch of NASA Daily Space Image Viewer  
- Daily APOD display  
- HD modal viewer  
- DatePicker for historical APODs  
- Gallery of recent entries  
- Skeleton loading states  
- Server-side APOD fetching  
- Basic error handling  
- Vercel deployment  

---

## v1.1.0 — UI Improvements

**Date:** 2026-09-03

### Changes
- Improved hero layout  
- Better spacing and typography  
- Updated modal transitions  
- Enhanced gallery responsiveness  

### Fixes
- Corrected modal close behavior  
- Fixed inconsistent thumbnail sizes  

---

## v1.2.0 — Error Handling Enhancements

**Date:** 2026-09-04

### Changes
- Added friendly error messages for invalid dates  
- Improved fallback behavior for missing HD images  
- Better handling of video APODs  

### Fixes
- Resolved crash when NASA API returns incomplete fields  

---

## v1.3.0 — Caching Optimization

**Date:** 2026-09-05

### Changes
- Implemented 24-hour revalidation  
- Reduced NASA API calls  
- Improved gallery caching  
- Faster modal HD image loading  

### Fixes
- Addressed slow initial load during NASA API downtime  

---

## v1.4.0 — Documentation Expansion

**Date:** 2026-09-06

### Changes
- Added full GitHub wiki  
- Added issue templates  
- Added pull request template  
- Added security and support documentation  

---

## Future Versions

Planned updates include:

- Automated testing suite  
- Accessibility improvements  
- Additional APOD browsing modes  
- Performance profiling  
- Optional dark/light theme toggle  

---

## Summary

The changelog provides a clear history of how the project has evolved over time.  
It helps contributors track progress, understand major updates, and anticipate future improvements.
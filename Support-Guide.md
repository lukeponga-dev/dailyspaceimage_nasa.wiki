# Support Guide

This page explains how users can get help with the NASA Daily Space Image Viewer. It outlines support channels, troubleshooting steps, and guidance for reporting issues or requesting new features.

---

## Overview

Support is available through GitHub issues, discussions, documentation, and direct contact for security-related concerns.  
This guide helps users find the right support path depending on their needs.

---

## When to Use GitHub Issues

Open an issue if you encounter:

- A reproducible bug  
- Incorrect APOD data  
- UI layout problems  
- Modal or gallery failures  
- DatePicker validation issues  
- Performance problems  

Use the **Bug Report** template to ensure all required details are included.

---

## When to Use Discussions

Start a discussion if you want to talk about:

- Ideas for new features  
- Improvements to UI or UX  
- Architectural questions  
- NASA API behavior  
- General project feedback  

Discussions are ideal for open-ended conversations.

---

## When to Request a Feature

Submit a feature request if you want:

- New APOD browsing modes  
- Additional UI components  
- Enhanced modal features  
- More gallery options  
- Accessibility improvements  
- Performance enhancements  

Use the **Feature Request** template for clarity.

---

## Troubleshooting Guide

### APOD Not Loading
Check:
- Internet connection  
- NASA API availability  
- Browser console for errors  
- Whether the APOD is a video (modal disabled)  

### HD Image Not Loading
Possible causes:
- `hdurl` missing  
- NASA server slow  
- Network issues  

The modal will fall back to the standard image if HD is unavailable.

### DatePicker Errors
Ensure:
- Date is not before 1995-06-16  
- Date is not in the future  
- Date is in `YYYY-MM-DD` format  

### Gallery Not Displaying
Check:
- API response shape  
- Browser console  
- Network stability  

---

## Security Issues

Do **not** open public issues for security concerns.

Instead, email:
`
developmentdesignsltd@gmail.com
`
Include:
- Description of the issue  
- Steps to reproduce  
- Potential impact  
- Suggested fix (optional)  

---

## Documentation

The wiki contains detailed information about:

- Architecture  
- Components  
- API usage  
- Deployment  
- Error handling  
- Testing  
- Caching  
- Design system  
- Changelog  
- Contribution guidelines  

Users should review documentation before opening issues.

---

## Support Limitations

Support does not cover:

- NASA API outages  
- Rate limit restrictions  
- Third-party browser extensions  
- Local network issues  
- Custom forks of the project  

---

## Summary

This Support Guide helps users find the right path for assistance, whether they need to report a bug, request a feature, start a discussion, or troubleshoot common issues.  
Security concerns should be reported privately, while general questions can be handled through GitHub discussions.


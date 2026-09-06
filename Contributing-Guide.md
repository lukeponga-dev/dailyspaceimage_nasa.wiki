# Contributing Guide

This page explains how contributors can participate in the development of the NASA Daily Space Image Viewer. It outlines contribution standards, workflow expectations, and best practices for submitting issues and pull requests.

---

## Overview

Contributions are welcome.  
This guide ensures that all contributions are consistent, high‑quality, and aligned with the project’s goals.

---

## Ways to Contribute

You can contribute by:

- Reporting bugs  
- Requesting new features  
- Improving documentation  
- Submitting pull requests  
- Enhancing UI or UX  
- Optimizing performance  
- Improving error handling  
- Adding new APOD browsing features  

---

## Before You Start

Please ensure you:

- Read the README  
- Review the wiki pages  
- Check existing issues  
- Check existing discussions  
- Understand the project architecture  

This prevents duplicate work and ensures your contribution fits the project direction.

---

## Development Setup

1. Clone the repository  
2. Install dependencies

```
npm install
```
3. Start development server

```
npm run dev
```

4. Ensure environment variables are configured  
- `NASA_API_KEY`

---

## Coding Standards

Follow these guidelines:

### General
- Write clear, readable code  
- Keep components small and focused  
- Avoid unnecessary complexity  
- Use descriptive variable names  

### React / Next.js
- Prefer server components when possible  
- Keep client components minimal  
- Use Tailwind for styling  
- Avoid inline styles unless necessary  

### API Handling
- Never expose API keys client‑side  
- Use centralized fetch utilities  
- Normalize NASA API responses  
- Handle missing fields gracefully  

---

## Submitting Issues

When opening an issue:

- Use the correct issue template  
- Provide clear reproduction steps  
- Include screenshots if relevant  
- Describe expected vs actual behavior  
- Add environment details  

This helps maintainers diagnose problems quickly.

---

## Submitting Pull Requests

Follow the pull request template.

### Requirements
- PR must be scoped and focused  
- Include a clear summary  
- Reference related issues  
- Include screenshots for UI changes  
- Pass linting and type checks  
- Avoid unrelated changes  

### Workflow
1. Fork the repository  
2. Create a feature branch  
3. Commit changes with clear messages  
4. Push the branch  
5. Open a pull request  

Maintainers will review and provide feedback.

---

## Code Review Expectations

Reviews focus on:

- Code clarity  
- Architectural consistency  
- UI/UX quality  
- Error handling  
- Performance impact  
- Maintainability  

Feedback is constructive and aimed at improving the project.

---

## Documentation Contributions

Documentation is as important as code.

You can contribute by:

- Improving wiki pages  
- Adding examples  
- Clarifying architecture  
- Updating outdated sections  
- Adding new guides  

---

## Community Standards

All contributors must follow the Code of Conduct.

Key principles:

- Be respectful  
- Provide constructive feedback  
- Avoid harassment or discrimination  
- Collaborate openly  

---

## Summary

This guide outlines how to contribute effectively to the NASA Daily Space Image Viewer.  
Following these standards ensures a smooth workflow and helps maintain a high‑quality codebase.

The next page will cover the Support Guide or any additional documentation you want to add.
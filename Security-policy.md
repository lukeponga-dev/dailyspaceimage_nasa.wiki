# Security Policy

This page outlines the security practices, reporting procedures, and expectations for contributors and users of the NASA Daily Space Image Viewer. It ensures the project remains safe, stable, and protected from vulnerabilities.

---

## Overview

Security is a core priority.  
This policy explains how security issues are handled, how to report vulnerabilities, and what standards contributors must follow.

---

## Supported Versions

The latest version of the project receives full security support.

Older versions may not receive patches unless the issue is severe or widely impactful.

---

## Reporting a Security Issue

Do **not** open public GitHub issues for security concerns.

Instead, report privately via email:
`
developmentdesignsltd@gmail.com 
`
Include:
- Description of the vulnerability  
- Steps to reproduce  
- Potential impact  
- Suggested fix (optional)  

You will receive acknowledgment within a reasonable timeframe.

---

## What to Report

Please report:
- API key exposure  
- Authentication bypasses  
- Data leaks  
- Broken access controls  
- Injection vulnerabilities  
- Malicious dependency behavior  
- Any issue that could compromise user safety  

---

## What Not to Report

The following are **not** considered security issues:
- NASA API downtime  
- Rate limit errors  
- Missing APOD fields  
- Browser extension conflicts  
- Local network issues  
- UI bugs without security impact  

---

## Handling Sensitive Data

The project follows strict rules:

### API Keys
- Never exposed client-side  
- Stored in environment variables  
- Only used server-side  

### User Data
The app does not store or process personal user data.

### External APIs
Only NASA’s public APOD API is used.

---

## Dependency Security

Dependencies are monitored for:
- Known vulnerabilities  
- Outdated packages  
- Unsafe transitive dependencies  

Updates are applied regularly to maintain security.

---

## Secure Development Practices

Contributors must follow:
- Clear, readable code  
- Avoiding unsafe patterns  
- Validating all external data  
- Avoiding client-side secrets  
- Using server-side fetches for protected operations  

---

## Vulnerability Disclosure

If a vulnerability is confirmed:
- A fix will be prepared  
- A patch release will be published  
- The changelog will be updated  
- Contributors will be credited (optional)  

---

## Summary

This Security Policy ensures the NASA Daily Space Image Viewer remains safe, stable, and protected.  
Security issues should be reported privately, and contributors must follow secure development practices to maintain project integrity.
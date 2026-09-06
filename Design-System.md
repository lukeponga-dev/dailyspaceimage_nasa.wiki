# Design System

This page describes the design principles, layout rules, typography, spacing, and UI patterns used in the NASA Daily Space Image Viewer. The goal is to maintain a consistent, clean, and predictable visual experience across all components.

---

## Overview

The design system is intentionally minimal and focused on clarity.  
It uses Tailwind CSS for styling and relies on simple, readable layouts that highlight NASA’s imagery.

Key principles:
- Minimal UI
- High contrast
- Predictable spacing
- Consistent typography
- Image-first layout

---

## Typography

The app uses a clean, modern sans-serif font.

### Headings
- Bold
- Clear hierarchy
- Used for titles, section headers, and modal headers

### Body Text
- Medium weight
- Comfortable line height
- Used for explanations, descriptions, and metadata

### Small Text
- Used for dates, labels, and secondary information

---

## Color Palette

The palette is intentionally simple:

### Background
- Neutral dark background for contrast
- Ensures images stand out

### Text
- High-contrast white or light gray
- Secondary text uses muted gray

### Accent
- Minimal accent colors
- Used sparingly for buttons or interactive elements

---

## Spacing

Spacing follows a predictable scale:

- Small spacing for tight UI elements
- Medium spacing for component separation
- Large spacing for hero sections and modal padding

Consistency ensures the layout feels stable and uncluttered.

---

## Layout Rules

### Hero Section
- Centered content
- Large image area
- Clear title and explanation
- Responsive scaling for mobile and desktop

### Gallery
- Grid layout
- Consistent thumbnail sizes
- Predictable spacing between items

### Modal
- Full-screen overlay
- Centered HD image
- Clear close button
- Progressive loading behavior

---

## Image Handling

Images are the core of the design system.

Rules:
- Always prioritize image visibility
- Avoid clutter around images
- Use skeleton loaders to maintain layout stability
- Use responsive scaling to avoid cropping

---

## Buttons and Interactions

Buttons follow simple rules:
- Clear text labels
- High contrast
- Minimal styling
- Predictable hover states

Interactions are designed to be intuitive:
- Modal opens on click
- Modal closes on Escape or close button
- DatePicker provides immediate feedback

---

## Accessibility

The design system includes:
- High contrast text
- Keyboard navigation support
- Clear focus states
- Descriptive alt text for images

Accessibility ensures the app is usable for all users.

---

## Summary

The design system emphasizes clarity, consistency, and simplicity.  
It supports an image-first experience that highlights NASA’s APOD content while maintaining a clean and predictable UI.

The next page will cover the changelog and version history.
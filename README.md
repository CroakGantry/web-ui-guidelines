# Web UI/UX Guidelines

Concise, actionable rules for building accessible, performant, and delightful web interfaces. Uses **MUST**, **SHOULD**, and **NEVER** to clearly communicate requirements.

## Overview

This repository contains comprehensive guidelines covering:

- **Interactions** – Keyboard support, touch targets, forms, navigation, feedback
- **Animation** – Motion preferences, performance, interruptibility
- **Layout** – Responsive design, safe areas, alignment
- **Content & Accessibility** – Semantic HTML, ARIA, typography, internationalization
- **Performance** – Re-renders, layout thrashing, images, virtualization
- **Dark Mode & Theming** – Color schemes, native controls
- **Hydration** – React/SSR input handling
- **Design** – Contrast, shadows, border radii

## Files

- [`AGENTS.md`](./AGENTS.md) – The main guidelines document
- [`.cursorrules`](./.cursorrules) – Cursor IDE integration for enforcing guidelines during development

## Usage

### As a Reference

Read through `AGENTS.md` to understand the requirements for building accessible, performant UIs.

### In Cursor IDE

The `.cursorrules` file automatically integrates with Cursor IDE, providing context-aware guidance when developing projects that follow these guidelines.

### In Your Project

Copy `AGENTS.md` to your project root to use as a reference for AI assistants and team members.

## Key Principles

### Accessibility First
- Full keyboard support per WAI-ARIA APG patterns
- Visible focus indicators on all interactive elements
- Semantic HTML before ARIA
- Color-blind friendly designs with redundant cues

### Performance Matters
- Minimize re-renders
- Batch layout reads/writes
- Virtualize large lists
- Explicit image dimensions to prevent CLS

### User Experience
- Deep-linkable state via URL
- Optimistic UI with rollback
- Confirm destructive actions
- No dead ends—always offer next steps

## License

MIT

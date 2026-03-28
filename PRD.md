# sayac-app — Product Requirements Document

## 1. Project Overview

- **Project Name:** sayac-app
- **Type:** UI / Single Page Application (SPA)
- **Core Functionality:** A simple counter application with increment, decrement, and reset capabilities. Displays the counter value prominently in the center of the screen.
- **Target Users:** General users who need a quick counter tool for counting items, activities, or any numerical tracking.
- **Target Platform:** Web (responsive, desktop-first)

---

## 2. Goals

- Provide an intuitive, visually clean counter that can be incremented, decremented, and reset.
- Deliver a satisfying tactile feel through button interactions and visual feedback.
- Maintain simplicity — no accounts, no backend, no data persistence beyond session.

---

## 3. Target Platform

| Attribute | Value |
|-----------|-------|
| Platform | Web |
| Device Type | Desktop, Mobile, Tablet |
| Browser Support | Modern browsers (Chrome, Firefox, Safari, Edge — last 2 versions) |
| PWA | No |

---

## 4. Functional Requirements

### 4.1 Core Features

| # | Feature | Description |
|---|---------|-------------|
| 1 | **Increment** | Increase counter by 1 per button press |
| 2 | **Decrement** | Decrease counter by 1 per button press (can go negative) |
| 3 | **Reset** | Set counter back to 0 |
| 4 | **Counter Display** | Show current counter value in large, centered text |

### 4.2 User Interactions

- **Increment button:** Tap/click to +1
- **Decrement button:** Tap/click to -1
- **Reset button:** Tap/click to set counter to 0
- **Keyboard shortcuts:** `+` or `ArrowUp` for increment, `-` or `ArrowDown` for decrement, `R` for reset

### 4.3 State Management

- Counter value stored in React state (useState)
- No persistence — refresh resets to 0
- No upper/lower bound

### 4.4 Edge Cases

- Counter can go negative
- Counter has no upper limit (JavaScript number safe range)
- Rapid clicking should not cause lag or missed counts

---

## 5. Technical Requirements

### 5.1 Stack

| Layer | Technology |
|-------|------------|
| Framework | React 18+ with Vite |
| Language | TypeScript |
| Styling | CSS Modules or plain CSS (no Tailwind) |
| State | React useState |
| Build | Vite |

### 5.2 Project Structure

```
sayac-app/
├── index.html
├── package.json
├── vite.config.ts
├── tsconfig.json
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   ├── App.css
│   ├── index.css
│   └── vite-env.d.ts
├── public/
└── SPEC.md (this document)
```

### 5.3 No Backend

This is a pure frontend application. No database, no API calls, no authentication.

---

## 6. UI/UX Requirements

### 6.1 Visual Design

| Property | Value |
|----------|-------|
| Theme | Dark mode |
| Primary Color | Dark purple (#6B21A8 / purple-800 range) |
| Background | Deep dark (#0F0A1A or similar) |
| Text Color | White / light lavender |
| Button Shape | Rounded (border-radius: 12px) |
| Font | System sans-serif stack, large display for counter |

### 6.2 Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| `bg-primary` | #0F0A1A | Page background |
| `bg-card` | #1A1030 | Container/card background |
| `accent` | #7C3AED | Buttons, highlights |
| `accent-hover` | #6D28D9 | Button hover |
| `accent-active` | #5B21B6 | Button active/pressed |
| `text-primary` | #F5F3FF | Main counter text |
| `text-secondary` | #C4B5FD | Secondary text, labels |
| `danger` | #EF4444 | Reset button |

### 6.3 Layout

- Single page, vertically centered content
- Counter value: extra-large font (4rem+), centered
- Buttons row below counter: 3 buttons (Decrement, Reset, Increment)
- Minimal padding, focused design

### 6.4 Animations & Feedback

- Button press: subtle scale animation (transform: scale(0.95))
- Counter change: brief color flash or number pop animation
- Reset: subtle shake or pulse animation on counter

---

## 7. Non-Functional Requirements

| Property | Target |
|----------|--------|
| Initial Load | < 1s on 3G |
| Bundle Size | < 100KB gzipped |
| Accessibility | Keyboard navigable, aria-labels on buttons |
| Responsive | Works on 320px+ width |

---

## 8. Architecture Decisions

**DECISION:** Plain React with Vite, no additional state management
**ALTERNATIVES_CONSIDERED:** Zustand, Jotai, Redux Toolkit
**RATIONALE:** Counter state is a single integer. useState is sufficient and adds zero overhead.
**TRADE_OFFS:** No global state persistence, but requirements do not call for it.

**DECISION:** CSS Modules for styling
**ALTERNATIVES_CONSIDERED:** Tailwind CSS, styled-components, CSS-in-JS
**RATIONALE:** Simple project — plain CSS or CSS Modules avoids build complexity.
**TRADE_OFFS:** Less utility-first speed, but appropriate for a small app.

---

## 9. Screen Designs

### 9.1 Main Counter View

The only screen. Layout from top to bottom:

1. **App title** — "Sayaç" (small, top of page)
2. **Counter display** — Large centered number
3. **Button row** — Decrement (−), Reset (↺), Increment (+)

### 9.2 Empty State

Not applicable — counter always shows a value (starts at 0).

### 9.3 Error State

Not applicable — no network calls or complex operations that can fail.

---

## 10. Acceptance Criteria

- [ ] Counter starts at 0
- [ ] Increment button increases count by 1
- [ ] Decrement button decreases count by 1
- [ ] Reset button sets count to 0
- [ ] Counter can go negative
- [ ] Keyboard shortcuts work (+/-/R keys)
- [ ] Dark purple theme applied
- [ ] Responsive layout works on mobile
- [ ] No console errors
- [ ] Builds with `npm run build` without errors

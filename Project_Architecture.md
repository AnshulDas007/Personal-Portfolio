# Project Architecture Document

## Project: Personal Portfolio Website

**Author**: Anshul Das  
**Version**: 1.0  
**Last Updated**: April 2026

---

## 1. Architecture Overview

This portfolio follows a **Static Single-Page Application (SPA)** architecture. It is entirely client-side with no backend, database, or build pipeline. All content is embedded directly in one HTML file, styled with one CSS file, and enhanced with inline vanilla JavaScript.

```
┌─────────────────────────────────────────────────┐
│                   Browser                        │
├─────────────────────────────────────────────────┤
│  Personal_Portfolio.html                         │
│  ┌─────────────┬──────────────┬───────────────┐ │
│  │  Structure   │   Styling    │  Behavior      │ │
│  │  (HTML5)     │  (CSS3)      │  (Vanilla JS)  │ │
│  └──────┬──────┴──────┬───────┴───────┬───────┘ │
│         │             │               │          │
│  Semantic     Design System   IntersectionObserver│
│  Sections     CSS Variables   Mobile Menu Toggle  │
│  SEO Tags     Responsive BPs  Scroll Navbar      │
├─────────────────────────────────────────────────┤
│              External CDN Resources              │
│  ┌──────────────────┐  ┌──────────────────────┐ │
│  │  Google Fonts     │  │  Font Awesome 6.4    │ │
│  │  (Inter)          │  │  (Icons)             │ │
│  └──────────────────┘  └──────────────────────┘ │
└─────────────────────────────────────────────────┘
```

## 2. File Architecture

```
Personal Portfolio/
│
├── Personal_Portfolio.html     # Entry point: markup + inline JS
│   ├── <head>                  # Meta, fonts, icons, CSS link
│   ├── <nav>                   # Fixed navigation bar
│   ├── <section#hero>          # Hero with profile photo
│   ├── <section#about>         # Bio, stats, skills, education
│   ├── <div.experience-bg>     # Experience with alt background
│   │   └── <section#experience># Timeline cards
│   ├── <section#projects>      # 6 project cards in grid
│   ├── <div.case-study-bg>     # Case study with alt background
│   │   └── <section#case-study># Problem/Solution/Features/Design
│   ├── <section#contact>       # Contact info and social links
│   ├── <footer>                # Attribution
│   └── <script>                # Inline JS (animations, menu, scroll)
│
├── design.CSS                  # Complete stylesheet
│   ├── :root                   # CSS Custom Properties (design tokens)
│   ├── Reset & Base            # Box-sizing, typography, links
│   ├── Navbar                  # Fixed nav with glassmorphism
│   ├── Hero                    # Full-viewport intro section
│   ├── Sections (common)       # Shared section patterns
│   ├── About                   # Grid, stats, skills, education
│   ├── Experience              # Timeline card layout
│   ├── Projects                # Auto-fit card grid
│   ├── Case Study              # 2x2 grid blocks
│   ├── Contact                 # Centered contact layout
│   ├── Footer                  # Minimal footer
│   ├── Animations              # Reveal, float, pulse keyframes
│   ├── @media (max: 900px)     # Tablet breakpoint
│   ├── @media (max: 600px)     # Mobile breakpoint
│   └── Scrollbar               # Custom scrollbar styling
│
└── Profile_photo.png           # Profile image (gitignored)
```

## 3. Design System Architecture

The CSS follows a **token-based design system** using CSS Custom Properties defined in `:root`. This ensures consistency and makes theming changes trivial.

### 3.1 Design Tokens

```
:root
├── Colors
│   ├── --bg-primary:     #0a0a0f       (page background)
│   ├── --bg-secondary:   #111118       (alt section bg)
│   ├── --accent:         #e8651a       (orange highlights)
│   ├── --accent-dim:     rgba(...)     (subtle accent bg)
│   ├── --accent-glow:    rgba(...)     (glow effects)
│   ├── --text-primary:   #e8e8ec       (headings)
│   ├── --text-secondary: #9494a0       (descriptions)
│   └── --text-muted:     #5e5e6e       (subtle text)
│
├── Typography
│   ├── --font-main:      Inter         (primary font)
│   ├── --fs-hero:        clamp(2.8-4.5rem)
│   ├── --fs-h2:          clamp(1.8-2.5rem)
│   ├── --fs-body:        1rem
│   └── --fs-small:       0.875rem
│
├── Spacing
│   ├── --section-padding: clamp(60-120px) clamp(20-100px)
│   ├── --gap-sm/md/lg/xl: 12-60px
│   └── --card-padding:   28px
│
└── Effects
    ├── --radius-sm/md/lg: 8-20px
    ├── --shadow-card:     0 4px 30px
    ├── --shadow-glow:     0 0 40px (accent)
    └── --transition-*:    0.2s / 0.4s cubic-bezier
```

### 3.2 Component Hierarchy

```
Navbar
├── Logo (accent first letter)
├── Nav Links × 5
├── Nav CTA Button
└── Hamburger Menu Toggle (mobile only)

Hero
├── Hero Content (flex: text | image)
│   ├── Hero Text
│   │   ├── Status Label (pill badge)
│   │   ├── Title (h1 with accent span)
│   │   ├── Subtitle
│   │   ├── Description
│   │   └── CTA Buttons × 2
│   └── Hero Image
│       ├── Circle Backdrop (absolute, behind)
│       └── Image Wrapper (circular, overflow hidden)

Section (reusable pattern)
├── Section Header
│   ├── Section Label (uppercase, accent)
│   ├── Section Title (h2)
│   └── Section Divider (accent underline)
└── Section Content (varies)

Project Card × 6
├── Project Icon (accent bg square)
├── Project Title (h3)
├── Project Subtitle (uppercase, accent)
├── Project Description (paragraph)
└── Project Tags (flex wrap pills)
```

## 4. JavaScript Architecture

All JavaScript is inline (no external files, no modules). It handles 3 behaviors:

### 4.1 Scroll-Triggered Animations
```
IntersectionObserver
├── Target: all .reveal elements
├── Threshold: 0.1
├── Root Margin: -40px bottom
└── Action: add .revealed class → triggers CSS transition
```

### 4.2 Mobile Menu
```
Menu Toggle (click)
├── Toggle .active class on .nav-links
└── Close on any nav link click
```

### 4.3 Navbar Scroll Effect
```
Window scroll event
├── scrollY > 50: reduce padding (12px)
└── scrollY ≤ 50: normal padding (18px)
```

## 5. Responsive Breakpoints

| Breakpoint | Target | Key Changes |
|-----------|--------|-------------|
| > 900px | Desktop | Full multi-column layouts, 320px hero image |
| 600-900px | Tablet | Single-column about, 260px hero image |
| < 600px | Mobile | Hamburger menu, stacked hero, 200px hero image |

### Layout Changes by Breakpoint:

```
Desktop (>900px)          Tablet (600-900px)       Mobile (<600px)
┌─────┬─────┐            ┌──────────┐             ┌──────────┐
│Text │Image│            │   Text   │             │  Image   │
│     │     │  Hero      │  Image   │             │   Text   │
└─────┴─────┘            └──────────┘             └──────────┘

┌──┬──┬──┐               ┌──────────┐             ┌──────────┐
│  │  │  │               │          │             │          │
│  │  │  │  Projects     │    ×1    │             │    ×1    │
└──┴──┴──┘               └──────────┘             └──────────┘
```

## 6. Performance Considerations

| Aspect | Decision | Rationale |
|--------|----------|-----------|
| Framework | None (vanilla) | Zero JS bundle, instant load |
| CSS Approach | Single file, no preprocessor | Simple, no build step |
| External Deps | CDN only (Fonts, Icons) | Browser caching, global CDN |
| Animations | CSS transforms + opacity | GPU-accelerated, smooth |
| Images | Single PNG (profile photo) | Minimal asset footprint |
| Fonts | `display=swap` | No FOIT (Flash of Invisible Text) |

## 7. Deployment Architecture

```
┌─────────────┐     ┌─────────────────┐     ┌───────────┐
│   GitHub     │────→│  GitHub Pages    │────→│  Browser  │
│   Repo       │     │  (Static Host)   │     │  (Client) │
└─────────────┘     └─────────────────┘     └───────────┘
        │
        │  CDN (cached)
        ▼
┌─────────────────────────────────────┐
│  fonts.googleapis.com  (Inter)      │
│  cdnjs.cloudflare.com  (FA Icons)   │
└─────────────────────────────────────┘
```

No CI/CD pipeline needed. Push to `main` branch and GitHub Pages serves the files directly.

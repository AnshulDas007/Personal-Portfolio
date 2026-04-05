# Project Requirements Document

## Project: Personal Portfolio Website

**Author**: Anshul Das  
**Version**: 1.0  
**Last Updated**: April 2026

---

## 1. Project Overview

Build a professional, single-page portfolio website to showcase data analytics, machine learning, and full-stack development skills for job applications and professional networking.

## 2. Objectives

- Present a professional online presence for recruiters and potential employers
- Showcase technical projects with clear descriptions and technology stacks
- Provide easy access to contact information and social profiles
- Ensure the site is responsive, fast-loading, and visually impressive

## 3. Functional Requirements

### 3.1 Navigation
- Fixed top navigation bar with links to all sections
- Smooth scroll behavior on anchor link clicks
- Mobile hamburger menu with full-screen overlay for screens < 600px
- Navigation bar shrinks on scroll for better content visibility

### 3.2 Hero Section
- Full-viewport height introduction area
- Profile photo displayed in a circular frame with background circle effect
- Name, role title, and brief description
- "Open to Opportunities" status badge
- Two CTA buttons: "See My Work" (anchor scroll) and "Download Resume" (PDF link)

### 3.3 About Section
- Professional bio (3 paragraphs)
- Stats display: project count, internship count, best R² score
- Technical skills grid with hover-interactive tags
- Education timeline with institution, degree, year, and percentage/score

### 3.4 Experience Section
- Timeline-style cards for each internship
- Each card includes: role, company, location, date range, and bullet-point responsibilities
- Alternate background for visual separation from other sections

### 3.5 Projects Section
- Grid layout displaying 6 project cards
- Each card includes: icon, title, subtitle/category, description, technology tags
- Cards should have hover effects for interactivity

### 3.6 Case Study Section
- Deep-dive into one featured project (KPI Analytics Dashboard)
- 4-block grid: Problem, Solution, Key Features, Design Decisions
- Alternate background for visual separation

### 3.7 Contact Section
- Contact paragraph inviting opportunities
- Email and phone links with icons
- Social media icon links: LinkedIn, GitHub, Email

### 3.8 Footer
- Simple footer with attribution and year

## 4. Non-Functional Requirements

### 4.1 Performance
- No JavaScript frameworks; vanilla JS only
- External resources limited to Google Fonts and Font Awesome CDN
- Page should load in under 2 seconds on broadband connections
- No build step required

### 4.2 Responsiveness
- Desktop: 900px+ (multi-column layouts)
- Tablet: 600-900px (reduced columns, smaller images)
- Mobile: < 600px (single-column, hamburger menu)

### 4.3 Browser Compatibility
- Must work in Chrome, Firefox, Safari, Edge (latest versions)
- Graceful degradation for older browsers

### 4.4 Accessibility
- Semantic HTML5 elements (nav, section, footer)
- Alt text on all images
- Aria labels on interactive elements
- Sufficient color contrast ratios

### 4.5 SEO
- Descriptive title tag and meta description
- Single H1 per page with proper heading hierarchy
- Semantic HTML structure

## 5. Design Requirements

### 5.1 Color Palette
| Token | Value | Usage |
|-------|-------|-------|
| Background Primary | `#0a0a0f` | Page background |
| Background Secondary | `#111118` | Alternate section backgrounds |
| Accent | `#e8651a` | Buttons, highlights, links |
| Text Primary | `#e8e8ec` | Headings, body text |
| Text Secondary | `#9494a0` | Subtitles, descriptions |
| Text Muted | `#5e5e6e` | Less important text |

### 5.2 Typography
- **Font Family**: Inter (Google Fonts)
- **Hero Title**: clamp(2.8rem, 6vw, 4.5rem), weight 800
- **Section Titles**: clamp(1.8rem, 3.5vw, 2.5rem), weight 700
- **Body Text**: 1rem, weight 400

### 5.3 Visual Effects
- Glassmorphism card backgrounds (semi-transparent with border)
- Scroll-triggered reveal animations (fade-in from bottom)
- Hover effects on cards, buttons, and skill tags
- Floating glow animation in hero section background
- Custom scrollbar styling

## 6. Content Requirements

### 6.1 Projects (6 total)
1. Online Retail Sales Analytics
2. Hotel Management System
3. Time Series Energy Forecasting
4. Intelligent Timetable Builder
5. ASL Hand Gesture Recognition
6. Agentic Deep-Research Copilot

### 6.2 Experience (2 internships)
1. ML Intern at Praj Industries, Pune (Jun 2025 - Dec 2025)
2. Summer Intern (Data Analytics) at SECL (May 2024 - Jul 2024)

### 6.3 Education
1. BITS Pilani, B.E. Chemical Engineering (2022-2026)
2. Mother's Public School, Class XII (89%, 2022)
3. DAV Public School, Class X (98.4%, 2020)

## 7. Deliverables

| Deliverable | Format | Description |
|-------------|--------|-------------|
| Main Page | `.html` | Single-page portfolio with all sections |
| Stylesheet | `.css` | Complete design system and responsive styles |
| Profile Photo | `.png` | Professional photo (gitignored for privacy) |
| README | `.md` | Project documentation |
| Requirements | `.md` | This document |
| Architecture | `.md` | Technical architecture and design decisions |

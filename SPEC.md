# Seun Wiring Enterprise - Engineering Website Specification

## 1. Project Overview

**Project Name:** Seun Wiring Enterprise  
**Type:** Multi-page Engineering Company Website  
**Core Functionality:** A comprehensive engineering website showcasing both online services (consultations, digital solutions) and physical services (wiring, installations, repairs)  
**Target Users:** Residential clients, commercial businesses, industrial clients seeking electrical/engineering services

---

## 2. UI/UX Specification

### Layout Structure

**Pages:**
1. **Home** - Hero, services overview, why choose us, testimonials, CTA
2. **Services** - Detailed service listings (online & physical)
3. **About** - Company history, team, certifications
4. **Portfolio** - Project gallery with filtering
5. **Online Services** - Digital consultation, remote monitoring, e-learning
6. **Contact** - Form, map, contact info

**Responsive Breakpoints:**
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

### Visual Design

**Color Palette:**
- Primary: `#1a1a2e` (Deep Navy)
- Secondary: `#16213e` (Dark Blue)
- Accent: `#e94560` (Electric Red)
- Accent Secondary: `#0f3460` (Steel Blue)
- Light: `#f5f5f5` (Off White)
- Text Primary: `#ffffff`
- Text Secondary: `#a0a0a0`
- Success: `#00d9a5`
- Warning: `#ffc107`

**Typography:**
- Headings: 'Orbitron', sans-serif (tech/engineering feel)
- Body: 'Roboto', sans-serif
- Sizes: H1: 48px, H2: 36px, H3: 24px, Body: 16px

**Spacing System:**
- Section padding: 80px vertical
- Container max-width: 1200px
- Card padding: 30px
- Element gaps: 20px

**Visual Effects:**
- Box shadows: `0 10px 30px rgba(0,0,0,0.3)`
- Hover transitions: 0.3s ease
- Gradient overlays on hero
- Animated circuit board background pattern

### Components

**Navigation:**
- Fixed top navbar with logo
- Hamburger menu on mobile
- Smooth scroll to sections

**Hero Section:**
- Full viewport height
- Animated background with circuit pattern
- Main headline + subheadline
- CTA buttons

**Service Cards:**
- Icon, title, description
- Hover: scale up + glow effect
- Category badge (Online/Physical)

**Contact Form:**
- Name, email, phone, service type, message
- Validation with visual feedback

**Footer:**
- 4-column layout: About, Services, Contact, Social
- Newsletter signup
- Copyright

---

## 3. Functionality Specification

### Core Features

**Navigation:**
- Single-page scroll navigation
- Mobile menu toggle
- Active state on scroll

**Services Display:**
- Filter by category (All/Online/Physical)
- Animated card reveal on filter

**Contact Form:**
- Client-side validation
- Success/error message display

**Interactive Elements:**
- Smooth scroll animations
- Scroll-triggered fade-ins
- Counter animations for stats

**Portfolio Gallery:**
- Image grid with lightbox
- Category filtering

### User Interactions
- Hover effects on all clickable elements
- Button press animations
- Form field focus states

---

## 4. Acceptance Criteria

- [ ] All 6 sections visible on single page
- [ ] Navigation works with smooth scroll
- [ ] Service filter functional
- [ ] Contact form validates inputs
- [ ] Responsive on all breakpoints
- [ ] All animations smooth (60fps)
- [ ] No console errors
- [ ] All external resources load
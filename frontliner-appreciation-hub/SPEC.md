# Frontliner Appreciation Hub - Specification Document

## Project Overview
- **Project Name**: Frontliner Appreciation Hub
- **Type**: Interactive educational website
- **Core Functionality**: A celebration platform for UAE frontliners featuring digital appreciation wall, interactive quizzes, badge rewards, and career exploration
- **Target Users**: UAE residents, students, visitors expressing gratitude to frontliners

## Visual & Rendering Specification

### Color Palette
- **Primary**: Deep Navy `#0A1628`
- **Secondary**: Royal Gold `#D4AF37`
- **Accent Red**: `#C8102E`
- **Accent Green**: `#009639`
- **White**: `#FFFFFF`
- **Light Background**: `#F5F7FA`

### Typography
- **Headings**: 'Poppins' (700, 600) - Modern, clean
- **Body**: 'Inter' (400, 500) - Highly readable
- **Accent/Arabic feel**: 'Amiri' for special elements

### Visual Effects
- Glowing gold borders on cards and buttons
- Animated gradient backgrounds
- Particle effects on hero section
- Smooth hover transitions (0.3s ease)
- Card flip animations for facts section
- Floating animation on icons
- Counter animations for statistics

## Website Sections

### 1. Navigation Bar
- Logo with UAE emblem
- Navigation links with smooth scroll
- Dark/Light mode toggle
- Mobile hamburger menu

### 2. Hero Section
- Full viewport height
- Animated UAE skyline silhouette
- Particle background effect
- "Thank You" message with typewriter effect
- Animated call-to-action button
- Subtle parallax scrolling

### 3. Thank You Wall
- Grid of glowing appreciation cards
- Form to submit new messages
- Floating animation on cards
- Character counter for messages
- Message author name input
- Submit button with glow effect

### 4. Frontliner Facts
- Interactive flip cards (6 cards)
- Categories: Doctors, Nurses, Police, Firefighters, Paramedics, Civil Defense
- Front: Icon + Title
- Back: Statistics and facts
- 3D flip animation on click/hover

### 5. Emergency Roles Explorer
- 4 large interactive cards
- Each role expandable with modal popup
- Role descriptions, skills needed, daily duties
- Career paths information
- Icons for each role

### 6. Quiz & Rewards Section
- 5 multiple-choice questions
- Progress bar during quiz
- Score calculation
- Badge unlock system (5 badges)
- Animated badge reveal
- Retry option

### 7. Achievements Section
- Badge showcase grid
- Progress tracker visualization
- Local storage for badge persistence
- Share achievement button

### 8. Footer
- Social media links
- Credits and attribution
- UAE-inspired decorative elements

## Interaction Specification

### User Controls
- Mouse click for card flips, buttons, modals
- Keyboard navigation support
- Form submissions with validation
- Scroll-triggered animations

### Animations
- ScrollReveal for section animations
- Counter animation for statistics
- Particle background
- Card hover effects
- Badge unlock celebration animation
- Mode toggle transition (0.5s)

## Technical Implementation

### Structure
- Single HTML file
- Embedded CSS (scoped styles)
- Vanilla JavaScript for interactivity

### External Resources
- Google Fonts: Poppins, Inter, Amiri
- Lucide Icons (via CDN)
- No framework dependencies

### Responsive Breakpoints
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## Acceptance Criteria
1. All 8 sections visible and functional
2. Dark/Light mode toggle works
3. Thank you wall accepts and displays messages
4. Flip cards animate on interaction
5. Role modals open and close properly
6. Quiz calculates score and awards badges
7. Achievements persist with localStorage
8. Fully responsive on mobile devices
9. Smooth animations throughout
10. No console errors
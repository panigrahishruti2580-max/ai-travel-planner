# AI Travel Planner - Design Guidelines

## Design Approach
**Reference-Based Approach** inspired by Airbnb's visual storytelling, Google Travel's clean itinerary organization, and Booking.com's trust-building elements. This travel application prioritizes emotional engagement and wanderlust-inducing visuals while maintaining functional clarity.

## Core Design Principles
1. **Aspirational & Inspiring**: Every element should evoke the excitement of travel
2. **Clarity in Complexity**: Organize detailed itineraries without overwhelming users
3. **Trust & Confidence**: Design decisions that communicate reliability and expertise

## Typography System
- **Primary Font**: 'Inter' (Google Fonts) - headers, navigation, UI elements
- **Secondary Font**: 'Merriweather' (Google Fonts) - itinerary descriptions, body text for warmth

**Hierarchy:**
- Hero Headline: text-5xl to text-7xl, font-bold
- Section Headers: text-3xl to text-4xl, font-semibold
- Itinerary Day Headers: text-2xl, font-semibold
- Activity Titles: text-xl, font-medium
- Body Text: text-base, regular
- Metadata (times, budget): text-sm, medium

## Layout System
**Spacing Primitives**: Tailwind units of 3, 4, 6, 8, 12, and 16 for consistent rhythm
- Component padding: p-6, p-8
- Section spacing: py-16, py-20, py-24
- Card gaps: gap-6, gap-8
- Element margins: mb-4, mb-6, mb-8

**Container Strategy:**
- Full-width hero: w-full
- Content sections: max-w-7xl mx-auto
- Forms and planning interface: max-w-4xl
- Itinerary cards: max-w-6xl

## Page Structure & Sections

### 1. Hero Section (80vh minimum)
Full-width background image showcasing aspirational travel destination with subtle gradient overlay for text readability. Center-aligned content with:
- Main headline with travel-focused messaging
- Subheading explaining AI-powered personalization
- Primary CTA button with blurred background backdrop
- Trust indicator (e.g., "10,000+ trips planned")

### 2. Trip Planning Interface
Prominent card-based form (elevation with shadow) containing:
- Destination input with autocomplete suggestions
- Date range picker (departure/return)
- Traveler count selector
- Preference toggles (Budget/Luxury, Adventure/Relaxation, Cultural/Beach, etc.)
- Large, prominent "Generate My Itinerary" CTA button
- Loading state with travel-themed animation

### 3. AI-Generated Itinerary Display
Dynamic section that appears after generation:

**Itinerary Header Card:**
- Destination name with country flag icon
- Trip duration summary
- Budget estimate breakdown
- Quick stats (activities included, meals suggested, estimated walking distance)

**Day-by-Day Breakdown:**
- Timeline-style layout with connector lines between days
- Each day card contains:
  - Day number and date
  - Morning/Afternoon/Evening time blocks
  - Activity cards with icons (food, attraction, culture, etc.)
  - Location pins with map integration possibility
  - Duration estimates and walking/transit times

### 4. Features Showcase (3-column grid on desktop)
Cards highlighting AI capabilities:
- Personalized Recommendations
- Smart Budget Planning
- Local Insider Tips
- Flexible Itineraries
Each with icon, title, description

### 5. How It Works (Step-by-step)
Numbered process flow (1-2-3) with:
- Large step numbers
- Clear action descriptions
- Supporting icons

### 6. Inspiration Gallery
Grid of destination cards (3-4 columns) with:
- High-quality destination images
- Destination name overlay
- Quick facts (best season, budget range)
- "Plan Trip" CTA on hover

### 7. Social Proof Section
2-column testimonial cards with:
- User photo placeholders
- Trip details (destination, duration)
- Review text
- Star ratings

### 8. Final CTA Section
Full-width with background image treatment:
- Compelling headline
- Supporting text about AI capabilities
- Primary and secondary CTAs
- No sign-up required messaging

### 9. Rich Footer
Multi-column layout with:
- Quick links (Popular Destinations, Trip Types)
- About & Support links
- Newsletter signup form
- Social media icons
- Trust badges (secure, AI-powered, etc.)

## Component Library

### Cards
- Elevated with soft shadows (shadow-lg)
- Rounded corners (rounded-xl, rounded-2xl)
- Padding p-6 to p-8
- Hover states with subtle lift (transform translate-y)

### Buttons
- Primary: Large, rounded-full, px-8 py-4
- Secondary: Outlined style
- Icon buttons for actions within itinerary
- Blur backdrop for buttons over images

### Form Elements
- Large, generous input fields (h-12 to h-14)
- Rounded corners matching card style
- Clear focus states
- Inline validation feedback

### Icons
**Heroicons** via CDN for:
- Map pins, calendar, users, currency
- Activity types (utensils for food, camera for attractions, etc.)
- Navigation and UI controls

### Itinerary Timeline
- Vertical connector lines between day cards
- Circle markers for time points
- Expandable/collapsible day sections

## Images

**Hero Section:**
Large, high-quality landscape image of iconic travel destination (mountains, beach, or cityscape). Ensure gradient overlay from bottom for text legibility. Aspect ratio 16:9, full viewport width.

**Destination Cards:**
Grid of 6-8 destination preview images throughout the page. Square aspect ratio (1:1), showing diverse locations (urban, nature, cultural sites).

**CTA Section Background:**
Secondary hero-style image, different from main hero. Consider aerial view or sunset destination scene.

**Trust Elements:**
Small circular user avatars for testimonials (80x80px placeholders).

## Accessibility
- Maintain WCAG AA contrast ratios throughout
- Keyboard navigation for all interactive elements
- Clear focus indicators on form fields and buttons
- ARIA labels for AI-generated content regions
- Loading states with descriptive text for screen readers

## Animations
**Minimal and Purposeful:**
- Smooth page load fade-in for hero
- Skeleton loading states for AI generation process
- Subtle hover elevations on cards (transform: translateY(-2px))
- Smooth expand/collapse for itinerary days
- NO scroll-triggered animations or parallax effects
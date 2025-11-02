# Rocket English Course - Landing Page Design Guidelines

## Design Approach
**Reference-Based with Custom Branding**: This landing page combines educational platform patterns (like Udemy, Coursera) with high-conversion sales page techniques (like ClickFunnels, Leadpages). The design emphasizes trust-building through social proof, clear value propositions, and urgency-driven conversion elements.

## Core Design Elements

### A. Typography
**Font Family**: Google Fonts - Montserrat (primary), Poppins (alternative)
- **Headings**: Extra-bold (800), 32-80px desktop / 24-48px mobile
- **Sub-headings**: Bold (700), 18-28px desktop / 16-22px mobile  
- **Body Text**: Regular (400), 15-18px desktop / 14-16px mobile
- **Emphasis**: Bold (700) for key phrases within paragraphs
- **Line Height**: 1.6-1.8 for all body text, 1.2 for headlines

### B. Color System
**Primary Colors**:
- Vermelho Vibrante: `#E31C23` (main brand, CTAs, emphasis)
- Azul Marinho: `#0A1E42` (primary buttons, trust elements)
- Branco: `#FFFFFF` (backgrounds, button text)
- Preto: `#000000` (primary text)

**Secondary Colors**:
- Cinza Escuro: `#333333` (body text)
- Cinza Médio: `#666666` (secondary text)
- Cinza Claro: `#E0E0E0` (borders, dividers)
- Cinza Muito Claro: `#F8F9FA` (section backgrounds)
- Amarelo Destaque: `#FFD700` (badges, special offers)

### C. Layout System
**Container**: Max-width 1200px, centered with auto margins
**Spacing Units**: Tailwind-based - primarily use `p-8`, `p-20`, `gap-10`, `gap-16` for consistent rhythm
- Section padding: `py-20` desktop / `py-12` mobile
- Element spacing: `mb-4`, `mb-8`, `mb-12` for vertical rhythm
- Grid gaps: `gap-10` for card layouts

**Grid Patterns**:
- 2-column layouts for benefits/features (desktop)
- 3-column for trust pillars
- Single column stack on mobile (< 768px)

### D. Component Library

#### Navigation/Header
- Logo text split: "rocket" (red) + "english course" (navy blue)
- Sans-serif bold, 36-48px, centered at top

#### Hero Section
- Large format image (600x400px minimum) - Professor with USA flag background
- Headline hierarchy with selective red highlighting
- Primary CTA button below hero content
- Generous whitespace around elements (40-60px margins)

#### Text Sections
- Titles: Left-aligned, red (#E31C23), extra-bold
- Body paragraphs with strategic red bold highlights on key phrases
- 20px spacing between paragraphs
- Max-width 800px for readability on wide screens

#### Cards
- White background with subtle border (#E0E0E0, 1px)
- 8px border-radius
- Soft shadow: `0px 4px 16px rgba(0,0,0,0.08)`
- Hover effect: Increased shadow + `translateY(-4px)` with 0.3s transition
- Internal padding: 20-30px
- Image at top with 100% width, 250-300px height, object-fit cover

#### Carousel Components
- Centered container with overflow hidden
- Navigation: 40-50px arrow buttons (navy blue 80% opacity)
- Dots: 12px circles, red when active (#E31C23), gray inactive (#CCCCCC)
- Auto-play: 4-6 second intervals with pause on hover
- Smooth transitions: 0.6s ease-in-out

#### Country Flags
- Circular format: border-radius 50%
- Size: 60-70px desktop / 50px mobile
- Horizontal row, 15-20px gap
- Subtle shadow: `0px 2px 8px rgba(0,0,0,0.1)`
- Hover: scale 1.15 with increased shadow

#### Buttons
**Primary CTA** (Main action buttons):
- Background: Navy blue (#0A1E42)
- Text: White (#FFFFFF), sans-serif bold, 18-22px
- Padding: `16px 48px`
- Border-radius: 6px
- Hover: Darken to #05142F + shadow + `translateY(-2px)`
- Full width on mobile

**Secondary Button** (on red background):
- Background: White (#FFFFFF)
- Text: Red (#E31C23), bold, 20-22px
- Padding: `18px 60px`
- Hover: Light gray background (#F0F0F0) + scale 1.05

#### Form Inputs
- Height: 45px
- Padding: `12px 15px`
- Border: 1px solid #D0D0D0
- Border-radius: 6px
- Font: Sans-serif regular, 15px
- Focus state: 2px red border (#E31C23) + soft red shadow
- Labels: Gray (#333333), 14px, 8px margin-bottom
- Input masks for phone: (XX) XXXXX-XXXX

#### FAQ Accordion
- Full-width red background (#E31C23)
- White text throughout
- Question headers: Bold, 18px, 20px padding, pointer cursor
- Hover: Darker red (#D42828)
- Answer content: Regular, 15px, 25px left padding, darker red background
- Expand icon: + / - symbols, 24px, rotate 180° transition
- Smooth expand/collapse: 0.4s ease

#### Trust Badges/Pillars
- 3-column grid desktop, stack mobile
- White background, light border
- Centered icons: 48px, red (#E31C23)
- Title: Red, bold, 18px
- Content: Gray (#333333), 14-15px, line-height 1.6

#### Price Display
- Giant text: 64-80px desktop / 40-48px mobile
- Extra-bold red (#E31C23)
- White background with 3px red border
- 40px padding, 8px border-radius
- Box shadow for emphasis

### E. Images

**Hero Image**: Professor smiling with USA flag background (600x400px min, centered)

**Social Proof Carousel**: Multiple photos of Professor Daniel Cordeiro with flags, auto-rotating horizontal slider

**Benefits Cards**: 
- Card 1: People on Brooklyn Bridge (conversational scene)
- Card 2: Group sitting on grass in NYC with American flag

**Material Section**:
- Woman studying with USA/Brazil flags visible
- Professor Daniel Cordeiro professional photo with flags

**Video Testimonials**: Placeholder for student testimonial videos (16:9 ratio, 500px height desktop)

**All images**: 8px border-radius, subtle shadows, object-fit cover, responsive scaling

### F. Responsive Behavior
**Breakpoints**:
- Desktop: 1200px+
- Tablet: 768-1199px  
- Mobile: < 768px

**Mobile Adjustments**:
- All grids collapse to single column
- Font sizes reduce by 2-4px
- Padding reduces from 80px to 60px (sections) and 40px to 20px (horizontal)
- Buttons expand to full width
- Images scale to 100% width with adjusted heights
- Carousels show single item with touch swipe

### G. Special Section Treatments

**FAQ Section**: Full-width red background (#E31C23) breaking out of container constraints, all white text

**Conversion Section**: 2-column layout (price highlight + form) with trust pillars below in 3 columns

**Text Highlighting Pattern**: Throughout all sections, use red (#E31C23) + bold weight to emphasize key phrases like "resultado garantido", "30 minutos por dia", "20 anos de experiência"

### H. Animations
Minimal and purposeful:
- Hover effects on cards/buttons (0.3s ease)
- Accordion expand/collapse (0.4s ease)
- Carousel transitions (0.6s ease-in-out)
- No auto-playing animations except carousels

### I. Hotmart CTA Integration
All "COMPRAR AGORA" buttons link to: `https://pay.hotmart.com/R36509344C`
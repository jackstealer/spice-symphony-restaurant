# 📁 Project Structure - Spice Symphony

## File Organization

```
restuarent_web/
│
├── 📄 index.html                    # Main HTML file (all sections)
│
├── 📁 css/
│   └── 📄 style.css                 # Complete stylesheet
│       ├── Variables & Reset
│       ├── Typography
│       ├── Buttons
│       ├── Loading Animation
│       ├── Navigation
│       ├── Hero Section
│       ├── About Section
│       ├── Menu Section
│       ├── Chef Section
│       ├── Gallery Section
│       ├── Lightbox
│       ├── Testimonials Section
│       ├── Reservation Section
│       ├── Contact Section
│       ├── Footer
│       ├── Scroll to Top Button
│       ├── Responsive Design
│       └── Custom Scrollbar
│
├── 📁 js/
│   ├── 📄 main.js                   # Main JavaScript functionality
│   │   ├── AOS Initialization
│   │   ├── Loading Animation
│   │   ├── Navbar Scroll Effect
│   │   ├── Mobile Menu Toggle
│   │   ├── Smooth Scrolling
│   │   ├── Menu Filter
│   │   ├── Gallery Lightbox
│   │   ├── Testimonials Slider
│   │   ├── Form Validation
│   │   ├── Newsletter Handler
│   │   ├── Scroll to Top
│   │   └── Add to Cart UI
│   │
│   ├── 📄 menu-data.js              # Menu items database
│   │   └── 16 menu items (4 categories)
│   │
│   └── 📄 testimonials-data.js      # Customer reviews database
│       └── 5 testimonials
│
├── 📄 README.md                     # Main documentation
├── 📄 CUSTOMIZATION_GUIDE.md        # How to customize
├── 📄 DEPLOYMENT.md                 # Deployment instructions
└── 📄 PROJECT_STRUCTURE.md          # This file
```

## 📄 index.html Structure

```html
<!DOCTYPE html>
<html>
  <head>
    ├── Meta Tags (SEO)
    ├── Google Fonts (Playfair Display, Poppins)
    ├── Font Awesome Icons
    ├── AOS Animation Library
    └── Custom CSS
  </head>
  
  <body>
    ├── 🔄 Loading Animation
    │
    ├── 🧭 Navigation Bar (Sticky)
    │   ├── Logo
    │   ├── Menu Links (8 sections)
    │   └── Hamburger Menu (Mobile)
    │
    ├── 🎯 Hero Section (#home)
    │   ├── Full-screen Background
    │   ├── Restaurant Name & Tagline
    │   ├── CTA Buttons (Book Table, View Menu)
    │   └── Scroll Indicator
    │
    ├── 📖 About Section (#about)
    │   ├── Restaurant Story
    │   ├── Image
    │   └── Feature Highlights (3 items)
    │
    ├── 🍽️ Menu Section (#menu)
    │   ├── Category Filters (5 buttons)
    │   └── Menu Grid (Dynamic - 16 items)
    │
    ├── 👨‍🍳 Chef Section (#chef)
    │   ├── Chef Image with Badge
    │   ├── Biography
    │   └── Signature Dish
    │
    ├── 🖼️ Gallery Section (#gallery)
    │   └── Image Grid (6 images)
    │
    ├── 🔍 Lightbox Modal
    │   ├── Full-screen Image Viewer
    │   └── Navigation Controls
    │
    ├── 💬 Testimonials Section (#testimonials)
    │   ├── Slider (5 reviews)
    │   ├── Navigation Buttons
    │   └── Dots Indicator
    │
    ├── 📅 Reservation Section (#reservation)
    │   ├── Info & Opening Hours
    │   └── Booking Form (7 fields)
    │
    ├── 📞 Contact Section (#contact)
    │   ├── Contact Information
    │   └── Google Map Embed
    │
    ├── 🔗 Footer
    │   ├── About Column
    │   ├── Quick Links
    │   ├── Opening Hours
    │   ├── Newsletter Form
    │   └── Copyright
    │
    ├── ⬆️ Scroll to Top Button
    │
    └── 📜 Scripts
        ├── AOS Library
        ├── menu-data.js
        ├── testimonials-data.js
        └── main.js
  </body>
</html>
```

## 🎨 CSS Architecture

### Variables (Lines 8-15)
```css
:root {
  --primary-color: #d4af37;
  --secondary-color: #1a1a1a;
  --dark-bg: #0d0d0d;
  --light-text: #ffffff;
  --gray-text: #b8b8b8;
  --accent-gold: #f4d03f;
  --transition: all 0.3s ease;
  --serif-font: 'Playfair Display', serif;
  --sans-font: 'Poppins', sans-serif;
}
```

### Component Structure
1. **Reset & Base** - Global styles
2. **Typography** - Headings, paragraphs
3. **Buttons** - Primary, secondary styles
4. **Sections** - Individual section styles
5. **Responsive** - Media queries
6. **Utilities** - Scrollbar, selection

## 🔧 JavaScript Architecture

### main.js Flow
```javascript
1. Initialize AOS
2. Loading Animation (1.5s delay)
3. Event Listeners Setup:
   ├── Scroll Events (navbar, active links, scroll-top)
   ├── Click Events (hamburger, filters, gallery, slider)
   └── Form Events (validation, submission)
4. Dynamic Content Loading:
   ├── Menu Items
   └── Testimonials
5. Interactive Features:
   ├── Lightbox
   ├── Slider
   └── Notifications
```

### Data Files
- **menu-data.js**: Array of 16 menu objects
- **testimonials-data.js**: Array of 5 testimonial objects

## 📊 Component Breakdown

### Navigation (Sticky)
- Desktop: Horizontal menu
- Mobile: Hamburger → Full-screen overlay
- Active link highlighting on scroll

### Hero Section
- Parallax background (fixed)
- Centered content
- Animated scroll indicator

### Menu System
- Filter buttons (5 categories)
- Dynamic grid rendering
- Add to cart UI feedback

### Gallery
- CSS Grid layout (responsive)
- Lightbox modal
- Keyboard navigation (←, →, Esc)

### Testimonials
- Auto-playing slider (5s interval)
- Manual controls (prev/next)
- Dot indicators
- Pause on hover

### Forms
- Reservation: 7 fields with validation
- Newsletter: Email validation
- Frontend validation only (no backend)

## 🎯 Key Features Implementation

### Smooth Scroll
```javascript
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener('click', smoothScroll);
});
```

### Menu Filter
```javascript
filterBtns.forEach(btn => {
  btn.addEventListener('click', () => {
    const filter = btn.getAttribute('data-filter');
    loadMenuItems(filter);
  });
});
```

### Lightbox
```javascript
galleryItems.forEach((item, index) => {
  item.addEventListener('click', () => {
    openLightbox(galleryImages[index]);
  });
});
```

### Form Validation
```javascript
reservationForm.addEventListener('submit', (e) => {
  e.preventDefault();
  // Validate all fields
  // Show success message
});
```

## 📱 Responsive Breakpoints

```css
/* Desktop First Approach */

@media (max-width: 1024px) {
  /* Tablet styles */
  - 2-column grids → 1-column
  - Smaller fonts
}

@media (max-width: 768px) {
  /* Mobile styles */
  - Hamburger menu
  - Stacked layouts
  - Adjusted spacing
}

@media (max-width: 480px) {
  /* Small mobile */
  - Further size reductions
  - Single column everything
}
```

## 🔗 External Dependencies

### CDN Links
1. **Google Fonts**: Playfair Display, Poppins
2. **Font Awesome 6**: Icons
3. **AOS Library**: Scroll animations

### Why CDN?
- Fast loading (cached)
- No local files needed
- Automatic updates
- Global distribution

## 💾 Data Structure

### Menu Item Object
```javascript
{
  id: Number,
  name: String,
  category: String, // "starters" | "mains" | "desserts" | "drinks"
  price: String,
  description: String,
  image: String (URL)
}
```

### Testimonial Object
```javascript
{
  id: Number,
  name: String,
  role: String,
  image: String (URL),
  rating: Number (1-5),
  text: String
}
```

## 🎨 Design System

### Colors
- **Primary**: Gold (#d4af37) - Luxury, premium
- **Background**: Dark (#0d0d0d) - Elegance
- **Text**: White/Gray - Readability

### Typography
- **Headings**: Playfair Display (serif) - Elegant
- **Body**: Poppins (sans-serif) - Modern, readable

### Spacing
- **Sections**: 100px padding (top/bottom)
- **Elements**: 20-60px gaps
- **Container**: 1200px max-width

### Animations
- **Duration**: 300ms-1000ms
- **Easing**: ease, ease-in-out
- **Scroll**: AOS library

## 🚀 Performance

### Optimizations
- Minimal external dependencies
- Efficient CSS (variables, no redundancy)
- Vanilla JavaScript (no jQuery)
- Lazy loading ready
- Optimized animations (GPU-accelerated)

### Load Time
- HTML: ~15KB
- CSS: ~20KB
- JS: ~10KB
- Total: ~45KB (excluding images)

## 📝 Code Quality

### Standards
- Semantic HTML5
- BEM-like CSS naming
- ES6+ JavaScript
- Commented code
- Consistent formatting

### Accessibility
- Alt text on images
- ARIA labels on links
- Keyboard navigation
- Focus states
- Semantic structure

---

**Total Lines of Code:**
- HTML: ~450 lines
- CSS: ~850 lines
- JavaScript: ~350 lines
- **Total: ~1,650 lines**

**Development Time:** Production-ready in minutes!

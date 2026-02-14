# 🎨 Customization Guide - Spice Symphony

## Quick Customization Checklist

### 1. Restaurant Information
**File: `index.html`**

- [ ] Restaurant name (search for "Spice Symphony")
- [ ] Tagline (line 82: "Where Flavors Meet Elegance")
- [ ] About section story (lines 110-115)
- [ ] Chef name and bio (lines 230-235)
- [ ] Address (lines 350-352)
- [ ] Phone numbers (lines 356-358)
- [ ] Email addresses (lines 362-364)
- [ ] Opening hours (lines 295-297, 425-427)
- [ ] Social media links (lines 368-371, 418-421)

### 2. Colors & Branding
**File: `css/style.css`** (lines 8-15)

```css
:root {
    --primary-color: #d4af37;      /* Main gold color */
    --secondary-color: #1a1a1a;    /* Dark gray */
    --dark-bg: #0d0d0d;            /* Background */
    --light-text: #ffffff;         /* White text */
    --gray-text: #b8b8b8;          /* Gray text */
    --accent-gold: #f4d03f;        /* Light gold accent */
}
```

**Popular Color Schemes:**
- **Blue Elegance**: `--primary-color: #4a90e2;`
- **Green Fresh**: `--primary-color: #2ecc71;`
- **Red Passion**: `--primary-color: #e74c3c;`
- **Purple Luxury**: `--primary-color: #9b59b6;`

### 3. Fonts
**File: `index.html`** (line 13)

Current fonts:
- **Headings**: Playfair Display (serif)
- **Body**: Poppins (sans-serif)

To change fonts, replace the Google Fonts link:
```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@400;600&display=swap" rel="stylesheet">
```

Then update in `css/style.css`:
```css
--serif-font: 'YourSerifFont', serif;
--sans-font: 'YourSansFont', sans-serif;
```

### 4. Hero Section
**File: `index.html`** (lines 78-95)

**Background Image** (line 78):
```html
background: url('YOUR-IMAGE-URL') center/cover no-repeat fixed;
```

**Tagline** (line 82):
```html
<p class="hero-tagline">Your Custom Tagline</p>
```

### 5. Menu Items
**File: `js/menu-data.js`**

Add new menu item:
```javascript
{
    id: 17,
    name: "Your Dish Name",
    category: "starters", // or "mains", "desserts", "drinks"
    price: "$25",
    description: "Delicious description of your dish",
    image: "https://your-image-url.com/image.jpg"
}
```

**Categories:**
- `starters` - Appetizers
- `mains` - Main courses
- `desserts` - Desserts
- `drinks` - Beverages

### 6. Testimonials
**File: `js/testimonials-data.js`**

Add new testimonial:
```javascript
{
    id: 6,
    name: "Customer Name",
    role: "Their Profession",
    image: "https://profile-image-url.com/photo.jpg",
    rating: 5, // 1-5 stars
    text: "Their review text goes here..."
}
```

### 7. Gallery Images
**File: `index.html`** (lines 250-275)

Replace image URLs in gallery items:
```html
<div class="gallery-item">
    <img src="YOUR-IMAGE-URL" alt="Description">
    <div class="gallery-overlay">
        <i class="fas fa-search-plus"></i>
    </div>
</div>
```

### 8. Google Map
**File: `index.html`** (line 376)

Get your embed code from [Google Maps](https://www.google.com/maps):
1. Search your restaurant location
2. Click "Share" → "Embed a map"
3. Copy the iframe code
4. Replace the src attribute

### 9. Logo
**File: `index.html`** (lines 40-43)

Current: Icon + Text logo

To add image logo:
```html
<div class="logo">
    <img src="your-logo.png" alt="Restaurant Logo" style="height: 50px;">
</div>
```

### 10. Favicon
Add to `<head>` section:
```html
<link rel="icon" type="image/png" href="favicon.png">
```

## 🎯 Common Customizations

### Change Animation Speed
**File: `js/main.js`** (line 6)
```javascript
AOS.init({
    duration: 1000, // Change to 500 (faster) or 1500 (slower)
    once: true,
    offset: 100
});
```

### Change Slider Auto-play Speed
**File: `js/main.js`** (line 235)
```javascript
let sliderInterval = setInterval(nextSlide, 5000); // 5000ms = 5 seconds
```

### Disable Parallax Effect
**File: `css/style.css`** (line 78)
```css
/* Remove 'fixed' from background */
background: url('...') center/cover no-repeat;
```

### Add More Menu Categories
1. Add button in `index.html`:
```html
<button class="filter-btn" data-filter="specials">Specials</button>
```

2. Add items with category "specials" in `js/menu-data.js`

### Change Button Style
**File: `css/style.css`** (lines 50-75)
```css
.btn {
    border-radius: 5px; /* Change from 50px for square buttons */
}
```

## 📱 Mobile Menu Customization

**File: `css/style.css`** (lines 650-660)

Adjust hamburger menu appearance and behavior.

## 🎨 Advanced Styling

### Add Gradient Overlays
```css
.section-name {
    background: linear-gradient(135deg, #color1, #color2);
}
```

### Custom Hover Effects
```css
.element:hover {
    transform: scale(1.05);
    box-shadow: 0 10px 30px rgba(0,0,0,0.3);
}
```

### Change Section Spacing
```css
section {
    padding: 80px 0; /* Adjust top/bottom padding */
}
```

## 🔧 JavaScript Customization

### Disable Loading Animation
**File: `js/main.js`** (lines 10-15)
```javascript
// Comment out or remove this code
```

### Change Scroll Offset for Active Links
**File: `js/main.js`** (line 28)
```javascript
if (window.scrollY >= sectionTop - 200) { // Change 200 to your value
```

## 📝 SEO Optimization

**File: `index.html`** (lines 5-9)

Update meta tags:
```html
<meta name="description" content="Your restaurant description">
<meta name="keywords" content="your, keywords, here">
<meta name="author" content="Your Restaurant Name">
```

## 🎯 Performance Tips

1. **Optimize Images**: Use WebP format, compress images
2. **Lazy Loading**: Add `loading="lazy"` to images
3. **Minify CSS/JS**: Use online minifiers before production
4. **CDN**: Host images on CDN for faster loading

## 🆘 Troubleshooting

**Menu items not showing?**
- Check `js/menu-data.js` syntax
- Ensure script is loaded in `index.html`

**Animations not working?**
- Check AOS library is loaded
- Verify internet connection (CDN)

**Mobile menu not working?**
- Check JavaScript console for errors
- Verify hamburger ID matches in HTML and JS

**Forms not validating?**
- Check `js/main.js` form validation code
- Ensure form IDs match

---

Need more help? Check the main README.md file!

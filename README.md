# 🍽️ Spice Symphony - Premium Restaurant Website

A fully responsive, modern, high-end restaurant website with premium dark + gold aesthetic and smooth animations.

## ✨ Features

### Design & UI
- **Premium Dark + Gold Theme** - Luxury aesthetic with elegant color scheme
- **Fully Responsive** - Works perfectly on all devices (desktop, tablet, mobile)
- **Smooth Animations** - AOS (Animate On Scroll) library integration
- **Glassmorphism Effects** - Modern UI design patterns
- **Custom Scrollbar** - Branded scrollbar design
- **Loading Animation** - Professional page load experience

### Sections
1. **Hero Section** - Full-screen parallax background with CTA buttons
2. **About Us** - Restaurant story with feature highlights
3. **Menu** - Filterable menu with categories (Starters, Mains, Desserts, Drinks)
4. **Chef Section** - Meet the chef with signature dish
5. **Gallery** - Image grid with lightbox functionality
6. **Testimonials** - Auto-playing slider with customer reviews
7. **Reservation** - Form with frontend validation
8. **Contact** - Contact info with embedded Google Map
9. **Footer** - Quick links, hours, and newsletter subscription

### Interactive Features
- Sticky navigation bar with scroll effect
- Mobile hamburger menu
- Smooth scroll navigation
- Menu filtering system
- Gallery lightbox with keyboard navigation
- Testimonials auto-slider
- Form validation (reservation & newsletter)
- Add to cart UI (visual feedback)
- Scroll to top button
- Active section highlighting in navigation

## 📁 Project Structure

```
restuarent_web/
├── index.html              # Main HTML file
├── css/
│   └── style.css          # All styles (Dark + Gold theme)
├── js/
│   ├── main.js            # Main JavaScript functionality
│   ├── menu-data.js       # Menu items data
│   └── testimonials-data.js # Customer testimonials data
└── README.md              # This file
```

## 🚀 Getting Started

### Option 1: Direct Open
Simply open `index.html` in your web browser. No server required!

### Option 2: Local Server (Recommended)
For better performance and to avoid CORS issues:

**Using Python:**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Using Node.js (http-server):**
```bash
npx http-server -p 8000
```

**Using PHP:**
```bash
php -S localhost:8000
```

Then open: `http://localhost:8000`

## 🎨 Customization

### Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --primary-color: #d4af37;      /* Gold */
    --secondary-color: #1a1a1a;    /* Dark Gray */
    --dark-bg: #0d0d0d;            /* Almost Black */
    --accent-gold: #f4d03f;        /* Light Gold */
}
```

### Menu Items
Edit `js/menu-data.js` to add/modify menu items:
```javascript
{
    id: 1,
    name: "Your Dish Name",
    category: "starters", // starters, mains, desserts, drinks
    price: "$20",
    description: "Your description",
    image: "your-image-url"
}
```

### Testimonials
Edit `js/testimonials-data.js` to add/modify reviews:
```javascript
{
    id: 1,
    name: "Customer Name",
    role: "Their Role",
    image: "profile-image-url",
    rating: 5,
    text: "Review text"
}
```

### Images
Replace image URLs in:
- `index.html` - Hero background, about, chef, gallery sections
- `js/menu-data.js` - Menu item images
- `js/testimonials-data.js` - Customer profile images

## 📱 Responsive Breakpoints

- **Desktop**: 1024px and above
- **Tablet**: 768px - 1023px
- **Mobile**: 480px - 767px
- **Small Mobile**: Below 480px

## 🔧 Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Flexbox, Grid, Animations
- **JavaScript (ES6+)** - Modern vanilla JS
- **AOS Library** - Scroll animations
- **Font Awesome 6** - Icons
- **Google Fonts** - Playfair Display (serif) + Poppins (sans-serif)

## ⚡ Performance Features

- Optimized images from Unsplash
- Minimal external dependencies
- Efficient CSS with variables
- Smooth 60fps animations
- Fast loading time
- SEO optimized meta tags

## 🎯 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 Form Validation

### Reservation Form
- All fields required
- Email format validation
- Phone number format validation
- Future date validation
- Success confirmation message

### Newsletter Form
- Email format validation
- Success confirmation message

## 🎨 Design Credits

- **Fonts**: Google Fonts (Playfair Display, Poppins)
- **Icons**: Font Awesome
- **Images**: Unsplash (high-quality food photography)
- **Animations**: AOS Library

## 📄 License

This project is open source and available for personal and commercial use.

## 🤝 Contributing

Feel free to fork, modify, and use this template for your restaurant website!

## 📞 Support

For questions or issues, please open an issue in the repository.

---

**Built with ❤️ for food lovers and restaurant owners**

🍽️ Enjoy your premium restaurant website!

# Al Sorouh Advanced Real Estate Development
## شركة الصروح المتقدمة للتطوير العقاري

A modern, premium bilingual (Arabic/English) website for a Saudi General Contracting & Real Estate Development Company.

## 🎨 Brand Colors

- **Primary Gold**: `#af8839`
- **Dark Blue**: `#26525d`
- **Backgrounds**: White and light gray for elegance and contrast

## ✨ Features

- **Bilingual Support**: Full Arabic/English language toggle with RTL/LTR support
- **Modern Design**: Premium, luxurious, and corporate aesthetic
- **Responsive**: Fully responsive design for all devices
- **Smooth Animations**: Fade-in effects, animated counters, and parallax scrolling
- **Interactive Elements**: Hover effects, smooth scrolling, and dynamic navigation
- **Contact Form**: Functional form with validation
- **Social Media Integration**: Twitter, LinkedIn, Instagram, and WhatsApp links

## 📁 File Structure

```
construction4-cloud-opus/
│
├── index.html          # Main HTML structure
├── styles.css          # All styles and responsive design
├── script.js           # JavaScript functionality
└── README.md           # Documentation
```

## 🌐 Website Sections

1. **Header**: Navigation with language toggle and mobile menu
2. **Hero**: Stunning hero section with animated statistics
3. **About Us**: Company introduction with key values
4. **Our Vision**: Corporate vision and values cards
5. **Our Services**: Six comprehensive service categories:
   - Marketing & Sales
   - In-Person & Online Auctions
   - Marketing Studies & Research
   - Sales & Leasing
   - Property & Facilities Management
   - Real Estate Wealth Management
6. **CTA Section**: Call-to-action for potential investors
7. **Contact**: Contact information and inquiry form
8. **Footer**: Quick links, services, and social media

## 🚀 Getting Started

Simply open `index.html` in a modern web browser. No build process required!

### Recommended Browsers
- Google Chrome (latest)
- Mozilla Firefox (latest)
- Safari (latest)
- Microsoft Edge (latest)

## 🛠 Customization

### Changing Colors

Edit the CSS variables in `styles.css`:

```css
:root {
    --primary-gold: #af8839;
    --dark-blue: #26525d;
    /* ... other variables ... */
}
```

### Updating Content

All content is stored in `index.html` with bilingual data attributes:

```html
<p data-ar="Arabic text" data-en="English text">Arabic text</p>
```

### Adding New Services

Duplicate a service card in the services section:

```html
<div class="service-card">
    <div class="service-header">
        <div class="service-number">07</div>
        <div class="service-icon">
            <i class="fas fa-icon-name"></i>
        </div>
    </div>
    <h3 class="service-title" data-ar="Arabic Title" data-en="English Title">
        Arabic Title
    </h3>
    <!-- ... -->
</div>
```

### Updating Contact Information

Modify the contact section in `index.html` with your actual contact details.

## 🌍 Language Support

The website automatically detects and saves the user's language preference in localStorage. Supported languages:

- **Arabic** (Default, RTL)
- **English** (LTR)

## 📱 Responsive Breakpoints

- **Desktop**: > 1024px
- **Tablet**: 768px - 1024px
- **Mobile**: < 768px
- **Small Mobile**: < 480px

## 🎯 Key Features Explained

### Language Toggle
- Click the language button to switch between Arabic and English
- Preference is saved and restored on subsequent visits
- Full RTL/LTR layout switching

### Animated Statistics
- Counters animate when scrolled into view
- Smooth number incrementing effect

### Smooth Scrolling
- All navigation links scroll smoothly to sections
- Header adjusts on scroll for better visibility

### Form Validation
- Real-time validation on form inputs
- Success message on submission
- Required field highlighting

## 🖼 Images

The website uses high-quality placeholder images from Unsplash. To use your own images:

1. Replace the image URLs in `index.html`
2. Or replace images in your project directory
3. Ensure images are optimized for web (WebP recommended)

## 🔧 Browser Support

- Modern browsers with ES6+ support
- CSS Grid and Flexbox support required
- JavaScript enabled

## 📊 Performance

- Lightweight and fast loading
- No external dependencies (except fonts and icons)
- Optimized CSS for smooth animations
- Lazy loading support for images

## 🎓 Accessibility

- Semantic HTML structure
- Keyboard navigation support
- Focus indicators
- ARIA labels where needed
- High color contrast for readability

## 📞 Contact Form

The contact form includes:
- Name field
- Email field
- Phone number field
- Service selection dropdown
- Message textarea

**Note**: The form currently only validates and shows a success message. To make it functional, integrate with a backend service or form handling service like Formspree, Netlify Forms, or similar.

## 🔗 External Resources

- **Google Fonts**: Cairo (Arabic) and Playfair Display (English)
- **Font Awesome**: Icons (CDN version 6.4.0)
- **Unsplash**: High-quality placeholder images

## 📄 License

This website design is created for Al Sorouh Advanced Real Estate Development.

## 👨‍💻 Development

Built with:
- HTML5
- CSS3 (with CSS Variables, Grid, Flexbox)
- Vanilla JavaScript (ES6+)

## 🌟 Credits

Design and development for Al Sorouh Advanced Real Estate Development (شركة الصروح المتقدمة للتطوير العقاري).

## 📞 Company Information

**Al Sorouh Advanced Real Estate Development**
شركة الصروح المتقدمة للتطوير العقاري

**Address**:
Kingdom of Saudi Arabia - Riyadh
Street No. 379, Additional No. 6299
Postal Code: 13255

**Contact**:
Email: info@sorouh.sa
Phone: +966 11 450 0189
Mobile: +966 50 384 0391 | +966 53 312 2245 | +966 54 999 2121

---

© 2024 Al Sorouh Advanced Real Estate Development. All rights reserved.
© 2024 شركة الصروح المتقدمة للتطوير العقاري. جميع الحقوق محفوظة.

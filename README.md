# Cafe De Flora - Premium Restaurant Website

A modern, luxury café website showcasing the elegance and sophistication of Cafe De Flora in New Delhi.

## 🌟 Features

### Design & Aesthetics
- **Premium luxury aesthetic** with warm color palette (beige, green, gold accents)
- **Fully responsive** - Mobile-first design that works perfectly on all devices
- **Smooth animations** and elegant hover effects
- **Professional typography** using Cormorant Garamond and Montserrat fonts
- **High-quality imagery** showcasing food, beverages, and ambience

### Pages Included

1. **Home Page** (`index.html`)
   - Hero section with compelling tagline
   - Welcome section with key features
   - Menu highlights
   - Customer testimonials
   - Location preview
   - Clear calls-to-action

2. **About Page** (`about.html`)
   - Brand story and heritage
   - Core values
   - Culinary philosophy
   - Location highlights
   - Why choose us

3. **Menu Page** (`menu.html`)
   - Interactive filter system (All, Food, Beverages, Vegan)
   - 15 food items with images
   - 5 beverage items with images
   - Vegan options clearly marked
   - Dietary information section

4. **Gallery Page** (`gallery.html`)
   - Grid layout with all food and beverage images
   - Filter functionality
   - Lightbox image viewer
   - Instagram integration section

5. **Reviews Page** (`reviews.html`)
   - 4.3-star rating display with breakdown
   - Featured customer reviews
   - Review highlights
   - "What guests love most" statistics
   - Link to Google Reviews

6. **Reservations Page** (`reservations.html`)
   - Direct phone reservation
   - Important information about dining
   - Reservation policies
   - FAQ section

7. **Contact Page** (`contact.html`)
   - Contact information cards
   - Embedded Google Maps
   - Contact form
   - Quick contact options (WhatsApp, Email, Social)
   - Directions guide

### Interactive Features

- **Mobile Navigation** - Hamburger menu for smaller screens
- **Smooth Scrolling** - Elegant page transitions
- **Menu Filters** - Dynamic filtering of food/beverage items
- **Gallery Filters** - Sort images by category
- **Lightbox Gallery** - Click to enlarge images
- **Contact Form Validation** - Real-time form validation
- **Scroll Animations** - Elements fade in on scroll
- **Parallax Effects** - Subtle depth on hero sections

## 📁 File Structure

```
business-website/
├── index.html              # Home page
├── about.html              # About page
├── menu.html               # Menu page
├── gallery.html            # Gallery page
├── reviews.html            # Reviews page
├── reservations.html       # Reservations page
├── contact.html            # Contact page
├── styles.css              # All styling
├── script.js               # All JavaScript functionality
├── README.md               # This file
├── Cafe images/            # Cafe ambience images folder
└── menu/                   # Menu images folder
    ├── Beverages/          # Beverage images (5 items)
    └── food/               # Food images (15 items)
```

## 🎨 Color Palette

- **Primary**: `#8B7355` (Warm Brown)
- **Secondary**: `#7A9D7E` (Sage Green)
- **Accent Gold**: `#D4AF37`
- **Cream**: `#F9F6F2`
- **Beige**: `#EAE4DD`
- **Text Dark**: `#2C2520`

## 🚀 Getting Started

### Option 1: Open Directly
Simply open `index.html` in your web browser to view the website locally.

### Option 2: Use a Local Server (Recommended)
For the best experience, use a local web server:

```bash
# If you have Python installed:
python -m http.server 8000

# Or use VS Code's Live Server extension
# Right-click index.html → "Open with Live Server"
```

Then navigate to `http://localhost:8000` in your browser.

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px

## ⚙️ Customization Guide

### Updating Content

1. **Restaurant Information**
   - Edit contact details in all HTML files (footer sections)
   - Update phone numbers: Search for `088829 27513`
   - Update address: Search for `Santushti Shopping Complex`

2. **Images**
   - Replace images in `menu/food/` and `menu/Beverages/` folders
   - Add cafe ambience photos to `Cafe images/` folder
   - Update image paths in HTML files as needed

3. **Colors**
   - All colors are defined in CSS variables at the top of `styles.css`
   - Edit `:root` section to change the entire color scheme

4. **Menu Items**
   - Edit `menu.html` to add/remove menu items
   - Follow the existing structure for consistency

5. **Reviews**
   - Update customer testimonials in `reviews.html`
   - Modify rating statistics as needed

### Adding New Features

The website is built with clean, modular code:
- HTML structure is semantic and easy to understand
- CSS uses BEM-like naming conventions
- JavaScript is organized into functions
- All code is well-commented

## 🔧 Technical Details

### Technologies Used
- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Grid, Flexbox, Animations
- **Vanilla JavaScript** - No frameworks, pure JS
- **Google Fonts** - Cormorant Garamond, Montserrat

### Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

### Performance Optimizations
- Lazy loading images
- Smooth scroll with intersection observer
- Debounced scroll events
- Optimized animations
- Minimal external dependencies

## 📊 SEO Features

- Semantic HTML5 elements
- Meta descriptions on all pages
- Proper heading hierarchy
- Alt text for images
- Mobile-friendly design
- Fast loading times

## ♿ Accessibility

- ARIA labels where needed
- Keyboard navigation support
- High contrast ratios
- Focus indicators
- Skip to content functionality
- Screen reader friendly

## 🌐 Deployment

### GitHub Pages
1. Create a GitHub repository
2. Push all files to the repository
3. Go to Settings → Pages
4. Select main branch
5. Your site will be live at `https://yourusername.github.io/repository-name`

### Netlify/Vercel
1. Connect your repository
2. Deploy automatically
3. Custom domain support

### Traditional Hosting
1. Upload all files via FTP
2. Ensure proper file permissions
3. Point domain to hosting

## 📝 To-Do (Future Enhancements)

- [ ] Add online ordering integration
- [ ] Implement table booking system
- [ ] Add blog section for cafe stories
- [ ] Create email newsletter signup
- [ ] Add multiple language support
- [ ] Integrate with Instagram API for live feed
- [ ] Add Google Analytics tracking
- [ ] Create admin panel for content management

## 🤝 Support

For questions or issues:
- Check the code comments for detailed explanations
- All CSS is organized by section
- JavaScript functions are well-documented

## 📄 License

This website template is created for Cafe De Flora. All rights reserved.

## 🎉 Credits

- **Design & Development**: Custom built
- **Fonts**: Google Fonts
- **Images**: Provided by client (menu folder)

---

**Built with ❤️ for Cafe De Flora - Where Taste Meets Timeless Elegance**

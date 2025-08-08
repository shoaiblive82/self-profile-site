# 🚀 Modern Portfolio Website

A stunning, fully responsive single-page portfolio website built with HTML, CSS, and JavaScript. Features a modern design with dark mode, smooth animations, and advanced interactive elements.

## ✨ Features

### 🎨 Design & UI
- **Modern & Professional Design** - Clean, contemporary layout
- **Dark/Light Mode Toggle** - Seamless theme switching with local storage
- **Fully Responsive** - Works perfectly on all devices and screen sizes
- **Smooth Animations** - CSS3 animations and JavaScript-powered interactions
- **Custom Cursor Effects** - Interactive cursor follower for enhanced UX

### 🛠️ Advanced Functionality
- **Loading Screen** - Professional loading animation
- **Sticky Navigation** - Smart navigation bar with scroll effects
- **Mobile-Friendly Menu** - Hamburger menu for mobile devices
- **Smooth Scrolling** - Buttery smooth navigation between sections
- **Project Filtering** - Dynamic project categorization with animations
- **Animated Statistics** - Count-up animations for achievement numbers
- **Skill Progress Bars** - Animated skill level indicators
- **Typing Effect** - Dynamic text animation in hero section

### 📱 Interactive Elements
- **Contact Form** - Functional form with validation and feedback
- **Back to Top Button** - Smooth scroll to top functionality
- **Intersection Observer** - Scroll-triggered animations
- **Parallax Effects** - Subtle parallax scrolling on hero section
- **Hover Effects** - Interactive hover states throughout

### 🎯 Performance & Accessibility
- **Optimized Performance** - Throttled scroll events and efficient animations
- **Keyboard Navigation** - Full keyboard accessibility support
- **SEO Friendly** - Semantic HTML and proper meta tags
- **Print Styles** - Optimized for printing
- **Error Handling** - Graceful handling of image loading failures

## 🛠️ Technologies Used

- **HTML5** - Semantic markup and modern HTML features
- **CSS3** - Advanced styling with custom properties, Grid, Flexbox
- **JavaScript ES6+** - Modern JavaScript with advanced DOM manipulation
- **Font Awesome** - Beautiful icon library
- **Google Fonts** - Poppins font family for modern typography

## 📁 File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript functionality
└── README.md           # Documentation
```

## 🚀 Getting Started

1. **Clone or Download** the repository
2. **Open** `index.html` in your web browser
3. **Customize** the content to match your information
4. **Deploy** to your preferred hosting platform

## 🎨 Customization Guide

### Personal Information
Update the following sections in `index.html`:

```html
<!-- Hero Section -->
<h1>Hi, I'm [Your Name]</h1>
<h2>[Your Title]</h2>
<p>[Your Description]</p>

<!-- Contact Information -->
<span>[your.email@email.com]</span>
<span>[+1 (555) 123-4567]</span>
<span>[Your Location]</span>
```

### Colors & Themes
Modify CSS custom properties in `styles.css`:

```css
:root {
    --primary-color: #6366f1;    /* Primary brand color */
    --secondary-color: #f59e0b;  /* Secondary accent color */
    --accent-color: #10b981;     /* Additional accent color */
}
```

### Skills & Technologies
Update the skills section in `index.html`:

```html
<div class="skill-item">
    <div class="skill-info">
        <span>[Skill Name]</span>
        <span>[Percentage]%</span>
    </div>
    <div class="skill-bar">
        <div class="skill-progress" data-width="[Percentage]"></div>
    </div>
</div>
```

### Projects
Add or modify projects in the projects section:

```html
<div class="project-card" data-category="[web/mobile/design]">
    <div class="project-image">
        <!-- Project image or icon -->
    </div>
    <div class="project-info">
        <h3>[Project Title]</h3>
        <p>[Project Description]</p>
        <div class="project-tech">
            <span>[Technology 1]</span>
            <span>[Technology 2]</span>
        </div>
    </div>
</div>
```

### Social Links
Update social media links:

```html
<div class="social-links">
    <a href="[GitHub URL]" aria-label="GitHub">
        <i class="fab fa-github"></i>
    </a>
    <a href="[LinkedIn URL]" aria-label="LinkedIn">
        <i class="fab fa-linkedin-in"></i>
    </a>
    <!-- Add more social links -->
</div>
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎯 Key Features Breakdown

### 1. Dark Mode Toggle
- Persistent theme selection using localStorage
- Smooth transitions between themes
- Icon changes based on current theme

### 2. Responsive Navigation
- Desktop: Horizontal navigation with hover effects
- Mobile: Hamburger menu with slide-out functionality
- Active section highlighting

### 3. Scroll Animations
- Intersection Observer API for performance
- Multiple animation types (fade-in, slide-in)
- Staggered animations for better visual flow

### 4. Project Filtering
- JavaScript-powered category filtering
- Smooth transitions between filter states
- Maintains visual hierarchy

### 5. Contact Form
- Client-side validation
- Visual feedback for user actions
- Simulated form submission with notifications

## 🔧 Advanced Customization

### Adding New Sections
1. Add HTML structure in `index.html`
2. Style the section in `styles.css`
3. Add navigation link if needed
4. Include any JavaScript functionality in `script.js`

### Modifying Animations
- CSS animations are defined in `styles.css`
- JavaScript animations use the Intersection Observer API
- Timing and easing can be adjusted in CSS custom properties

### Performance Optimization
- Images are handled with error fallbacks
- Scroll events are throttled for better performance
- Animations pause when page is not visible

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## 📞 Support

If you have any questions or need help customizing the portfolio, feel free to reach out!

---

**Built with ❤️ using HTML, CSS, and JavaScript** 
# Collins Kaveva - Cybersecurity Portfolio

A modern, premium cybersecurity portfolio website built with pure HTML, CSS, and JavaScript. Designed for 2026 with a dark futuristic UI, cybersecurity-inspired aesthetic, and interactive animations.

## 🚀 Features

- **Dark Futuristic UI** - Cybersecurity-inspired aesthetic with glassmorphism elements
- **Animated Background** - Cyber grid background with floating particles
- **Terminal-Style Design** - Command-line inspired sections
- **Smooth Animations** - Typing effects, scroll reveals, and hover interactions
- **Responsive Design** - Fully responsive across all devices
- **Neon Accent Colors** - Green, cyan, and purple glow effects
- **Interactive Elements** - Animated counters, skill bars, and timeline

## 📁 Project Structure

```
cybersecurity-portfolio/
├── index.html          # Main HTML file with all sections
├── style.css           # Cyber-themed styling and animations
├── script.js           # Interactive JavaScript features
├── assets/             # Assets folder (for images, documents, etc.)
└── README.md           # This file
```

## 🎨 Sections

1. **Hero Section** - Animated typing effect, terminal window, social links
2. **About Me** - Profile placeholder, animated statistics, career goals
3. **Skills** - Categorized skill cards with progress bars
4. **Experience** - Vertical timeline with animated connectors
5. **Projects** - Premium project cards with hover effects
6. **Certifications** - Glowing certification cards
7. **Resume** - Download CV button with preview
8. **Cybersecurity Interests** - Floating cards with icons
9. **Contact** - Contact form and social links
10. **Footer** - Minimal futuristic footer with social links

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS variables, Flexbox, Grid
- **Vanilla JavaScript** - No frameworks, pure JS for interactivity
- **Font Awesome** - Icons
- **Google Fonts** - Orbitron, Rajdhani, Fira Code

## 📦 Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. No build process or dependencies required!

## 🎯 Customization

### Personal Information

Edit the following in `index.html`:
- Name and role in the Hero section
- Social media links
- About Me text
- Skills and progress percentages
- Experience timeline
- Project details
- Certifications
- Contact information

### Colors

Edit CSS variables in `style.css`:
```css
:root {
    --primary-color: #00ff88;
    --secondary-color: #00d4ff;
    --accent-color: #a855f7;
    --bg-dark: #0a0a0f;
    /* ... more variables */
}
```

### Adding Your CV

1. Place your CV file in the `assets/` folder
2. Update the download link in the Resume section:
```html
<a href="assets/your-cv.pdf" class="btn btn-primary btn-lg">
    <i class="fas fa-download"></i> Download Full CV
</a>
```

### Adding Profile Image

1. Place your profile image in the `assets/` folder
2. Update the About section in `index.html`:
```html
<div class="about-image">
    <img src="assets/your-photo.jpg" alt="Collins Kaveva" class="profile-img">
</div>
```

Add corresponding CSS in `style.css`:
```css
.profile-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 20px;
}
```

## 🌐 Deployment

### GitHub Pages

1. Push this repository to GitHub
2. Go to repository Settings > Pages
3. Select the main branch as source
4. Your portfolio will be live at `https://yourusername.github.io/cybersecurity-portfolio`

### Netlify

1. Drag and drop the project folder to Netlify
2. Your site will be live instantly

### Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel` in the project directory
3. Follow the prompts

## 📱 Responsive Breakpoints

- Desktop: 1024px and above
- Tablet: 768px - 1023px
- Mobile: 320px - 767px

## ✨ Key Features Explained

### Typing Animation
Automatically cycles through different titles in the Hero section.

### Scroll Reveal
Elements animate in as you scroll down the page.

### Skill Progress Bars
Animate when scrolled into view.

### Animated Counters
Statistics count up when visible.

### Terminal Window
Displays a fake terminal with security commands.

### Particle Background
Floating particles create a dynamic cyber atmosphere.

### Cyber Grid
Animated grid background moves continuously.

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📝 License

This portfolio is free to use and modify for personal projects.

## 👤 Author

**Collins Kaveva**
- GitHub: [@collo-kaveva](https://github.com/collo-kaveva)
- LinkedIn: [Collins Kaveva](https://www.linkedin.com/in/collins-kaveva-9b890a324/)
- Email: ckaveva@gmail.com

## 🙏 Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- Cybersecurity community for inspiration

---

Built with ❤️ for the cybersecurity community

# 🎨 Prem Giri - Portfolio Website

A modern, animated, and fully responsive portfolio website showcasing your skills, projects, and experience as a Full Stack Developer, QA Engineer, and AI Integration Specialist.

## ✨ Features

### Design & Animations
- **Animated Background**: Floating gradient particles that create an immersive experience
- **Smooth Scrolling**: Seamless navigation between sections
- **Typing Effect**: Dynamic hero subtitle with rotating phrases
- **Fade-in Animations**: Elements animate into view as you scroll
- **Hover Effects**: Interactive cards and buttons with smooth transitions
- **Floating Cards**: Animated skill indicators around profile
- **Parallax Effects**: Subtle depth with scroll-based movements

### Sections
1. **Hero Section**: Eye-catching introduction with animated profile and social links
2. **About Section**: Professional summary with education, location, and language info
3. **Skills Section**: Categorized technical skills with visual cards
4. **Projects Section**: Featured projects with technologies and descriptions
5. **Certifications**: Professional certifications display
6. **Contact Section**: Contact information and functional email form

### Responsive Design
- Fully mobile-responsive
- Hamburger menu for mobile devices
- Optimized layouts for all screen sizes
- Touch-friendly interactions

## 🚀 Quick Start

### Option 1: Open Directly
1. Navigate to `C:\Project 1`
2. Double-click `index.html` to open in your browser

### Option 2: Use Live Server (Recommended)
1. Install VS Code extension: "Live Server"
2. Right-click `index.html`
3. Select "Open with Live Server"

## 📁 File Structure

```
C:\Project 1\
├── index.html      # Main HTML structure
├── styles.css      # All styling and animations
├── script.js       # Interactive functionality
└── README.md       # This file
```

## 🎨 Customization Guide

### 1. Update Personal Information

**Contact Details** (in `index.html`):
```html
<!-- Search for these and update: -->
Email: premgiri44444@gmail.com
Phone: +91 9767665475
Location: Pune, Maharashtra
```

**Social Media Links**:
```html
<!-- Find the social-links section and update href attributes: -->
<a href="YOUR_LINKEDIN_URL" class="social-link">
<a href="YOUR_GITHUB_URL" class="social-link">
```

### 2. Customize Colors

Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #6366f1;      /* Change primary color */
    --secondary-color: #8b5cf6;    /* Change secondary color */
    --accent-color: #ec4899;       /* Change accent color */
}
```

### 3. Add Your Photo

Replace the icon with your actual photo:
1. Add your photo to the project folder (e.g., `profile.jpg`)
2. In `index.html`, find the `.inner-circle` div:
```html
<!-- Replace: -->
<i class="fas fa-user-tie"></i>
<!-- With: -->
<img src="profile.jpg" alt="Prem Giri" style="width: 100%; height: 100%; border-radius: 50%; object-fit: cover;">
```

### 4. Update Projects

In `index.html`, find the `.projects-grid` section and modify:
```html
<div class="project-card">
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Your project description...</p>
        <div class="project-tech">
            <span>Technology 1</span>
            <span>Technology 2</span>
        </div>
        <div class="project-links">
            <a href="YOUR_LIVE_DEMO_URL">Live Demo</a>
            <a href="YOUR_GITHUB_URL">Source Code</a>
        </div>
    </div>
</div>
```

### 5. Modify Skills

Update skills in the `.skills-grid` section:
```html
<div class="skill-tags">
    <span class="skill-tag">Your Skill</span>
    <!-- Add more as needed -->
</div>
```

### 6. Change Typing Animation

Edit the phrases in `script.js`:
```javascript
const phrases = [
    'Your Role 1',
    'Your Role 2',
    'Your Role 3'
];
```

## 🎯 Features Breakdown

### Interactive Elements
- **Navigation**: Auto-highlights current section
- **Mobile Menu**: Responsive hamburger menu
- **Smooth Scroll**: Click any nav link for smooth scrolling
- **Form**: Email form that opens default mail client
- **Animations**: Scroll-triggered fade-in effects

### Performance Optimizations
- Efficient CSS animations using transforms
- Intersection Observer for scroll animations
- Minimal JavaScript for fast loading
- Optimized for 60fps animations

## 📱 Browser Compatibility

Tested and working on:
- ✅ Chrome (Recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Flexbox & Grid
- **JavaScript (ES6+)**: Interactive features
- **Font Awesome 6**: Icon library
- **Google Fonts**: Inter font family

## 💡 Tips & Tricks

### 1. Add More Projects
Copy an existing `.project-card` div and paste it in the `.projects-grid` section.

### 2. Change Animation Speed
In `styles.css`, modify animation durations:
```css
animation: fadeInUp 0.8s ease-out; /* Change 0.8s to your preferred speed */
```

### 3. Disable Animations
If you want to disable animations, comment out the Intersection Observer code in `script.js`.

### 4. Add Blog Section
You can easily add a new section by following the existing section patterns in `index.html`.

## 📧 Contact Form Setup

The contact form currently uses `mailto:` which opens the user's default email client. 

**To use a backend service:**
1. Sign up for a service like Formspree, EmailJS, or Netlify Forms
2. Update the form submission handler in `script.js`
3. Follow the service's integration guide

## 🎨 Color Schemes (Presets)

Try these color combinations by updating CSS variables:

**Ocean Blue:**
```css
--primary-color: #0ea5e9;
--secondary-color: #06b6d4;
--accent-color: #8b5cf6;
```

**Sunset Orange:**
```css
--primary-color: #f97316;
--secondary-color: #fb923c;
--accent-color: #ec4899;
```

**Forest Green:**
```css
--primary-color: #10b981;
--secondary-color: #059669;
--accent-color: #8b5cf6;
```

## 🚀 Deployment Options

### GitHub Pages (Free)
1. Create a GitHub repository
2. Push these files to the repository
3. Go to Settings → Pages
4. Select main branch as source
5. Your site will be live at `username.github.io/repo-name`

### Netlify (Free)
1. Create account at netlify.com
2. Drag and drop the project folder
3. Your site will be live instantly

### Vercel (Free)
1. Create account at vercel.com
2. Import from GitHub or upload files
3. Deploy with one click

## 🐛 Troubleshooting

**Animations not working:**
- Clear browser cache (Ctrl+Shift+R)
- Check browser console for errors

**Mobile menu not closing:**
- Ensure `script.js` is properly loaded
- Check for JavaScript errors in console

**Form not working:**
- Verify email address in `index.html` is correct
- Check if browser allows `mailto:` links

## 📝 Next Steps

1. ✅ Customize content with your information
2. ✅ Add your actual profile photo
3. ✅ Update project links
4. ✅ Add your social media URLs
5. ✅ Test on different devices
6. ✅ Deploy to hosting platform
7. ✅ Share with the world!

## 🤝 Credits

Created by Prem Giri
- Email: premgiri44444@gmail.com
- Location: Pune, Maharashtra

---

**Made with ❤️ and lots of ☕**

Need help customizing? Feel free to reach out!
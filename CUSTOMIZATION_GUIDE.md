# 🎯 Quick Customization Checklist

Use this checklist to personalize your portfolio step by step!

## ⚡ 5-Minute Quick Start

### 1. Update Your Name & Contact (index.html)
- [ ] Line 6: Update page title
- [ ] Line 42: Update "Prem Giri" with your name
- [ ] Line 53: Update email link
- [ ] Line 56: Update phone link
- [ ] Search and replace "premgiri44444@gmail.com" with your email
- [ ] Search and replace "+91 9767665475" with your phone

### 2. Add Social Media Links (index.html)
Find the social links section (around line 53-62) and update:
```html
<a href="https://linkedin.com/in/YOUR_USERNAME" class="social-link">
<a href="https://github.com/YOUR_USERNAME" class="social-link">
```

### 3. Update About Section (index.html)
- [ ] Line 106-119: Update your professional summary
- [ ] Line 127-132: Update education details
- [ ] Line 137-141: Update location
- [ ] Line 146-150: Update languages

### 4. Customize Projects (index.html)
For each project (starting around line 280):
- [ ] Update project name
- [ ] Update description
- [ ] Update technologies used
- [ ] Add GitHub/demo links

### 5. Add Your Photo
Replace this section (around line 70):
```html
<div class="inner-circle">
    <i class="fas fa-user-tie"></i>
</div>
```

With:
```html
<div class="inner-circle">
    <img src="your-photo.jpg" alt="Your Name" 
         style="width: 100%; height: 100%; border-radius: 50%; object-fit: cover;">
</div>
```

## 🎨 30-Minute Customization

### 1. Change Color Scheme (styles.css)
Go to line 8-15 and update:
```css
:root {
    --primary-color: #YOUR_COLOR;      /* Main theme color */
    --secondary-color: #YOUR_COLOR;    /* Secondary theme */
    --accent-color: #YOUR_COLOR;       /* Accent highlights */
}
```

**Popular Color Schemes:**
```css
/* Purple & Pink (Current) */
--primary-color: #6366f1;
--secondary-color: #8b5cf6;
--accent-color: #ec4899;

/* Blue & Cyan */
--primary-color: #0ea5e9;
--secondary-color: #06b6d4;
--accent-color: #3b82f6;

/* Green & Teal */
--primary-color: #10b981;
--secondary-color: #14b8a6;
--accent-color: #059669;

/* Orange & Red */
--primary-color: #f97316;
--secondary-color: #fb923c;
--accent-color: #ef4444;
```

### 2. Update Typing Animation (script.js)
Around line 16-22, customize the phrases:
```javascript
const phrases = [
    'Your Job Title',
    'Your Specialty',
    'Your Passion',
    'Your Skills'
];
```

### 3. Add More Skills (index.html)
Copy this template for each skill category:
```html
<div class="skill-category">
    <div class="category-icon">
        <i class="fas fa-ICON_NAME"></i>
    </div>
    <h3>Category Name</h3>
    <div class="skill-tags">
        <span class="skill-tag">Skill 1</span>
        <span class="skill-tag">Skill 2</span>
        <span class="skill-tag">Skill 3</span>
    </div>
</div>
```

**Icon Names (replace ICON_NAME):**
- laptop-code (Frontend)
- server (Backend)
- database (Database)
- robot (AI/ML)
- bug (Testing)
- tools (DevOps)
- mobile-alt (Mobile)
- paint-brush (Design)

### 4. Add More Projects (index.html)
Copy this entire block for each new project:
```html
<div class="project-card">
    <div class="project-image">
        <div class="project-overlay">
            <i class="fas fa-code"></i> <!-- Change icon -->
        </div>
    </div>
    <div class="project-content">
        <h3>Project Name</h3>
        <p>
            Brief description of your project. What problem does it solve?
            What technologies did you use?
        </p>
        <div class="project-tech">
            <span>Tech 1</span>
            <span>Tech 2</span>
            <span>Tech 3</span>
        </div>
        <div class="project-links">
            <a href="#" class="project-link">
                <i class="fas fa-external-link-alt"></i>
                Live Demo
            </a>
            <a href="#" class="project-link">
                <i class="fab fa-github"></i>
                Source Code
            </a>
        </div>
    </div>
</div>
```

**Project Icons:**
- fa-code (General coding)
- fa-mobile-alt (Mobile app)
- fa-shopping-cart (E-commerce)
- fa-chart-line (Analytics)
- fa-robot (AI project)
- fa-gamepad (Game)
- fa-graduation-cap (Educational)

### 5. Customize Statistics (index.html)
Around line 121-133, update your stats:
```html
<div class="stat-item">
    <h4>NUMBER</h4>
    <p>Description</p>
</div>
```

## 🚀 Advanced Customization

### 1. Add a Blog/Articles Section

After the certifications section, add:
```html
<section class="blog">
    <div class="container">
        <h2 class="section-title">Latest Articles</h2>
        <div class="projects-grid">
            <div class="project-card">
                <div class="project-content">
                    <h3>Article Title</h3>
                    <p>Article excerpt or description...</p>
                    <div class="project-meta">
                        <span><i class="fas fa-calendar"></i> Date</span>
                        <span><i class="fas fa-clock"></i> 5 min read</span>
                    </div>
                    <div class="project-links">
                        <a href="#" class="project-link">
                            <i class="fas fa-arrow-right"></i>
                            Read More
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>
```

Then add CSS:
```css
.blog {
    padding: 5rem 0;
    background: linear-gradient(to bottom, var(--darker-bg), var(--dark-bg));
}
```

### 2. Add Testimonials Section

```html
<section class="testimonials">
    <div class="container">
        <h2 class="section-title">What People Say</h2>
        <div class="cert-grid">
            <div class="cert-card">
                <p>"Quote from colleague or client..."</p>
                <h3>Person Name</h3>
                <span class="cert-date">Position, Company</span>
            </div>
        </div>
    </div>
</section>
```

### 3. Change Font

Add to the `<head>` in index.html:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

Update in styles.css:
```css
body {
    font-family: 'Poppins', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}
```

### 4. Add Download Resume Button

In the hero section buttons:
```html
<a href="path/to/your-resume.pdf" download class="btn btn-secondary">
    <span>Download Resume</span>
    <i class="fas fa-download"></i>
</a>
```

## 📱 Testing Checklist

Before going live, test these:

### Desktop (Chrome, Firefox, Safari, Edge)
- [ ] All sections load properly
- [ ] Navigation works smoothly
- [ ] Animations play correctly
- [ ] All links work
- [ ] Contact form opens email client
- [ ] No console errors

### Mobile (Phone & Tablet)
- [ ] Hamburger menu opens/closes
- [ ] Text is readable
- [ ] Buttons are tappable
- [ ] Images load properly
- [ ] Scrolling is smooth
- [ ] No horizontal scroll

### Performance
- [ ] Page loads in under 3 seconds
- [ ] Animations are smooth (60fps)
- [ ] No layout shifts
- [ ] Images are optimized

## 🎨 Design Tips

### Colors
- Use 3 main colors maximum
- Ensure good contrast for readability
- Test with colorblind simulators

### Typography
- Keep font sizes readable (16px minimum for body)
- Use max 2-3 font families
- Maintain consistent heading hierarchy

### Images
- Optimize images (use TinyPNG or similar)
- Max file size: 100KB for web
- Use WebP format when possible

### Spacing
- Maintain consistent spacing
- Use multiples of 8px (8, 16, 24, 32, etc.)
- Give elements room to breathe

## 🔧 Common Modifications

### Change Background
```css
.bg-animation {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

### Adjust Animation Speed
```css
.particle {
    animation: float 15s infinite ease-in-out; /* Change 15s */
}
```

### Change Button Style
```css
.btn-primary {
    border-radius: 8px; /* From 50px for sharp corners */
    padding: 1rem 2.5rem;
}
```

### Add Background Pattern
```css
body {
    background-image: url('data:image/svg+xml,...'); /* Add pattern */
}
```

## 📦 Before Deployment

- [ ] Test on multiple browsers
- [ ] Test on mobile devices
- [ ] Compress images
- [ ] Minify CSS/JS (optional)
- [ ] Add favicon.ico
- [ ] Add Open Graph meta tags
- [ ] Set up analytics (Google Analytics)
- [ ] Add sitemap.xml
- [ ] Test page speed (PageSpeed Insights)

## 🎓 Learning Resources

- **HTML/CSS**: MDN Web Docs
- **JavaScript**: javascript.info
- **Design**: Dribbble, Behance
- **Icons**: Font Awesome, Heroicons
- **Colors**: Coolors.co, Adobe Color
- **Fonts**: Google Fonts

---

**Remember**: Your portfolio is never "done" - keep updating it with new projects and skills!

Good luck! 🚀
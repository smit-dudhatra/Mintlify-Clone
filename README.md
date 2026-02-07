# Mintlify-Inspired Documentation Platform

A desktop-first documentation-style website inspired by Mintlify, built with pure HTML and CSS. This project focuses on content structure, readability, and layout accuracy.

## 📋 Project Overview

This project recreates a documentation platform similar to Mintlify's website, emphasizing clean structure, intelligent organization, and modern design patterns used by leading documentation platforms.

## 🎯 Features

- **Pure HTML & CSS** - No JavaScript, frameworks, or libraries
- **Desktop-optimized** - Built for desktop viewing (1200px+)
- **Dark theme** - Modern dark interface with emerald/teal accents
- **Documentation-first** - Sidebar navigation and content card layouts
- **10 comprehensive sections** - Complete platform structure
- **Image placeholders** - Red div placeholders for easy image replacement

## 📁 File Structure

```
project/
├── index.html          # Main HTML structure
├── style.css          # Complete styling
└── README.md          # Documentation
```

## 🚀 Getting Started

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Text editor (VS Code, Sublime Text, etc.)

### Installation

1. Download all three files to the same directory
2. Open `index.html` in your web browser
3. Or use a local development server:

```bash
# Python 3
python -m http.server 8000

# Node.js
npx http-server
```

Visit `http://localhost:8000` in your browser.

## 📐 Page Sections

### 1. **Top Navigation Bar**
- Mintlify logo with icon
- Navigation links: Resources, Documentation, Customers, Blog, Pricing
- Right-aligned: Contact sales, Log in, Get Started CTA
- Sticky positioning with backdrop blur

### 2. **Hero Section**
- Large headline: "The Intelligent Knowledge Platform"
- Descriptive subtitle
- Email input + CTA button combo
- Full-width background illustration (aurora/gradient effect)

### 3. **Documentation Preview Section**
- Left sidebar navigation (280px wide)
- Collapsible menu structure
- Main content area with cards
- 4 feature cards in 2x2 grid
- Dark background with subtle borders

### 4. **Trusted By / Logos**
- 8 company logos in single row
- Includes: ANTHROPIC, Coinbase, Microsoft, ByteDance, Hashicorp, X, PayPal, Roblox
- Muted color scheme

### 5. **Feature Highlights**
- "Built for the intelligence age" section title
- Two alternating layouts (text-left/image-right and vice versa)
- Feature labels (DEVELOPER EXPERIENCE, KNOWLEDGE MANAGEMENT)
- Large descriptive text with visuals

### 6. **Intelligent Assistant / UI Preview**
- Centered layout
- "INTELLIGENT" label
- Large UI mockup showcase
- Feature description

### 7. **Enterprise Features Section**
- "ENTERPRISE READINESS" badge
- Main heading: "Bring intelligence to enterprise knowledge"
- 2-column feature cards
- Security and compliance highlights
- "Schedule a demo" CTA

### 8. **Stats Section**
- Left: Statistics (2M+ developers, 3+ years)
- Right: Large visual/illustration
- Company logos row
- Dark background

### 9. **Case Studies / Customer Stories**
- Section title: "Unlock knowledge for any industry"
- 4-column card grid
- Image headers with content below
- Colored accent cards (cyan, purple)
- "Read story" links

### 10. **Final Call-To-Action**
- Large centered headline
- Dual CTA buttons (white and outline)
- Feature checkmarks
- Gradient background

### 11. **Footer**
- Brand section with social links (LinkedIn, X, YouTube)
- 4 columns: Product, Resources, Company, Privacy/Legal
- Bottom bar with copyright and additional links

## 🎨 Design System

### Color Palette

```css
/* Backgrounds */
Primary Background: #0a0a0f
Secondary Background: rgba(255, 255, 255, 0.02)
Card Background: rgba(0, 0, 0, 0.4)

/* Accent Colors */
Primary Accent (Teal): #00d4aa
Hover Accent: rgba(0, 212, 170, 0.4)

/* Text Colors */
Primary Text: #ffffff
Secondary Text: rgba(255, 255, 255, 0.7)
Tertiary Text: rgba(255, 255, 255, 0.6)
Muted Text: rgba(255, 255, 255, 0.4)

/* Borders */
Border Color: rgba(255, 255, 255, 0.08)
```

### Typography

```css
/* Headings */
Hero H1: 72px, weight 600, -0.03em letter-spacing
Section Title: 48px, weight 600, -0.02em letter-spacing
Feature H2: 40px, weight 600, -0.02em letter-spacing

/* Body Text */
Large Body: 20px, line-height 1.6
Standard Body: 16-18px, line-height 1.6-1.7
Small Text: 14px, line-height 1.6

/* Font Stack */
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Inter', 
             'Roboto', 'Helvetica Neue', sans-serif
```

### Component Styles

**Buttons:**
- Primary: Teal background (#00d4aa), black text
- Outline: Transparent with 2px border
- Border radius: 8px
- Padding: 10-16px vertical, 20-40px horizontal

**Cards:**
- Background: rgba(255, 255, 255, 0.02-0.03)
- Border: 1px solid rgba(255, 255, 255, 0.08)
- Border radius: 12-16px
- Padding: 24-40px

**Input Fields:**
- Background: rgba(255, 255, 255, 0.1)
- Border: 1px solid rgba(255, 255, 255, 0.15)
- Border radius: 8px
- Placeholder: rgba(255, 255, 255, 0.5)

## 🖼️ Adding Images

Replace red placeholder divs with actual images:

### Example Replacement

**Before:**
```html
<div class="image-placeholder" style="height: 500px;"></div>
```

**After:**
```html
<img src="images/hero-background.png" alt="Hero Background">
```

### Recommended Image Sizes

| Section | Dimensions | Format |
|---------|-----------|---------|
| Hero Background | 1920px × 800px | WebP/PNG |
| Feature Visuals | 700px × 350px | WebP/PNG |
| Doc Card Icons | 48px × 48px | SVG/PNG |
| Case Study Images | 400px × 250px | WebP/JPG |
| Stats Visual | 600px × 400px | WebP/PNG |
| Assistant Preview | 1200px × 500px | WebP/PNG |

### Image Optimization

1. Use WebP format for better compression
2. Optimize with tools like:
   - [Squoosh.app](https://squoosh.app)
   - [TinyPNG](https://tinypng.com)
   - ImageOptim (Mac)
3. Use SVG for icons and logos
4. Include appropriate `alt` text for accessibility

## 🎯 Customization Guide

### Changing Brand Colors

```css
/* In style.css, replace #00d4aa with your brand color */
.btn-primary {
    background-color: #YOUR-COLOR;
}

.feature-label {
    color: #YOUR-COLOR;
}
```

### Adjusting Layout Widths

```css
.container {
    max-width: 1200px; /* Change to your preferred width */
}

.doc-sidebar {
    /* Change sidebar width */
    width: 280px;
}
```

### Modifying Grid Layouts

```css
/* Change case studies from 4 to 3 columns */
.case-grid {
    grid-template-columns: repeat(3, 1fr);
}

/* Change testimonials layout */
.doc-cards {
    grid-template-columns: repeat(3, 1fr); /* from 2 to 3 */
}
```

### Content Updates

#### Update Company Name
Search and replace "mintlify" throughout `index.html`

#### Update Navigation Links
Edit lines 19-24 in `index.html`:
```html
<a href="#your-link">Your Link</a>
```

#### Update Trusted By Logos
Edit lines 59-66 in `index.html`

#### Update Footer Content
Edit lines 394-450 in `index.html`

## 🔧 Advanced Customization

### Adding Google Fonts

```html
<!-- In index.html <head> -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
```

```css
/* In style.css */
body {
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
}
```

### Adding Hover Effects

```css
/* Example: Card hover effects */
.doc-card {
    transition: all 0.3s ease;
}

.doc-card:hover {
    transform: translateY(-4px);
    border-color: #00d4aa;
    box-shadow: 0 8px 24px rgba(0, 212, 170, 0.15);
}
```

### Creating Custom Feature Labels

```css
.feature-label.security {
    color: #ff6b6b;
}

.feature-label.performance {
    color: #4ecdc4;
}
```

## 📱 Browser Support

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Opera 76+

## ✨ Key Features Implemented

- ✅ Semantic HTML5 structure
- ✅ CSS Grid and Flexbox layouts
- ✅ Sticky navigation with backdrop blur
- ✅ Documentation-style sidebar navigation
- ✅ Multi-column card grids
- ✅ Consistent spacing system
- ✅ Accessible color contrast ratios
- ✅ Hover states on interactive elements
- ✅ Clean, organized CSS structure

## 📝 Best Practices

1. **Accessibility**: Always add `alt` attributes to images
2. **Performance**: Optimize images before deployment
3. **Consistency**: Use CSS variables for repeated values
4. **Maintainability**: Keep HTML semantic and CSS organized
5. **SEO**: Use proper heading hierarchy (h1 → h2 → h3)

## 🚦 Deployment Checklist

- [ ] Replace all image placeholders
- [ ] Update all text content
- [ ] Customize colors to match your brand
- [ ] Update navigation links
- [ ] Add your logo
- [ ] Update footer information
- [ ] Test in multiple browsers
- [ ] Optimize images for web
- [ ] Add meta tags for SEO
- [ ] Test all links

## 🎓 Learning Resources

- [CSS Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Flexbox Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Web Accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/)
- [Color Contrast Checker](https://webaim.org/resources/contrastchecker/)

## 📄 License

Free to use for personal and commercial projects.

## 🙏 Credits

Design inspiration: [Mintlify.com](https://mintlify.com)

---

**Built for modern documentation platforms**
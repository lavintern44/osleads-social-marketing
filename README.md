# OsLeads.ai Brand Identity Design Package

## 📦 Package Contents

This folder contains the complete brand identity design system for **OsLeads.ai**, an AI-First Development Agency.

## 📁 File Structure

```
osleads ui/
├── brand-identity-guide.md          # Complete brand guidelines (this file)
├── brand-showcase.html              # Interactive design system showcase
├── logo-examples.html               # Logo variations and usage guidelines
├── README.md                        # This file
└── assets/
    ├── osleads-logo-primary.svg     # Primary logo (light background)
    ├── osleads-logo-dark.svg        # Dark background logo
    └── osleads-design-system.css    # Complete CSS design tokens
```

## 🚀 Quick Start

### View the Brand Showcase
Open `brand-showcase.html` in your browser to see:
- Logo variations
- Complete color palette
- Typography scale
- Button styles
- Brand gradients
- Micro-animations

### View Logo Examples
Open `logo-examples.html` to see:
- All logo variations
- Usage guidelines
- Download options for SVG files

### Read the Brand Guide
Open `brand-identity-guide.md` for comprehensive documentation on:
- Logo specifications
- Color palette with hex codes
- Typography guidelines
- Visual elements
- Animation principles
- Brand voice & messaging
- Usage do's and don'ts

## 🎨 Quick Reference

### Brand Colors
- **Brand Blue**: `#2563EB` - Primary CTAs, links, interactive elements
- **Deep Navy**: `#0F172A` - Text, dark backgrounds, headers
- **Cyan/Teal**: `#14B8A6` - Accents, gradients, secondary highlights
- **Light Background**: `#F8FAFC` - Page backgrounds

### Typography
- **Font Family**: Inter (Google Fonts)
- **Weights**: 300, 400, 500, 600, 700, 800
- **Display**: 64px / 800 weight
- **Body**: 16px / 400 weight

### Logo Usage
- **Primary**: Navy "OsLeads" + Blue ".ai" on light backgrounds
- **Dark**: White "OsLeads" + Teal ".ai" on dark backgrounds
- **Minimum Size**: 120px width (digital)

## 💻 Using the Design System

### In HTML
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="assets/osleads-design-system.css">
</head>
<body>
    <!-- Logo -->
    <div class="logo">
        <span class="logo-osleads">OsLeads</span><span class="logo-ai">.ai</span>
    </div>

    <!-- Primary Button -->
    <button class="btn btn-primary">Start Your Project</button>

    <!-- Card -->
    <div class="card">
        <h3 class="card-title">AI Solutions</h3>
        <p class="card-description">Enterprise-grade AI development</p>
    </div>
</body>
</html>
```

### In CSS
Import the design system:
```css
@import url('assets/osleads-design-system.css');

/* Use design tokens */
.custom-element {
    color: var(--color-brand-blue);
    font-weight: var(--font-weight-bold);
    padding: var(--spacing-lg);
    border-radius: var(--radius-md);
}
```

## 📐 Design Principles

1. **Modern & Clean**: Embrace white space and minimalism
2. **High Contrast**: Ensure accessibility with proper color contrast
3. **Purposeful Animation**: Use motion to enhance UX, not distract
4. **Consistent Typography**: Maintain strict type hierarchy
5. **Professional**: Enterprise-grade quality in every detail

## 🎯 Brand Voice

- **Tone**: Professional yet approachable
- **Style**: Confident but not arrogant
- **Content**: Technical without jargon overload
- **Focus**: Action-oriented and results-focused

### Key Messages
- "Faster. User-friendly. AI-powered."
- "Enterprise Solutions at AI Speed"
- "Where AI Meets Enterprise Excellence"

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px

## 🔧 Tools & Technologies

- **HTML5** for semantic structure
- **CSS3** with custom properties (CSS variables)
- **SVG** for scalable logos
- **Google Fonts** for Inter typography
- **Modern animations** using CSS keyframes

## 📄 File Formats

### Logos
- **SVG Format**: Vector-based, infinitely scalable, recommended for web
- **HTML/CSS Logos**: Embedded directly in code for easy customization

### Design System
- **CSS File**: Complete design tokens and component library
- **HTML Examples**: Interactive showcases and documentation

## 🚫 Usage Restrictions

### DO NOT:
- ❌ Distort or stretch the logo
- ❌ Use colors outside the defined palette
- ❌ Apply gradients or effects to the logo
- ❌ Use low-contrast color combinations
- ❌ Change the relationship between "OsLeads" and ".ai"
- ❌ Use serif fonts for digital applications

### DO:
- ✅ Maintain proper clear space around the logo
- ✅ Use approved color combinations
- ✅ Ensure accessibility standards
- ✅ Keep designs clean and minimal
- ✅ Use animations purposefully

## 📞 Contact Information

**Company**: OsLeads.ai  
**Email**: hello@osleads.ai  
**Location**: Bhopal, India  
**Social**: LinkedIn, X (Twitter), Instagram

## 📅 Version History

- **v1.0** - December 2025 - Initial brand identity design system

---

## 🎓 Additional Resources

### For Designers
- Review `brand-showcase.html` for visual design system
- Use `logo-examples.html` to understand logo applications
- Reference `brand-identity-guide.md` for detailed specifications

### For Developers
- Import `assets/osleads-design-system.css` for all CSS variables
- Use provided class names for consistent styling
- Reference design tokens for custom components

### For Marketers
- Follow brand voice guidelines in `brand-identity-guide.md`
- Use approved messaging and taglines
- Ensure all materials maintain brand consistency

---

**Need Help?**  
For questions about the brand identity or usage guidelines, contact: hello@osleads.ai

**License**  
All brand assets are proprietary to OsLeads.ai. Use only with permission.

---

*Generated: December 2025*  
*Brand Identity Design by Antigravity AI*

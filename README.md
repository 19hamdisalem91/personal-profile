# OptiMaMed - Professional Software Consulting Website

A professional static website for OptiMaMed, providing software consulting services for medical practices.

## Overview

This is a static website built with vanilla HTML, CSS, and JavaScript. It features:
- Professional minimal/tech design
- Fully responsive layout
- SEO optimized with structured data
- Privacy policy and terms of service pages
- Contact information and form

## Project Structure

```
/
├── index.html           # Main landing page
├── privacy.html         # Privacy policy
├── terms.html          # Terms of service
├── css/
│   └── style.css       # All styling
├── js/
│   └── main.js         # Interactions and animations
├── assets/
│   ├── logo.svg        # Company logo
│   └── favicon.ico     # Browser icon (to be added)
└── README.md           # This file
```

## Local Testing

### Option 1: Open in Browser
Simply open `index.html` in your web browser.

### Option 2: Local Server (Recommended)
Run a local web server to test:

```bash
# Using Python 3
python3 -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js (if you have http-server installed)
npx http-server -p 8000
```

Then visit `http://localhost:8000` in your browser.

## Deployment to Dokploy

### Prerequisites
- Git repository connected to Dokploy
- Domain configured: optimamed.net

### Deployment Steps

1. **Commit and Push Code**
   ```bash
   git add .
   git commit -m "Initial OptiMaMed website"
   git push origin main
   ```

2. **Configure Dokploy**
   - Go to your Dokploy dashboard
   - Create a new service
   - Select **"Static"** as the build type
   - Enable **"Single Page Application (SPA)"** option
   - Set **Output Directory** to `.` (root)
   - Connect your Git repository
   - Set branch to `main`

3. **Domain Configuration**
   - In Dokploy service settings, add domain: `optimamed.net`
   - Ensure DNS is configured:
     - A record pointing to your VPS IP
     - Or CNAME if using a subdomain

4. **Deploy**
   - Click "Deploy" in Dokploy
   - Wait for deployment to complete
   - SSL certificate will be automatically provisioned

5. **Verify**
   - Visit https://optimamed.net
   - Check that all pages load correctly
   - Test responsiveness on mobile devices
   - Verify all links work

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Features

### Design
- Modern minimal/tech aesthetic
- Blue color scheme (#2563eb)
- Responsive mobile-first design
- Smooth scrolling and animations
- Professional typography

### SEO
- Proper HTML5 semantic markup
- Meta tags and Open Graph tags
- Structured data (JSON-LD)
- Optimized for search engines

### Sections
- Hero with clear value proposition
- About section with company values
- Services with detailed descriptions
- Contact section with form and info
- Footer with legal links

## Customization

### Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --primary-color: #2563eb;
    --primary-dark: #1e40af;
    --primary-light: #3b82f6;
    /* ... */
}
```

### Content
Edit the HTML files directly to update text, services, or contact information.

### Logo
Replace `assets/logo.svg` with your own logo while maintaining similar dimensions.

## Contact

**OptiMaMed**
- Email: hamdi.ghodbane@outlook.com
- Phone: +216 23 003 003
- Location: Tunisia
- Website: https://optimamed.net

## License

Copyright © 2026 OptiMaMed. All rights reserved.

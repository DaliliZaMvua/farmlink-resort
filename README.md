# 🌿 Farmlink Gardens Resort - Professional Website

A modern, fully-responsive website for **Farmlink Gardens Resort** - a premier family destination in Maua, Meru County, Kenya offering swimming pools, restaurant services, event venues, and outdoor experiences.

## 📋 Overview

This is a professional, SEO-optimized website built with HTML5, CSS3, and vanilla JavaScript. It showcases all services offered by Farmlink Gardens Resort with a clean, modern design that works perfectly on all devices.

**Location:** Kaathene Market, Maua, Meru County, Kenya  
**Contact:** +254 725 960 853  
**Email:** josephmutharimi@gmail.com

## ✨ Key Features

### 🎯 Core Functionality
- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI/UX** - Clean, professional, and user-friendly interface
- **WhatsApp Integration** - Direct WhatsApp booking system with formatted messages
- **Smooth Navigation** - Sticky navigation with smooth scrolling
- **SEO Optimized** - Schema markup, meta tags, and structured data
- **Performance Optimized** - Fast loading times and efficient code
- **Mobile Menu** - Hamburger menu for mobile devices

### 📱 Services Showcase
- 🏊 **Swimming Pool** (Adults & Kids)
- 🍽️ **Restaurant & Outdoor Dining**
- 🎉 **Events & Parties** Planning
- 👨‍👩‍👧‍👦 **Kids Playground**
- 🏢 **Meeting & Event Halls**
- 🌳 **Outdoor Experience**

### 📊 Website Sections
1. **Hero Section** - Eye-catching banner with call-to-action
2. **About Us** - Resort description with statistics
3. **Services** - Detailed service cards with features
4. **Gallery** - Image showcase with lightbox effect
5. **Location** - Google Maps integration
6. **Contact & Booking** - Contact info and WhatsApp booking form
7. **Footer** - Links and social media

## 🛠️ Technology Stack

| Technology | Purpose |
|-----------|---------|
| **HTML5** | Semantic structure and accessibility |
| **CSS3** | Modern styling, flexbox, grid, animations |
| **JavaScript (Vanilla)** | Interactivity, form handling, animations |
| **Font Awesome** | Professional icons |
| **Google Fonts** | Beautiful typography |

## 📁 File Structure

```
farmlink-resort/
├── index.html          # Main HTML file
├── styles.css          # Complete CSS styling
├─��� script.js           # JavaScript functionality
├── README.md           # This file
└── assets/
    ├── hero.jpg        # Hero section image
    ├── swimming-pool.jpg
    ├── restaurant.jpg
    ├── playground.jpg
    ├── events.jpg
    └── outdoor.jpg
```

## 🎨 Design System

### Color Palette
- **Primary Color (Dark Green):** `#185a31` - Used for headers, text
- **Secondary Color (Bright Green):** `#25D366` - CTAs, highlights
- **Accent Color (Orange):** `#f39c12` - Secondary highlights
- **Text Dark:** `#333333`
- **Text Light:** `#666666`
- **Background Light:** `#f8f8f8`

### Typography
- **Font Family:** 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
- **Line Height:** 1.6 for readability

### Spacing & Sizing
- **Section Padding:** 80px vertical (responsive)
- **Max Width:** 1200px container
- **Gap/Margins:** 20-50px depending on context

## 🚀 Features in Detail

### 1. **WhatsApp Booking System**
- Collects: Name, Phone, Date, Service Type, Special Requests
- Automatically formats message
- Opens WhatsApp Web/App with pre-filled details
- **No Backend Required** - Works entirely on client-side

### 2. **Responsive Navigation**
- Sticky navbar at top
- Links highlight on active section
- Mobile hamburger menu
- Smooth scrolling to sections

### 3. **Gallery with Lightbox**
- Grid layout that adapts to screen size
- Hover effects with overlay
- Click to open lightbox viewer
- Smooth animations

### 4. **Google Maps Integration**
- Embedded map showing location
- Direct link to open in Google Maps

### 5. **SEO Optimization**
- Meta tags for search engines
- Open Graph tags for social media
- Schema.org structured data (LocalBusiness)
- Semantic HTML structure
- Image alt texts

### 6. **Accessibility**
- Semantic HTML elements
- Proper heading hierarchy
- Alt text on images
- Keyboard navigable
- Focus states on interactive elements

## 📱 Responsive Breakpoints

```css
Desktop:     1200px and above
Tablet:      769px - 1199px
Mobile:      Below 768px
Small Phone: Below 480px
```

## 🔧 Customization Guide

### Change Contact Information
Edit the contact section in `index.html`:
```html
<p><strong>Phone:</strong> +254 725 960 853</p>
<p><strong>Email:</strong> josephmutharimi@gmail.com</p>
```

### Update WhatsApp Number
Find and replace `254725960853` with your WhatsApp Business number (international format, no +).

### Modify Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --primary-color: #185a31;
    --secondary-color: #25D366;
    --accent-color: #f39c12;
}
```

### Add Images
1. Create `assets` folder in root
2. Add images (jpg, png, webp format)
3. Update `src` attributes in HTML

### Update Services
Duplicate a service card in `#services` section and update:
- Icon (Font Awesome class)
- Title and subtitle
- Description
- Features list

## 📊 Form Data Handling

The booking form currently uses WhatsApp for demonstrations. For production:

### Option 1: Email Notifications
```javascript
fetch('/api/send-email', {
    method: 'POST',
    body: JSON.stringify(formData)
});
```

### Option 2: Backend Database
```javascript
fetch('/api/bookings', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(formData)
});
```

### Option 3: Google Forms Integration
Send form data to Google Forms for automatic responses.

## ⚡ Performance Tips

### Image Optimization
- Use WebP format for modern browsers
- Compress images (target < 200KB per image)
- Use appropriate dimensions (don't scale in CSS)
- Implement lazy loading for below-fold images

### Code Optimization
- Minify CSS and JavaScript in production
- Use CSS Grid for modern layouts
- Avoid unnecessary animations
- Optimize font loading

### Hosting Recommendations
- **GitHub Pages** - Free, fast, SSL included
- **Netlify** - Easy deployment, great performance
- **Vercel** - Excellent for static sites
- **Firebase Hosting** - Scalable, fast

## 🔐 Security Considerations

- WhatsApp links are safe (no server connection needed)
- Form data doesn't leave device until submitted to WhatsApp
- Use HTTPS on all production deployments
- Validate phone numbers on server-side if adding backend
- Never store sensitive data in localStorage

## 📊 Analytics Integration

Add Google Analytics by placing before `</head>`:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_ID');
</script>
```

## 🎯 SEO Checklist

- ✅ Meta title and description
- ✅ Structured data (schema.org)
- ✅ Open Graph tags
- ✅ Mobile responsive
- ✅ Fast loading time
- ✅ Semantic HTML
- ✅ Alt text on images
- ✅ Internal linking
- ✅ Sitemap (optional for sites < 50 pages)

## 🐛 Troubleshooting

### WhatsApp link not working
- Check phone number format (must be 12 digits)
- Ensure WhatsApp is installed on device
- Test on different devices/browsers

### Images not loading
- Verify file paths relative to HTML
- Check image file exists in correct folder
- Ensure file names match exactly (case-sensitive)

### Sticky navbar not working
- Check for z-index conflicts
- Ensure position: sticky is supported
- Check CSS isn't being overridden

## 📚 Resources

- **Font Awesome Icons:** https://fontawesome.com/
- **Google Fonts:** https://fonts.google.com/
- **Web.dev SEO Guide:** https://web.dev/lighthouse-seo/
- **MDN Web Docs:** https://developer.mozilla.org/

## 🚀 Deployment Steps

1. **Create GitHub Repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Settings → Pages
   - Source: Main branch
   - Domain: yourrepo.github.io

3. **Custom Domain (Optional)**
   - Update CNAME file
   - Point DNS records to GitHub

4. **SSL Certificate**
   - Automatically provided by GitHub Pages
   - Other hosts provide free SSL too

## 📈 Future Enhancements

- [ ] Online booking system with calendar
- [ ] Payment integration (M-Pesa, Stripe)
- [ ] Guest reviews/testimonials section
- [ ] Blog for updates and news
- [ ] Virtual tour 360° images
- [ ] Multi-language support
- [ ] Live chat widget
- [ ] Mobile app
- [ ] Loyalty program dashboard
- [ ] Email newsletter signup

## 📞 Support & Maintenance

**For Website Updates:**
- Contact: josephmutharimi@gmail.com
- Phone: +254 725 960 853
- Updates: Monthly maintenance recommended

## 📄 License

This website is proprietary to Farmlink Gardens Resort. © 2025 All rights reserved.

## 🤝 Credits

Built with modern web technologies and best practices in:
- Responsive Web Design
- User Experience (UX)
- Search Engine Optimization (SEO)
- Web Performance
- Accessibility (A11y)

---

**🌿 Farmlink Gardens Resort**  
*Relax • Enjoy • Refresh*

Your perfect getaway destination in Maua, Meru County, Kenya.

For more information: https://daliizamvua.github.io/farmlink-resort/

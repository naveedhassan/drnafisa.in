# Nafisa Wellness Clinic Website

**Trusted Care for Every Woman**

A professional, responsive website for Dr. Nafisa Hassan's gynecology clinic in Ranchi, Jharkhand.

## Features

- **Bilingual Support**: Complete Hindi/English language toggle with simple Hindustani (Hindi-Urdu) translations
- **Modern Design**: Clean, professional layout with purple (#4A3B8C) and teal (#3DB39E) color scheme
- **Fully Responsive**: Optimized for mobile, tablet, and desktop devices
- **Single-Page Scrolling**: Smooth navigation with all content on one page
- **Key Sections**:
  - Hero section with doctor's photo and quick contact buttons
  - Comprehensive about section highlighting qualifications and achievements
  - COVID-19 community service story
  - Complete services listing
  - Clinic facilities information
  - Patient testimonials
  - Women's health tips and blog
  - Contact information with WhatsApp and phone buttons

## Project Structure

```
drnafisa.in/
├── index.html             # Main website file
├── css/
│   └── style.css          # All styling and responsive design
├── js/
│   ├── translations.js    # Hindi/English translations
│   └── script.js          # Interactive functionality
├── images/
│   ├── dr-nafisa.jpg      # Doctor's professional photo
│   ├── visiting-card-front.png
│   └── visiting-card-back.png
└── README.md              # This file
```

## Language Toggle Feature

The website supports both English and Hindi (using simple Hindustani - a mix of Hindi-Urdu words that's easy to understand).

### How it works:
1. Click the language toggle button (🌐) in the navigation menu
2. The entire website content switches between English and Hindi
3. Your language preference is saved in the browser (localStorage)
4. When you return to the website, it will remember your language choice

### Adding More Translations:
To add or modify translations, edit `js/translations.js`:

```javascript
const translations = {
    en: {
        key_name: "English text here"
    },
    hi: {
        key_name: "हिंदी टेक्स्ट यहाँ"
    }
}
```

Then add the `data-lang-key` attribute to the HTML element:
```html
<p data-lang-key="key_name">English text here</p>
```

## How to Use

### Local Testing

1. Open `index.html` in any modern web browser
2. The website will work immediately - no server required

### Deploying to Web

#### Option 1: GitHub Pages (Free)
1. Create a GitHub account
2. Create a new repository named `drnafisa.in`
3. Upload all files to the repository
4. Go to Settings > Pages
5. Select main branch and save
6. Your site will be live at `https://yourusername.github.io/drnafisa.in`

#### Option 2: Netlify (Free)
1. Sign up at netlify.com
2. Drag and drop the entire folder
3. Get instant hosting with custom domain support

#### Option 3: Traditional Hosting
1. Purchase hosting from any provider (Hostinger, Bluehost, etc.)
2. Upload all files via FTP to the public_html folder
3. Configure your domain (www.drnafisa.in) to point to the hosting

## Customization

### Updating Content
- Open `index.html` in any text editor
- Find the section you want to update
- Modify text, phone numbers, or email addresses
- Save and refresh browser

### Adding More Testimonials
Find the testimonials section in `index.html` and duplicate this structure:

```html
<div class="testimonial-card">
    <div class="stars">★★★★★</div>
    <p class="testimonial-text">
        Your testimonial text here...
    </p>
    <div class="testimonial-author">
        <strong>Patient Name</strong>
        <span>Role/Description</span>
    </div>
</div>
```

### Adding Blog Posts
Find the blog section and duplicate this structure:

```html
<article class="blog-card">
    <div class="blog-category">Category</div>
    <h3>Article Title</h3>
    <p>Article content...</p>
    <ul class="tips-list">
        <li>Tip 1</li>
        <li>Tip 2</li>
    </ul>
</article>
```

### Changing Colors
In `css/style.css`, modify the CSS variables at the top:

```css
:root {
    --primary-purple: #4A3B8C;  /* Main purple color */
    --primary-teal: #3DB39E;    /* Main teal color */
}
```

## Contact Information

**Dr. Nafisa Hassan**
MD, Obstetrics & Gynaecology

**Clinic Address:**
Mallik Lodge, Cental Street
Hindpiri, Ranchi, Jharkhand - 834001

**Phone:** +91 9470565009
**Email:** dr.nafisahassan@gmail.com
**Website:** www.drnafisa.in

**Clinic Hours:**
Monday - Saturday
9:00 AM - 11:00 AM
6:00 PM - 9:00 PM

## Technical Details

- **HTML5**: Semantic markup, SEO-friendly
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript**: Vanilla JS for interactivity
- **No Dependencies**: No frameworks required
- **Performance**: Fast loading, optimized images
- **Accessibility**: ARIA labels, keyboard navigation support

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

Copyright © 2025 Nafisa Wellness Clinic. All rights reserved.

---

**Built with care for women's healthcare in Ranchi, Jharkhand**
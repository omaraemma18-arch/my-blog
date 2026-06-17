# Omara Emmanuel's Personal Blog

A modern, responsive personal blog website built with HTML, CSS, and JavaScript.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Home Page**: Hero section with profile picture and quick introduction
- **About Page**: Detailed information about Omara Emmanuel
- **Blog Page**: Collection of blog posts with dates and descriptions
- **Contact Page**: Contact form for visitors to get in touch
- **Modern Styling**: Clean and professional design with smooth animations

## File Structure

```
blog/
├── index.html          # Homepage
├── about.html          # About page
├── blog.html           # Blog posts listing
├── contact.html        # Contact form
├── styles.css          # Main stylesheet
├── script.js           # JavaScript functionality
├── assets/             # Assets folder
│   └── images/         # Images directory (for profile pictures)
├── posts/              # Blog posts directory
└── README.md          # This file
```

## Getting Started

1. Open `index.html` in your web browser
2. Navigate through the site using the top navigation menu
3. Customize the content with your own information

## Customization

### Adding Your Profile Picture

Replace the profile picture URL in the HTML files:
- Current: `https://api.dicebear.com/7.x/avataaars/svg?seed=Omara`
- Replace with your actual image path: `assets/images/your-profile.jpg`

### Updating Content

- Edit the name "Omara Emmanuel" throughout the files
- Update the About page with your own information
- Add new blog posts to `blog.html`
- Update contact information in `contact.html`

### Color Scheme

Change the colors in `styles.css` by modifying the CSS variables:

```css
:root {
  --primary-color: #2c3e50;      /* Dark blue */
  --secondary-color: #3498db;    /* Light blue */
  --accent-color: #e74c3c;       /* Red */
  --light-bg: #ecf0f1;           /* Light gray */
}
```

## Browser Compatibility

Works on all modern browsers:
- Chrome
- Firefox
- Safari
- Edge

## License

© 2026 Omara Emmanuel. All rights reserved.

## Tips

- Host your blog on GitHub Pages, Netlify, or any static hosting service
- Consider adding a blog database or CMS for managing posts dynamically
- Add social media links in the footer and contact section
- Consider implementing a proper contact form backend for form submissions

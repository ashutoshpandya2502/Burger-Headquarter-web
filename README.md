# Burger Headquarter Website

A modern, responsive single-page website for a burger café built with HTML, Tailwind CSS, Vanilla JavaScript, and AOS (Animate On Scroll) library.

## Features

- 🍔 **Modern UI Design** - Clean, visually appealing layout with Tailwind CSS
- 📱 **Fully Responsive** - Optimized for both mobile and desktop screens
- ✨ **Smooth Animations** - Scroll-based animations using AOS library
- 🍽️ **Menu Showcase** - Menu items with images, names, and prices
- ⭐ **Customer Reviews** - Reviews section with ratings
- 📝 **Contact Form** - Integrated with Formspree (no backend required)
- 💬 **WhatsApp Integration** - Clickable WhatsApp button for direct communication
- 🎨 **Branding** - Clean layout highlighting the café's branding

## Tech Stack

- **HTML5** - Semantic markup
- **Tailwind CSS** - Utility-first CSS framework (via CDN)
- **Vanilla JavaScript** - Pure JavaScript for interactivity
- **AOS (Animate On Scroll)** - Scroll animation library

## Getting Started

### Prerequisites

- Node.js (for running the development server)
- npm (comes with Node.js)

### Installation

1. Clone or download this repository

2. Install dependencies (optional - uses npx for http-server):
   ```bash
   npm install
   ```

### Running Locally

To run the project locally, use one of the following commands:

```bash
npm start
```

or

```bash
npm run dev
```

This will start a local development server on `http://localhost:3000` and automatically open it in your browser.

### Alternative: Using Python

If you prefer using Python, you can also run:

```bash
# Python 3
python -m http.server 3000

# Python 2
python -m SimpleHTTPServer 3000
```

Then open `http://localhost:3000` in your browser.

## Configuration

### Formspree Setup

1. Go to [Formspree.io](https://formspree.io/) and create a free account
2. Create a new form and get your form endpoint URL
3. In `index.html`, find the contact form and replace `YOUR_FORM_ID` with your Formspree form ID:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" id="contactForm">
   ```

### WhatsApp Setup

1. In `index.html`, find the WhatsApp button link
2. Replace `1234567890` with your actual WhatsApp number (include country code, no + sign):
   ```html
   <a href="https://wa.me/1234567890?text=Hello%20Burger%20Headquarter!%20I%20would%20like%20to%20place%20an%20order.">
   ```
   Example: For US number (555) 123-4567, use `15551234567`

## Project Structure

```
burger-cafe-website/
├── index.html      # Main HTML file with all sections
├── script.js       # JavaScript for interactions and animations
├── package.json    # Project configuration
└── README.md       # This file
```

## Sections

1. **Hero Section** - Welcome message with call-to-action
2. **About Us** - Information about the café with image
3. **Menu** - Showcase of menu items with images, descriptions, and prices
4. **Reviews** - Customer reviews with ratings
5. **Contact** - Contact information and form
6. **WhatsApp Button** - Floating button for quick communication

## Customization

### Colors

The website uses an orange/amber color scheme. To change colors, update the Tailwind classes:
- Primary: `orange-600`, `orange-500`
- Hover: `orange-700`
- Background gradients: `from-orange-500 via-orange-600 to-amber-600`

### Images

Menu images are currently using Unsplash placeholder images. Replace them with your own images:
- Update the `src` attribute in menu item `<img>` tags
- Recommended size: 400x300px for menu items

### Content

All text content can be easily customized by editing the HTML directly.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT

## Notes

- The website is lightweight and easy to maintain
- All animations are handled by AOS library
- No build process required - just open the HTML file or use a simple HTTP server
- Formspree handles form submissions without requiring a backend

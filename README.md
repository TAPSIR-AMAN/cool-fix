# CoolFix Refrigeration - Website

A responsive website for a refrigeration and appliance repair shop in Kalimpong, West Bengal.

## Overview

This website is designed for a refrigeration shop that repairs various appliances including refrigerators, ACs, geysers, washing machines, and microwaves. The website is fully responsive and works well on all device sizes.

## Features

- Responsive design that works on mobile, tablet, and desktop
- Modern and clean UI with smooth animations
- Mobile-friendly navigation menu
- Service showcase section
- About us section
- Customer testimonials slider
- Contact form for service booking
- Google Maps integration
- Social media links

## File Structure

```
├── index.html              # Main HTML file
├── css/
│   └── styles.css          # Main stylesheet with responsive design
├── js/
│   └── script.js           # JavaScript for interactive elements
└── images/                 # Directory for website images
```

## Customization Guide

### 1. Changing Content

Edit the `index.html` file to update:
- Shop name and tagline
- Services offered
- About us information
- Contact details
- Testimonials
- Google Maps location

### 2. Changing Colors

The website uses CSS variables for easy color customization. Open `css/styles.css` and modify the color variables in the `:root` section:

```css
:root {
    --primary-color: #0056b3;      /* Main brand color */
    --secondary-color: #00a8e8;    /* Secondary brand color */
    --accent-color: #f8f9fa;       /* Background accent color */
    --dark-color: #343a40;         /* Dark text and footer color */
    --light-color: #f8f9fa;        /* Light background color */
    --text-color: #333;            /* Main text color */
    --text-light: #6c757d;         /* Secondary text color */
    /* ... other color variables ... */
}
```

### 3. Adding Images

1. Place your images in the `images/` directory
2. Update the image paths in `index.html`:
   - Hero image: Replace `images/hero-image.jpg`
   - About image: Replace `images/about-image.jpg`
   - Testimonial images: Replace `images/testimonial-1.jpg`, etc.

### 4. Responsive Breakpoints

The website uses these responsive breakpoints:
- Extra small devices (phones): up to 576px
- Small devices (landscape phones): up to 768px
- Medium devices (tablets): up to 992px
- Large devices (desktops): up to 1200px

## Browser Compatibility

This website is compatible with:
- Google Chrome (latest)
- Mozilla Firefox (latest)
- Safari (latest)
- Microsoft Edge (latest)
- Opera (latest)

## Setup Instructions

1. Download all files to your web hosting server
2. Ensure the directory structure is maintained
3. Replace placeholder images with your actual shop images
4. Update the Google Maps iframe with your actual shop location
5. Update contact information with your actual details

## Contact Form Integration

The contact form currently shows a confirmation message but doesn't send data. To make it functional:

1. Set up a server-side script (PHP, Node.js, etc.) to process form submissions
2. Update the form action in `index.html`
3. Modify the form submission handler in `js/script.js`

## Credits

- Fonts: [Google Fonts - Poppins](https://fonts.google.com/specimen/Poppins)
- Icons: [Font Awesome](https://fontawesome.com/)
- Maps: [Google Maps](https://www.google.com/maps)

## License

This website template is free to use for your business. 
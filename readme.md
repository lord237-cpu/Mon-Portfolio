# Ivan Lord - Personal Website

A modern, responsive personal website with a clean design and dark/light mode toggle.

## Features

- Responsive design that works on all devices
- Dark/light mode toggle with system preference detection
- Smooth scrolling navigation
- Modern animations and transitions
- Contact form with basic validation
- Social media links
- Project showcase section

## Technologies Used

- HTML5
- CSS3 (with custom properties, flexbox, grid)
- JavaScript (ES6+)
- Font Awesome icons
- Google Fonts (Poppins)

## Getting Started

To view the website locally:

1. Clone or download this repository
2. Open `index.html` in your browser

## Customization

### Changing Colors

The color scheme can be easily modified by editing the CSS variables in the `:root` selector in `styles.css`:

```css
:root {
    --primary-color: #6c63ff;
    --secondary-color: #f50057;
    /* other variables */
}
```

### Adding Projects

To add more projects, duplicate the project card HTML structure in `index.html`:

```html
<div class="project-card">
    <div class="project-image"></div>
    <h3>Project Title</h3>
    <p>Project description goes here</p>
    <div class="project-links">
        <a href="#" class="project-link">View Live</a>
        <a href="#" class="project-link">Source Code</a>
    </div>
</div>
```

### Social Media Links

Update the social media links in the HTML file with your actual profiles:

```html
<div class="social-links">
    <a href="https://github.com/yourusername" class="social-icon"><i class="fab fa-github"></i></a>
    <a href="https://linkedin.com/in/yourprofile" class="social-icon"><i class="fab fa-linkedin"></i></a>
    <a href="https://twitter.com/yourhandle" class="social-icon"><i class="fab fa-twitter"></i></a>
</div>
```

## License

This project is available for personal use.

## Contact

For any questions or suggestions, please use the contact form on the website.

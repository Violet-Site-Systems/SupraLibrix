# SupraLibrix Dashboard

## Overview

The SupraLibrix Dashboard is a comprehensive front-end showcase that demonstrates all the features and capabilities of the SupraLibrix geometric visualization library.

## Features

### 🎨 Modern Design
- Dark theme with gradient accents
- Responsive layout that works on desktop, tablet, and mobile
- Smooth animations and hover effects
- Professional card-based layout

### 📊 Sections

1. **Hero Section**: Overview with key statistics (10+ polygon types, 3D rendering, 100% interactive)
2. **Core Features**: 6 feature cards highlighting main capabilities
3. **Live Demos**: Embedded demonstrations of interactive sliders, 3D tetrahedron, and draggable elements
4. **Use Cases**: 6 practical applications across different domains
5. **Technical Specs**: Code examples and browser support information

### 🎯 CSS Features Demonstrated

- CSS Variables (Custom Properties)
- CSS Grid & Flexbox layouts
- Linear gradients and color schemes
- CSS transforms and animations
- Box shadows and backdrop filters
- Custom scrollbar styling
- Responsive design with media queries
- Intersection Observer API for scroll animations

## How to Use

### View the Dashboard

Simply open `dashboard.html` in any modern web browser:

```bash
# Using a local web server (recommended)
python3 -m http.server 8080
# Then visit: http://localhost:8080/dashboard.html

# Or open directly
open dashboard.html  # macOS
xdg-open dashboard.html  # Linux
start dashboard.html  # Windows
```

### Navigation

The sticky header provides quick navigation to:
- Overview
- Features
- Demos
- Use Cases
- GitHub Repository

Click any navigation link for smooth scrolling to that section.

### Interactive Elements

- **Feature Cards**: Hover over cards to see elevation effects
- **Demo Previews**: Live embedded demonstrations you can interact with
- **Links**: Click "View Demo →" links to open full demos in new pages

## Browser Support

- ✓ Chrome/Edge (latest)
- ✓ Firefox (latest)
- ✓ Safari (latest)
- ✓ Mobile browsers
- ✓ Touch events supported

## Files

- `dashboard.html` - Main dashboard page
- `dashboard.css` - Stylesheet with all visual styling
- `.gitignore` - Excludes screenshots and development files

## Customization

### Colors

Edit the CSS variables in `dashboard.css`:

```css
:root {
    --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    --bg-primary: #0f0f23;
    --text-primary: #ffffff;
    /* ... more variables */
}
```

### Sections

The dashboard is built with semantic HTML5. Each section can be customized by editing the corresponding HTML in `dashboard.html`.

### Animations

Scroll-triggered animations use Intersection Observer API. Modify the JavaScript at the bottom of `dashboard.html` to adjust animation timing and thresholds.

## Contributing

To add new features or demos:

1. Add a new feature card in the Features section
2. Create a new demo card with an embedded iframe
3. Update the use cases section with relevant applications
4. Ensure responsive design is maintained

## License

Part of the SupraLibrix project - an open-source geometric visualization library.

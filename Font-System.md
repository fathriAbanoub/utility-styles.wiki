# Font System

Bob Styles provides an intelligent font management system with automatic Google Fonts integration and fallback detection.

## Font Categories

### UI Fonts
Optimized for user interfaces and web applications:
- **Primary**: Inter (clean, modern, highly legible)
- **Secondary**: Open Sans (friendly, approachable)

### E-commerce Fonts
Perfect for online stores and product catalogs:
- **Primary**: Inter (professional, trustworthy)
- **Secondary**: Poppins (friendly, approachable)

### Blog Fonts
Ideal for content-heavy sites and articles:
- **Primary**: Open Sans (highly readable)
- **Secondary**: Montserrat (elegant headers)

### Code Fonts
Monospace fonts for code and technical content:
- **Primary**: Fira Code (ligatures, programming-focused)
- **Secondary**: Source Code Pro (clean, readable)

## Font Classes

### Base Font Families
```css
.font-inter        /* Inter font family */
.font-poppins      /* Poppins font family */
.font-montserrat   /* Montserrat font family */
.font-open-sans    /* Open Sans font family */
```

### E-commerce Typography Classes
```css
.font-heading      /* Inter 600, optimized for headings */
.font-subheading   /* Inter 500, for subheadings */
.font-body         /* Inter 400, for body text */
.font-price        /* Inter 700, for pricing */
.font-button       /* Inter 600, uppercase, letter-spaced */
```

### Style Variants
```css
.font-elegant      /* Montserrat-based elegant styling */
.font-friendly     /* Poppins-based friendly styling */
.font-readable     /* Open Sans-based readable styling */
```

## Automatic Font Loading

Bob Styles automatically imports Google Fonts:

```css
@import url("https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Poppins:wght@300;400;500;600;700&family=Montserrat:wght@300;400;500;600;700&family=Open+Sans:wght@300;400;500;600;700&display=swap");
```

## Font Detection System

### JavaScript Font Detection
Bob Styles includes a font detection script that ensures fonts are loaded:

```html
<script src="path/to/bob-styles/dist/js/font-detection.js"></script>
```

### Fallback System
Automatic fallbacks ensure content remains readable:

```css
.font-heading {
  font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}
```

## Usage Examples

### Basic Typography
```html
<h1 class="font-heading text-3xl">Main Heading</h1>
<h2 class="font-subheading text-2xl">Subheading</h2>
<p class="font-body text-base">Body text content</p>
<span class="font-price text-xl">$99.99</span>
<button class="font-button">Add to Cart</button>
```

### E-commerce Product Page
```html
<div class="product">
  <h1 class="font-heading text-3xl">Product Name</h1>
  <p class="font-body text-lg opacity-75">Product description</p>
  <div class="font-price text-2xl">$149.99</div>
  <button class="font-button rounded shadow p-4">Buy Now</button>
</div>
```

### Blog Article
```html
<article class="font-readable">
  <h1 class="font-elegant text-3xl font-bold">Article Title</h1>
  <p class="text-base leading-relaxed">Article content...</p>
</article>
```

## Fluid Typography Integration

Bob Styles integrates with the fluid typography system:

```css
.font-heading {
  font-size: clamp(1.5rem, 4vw, 3rem);
  line-height: 1.2;
}
```

## Custom Font Integration

### Adding Custom Fonts
```scss
@import url('https://fonts.googleapis.com/css2?family=YourFont:wght@400;600&display=swap');

.font-custom {
  font-family: 'YourFont', var(--font-fallback);
}
```

### Font Loading Optimization
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
```

## Performance Considerations

### Font Display Strategy
```css
@font-face {
  font-family: 'Inter';
  font-display: swap; /* Ensures text remains visible during font load */
}
```

### Subset Loading
Bob Styles loads optimized font subsets for better performance:
- Latin characters only
- Essential weights (300, 400, 500, 600, 700)
- Display=swap for immediate text rendering

## Accessibility

### Font Size Guidelines
- Minimum 16px for body text
- Sufficient contrast ratios
- Scalable with user preferences

### Screen Reader Compatibility
All font classes maintain semantic meaning and don't interfere with assistive technologies.

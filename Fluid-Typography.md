# Fluid Typography System

Bob Styles 2.0 introduces an advanced fluid typography system that automatically scales text based on viewport size using CSS clamp() functions.

## Overview

Fluid typography creates responsive text that scales smoothly between minimum and maximum sizes, providing optimal readability across all devices.

## Core Concepts

### Clamp() Function
```css
font-size: clamp(min-size, preferred-size, max-size);
```

### Viewport Units
- **vw**: Viewport width percentage
- **vh**: Viewport height percentage
- **vmin**: Smaller of vw or vh
- **vmax**: Larger of vw or vh

## Fluid Typography Classes

### Headings
```css
.fluid-h1 {
  font-size: clamp(2rem, 5vw, 4rem);
  line-height: 1.1;
}

.fluid-h2 {
  font-size: clamp(1.75rem, 4vw, 3rem);
  line-height: 1.2;
}

.fluid-h3 {
  font-size: clamp(1.5rem, 3vw, 2.5rem);
  line-height: 1.3;
}
```

### Body Text
```css
.fluid-body {
  font-size: clamp(1rem, 2.5vw, 1.25rem);
  line-height: 1.6;
}

.fluid-small {
  font-size: clamp(0.875rem, 2vw, 1rem);
  line-height: 1.5;
}
```

## Usage Examples

### Article Layout
```html
<article>
  <h1 class="fluid-h1 font-heading">Article Title</h1>
  <h2 class="fluid-h2 font-subheading">Section Heading</h2>
  <p class="fluid-body font-body">Article content with fluid typography...</p>
</article>
```

### Hero Section
```html
<section class="hero">
  <h1 class="fluid-h1 font-heading text-center">
    Welcome to Our Site
  </h1>
  <p class="fluid-body font-body text-center opacity-75">
    Responsive typography that scales beautifully
  </p>
</section>
```

## Browser Support

Fluid typography using clamp() is supported in:
- Chrome 79+
- Firefox 75+
- Safari 13.1+
- Edge 79+

### Fallbacks
```css
.fluid-heading {
  font-size: 2rem; /* Fallback */
  font-size: clamp(1.5rem, 4vw, 3rem);
}
```

## Best Practices

### Minimum and Maximum Limits
- Set reasonable minimum sizes for readability
- Prevent text from becoming too large on wide screens
- Consider accessibility guidelines (minimum 16px for body text)

### Testing
- Test across various screen sizes
- Check readability at all scales
- Verify performance on slower devices

# Font System

Bob Styles includes an intelligent font system with 4 curated categories, each with primary, secondary, and tertiary options, plus automatic fallback chains.

## Table of Contents

- [Overview](#overview)
- [Font Categories](#font-categories)
- [How It Works](#how-it-works)
- [Using Font Classes](#using-font-classes)
- [Font Weights](#font-weights)
- [Fallback System](#fallback-system)
- [Google Fonts Integration](#google-fonts-integration)
- [JavaScript API](#javascript-api)

## Overview

### Key Features

✅ **Automatic Google Fonts Loading** - No manual setup required  
✅ **Intelligent Fallbacks** - Graceful degradation if fonts fail  
✅ **JavaScript Detection** - Real-time font loading status  
✅ **Multiple Categories** - UI, E-commerce, Blog, Code  
✅ **Font Weight Variants** - 300, 400, 500, 600, 700  
✅ **System Font Fallbacks** - Native OS fonts as final backup

## Font Categories

Bob Styles includes 4 specialized font categories, each optimized for different use cases.

### 1. UI Fonts

**Best for**: Web applications, dashboards, admin panels, SaaS products

| Priority  | Font        | Weights                 | Description                           |
| --------- | ----------- | ----------------------- | ------------------------------------- |
| Primary   | **Inter**   | 300, 400, 500, 600, 700 | Modern, highly legible sans-serif     |
| Secondary | **Roboto**  | 300, 400, 500, 700      | Google's material design font         |
| Tertiary  | **Poppins** | 300, 400, 500, 600, 700 | Geometric sans-serif with personality |

**System Fallbacks**: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif

**Usage**:

```html
<body class="ui-font">
  <h1 class="ui-primary-font">Dashboard</h1>
  <p class="ui-secondary-font">Secondary text</p>
</body>
```

### 2. E-commerce Fonts

**Best for**: Online stores, product pages, shopping carts, checkout flows

| Priority  | Font           | Weights                 | Description                        |
| --------- | -------------- | ----------------------- | ---------------------------------- |
| Primary   | **Montserrat** | 300, 400, 500, 600, 700 | Bold, attention-grabbing headlines |
| Secondary | **Lato**       | 300, 400, 700           | Clean, professional body text      |
| Tertiary  | **Nunito**     | 300, 400, 600, 700      | Rounded, friendly appearance       |

**System Fallbacks**: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif

**Usage**:

```html
<body class="ecommerce-font">
  <h2 class="font-heading">Product Name</h2>
  <p class="font-price">$29.99</p>
  <button class="font-button">Add to Cart</button>
</body>
```

### 3. Blog Fonts

**Best for**: Articles, blogs, content-heavy sites, magazines, documentation

| Priority  | Font             | Weights       | Description                             |
| --------- | ---------------- | ------------- | --------------------------------------- |
| Primary   | **Merriweather** | 300, 400, 700 | Classic serif for long-form reading     |
| Secondary | **Lora**         | 400, 700      | Elegant serif with calligraphic touches |
| Tertiary  | **Crimson Text** | 400, 600, 700 | Book-style serif font                   |

**System Fallbacks**: Georgia, "Times New Roman", serif

**Usage**:

```html
<article class="blog-font">
  <h1 class="blog-primary-font">Article Title</h1>
  <p class="blog-secondary-font">Article content...</p>
</article>
```

### 4. Code Fonts

**Best for**: Code blocks, technical documentation, developer tools, terminals

| Priority  | Font                | Weights                      | Description                           |
| --------- | ------------------- | ---------------------------- | ------------------------------------- |
| Primary   | **Fira Code**       | 300, 400, 500, 600, 700      | Monospaced with programming ligatures |
| Secondary | **JetBrains Mono**  | 400, 700                     | Developer-focused monospace           |
| Tertiary  | **Source Code Pro** | 200, 300, 400, 600, 700, 900 | Adobe's coding font                   |

**System Fallbacks**: "SF Mono", Monaco, Inconsolata, "Roboto Mono", monospace

**Usage**:

```html
<pre class="code-font">
  <code class="code-primary-font">console.log('Hello');</code>
</pre>
```

## How It Works

### Automatic Font Loading

When you include Bob Styles, Google Fonts are automatically loaded:

```html
<link rel="stylesheet" href="bob-styles/dist/index.css" />
<!-- Google Fonts are imported inside the CSS automatically -->
```

### Font Detection Script

The JavaScript detection script checks if fonts loaded successfully:

```html
<script src="bob-styles/dist/js/font-detection.js"></script>
```

**What it does**:

1. Tests each font by measuring text width
2. Compares against fallback font measurements
3. Sets CSS variables for loaded fonts
4. Adds classes to document root

## Using Font Classes

### Category-Level Classes

Apply font category to entire sections:

```html
<!-- UI category -->
<div class="ui-font">
  <h1>Uses Inter by default</h1>
  <p>All children inherit UI fonts</p>
</div>

<!-- E-commerce category -->
<div class="ecommerce-font">
  <h1>Uses Montserrat by default</h1>
</div>

<!-- Blog category -->
<article class="blog-font">
  <h1>Uses Merriweather by default</h1>
</article>

<!-- Code category -->
<pre class="code-font">
  <code>Uses Fira Code by default</code>
</pre>
```

### Specific Font Classes

Choose specific fonts within a category:

```html
<!-- UI fonts -->
<h1 class="ui-primary-font">Inter (primary)</h1>
<h2 class="ui-secondary-font">Roboto (secondary)</h2>
<h3 class="ui-tertiary-font">Poppins (tertiary)</h3>

<!-- E-commerce fonts -->
<h1 class="ecommerce-primary-font">Montserrat</h1>
<p class="ecommerce-secondary-font">Lato</p>

<!-- Blog fonts -->
<h1 class="blog-primary-font">Merriweather</h1>
<p class="blog-secondary-font">Lora</p>

<!-- Code fonts -->
<code class="code-primary-font">Fira Code</code>
<code class="code-secondary-font">JetBrains Mono</code>
```

### Semantic Classes (E-commerce)

Pre-configured font combinations for common elements:

```html
<!-- E-commerce semantic classes -->
<h1 class="font-heading">Product Title</h1>
<h2 class="font-subheading">Category Name</h2>
<p class="font-body">Product description text</p>
<span class="font-price">$29.99</span>
<button class="font-button">ADD TO CART</button>
```

**What they include**:

- `font-heading`: Inter, 600 weight, 1.2 line-height
- `font-subheading`: Inter, 500 weight, 1.3 line-height
- `font-body`: Inter, 400 weight, 1.5 line-height
- `font-price`: Inter, 700 weight, 1.2 line-height
- `font-button`: Inter, 600 weight, uppercase, letter-spacing

### Alternative Font Styles

```html
<!-- Alternative combinations -->
<div class="font-elegant">Montserrat (elegant look)</div>
<div class="font-friendly">Poppins (friendly look)</div>
<div class="font-readable">Open Sans (highly readable)</div>
```

## Font Weights

### Available Weights

Each font category supports multiple weights:

```html
<!-- Category with default weight -->
<p class="ui-font">Regular (400)</p>

<!-- Specific weights -->
<p class="ui-font-300">Light (300)</p>
<p class="ui-font-400">Regular (400)</p>
<p class="ui-font-500">Medium (500)</p>
<p class="ui-font-600">SemiBold (600)</p>
<p class="ui-font-700">Bold (700)</p>
```

### Named Weight Classes

Use semantic weight names:

```html
<p class="ui-primary-Light">UI Primary Light</p>
<p class="ui-primary-Regular">UI Primary Regular</p>
<p class="ui-primary-Medium">UI Primary Medium</p>
<p class="ui-primary-SemiBold">UI Primary SemiBold</p>
<p class="ui-primary-Bold">UI Primary Bold</p>
```

### Utility Weight Classes

Generic font weight utilities:

```html
<p class="font-light">300 weight</p>
<p class="font-normal">400 weight</p>
<p class="font-medium">500 weight</p>
<p class="font-semibold">600 weight</p>
<p class="font-bold">700 weight</p>
```

## Fallback System

### How Fallbacks Work

If the primary font fails to load, the system automatically uses the next available font:

**UI Font Stack**:

```
Inter → Roboto → Poppins → -apple-system → BlinkMacSystemFont → "Segoe UI" → sans-serif
```

**Example Scenario**:

1. Browser tries to load Inter (primary)
2. If Inter fails, uses Roboto (secondary)
3. If Roboto fails, uses Poppins (tertiary)
4. If all fail, uses system fonts

### CSS Variable Detection

The system sets CSS variables for loaded fonts:

```css
:root {
  --ui-primary-loaded: 0; /* 0 = not loaded, 1 = loaded */
  --ui-secondary-loaded: 0;
  --ui-tertiary-loaded: 0;
}
```

After fonts load:

```css
:root {
  --ui-primary-loaded: 1; /* Inter loaded successfully */
}
```

### Fallback Classes

JavaScript adds classes when fonts load:

```html
<html class="ui-primary-loaded ecommerce-primary-loaded">
  <!-- Classes indicate which fonts loaded -->
</html>
```

### Manual Fallback Control

You can check font loading status:

```javascript
// Check if a font loaded
if (document.documentElement.classList.contains("ui-primary-loaded")) {
  console.log("Inter font loaded successfully");
} else {
  console.log("Using fallback font");
}
```

## Google Fonts Integration

### Automatic Import

Bob Styles automatically imports Google Fonts in the CSS:

```css
/* Automatically included in index.css */
@import url("https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700&display=swap");
/* ... and more */
```

### Custom Google Fonts

To use different Google Fonts, you can import the SCSS source and modify:

```scss
// my-custom-fonts.scss
$ui-fonts: (
  "primary": (
    name: "Roboto",
    // Change to your font
    weights:
      (
        400: "Regular",
        700: "Bold",
      ),
    url:
      "https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap",
  ),
);

@use "bob-styles/src/fonts/mixins/font-loader" as *;
@include generate-font-classes($ui-fonts, ("primary"), "ui");
```

### Offline Usage

For offline projects, download fonts and self-host:

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}
```

## JavaScript API

### Font Detection Functions

Access font detection utilities:

```javascript
// Check if specific font loaded
window.fontDetection.isFontLoaded("Inter"); // true/false

// Get all loaded fonts
window.fontDetection.getLoadedFonts();
// { ui: ['Inter'], ecommerce: ['Montserrat'], ... }

// Listen for font loading
window.addEventListener("fontsloaded", (e) => {
  console.log("Fonts loaded:", e.detail);
});
```

### Manual Font Loading

Trigger font detection manually:

```javascript
// Recheck all fonts
window.fontDetection.detectAllFonts();

// Check specific category
window.fontDetection.detectCategory("ui");
```

### CSS Variable Access

Read font loading status:

```javascript
const rootStyles = getComputedStyle(document.documentElement);
const uiPrimaryLoaded = rootStyles.getPropertyValue("--ui-primary-loaded");

if (uiPrimaryLoaded === "1") {
  console.log("UI primary font (Inter) is loaded");
}
```

## Best Practices

### 1. Choose the Right Category

```html
<!-- ✅ Good: UI fonts for app -->
<body class="ui-font">
  <div class="dashboard">...</div>
</body>

<!-- ❌ Bad: Blog fonts for app -->
<body class="blog-font">
  <div class="dashboard">...</div>
</body>
```

### 2. Use Semantic Classes

```html
<!-- ✅ Good: Semantic meaning -->
<h1 class="font-heading">Product Name</h1>
<p class="font-body">Description</p>

<!-- ❌ Bad: Generic classes -->
<h1 class="ui-primary-Bold">Product Name</h1>
<p class="ui-font-400">Description</p>
```

### 3. Consistent Category Usage

```html
<!-- ✅ Good: Single category -->
<div class="ui-font">
  <h1>Title</h1>
  <p>Content</p>
</div>

<!-- ❌ Bad: Mixing categories -->
<div class="ui-font">
  <h1 class="blog-primary-font">Title</h1>
  <p>Content</p>
</div>
```

### 4. Font Weight Hierarchy

```html
<!-- ✅ Good: Proper hierarchy -->
<h1 class="font-bold">Main Title</h1>
<h2 class="font-semibold">Subtitle</h2>
<p class="font-normal">Body text</p>

<!-- ❌ Bad: No hierarchy -->
<h1 class="font-bold">Main Title</h1>
<h2 class="font-bold">Subtitle</h2>
<p class="font-bold">Body text</p>
```

## Examples

### Complete UI Application

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <link rel="stylesheet" href="bob-styles/dist/index.css" />
    <script src="bob-styles/dist/js/font-detection.js"></script>
  </head>
  <body class="ui-font">
    <header class="head">
      <div class="headerleft">
        <h1 class="font-heading">My App</h1>
      </div>
    </header>

    <main>
      <h2 class="ui-primary-SemiBold">Dashboard</h2>
      <p class="ui-secondary-font">Welcome back!</p>
    </main>
  </body>
</html>
```

### E-commerce Product Page

```html
<div class="ecommerce-font">
  <div class="product-card">
    <h2 class="font-heading">Premium Sneakers</h2>
    <p class="font-body">Comfortable and stylish</p>
    <span class="font-price">$129.99</span>
    <button class="font-button">Add to Cart</button>
  </div>
</div>
```

### Blog Article

```html
<article class="blog-font">
  <h1 class="blog-primary-Bold">Article Title</h1>
  <p class="blog-primary-Regular">
    Long-form content with excellent readability...
  </p>
  <blockquote class="blog-secondary-font">
    "A quote in secondary font"
  </blockquote>
</article>
```

### Code Documentation

```html
<div class="code-font">
  <h3>Installation</h3>
  <pre class="code-primary-font"><code>npm install bob-styles</code></pre>

  <p>Then import in your project:</p>
  <pre
    class="code-primary-font"
  ><code>import 'bob-styles/dist/index.css';</code></pre>
</div>
```

## Troubleshooting

See the [Troubleshooting Guide](Troubleshooting) for common font-related issues.

## Next Steps

- [Explore Components](Components)
- [Learn Utility Classes](Utility-Classes)
- [View Complete Examples](Examples)
- [API Reference](API-Reference)
  ← [Troubleshooting](Troubleshooting)[Components](Components) →

# API Reference

JavaScript API documentation for Bob Styles font detection system.

## Table of Contents

- [Overview](#overview)
- [Font Detection API](#font-detection-api)
- [Events](#events)
- [CSS Variables](#css-variables)
- [Classes](#classes)

## Overview

Bob Styles includes a JavaScript font detection system that automatically:

- Detects if Google Fonts loaded successfully
- Sets CSS variables for loaded fonts
- Adds classes to the document root
- Provides a JavaScript API for manual control

## Font Detection API

### `window.fontDetection`

The global font detection object available after loading `font-detection.js`.

#### Methods

##### `isFontLoaded(fontFamily)`

Check if a specific font family has loaded.

**Parameters:**

- `fontFamily` (string): The font family name to check

**Returns:** `boolean` - true if font is loaded, false otherwise

**Example:**

```javascript
// Check if Inter font loaded
const interLoaded = window.fontDetection.isFontLoaded("Inter");
console.log(`Inter loaded: ${interLoaded}`);

// Check multiple fonts
const fonts = ["Inter", "Montserrat", "Merriweather", "Fira Code"];
fonts.forEach((font) => {
  console.log(`${font}: ${window.fontDetection.isFontLoaded(font)}`);
});
```

##### `getLoadedFonts()`

Get all loaded fonts grouped by category.

**Returns:** `object` - Object with categories as keys and arrays of loaded fonts as values

**Example:**

```javascript
const loadedFonts = window.fontDetection.getLoadedFonts();
console.log(loadedFonts);
// Output:
// {
//   ui: ['Inter', 'Roboto'],
//   ecommerce: ['Montserrat'],
//   blog: ['Merriweather', 'Lora'],
//   code: ['Fira Code']
// }
```

##### `detectAllFonts()`

Manually trigger font detection for all categories.

**Returns:** `void`

**Example:**

```javascript
// Recheck all fonts
window.fontDetection.detectAllFonts();
```

##### `detectCategory(category)`

Manually trigger font detection for a specific category.

**Parameters:**

- `category` (string): Category name ('ui', 'ecommerce', 'blog', or 'code')

**Returns:** `void`

**Example:**

```javascript
// Recheck only UI fonts
window.fontDetection.detectCategory("ui");

// Recheck e-commerce fonts
window.fontDetection.detectCategory("ecommerce");
```

## Events

### `fontsloaded`

Bob Styles fires **two complementary types of events**:

- `fontloaded` → Fires each time an individual font successfully loads
- `fontsloaded` → Fires once all categories have been checked (aggregate result)

This means you can react to single-font events or wait for the full batch to finish.

**Event Detail:**

```javascript
{
  ui: boolean,        // True if UI fonts loaded
  ecommerce: boolean, // True if e-commerce fonts loaded
  blog: boolean,      // True if blog fonts loaded
  code: boolean       // True if code fonts loaded
}
```

**Example:**

```javascript
window.addEventListener("fontsloaded", (event) => {
  console.log("Font loading complete:", event.detail);

  if (event.detail.ui) {
    console.log("UI fonts ready!");
  }

  if (event.detail.ecommerce) {
    console.log("E-commerce fonts ready!");
  }
});
```

### `fontloaded`

Fired when an individual font loads successfully.

**Event Detail:**

```javascript
{
  category: string,  // Category name
  fontKey: string,   // Font key (primary/secondary/tertiary)
  fontName: string   // Font family name
}
```

**Example:**

```javascript
window.addEventListener("fontloaded", (event) => {
  const { category, fontKey, fontName } = event.detail;
  console.log(`${fontName} loaded for ${category} (${fontKey})`);
});
```

## CSS Variables

Bob Styles sets CSS custom properties for font loading states **after automatic detection runs once the DOM is ready**.  
⚠️ Note: These variables are initialized lazily — they may not exist or may still be `0` until `detectAllFonts()` completes.  
You can safely read them after the `fontsloaded` event fires.

### Format

```css
--{category}-{fontKey}-loaded: 0 | 1
```

- `0` = Font not loaded
- `1` = Font loaded successfully

### Available Variables

#### UI Category

```css
--ui-primary-loaded: 0; /* Inter */
--ui-secondary-loaded: 0; /* Roboto */
--ui-tertiary-loaded: 0; /* Poppins */
```

#### E-commerce Category

```css
--ecommerce-primary-loaded: 0; /* Montserrat */
--ecommerce-secondary-loaded: 0; /* Lato */
--ecommerce-tertiary-loaded: 0; /* Nunito */
```

#### Blog Category

```css
--blog-primary-loaded: 0; /* Merriweather */
--blog-secondary-loaded: 0; /* Lora */
--blog-tertiary-loaded: 0; /* Crimson Text */
```

#### Code Category

```css
--code-primary-loaded: 0; /* Fira Code */
--code-secondary-loaded: 0; /* JetBrains Mono */
--code-tertiary-loaded: 0; /* Source Code Pro */
```

### Reading CSS Variables

**JavaScript:**

```javascript
const rootStyles = getComputedStyle(document.documentElement);
const uiPrimaryLoaded = rootStyles.getPropertyValue("--ui-primary-loaded");

if (uiPrimaryLoaded === "1") {
  console.log("UI primary font (Inter) is loaded");
} else {
  console.log("UI primary font is not loaded, using fallback");
}
```

**CSS:**

```css
/* Use CSS variable in calculations */
.conditional-style {
  opacity: calc(var(--ui-primary-loaded) * 1);
}

/* This element will be invisible if font not loaded */
```

## Classes

Bob Styles dynamically adds classes to `document.documentElement` **only after each font is successfully detected as loaded**.  
These classes are not present at initial page load — they appear in real time once detection confirms the font is ready.

### Format

```
{category}-{fontKey}-loaded
```

### Available Classes

#### UI Category

- `.ui-primary-loaded` - Inter loaded
- `.ui-secondary-loaded` - Roboto loaded
- `.ui-tertiary-loaded` - Poppins loaded

#### E-commerce Category

- `.ecommerce-primary-loaded` - Montserrat loaded
- `.ecommerce-secondary-loaded` - Lato loaded
- `.ecommerce-tertiary-loaded` - Nunito loaded

#### Blog Category

- `.blog-primary-loaded` - Merriweather loaded
- `.blog-secondary-loaded` - Lora loaded
- `.blog-tertiary-loaded` - Crimson Text loaded

#### Code Category

- `.code-primary-loaded` - Fira Code loaded
- `.code-secondary-loaded` - JetBrains Mono loaded
- `.code-tertiary-loaded` - Source Code Pro loaded

### Checking Classes

**JavaScript:**

```javascript
// Check if UI primary font loaded
if (document.documentElement.classList.contains("ui-primary-loaded")) {
  console.log("Inter font is loaded");
}

// Check multiple fonts
const fontsLoaded = {
  inter: document.documentElement.classList.contains("ui-primary-loaded"),
  montserrat: document.documentElement.classList.contains(
    "ecommerce-primary-loaded"
  ),
  merriweather: document.documentElement.classList.contains(
    "blog-primary-loaded"
  ),
  firaCode: document.documentElement.classList.contains("code-primary-loaded"),
};

console.log("Fonts loaded:", fontsLoaded);
```

**CSS:**

```css
/* Style based on font loading */
.ui-primary-loaded .my-element {
  /* Styles when Inter is loaded */
  font-feature-settings: "liga" 1;
}

/* Fallback styles when font not loaded */
.my-element {
  font-feature-settings: none;
}
```

## Practical Examples

### Loading Indicator

Show a loading indicator until fonts are ready:

```html
<div id="loading" class="flex-center" style="height: 100vh;">
  <p>Loading fonts...</p>
</div>

<div id="content" class="hidden">
  <!-- Your content here -->
</div>

<script>
  window.addEventListener("fontsloaded", (event) => {
    // Hide loading, show content
    document.getElementById("loading").classList.add("hidden");
    document.getElementById("content").classList.remove("hidden");
  });
</script>
```

### Conditional Rendering

Render different content based on font availability:

```javascript
window.addEventListener("fontsloaded", (event) => {
  const container = document.getElementById("typography-demo");

  if (event.detail.ui) {
    container.innerHTML = `
      <h1 class="ui-primary-font">Premium Typography</h1>
      <p class="ui-secondary-font">With custom fonts loaded</p>
    `;
  } else {
    container.innerHTML = `
      <h1>Basic Typography</h1>
      <p>Using system fonts</p>
    `;
  }
});
```

### Font Switching

Switch fonts dynamically based on availability:

```javascript
function applyBestFont(element, category = "ui") {
  const fonts = {
    ui: ["Inter", "Roboto", "Poppins"],
    ecommerce: ["Montserrat", "Lato", "Nunito"],
    blog: ["Merriweather", "Lora", "Crimson Text"],
    code: ["Fira Code", "JetBrains Mono", "Source Code Pro"],
  };

  const categoryFonts = fonts[category];

  for (const font of categoryFonts) {
    if (window.fontDetection.isFontLoaded(font)) {
      element.style.fontFamily = `'${font}', sans-serif`;
      console.log(`Applied ${font} to element`);
      return;
    }
  }

  console.log("No custom fonts available, using system default");
}

// Usage
const heading = document.querySelector("h1");
applyBestFont(heading, "ui");
```

### Performance Monitoring

Track font loading performance using browser timing APIs.  
Keep in mind that detection relies on rendering measurements,  
so load time values may vary slightly across browsers and devices.

```javascript
const fontLoadStart = performance.now();

window.addEventListener("fontsloaded", (event) => {
  const loadTime = performance.now() - fontLoadStart;

  console.log(`Fonts loaded in ${loadTime.toFixed(2)}ms`);
  console.log("Loading status:", event.detail);

  // Send analytics
  if (window.gtag) {
    gtag("event", "font_load", {
      load_time: loadTime,
      ui_loaded: event.detail.ui,
      ecommerce_loaded: event.detail.ecommerce,
    });
  }
});
```

### Graceful Degradation

Provide fallback content when fonts fail:

```javascript
// Wait for fonts with timeout
const fontTimeout = setTimeout(() => {
  console.warn("Font loading timeout - using fallbacks");
  document.body.classList.add("use-fallback-fonts");
}, 3000);

window.addEventListener("fontsloaded", (event) => {
  clearTimeout(fontTimeout);

  const allLoaded = Object.values(event.detail).every((loaded) => loaded);

  if (!allLoaded) {
    console.warn("Some fonts failed to load");
    document.body.classList.add("partial-font-load");
  }
});
```

### Dynamic Font Testing

Test if specific fonts are available before using:

```javascript
function useFontIfAvailable(element, fontName, fallback = "sans-serif") {
  if (window.fontDetection && window.fontDetection.isFontLoaded(fontName)) {
    element.style.fontFamily = `'${fontName}', ${fallback}`;
    return true;
  } else {
    element.style.fontFamily = fallback;
    return false;
  }
}

// Usage
const title = document.querySelector(".title");
const interAvailable = useFontIfAvailable(title, "Inter", "system-ui");

if (interAvailable) {
  console.log("Using Inter font");
} else {
  console.log("Inter not available, using system font");
}
```

## TypeScript Support

While Bob Styles doesn't include built-in TypeScript definitions, you can create your own:

```typescript
// bob-styles.d.ts
interface FontLoadedEvent extends CustomEvent {
  detail: {
    category: "ui" | "ecommerce" | "blog" | "code";
    fontKey: "primary" | "secondary" | "tertiary";
    fontName: string;
  };
}

interface FontsLoadedEvent extends CustomEvent {
  detail: {
    ui: boolean;
    ecommerce: boolean;
    blog: boolean;
    code: boolean;
  };
}

interface FontDetection {
  isFontLoaded(fontFamily: string): boolean;
  getLoadedFonts(): {
    ui: string[];
    ecommerce: string[];
    blog: string[];
    code: string[];
  };
  detectAllFonts(): void;
  detectCategory(category: "ui" | "ecommerce" | "blog" | "code"): void;
}

interface Window {
  fontDetection: FontDetection;
}

// Usage
declare global {
  interface WindowEventMap {
    fontloaded: FontLoadedEvent;
    fontsloaded: FontsLoadedEvent;
  }
}
```

## Browser Compatibility

Font detection works in all modern browsers:

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 11+
- ✅ Edge 79+
- ✅ Opera 47+

**Note:** Internet Explorer is not supported.

## Next Steps

- [View Advanced Usage](Advanced-Usage)
- [Learn Font System](Font-System)
- [Check Troubleshooting](Troubleshooting)
  ← [Utility-Classes](Utility-Classes)[Advanced-Usage](Advanced-Usage) →

# Advanced Usage

Advanced techniques and customization options for Bob Styles.

## Table of Contents

- [SCSS Customization](#scss-customization)
- [Custom Font Configuration](#custom-font-configuration)
- [Building Custom Themes](#building-custom-themes)
- [Performance Optimization](#performance-optimization)
- [Integration Patterns](#integration-patterns)

## SCSS Customization

### Importing Specific Modules

Import only the modules you need:

```scss
// my-styles.scss

// Import only UI fonts
@use "bob-styles/src/fonts/ui/index";

// Import only components
@use "bob-styles/src/components";

// Import only specific components
@use "bob-styles/src/components/header";
@use "bob-styles/src/components/header-left";
```

### Using SCSS Mixins

Bob Styles provides powerful SCSS mixins:

```scss
@use "bob-styles/src/fonts/mixins/font-loader" as *;
@use "bob-styles/src/fonts/config/ui-fonts" as *;

// Generate font stack for an element
.my-custom-element {
  @include generate-font-stack(
    $ui-fonts,
    $ui-font-fallback-order,
    "ui",
    "primary",
    600 // font weight
  );
}
```

### Creating Custom Utilities

Extend Bob Styles with your own utilities:

```scss
@use "bob-styles/src/index";

// Add custom spacing
.p-8 {
  padding: 2rem;
}

.m-8 {
  margin: 2rem;
}

// Add custom colors
.text-primary {
  color: #007bff;
}

.bg-primary {
  background-color: #007bff;
}

// Add custom shadows
.shadow-xl {
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
}
```

## Custom Font Configuration

### Adding Your Own Fonts

Create a custom font configuration:

```scss
// my-custom-fonts.scss
$my-fonts: (
  "primary": (
    name: "YourCustomFont",
    weights: (
      400: "Regular",
      700: "Bold",
    ),
    url:
      "https://fonts.googleapis.com/css2?family=YourCustomFont:wght@400;700&display=swap",
  ),
  "secondary": (
    name: "AnotherFont",
    weights: (
      400: "Regular",
    ),
    url: "https://fonts.googleapis.com/css2?family=AnotherFont&display=swap",
  ),
);

$my-font-fallback-order: ("primary", "secondary");

// Import Bob Styles mixins
@use "bob-styles/src/fonts/mixins/font-loader" as *;
@use "bob-styles/src/fonts/mixins/font-detection" as *;

// Generate font classes
@include generate-font-classes($my-fonts, $my-font-fallback-order, "custom");
@include font-loading-detection($my-fonts, $my-font-fallback-order, "custom");
```

### Self-Hosting Fonts

Host fonts locally instead of using Google Fonts:

```scss
// Define local fonts
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}

@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-bold.woff2") format("woff2");
  font-weight: 700;
  font-display: swap;
}

// Then use Bob Styles with local fonts
$ui-fonts: (
  "primary": (
    name: "Inter",
    weights: (
      400: "Regular",
      700: "Bold",
    ),
    url: "" // Empty for local fonts,,,,
  ),
);
```

## Building Custom Themes

### Creating a Theme System

Build a complete theme system:

```scss
// theme.scss
@use "bob-styles/src/index";

// Define theme colors
$theme-colors: (
  primary: #007bff,
  secondary: #6c757d,
  success: #28a745,
  danger: #dc3545,
  warning: #ffc107,
  info: #17a2b8,
);

// Generate color utilities
@each $name, $color in $theme-colors {
  .text-#{$name} {
    color: $color;
  }

  .bg-#{$name} {
    background-color: $color;
  }

  .border-#{$name} {
    border-color: $color;
  }
}

// Generate button variants
@each $name, $color in $theme-colors {
  .btn-#{$name} {
    @extend .font-button;
    @extend .p-3;
    @extend .rounded-lg;
    @extend .transition;
    background-color: $color;
    color: white;
    border: none;
    cursor: pointer;

    &:hover {
      background-color: darken($color, 10%);
    }
  }
}
```

### Dark Mode Support

Add dark mode to your theme:

```scss
// dark-mode.scss
:root {
  --bg-primary: #ffffff;
  --text-primary: #000000;
  --border-color: #e2e8f0;
}

[data-theme="dark"] {
  --bg-primary: #1a202c;
  --text-primary: #ffffff;
  --border-color: #2d3748;
}

.dark-mode-aware {
  background-color: var(--bg-primary);
  color: var(--text-primary);
  border-color: var(--border-color);
}
```

```javascript
// Toggle dark mode
function toggleDarkMode() {
  const current = document.documentElement.getAttribute("data-theme");
  const next = current === "dark" ? "light" : "dark";
  document.documentElement.setAttribute("data-theme", next);
  localStorage.setItem("theme", next);
}

// Load saved theme
const savedTheme = localStorage.getItem("theme") || "light";
document.documentElement.setAttribute("data-theme", savedTheme);
```

## Performance Optimization

### Code Splitting

Split CSS by page or feature:

```javascript
// webpack.config.js
module.exports = {
  entry: {
    home: "./src/home.js",
    dashboard: "./src/dashboard.js",
  },
  optimization: {
    splitChunks: {
      cacheGroups: {
        bobStyles: {
          test: /bob-styles/,
          name: "bob-styles",
          chunks: "all",
        },
      },
    },
  },
};
```

### Lazy Loading Fonts

Load fonts only when needed:

```javascript
// lazy-fonts.js
function loadFontCategory(category) {
  const fontMap = {
    ui: "https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap",
    ecommerce:
      "https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700&display=swap",
    blog: "https://fonts.googleapis.com/css2?family=Merriweather:wght@300;400;700&display=swap",
    code: "https://fonts.googleapis.com/css2?family=Fira+Code:wght@300;400;500;600;700&display=swap",
  };

  if (!fontMap[category]) return;

  const link = document.createElement("link");
  link.rel = "stylesheet";
  link.href = fontMap[category];
  document.head.appendChild(link);
}

// Load UI fonts immediately
loadFontCategory("ui");

// Load other fonts on interaction
document.addEventListener("DOMContentLoaded", () => {
  // Load blog fonts when scrolling to blog section
  const blogSection = document.querySelector(".blog-section");
  if (blogSection) {
    const observer = new IntersectionObserver((entries) => {
      if (entries[0].isIntersecting) {
        loadFontCategory("blog");
        observer.disconnect();
      }
    });
    observer.observe(blogSection);
  }
});
```

### Critical CSS

Extract critical CSS for faster initial render:

```bash
# Install critical CSS tool
npm install --save-dev critical

# Generate critical CSS
npx critical index.html --base dist --inline --minify > critical.css
```

```html
<!-- Inline critical CSS -->
<style>
  /* Critical CSS here */
  .ui-font {
    font-family: "Inter", sans-serif;
  }
  .flex {
    display: flex;
  }
</style>

<!-- Load full CSS asynchronously -->
<link
  rel="preload"
  href="bob-styles.css"
  as="style"
  onload="this.onload=null;this.rel='stylesheet'"
/>
<noscript><link rel="stylesheet" href="bob-styles.css" /></noscript>
```

## Integration Patterns

### React Hook for Font Detection

Create a custom React hook:

```javascript
// useFontDetection.js
import { useState, useEffect } from "react";

export function useFontDetection() {
  const [fontsLoaded, setFontsLoaded] = useState({
    ui: false,
    ecommerce: false,
    blog: false,
    code: false,
  });

  useEffect(() => {
    const handleFontsLoaded = (event) => {
      setFontsLoaded(event.detail);
    };

    window.addEventListener("fontsloaded", handleFontsLoaded);

    // Check if already loaded
    if (window.fontDetection) {
      setFontsLoaded({
        ui: document.documentElement.classList.contains("ui-primary-loaded"),
        ecommerce: document.documentElement.classList.contains(
          "ecommerce-primary-loaded"
        ),
        blog: document.documentElement.classList.contains(
          "blog-primary-loaded"
        ),
        code: document.documentElement.classList.contains(
          "code-primary-loaded"
        ),
      });
    }

    return () => window.removeEventListener("fontsloaded", handleFontsLoaded);
  }, []);

  return fontsLoaded;
}

// Usage in component
function MyComponent() {
  const fonts = useFontDetection();

  if (!fonts.ui) {
    return <div>Loading fonts...</div>;
  }

  return (
    <div className="ui-font">
      <h1 className="font-heading">Fonts Loaded!</h1>
    </div>
  );
}
```

### Vue Composable

Create a Vue 3 composable:

```javascript
// useFontDetection.js
import { ref, onMounted, onUnmounted } from 'vue';

export function useFontDetection() {
  const fontsLoaded = ref({
    ui: false,
    ecommerce: false,
    blog: false,
    code: false
  });

  const handleFontsLoaded = (event) => {
    fontsLoaded.value = event.detail;
  };

  onMounted(() => {
    window.addEventListener('fontsloaded', handleFontsLoaded);

    // Check if already loaded
    if (window.fontDetection) {
      fontsLoaded.value = {
        ui: document.documentElement.classList.contains('ui-primary-loaded'),
        ecommerce: document.documentElement.classList.contains('ecommerce-primary-loaded'),
        blog: document.documentElement.classList.contains('blog-primary-loaded'),
        code: document.documentElement.classList.contains('code-primary-loaded')
      };
    }
  });

  onUnmounted(() => {
    window.removeEventListener('fontsloaded', handleFontsLoaded);
  });

  return { fontsLoaded };
}

// Usage in component
<script setup>
import { useFontDetection } from './useFontDetection';

const { fontsLoaded } = useFontDetection();
</script>

<template>
  <div v-if="fontsLoaded.ui" class="ui-font">
    <h1 class="font-heading">Fonts Loaded!</h1>
  </div>
  <div v-else>Loading...</div>
</template>
```

### Angular Service

Create an Angular service:

```typescript
// font-detection.service.ts
import { Injectable } from "@angular/core";
import { BehaviorSubject, Observable } from "rxjs";

interface FontsLoaded {
  ui: boolean;
  ecommerce: boolean;
  blog: boolean;
  code: boolean;
}

@Injectable({
  providedIn: "root",
})
export class FontDetectionService {
  private fontsLoadedSubject = new BehaviorSubject<FontsLoaded>({
    ui: false,
    ecommerce: false,
    blog: false,
    code: false,
  });

  public fontsLoaded$: Observable<FontsLoaded> =
    this.fontsLoadedSubject.asObservable();

  constructor() {
    this.initFontDetection();
  }

  private initFontDetection(): void {
    window.addEventListener("fontsloaded", (event: any) => {
      this.fontsLoadedSubject.next(event.detail);
    });

    // Check if already loaded
    if ((window as any).fontDetection) {
      this.checkLoadedFonts();
    }
  }

  private checkLoadedFonts(): void {
    const loaded = {
      ui: document.documentElement.classList.contains("ui-primary-loaded"),
      ecommerce: document.documentElement.classList.contains(
        "ecommerce-primary-loaded"
      ),
      blog: document.documentElement.classList.contains("blog-primary-loaded"),
      code: document.documentElement.classList.contains("code-primary-loaded"),
    };
    this.fontsLoadedSubject.next(loaded);
  }

  public isFontLoaded(fontFamily: string): boolean {
    return (window as any).fontDetection?.isFontLoaded(fontFamily) || false;
  }
}

// Usage in component
import { Component, OnInit } from "@angular/core";
import { FontDetectionService } from "./font-detection.service";

@Component({
  selector: "app-root",
  template: `
    <div *ngIf="(fontService.fontsLoaded$ | async)?.ui" class="ui-font">
      <h1 class="font-heading">Fonts Loaded!</h1>
    </div>
  `,
})
export class AppComponent {
  constructor(public fontService: FontDetectionService) {}
}
```

## Next Steps

- [View Examples](Examples)
- [Check API Reference](API-Reference)

  ← [API-Reference](API-Reference)

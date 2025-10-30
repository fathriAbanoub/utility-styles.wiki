Installation & Setup Guide

Bob Styles is a lightweight, modular CSS utility library that provides intelligent font management, responsive utilities, and ready-to-use UI components for any modern web project.

🚀 Quick Installation
Using npm

```bash
npm install bob-styles
```

Using yarn

```bash
yarn add bob-styles
```

Using CDN

```html
<!-- CSS (includes Google Fonts automatically) -->
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/bob-styles@1.2.0/dist/index.css"
/>

<!-- Font Detection Script -->
<script src="https://cdn.jsdelivr.net/npm/bob-styles@1.2.0/dist/js/font-detection.js"></script>
```

🧱 Basic HTML Setup

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My App</title>

    <!-- Bob Styles CSS -->
    <link rel="stylesheet" href="node_modules/bob-styles/dist/index.css" />
  </head>
  <body class="ui-font">
    <h1 class="ui-primary-font">Hello World!</h1>
    <p class="ui-secondary-font">Welcome to Bob Styles</p>

    <!-- Font Detection Script -->
    <script src="node_modules/bob-styles/dist/js/font-detection.js"></script>
  </body>
</html>
```

⚙️ Using with Build Tools
Webpack / Vite / Parcel

```js
import "bob-styles/dist/index.css";
import "bob-styles/dist/js/font-detection.js";
```

SCSS Projects

```scss
@use "bob-styles/src/index.scss";

// Or import specific modules
@use "bob-styles/src/fonts";
@use "bob-styles/src/components";
```

🧰 Build from Source
Prerequisites

```bash
npm install -g sass
```

# or install locally

```bash
npm install
```

Building

# Build everything

```bash
npm run build
```

# Build CSS only

```bash
npm run build:scss
```

# Build JavaScript only

```bash
npm run build:js
```

# Watch mode

```bash
npm run dev
```

Using build.sh

```bash
chmod +x build.sh
./build.sh
```

🧠 Best Practices

Font Loading Strategy

```html
<link rel="stylesheet" href="dist/index.css" />
<script src="dist/js/font-detection.js"></script>
```

Fallback Hierarchy

Primary font (preferred)

Secondary font (fallback 1)

Tertiary font (fallback 2)

System fonts (final fallback)

Combine Classes Responsibly

# Good: Semantic combination

```html
<h1 class="font-heading text-3xl font-bold text-center">Welcome</h1>
```

# Good: Responsive with utilities

```html
<div class="flex flex-col md:flex-row gap-4 p-4">Content</div>
```

Category Usage

UI Fonts → buttons, forms, navigation

E-commerce Fonts → product titles, prices

Blog Fonts → long articles

Code Fonts → documentation, snippets

← [Home](Home)[Examples](Examples) →

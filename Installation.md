# Installation Guide

## Package Installation

### NPM Installation
```bash
npm install bob-styles
```

### Yarn Installation
```bash
yarn add bob-styles
```

## Usage Methods

### 1. SCSS Import (Recommended)
```scss
@import "bob-styles/src/index.scss";
```

### 2. CSS Import
```css
@import "bob-styles/dist/index.css";
```

### 3. HTML Link
```html
<link rel="stylesheet" href="node_modules/bob-styles/dist/index.css">
<script src="node_modules/bob-styles/dist/js/font-detection.js"></script>
```

## Build Setup

### Development Build
```bash
npm run dev
```

### Production Build
```bash
npm run build
```

### With Optimization
```bash
npm run build && npm run optimize
```

## Configuration

### Basic HTML Setup
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bob Styles App</title>
  <link rel="stylesheet" href="path/to/bob-styles/dist/index.css">
</head>
<body class="ui-font">
  <!-- Your content here -->
  <script src="path/to/bob-styles/dist/js/font-detection.js"></script>
</body>
</html>
```

## Verification

Test your installation:

```html
<div class="flex items-center justify-center p-4">
  <h1 class="font-heading text-2xl">Bob Styles is working!</h1>
</div>
```

## Next Steps

- Check out [Utility Classes](Utility-Classes) for available utilities
- Explore [Components](Components) for pre-built components
- Learn about [Font System](Font-System) for typography options

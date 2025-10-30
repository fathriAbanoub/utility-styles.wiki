# Welcome to Bob Styles Documentation

Bob Styles is a comprehensive CSS utility library with intelligent font management, automatic fallback systems, and pre-built components designed for modern web development.

## 🎯 What is Bob Styles?

Bob Styles provides:

- **Smart Font System**: 4 curated font categories (UI, E-commerce, Blog, Code) with automatic Google Fonts integration
- **Intelligent Fallbacks**: JavaScript-powered font detection ensures your content always looks great
- **Component Library**: Pre-built, customizable UI components
- **Utility Classes**: Tailwind-inspired utilities for rapid development
- **Zero Configuration**: Works out of the box with sensible defaults

## 🚀 Quick Start

```bash
npm install bob-styles
```

```html
<link rel="stylesheet" href="node_modules/bob-styles/dist/index.css" />
<script src="node_modules/bob-styles/dist/js/font-detection.js"></script>
```

```html
<body class="ui-font">
  <h1 class="font-heading">Your App Title</h1>
  <p class="font-body">Your content here</p>
</body>
```

## 📚 Documentation Overview

### Getting Started

- **[Installation](Installation)** - Setup guide for various environments
- **[Examples](Examples)** - Real-world usage examples
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### Core Features

- **[Font System](Font-System)** - Understanding the font categories and fallback system
- **[Components](Components)** - Pre-built UI components
- **[Utility Classes](Utility-Classes)** - Complete utility class reference

### Advanced

- **[API Reference](API-Reference)** - JavaScript API documentation
- **[Advanced Usage](Advanced-Usage)** - Custom configurations and SCSS usage

## 🎨 Font Categories at a Glance

| Category       | Primary Font | Best For                     | Fallbacks                        |
| -------------- | ------------ | ---------------------------- | -------------------------------- |
| **UI**         | Inter        | Web apps, dashboards         | Roboto → Poppins                 |
| **E-commerce** | Montserrat   | Online stores, product pages | Lato → Nunito                    |
| **Blog**       | Merriweather | Articles, content sites      | Lora → Crimson Text              |
| **Code**       | Fira Code    | Documentation, code blocks   | JetBrains Mono → Source Code Pro |

## 💡 Key Features

### Automatic Font Loading

No need to manually import Google Fonts - Bob Styles handles it automatically:

```html
<!-- Just include Bob Styles -->
<link rel="stylesheet" href="bob-styles/dist/index.css" />
<!-- Google Fonts are automatically loaded! -->
```

### Intelligent Fallbacks

If a font fails to load, the system automatically switches to the next available font:

```css
/* Automatically generated font stack */
.ui-font {
  font-family: "Inter", "Roboto", "Poppins", -apple-system, BlinkMacSystemFont, sans-serif;
}
```

### JavaScript Detection

Real-time font loading status with automatic fallback switching:

```javascript
// Automatically detects which fonts loaded successfully
// Applies fallbacks seamlessly
```

## 🛠️ Use Cases

### Web Application

```html
<body class="ui-font">
  <header class="head">
    <div class="headerleft">
      <h1 class="font-heading">Dashboard</h1>
    </div>
  </header>
</body>
```

### E-commerce Site

```html
<body class="ecommerce-font">
  <div class="product-card">
    <h2 class="font-heading">Product Name</h2>
    <p class="font-price">$29.99</p>
    <button class="font-button">Add to Cart</button>
  </div>
</body>
```

### Blog

```html
<article class="blog-font">
  <h1 class="blog-primary-font">Article Title</h1>
  <p class="blog-secondary-font">Article content...</p>
</article>
```

### Documentation

```html
<pre class="code-primary-font">
  <code>console.log('Hello World');</code>
</pre>
```

## 📦 What's Included

```
bob-styles/
├── dist/
│   ├── index.css           # Main stylesheet (minified)
│   ├── index.css.map       # Source map
│   └── js/
│       └── font-detection.js  # Font loading detection
└── src/
    ├── components/         # Component source files
    ├── fonts/             # Font system configuration
    └── index.scss         # Main SCSS entry point
```

## 🌟 Why Bob Styles?

1. **Production Ready**: Tested and optimized for real-world use
2. **Developer Friendly**: Clear documentation and intuitive class names
3. **Performance Focused**: Compressed CSS and optimized font loading
4. **Flexible**: Works with vanilla HTML, React, Vue, Angular, etc.
5. **Maintained**: Regular updates and bug fixes

## 🤝 Contributing

We welcome contributions! See our [Contributing Guidelines](https://github.com/fathriAbanoub/utility-styles/blob/main/CONTRIBUTING.md).

## 📝 License

MIT © [Bob Ayad](https://github.com/fathriAbanoub)

## 🔗 Links

- [GitHub Repository](https://github.com/fathriAbanoub/utility-styles)
- [npm Package](https://www.npmjs.com/package/bob-styles)
- [Report Issues](https://github.com/fathriAbanoub/utility-styles/issues)
- [Changelog](https://github.com/fathriAbanoub/utility-styles/releases)

---

**Ready to get started?** Head over to the [Installation Guide](Installation) →

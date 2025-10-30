Troubleshooting

Below are common issues and practical solutions when working with Bob Styles.

🕐 Fonts Not Loading

Possible causes:

❌ Incorrect CSS or JS path

🌐 No internet connection (Google Fonts required)

🕓 Detection script runs after 3 seconds

✅ Fix:

Verify paths:

```html
<link rel="stylesheet" href="node_modules/bob-styles/dist/index.css" />
<script src="node_modules/bob-styles/dist/js/font-detection.js"></script>
```

Open DevTools → check Network tab for font 404 errors.

Ensure font-detection.js runs before closing </body>.

Wait at least 3 seconds for fallback activation.

🎨 Styles Not Applying

Possible causes:

Custom CSS overrides Bob Styles

Index.css loaded after custom CSS

Cache issues

✅ Fix:

Ensure Bob Styles loads before your own CSS.

Try hard refresh (Ctrl+Shift+R / Cmd+Shift+R).

Verify class names match exactly.

🏗️ Build or Installation Errors

✅ Fix:

```bash
rm -rf node_modules package-lock.json
npm install
npm run build
```

If using local Sass:

```bash
npm install -g sass
```

⚡ Performance Tips

Minimize your bundle with tree-shaking when using Vite/Webpack.

Only import the modules you need:

```scss
@use "bob-styles/src/fonts";
@use "bob-styles/src/components";
```

## 💬 Need Help?

- [📦 npm Package](https://www.npmjs.com/package/bob-styles)

- [🐞 Report an Issue](https://github.com/fathriAbanoub/utility-styles/issues)

- [💬 Discussions](https://github.com/fathriAbanoub/utility-styles/discussions)

← [Examples](Examples)[Font-System](Font-System) →

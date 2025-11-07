# Build System

Bob Styles uses a modern build system with SCSS compilation, JavaScript processing, and automated optimization.

## Build Scripts

### Available Commands
```bash
npm run build        # Full production build
npm run dev          # Development build with watch
npm run build:scss   # Compile SCSS only
npm run build:js     # Copy JavaScript files
npm run optimize     # Run optimization analysis
npm run demo         # Start demo server
```

### Build Process
1. SCSS compilation with Sass
2. JavaScript file copying
3. Automated optimization
4. Source map generation

## SCSS Compilation

### Sass Configuration
```bash
sass src/index.scss dist/index.css --style compressed --source-map
```

### Watch Mode
```bash
sass --watch src/index.scss dist/index.css --source-map
```

### Output Structure
```
dist/
├── index.css          # Compiled CSS
├── index.css.map      # Source map
└── js/
    └── font-detection.js
```

## File Structure

### Source Files
```
src/
├── index.scss                    # Main entry point
├── variables.scss                # CSS variables
├── css-variables-automation.scss # Variable automation
├── fonts.scss                    # Font imports
├── components.scss               # Component imports
├── fluid-typography.scss         # Fluid typography
├── component-system.scss         # Component system
├── js/
│   └── font-detection.js        # Font detection script
├── fonts/                       # Font files
└── components/                  # Component partials
```

### Build Output
```
dist/
├── index.css         # Minified CSS (45KB)
├── index.css.map     # Source map
└── js/
    └── font-detection.js
```

## Development Workflow

### Local Development
```bash
# Start development server
npm run dev

# In another terminal
npm run demo  # Serves demo files on port 8000
```

### File Watching
The development build automatically watches for changes:
- SCSS files are recompiled
- Source maps are updated
- Browser can auto-reload

## Production Build

### Optimization Steps
1. SCSS compilation with compression
2. CSS minification
3. Source map generation
4. JavaScript file copying
5. Bundle analysis
6. Performance reporting

### Build Output Analysis
```bash
npm run optimize
# Outputs:
# - Bundle size metrics
# - Compression ratios
# - Performance recommendations
```

# Components Reference

Bob Styles includes a comprehensive component system with pre-built UI elements and advanced component architecture.

## Header Components

### Basic Header
```html
<header class="head">
  <div class="headerleft">
    <h1 class="font-heading">Site Title</h1>
    <p class="font-body">Tagline</p>
  </div>
  <ul class="headerright">
    <li><span>Login</span></li>
    <li><span>Cart</span></li>
  </ul>
</header>
```

### Navigation Header
```html
<nav class="flex items-center justify-between p-4">
  <div class="font-heading text-xl">Brand</div>
  <ul class="flex gap-4">
    <li><a href="#" class="font-body">Home</a></li>
    <li><a href="#" class="font-body">About</a></li>
    <li><a href="#" class="font-body">Contact</a></li>
  </ul>
</nav>
```

## Component System Architecture

### CSS Custom Properties Integration
Bob Styles automatically generates CSS custom properties for consistent theming:

```css
:root {
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-6: 1.5rem;
  
  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.125rem;
  --font-size-xl: 1.25rem;
  --font-size-2xl: 1.5rem;
  --font-size-3xl: 1.875rem;
  
  --font-weight-light: 300;
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
}
```

## Button Components

### Primary Button
```html
<button class="font-button rounded shadow transition p-3 cursor-pointer">
  Primary Action
</button>
```

### Secondary Button
```html
<button class="font-body rounded transition p-3 cursor-pointer opacity-75">
  Secondary Action
</button>
```

## Card Components

### Basic Card
```html
<div class="rounded-lg shadow-md p-4 transition">
  <h3 class="font-heading text-xl">Card Title</h3>
  <p class="font-body text-base opacity-75">Card description text</p>
  <button class="font-button rounded shadow transition p-2">Action</button>
</div>
```

### Product Card
```html
<div class="rounded-lg shadow-md overflow-hidden transition">
  <img src="product.jpg" alt="Product" class="w-full h-auto">
  <div class="p-4">
    <h3 class="font-heading text-lg">Product Name</h3>
    <p class="font-price text-xl">$99.99</p>
    <button class="font-button rounded shadow transition p-3 w-full">
      Add to Cart
    </button>
  </div>
</div>
```

## Layout Components

### Container
```html
<div class="w-full p-4">
  <div class="max-w-6xl mx-auto">
    <!-- Content -->
  </div>
</div>
```

### Flex Layout
```html
<div class="flex flex-col md:flex gap-4 p-4">
  <div class="flex-1 rounded shadow p-4">Main Content</div>
  <div class="w-full md:w-64 rounded shadow p-4">Sidebar</div>
</div>
```

## Form Components

### Input Field
```html
<div class="flex flex-col gap-2">
  <label class="font-medium text-sm">Email</label>
  <input type="email" class="rounded p-3 border transition">
</div>
```

### Form Group
```html
<form class="flex flex-col gap-4 p-4">
  <div class="flex flex-col gap-2">
    <label class="font-medium">Name</label>
    <input type="text" class="rounded p-3 border">
  </div>
  <div class="flex flex-col gap-2">
    <label class="font-medium">Message</label>
    <textarea class="rounded p-3 border" rows="4"></textarea>
  </div>
  <button class="font-button rounded shadow transition p-3">Submit</button>
</form>
```

## Advanced Components

### Modal
```html
<div class="fixed top-0 left-0 w-full h-full flex items-center justify-center z-50">
  <div class="absolute top-0 left-0 w-full h-full bg-black opacity-50"></div>
  <div class="relative rounded-lg shadow-lg p-6 bg-white">
    <h2 class="font-heading text-xl">Modal Title</h2>
    <p class="font-body">Modal content</p>
    <button class="font-button rounded shadow transition p-2">Close</button>
  </div>
</div>
```

### Dropdown
```html
<div class="relative">
  <button class="font-button rounded shadow transition p-3">Menu</button>
  <div class="absolute top-full left-0 rounded shadow-lg bg-white hidden">
    <a href="#" class="block p-3 font-body">Option 1</a>
    <a href="#" class="block p-3 font-body">Option 2</a>
    <a href="#" class="block p-3 font-body">Option 3</a>
  </div>
</div>
```

## Component Customization

### Using CSS Custom Properties
```css
.custom-button {
  --button-bg: #3b82f6;
  --button-text: white;
  --button-radius: var(--radius-lg);
  
  background: var(--button-bg);
  color: var(--button-text);
  border-radius: var(--button-radius);
}
```

### Extending Components
```scss
.enhanced-card {
  @extend .rounded-lg;
  @extend .shadow-md;
  @extend .p-4;
  @extend .transition;
  
  border: 1px solid #e5e7eb;
  
  &:hover {
    @extend .shadow-lg;
  }
}
```

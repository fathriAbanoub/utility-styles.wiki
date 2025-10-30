# Components

Bob Styles includes pre-built, customizable components to speed up your development.

## Table of Contents

- [Header Components](#header-components)
- [Customization](#customization)
- [Building Your Own](#building-your-own)

## Header Components

### `.head` - Base Header

The main header container with default styling.

**Features**:

- Flexbox layout
- Right-aligned content
- 40px padding
- Bottom border separator

**CSS Properties**:

```css
.head {
  display: flex;
  justify-content: flex-end;
  align-items: flex-start;
  padding: 40px;
  border-bottom: 1px solid #f3f3f3;
}
```

**Basic Usage**:

```html
<header class="head">
  <div>Header content</div>
</header>
```

### `.headerleft` - Left Section

Container for left-aligned header content (logo, title, navigation).

**Features**:

- Flexbox with centered alignment
- 20px gap between children
- Grows to fill available space

**CSS Properties**:

```css
.headerleft {
  display: flex;
  align-items: center;
  gap: 20px;
  flex-grow: 1;
}
```

**Usage**:

```html
<header class="head">
  <div class="headerleft">
    <img src="logo.png" alt="Logo" />
    <h1>My App</h1>
  </div>
</header>
```

### `.headertext` - Text Container

Specialized container for header title and subtitle.

**Features**:

- Styled h3 heading (24px, font-weight 500)
- Styled p description (14px, gray color)
- Zero margins for clean stacking

**CSS Properties**:

```css
.headertext h3 {
  margin: 0;
  font-weight: 500;
  font-size: 24px;
}

.headertext p {
  margin: 0;
  font-size: 14px;
  color: #9c9c9c;
}
```

**Usage**:

```html
<div class="headertext">
  <h3>Dashboard</h3>
  <p>Manage your account</p>
</div>
```

### `.headerright` - Right Section

Container for right-aligned header content (user menu, actions, notifications).

**Features**:

- Flexbox with centered alignment
- 20px gap between items
- List-style removed for clean appearance
- Cursor pointer on items

**CSS Properties**:

```css
.headerright {
  display: flex;
  align-items: center;
  gap: 20px;
  list-style: none;
  margin: 0;
}

.headerright li {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  position: relative;
}
```

**Usage**:

```html
<ul class="headerright">
  <li>
    <span>Profile</span>
  </li>
  <li>
    <span>Settings</span>
  </li>
</ul>
```

## Complete Header Examples

### Example 1: Simple Application Header

```html
<header class="head ui-font">
  <div class="headerleft">
    <div class="headertext">
      <h3>My Application</h3>
      <p>Welcome back, User</p>
    </div>
  </div>

  <ul class="headerright">
    <li>
      <span>Notifications</span>
    </li>
    <li>
      <span>Profile</span>
    </li>
  </ul>
</header>
```

**Result**: A header with left-aligned title/subtitle and right-aligned navigation items.

### Example 2: E-commerce Header

```html
<header class="head ecommerce-font">
  <div class="headerleft">
    <img src="logo.png" alt="Store Logo" style="height: 40px;" />
    <div class="headertext">
      <h3 class="font-heading">Premium Store</h3>
      <p>Quality products since 2020</p>
    </div>
  </div>

  <ul class="headerright">
    <li>
      <span>🔍 Search</span>
    </li>
    <li>
      <span>❤️ Wishlist (3)</span>
    </li>
    <li>
      <span>🛒 Cart (2)</span>
    </li>
    <li>
      <span>👤 Account</span>
    </li>
  </ul>
</header>
```

### Example 3: Dashboard Header with Actions

```html
<header class="head ui-font">
  <div class="headerleft">
    <button class="rounded-md p-2">☰</button>
    <div class="headertext">
      <h3>Analytics Dashboard</h3>
      <p>Real-time insights</p>
    </div>
  </div>

  <ul class="headerright">
    <li>
      <input
        type="search"
        placeholder="Search..."
        class="rounded p-2"
        style="border: 1px solid #ddd;"
      />
    </li>
    <li>
      <button class="rounded-md p-2 shadow">
        <span>Export Data</span>
      </button>
    </li>
    <li>
      <img
        src="avatar.jpg"
        alt="User"
        class="rounded-full"
        style="width: 40px; height: 40px;"
      />
      <span>John Doe</span>
    </li>
  </ul>
</header>
```

### Example 4: Blog Header

```html
<header class="head blog-font">
  <div class="headerleft">
    <div class="headertext">
      <h3 class="blog-primary-Bold">Tech Blog</h3>
      <p>Insights and tutorials</p>
    </div>
    <nav class="flex gap-4">
      <a href="#" class="font-semibold">Articles</a>
      <a href="#" class="font-semibold">About</a>
      <a href="#" class="font-semibold">Contact</a>
    </nav>
  </div>

  <ul class="headerright">
    <li>
      <button class="rounded-md p-2 font-button">Subscribe</button>
    </li>
  </ul>
</header>
```

### Example 5: Full-Width Header with Centered Content

```html
<header class="head" style="justify-content: space-between;">
  <div class="headerleft" style="flex-grow: 0;">
    <img src="logo.png" alt="Logo" style="height: 32px;" />
  </div>

  <div class="headertext text-center" style="flex-grow: 1;">
    <h3>Centered Title</h3>
    <p>Tagline here</p>
  </div>

  <ul class="headerright" style="flex-grow: 0;">
    <li><span>Login</span></li>
    <li><span>Sign Up</span></li>
  </ul>
</header>
```

## Customization

### Modifying Padding

```html
<!-- Increase padding -->
<header class="head p-6">
  <!-- content -->
</header>

<!-- Reduce padding -->
<header class="head p-2">
  <!-- content -->
</header>
```

### Changing Border

```html
<!-- Thicker border -->
<header class="head" style="border-bottom: 2px solid #000;">
  <!-- content -->
</header>

<!-- No border -->
<header class="head" style="border-bottom: none;">
  <!-- content -->
</header>

<!-- Colored border -->
<header class="head" style="border-bottom: 1px solid #007bff;">
  <!-- content -->
</header>
```

### Adjusting Alignment

```html
<!-- Center everything -->
<header class="head" style="justify-content: center;">
  <div class="headertext text-center">
    <h3>Centered Header</h3>
  </div>
</header>

<!-- Space between sections -->
<header class="head" style="justify-content: space-between;">
  <div class="headerleft">Left</div>
  <div class="headerright">Right</div>
</header>
```

### Custom Gaps

```html
<!-- Larger gaps in headerright -->
<ul class="headerright" style="gap: 40px;">
  <li>Item 1</li>
  <li>Item 2</li>
</ul>

<!-- Smaller gaps in headerleft -->
<div class="headerleft" style="gap: 10px;">
  <span>Item 1</span>
  <span>Item 2</span>
</div>
```

### Sticky Header

```html
<header class="head sticky top-0 z-50" style="background: white;">
  <!-- content -->
</header>
```

### Responsive Header

```html
<header class="head">
  <div class="headerleft">
    <div class="headertext">
      <h3>My App</h3>
      <p class="sm:hidden">Hidden on mobile</p>
    </div>
  </div>

  <ul class="headerright">
    <li class="lg:hidden">
      <span>☰ Menu</span>
    </li>
    <li class="hidden lg:block">
      <span>Full Navigation</span>
    </li>
  </ul>
</header>
```

## Building Your Own Components

### Creating a Custom Component

You can build on Bob Styles' foundation:

```html
<!-- Custom card component -->
<div class="flex flex-col p-4 rounded-lg shadow-md ui-font">
  <h3 class="font-heading text-xl">Card Title</h3>
  <p class="font-body text-sm">Card description</p>
  <button class="font-button p-2 rounded">Action</button>
</div>
```

### Combining Classes

```html
<!-- Custom button component -->
<button
  class="
  ui-primary-font 
  font-button 
  flex items-center gap-2 
  p-3 
  rounded-lg 
  shadow 
  transition
"
>
  <span>💾</span>
  <span>Save Changes</span>
</button>
```

### Using SCSS to Extend

If you're using the SCSS source:

```scss
// my-components.scss
@use "bob-styles/src/components" as *;

.my-custom-header {
  @extend .head;
  background: linear-gradient(to right, #667eea 0%, #764ba2 100%);
  color: white;

  .headertext h3 {
    color: white;
  }
}
```

## Styling Tips

### Adding Icons

```html
<ul class="headerright">
  <li>
    <!-- Using emoji -->
    <span>🔔</span>
    <span>Notifications</span>
  </li>
  <li>
    <!-- Using Font Awesome (if loaded) -->
    <i class="fas fa-user"></i>
    <span>Profile</span>
  </li>
</ul>
```

### Adding Badges

```html
<ul class="headerright">
  <li style="position: relative;">
    <span>🛒 Cart</span>
    <span
      style="
      position: absolute;
      top: -5px;
      right: -5px;
      background: red;
      color: white;
      border-radius: 50%;
      padding: 2px 6px;
      font-size: 10px;
    "
      >3</span
    >
  </li>
</ul>
```

### Hover Effects

```html
<ul class="headerright">
  <li
    class="transition"
    style="border-radius: 8px; padding: 8px;"
    onmouseover="this.style.background='#f0f0f0'"
    onmouseout="this.style.background='transparent'"
  >
    <span>Profile</span>
  </li>
</ul>
```

## Accessibility

### Semantic HTML

```html
<!-- ✅ Good: Semantic elements -->
<header class="head">
  <nav class="headerleft">
    <h1 class="headertext">
      <span>My App</span>
    </h1>
  </nav>
</header>

<!-- ❌ Bad: Divs everywhere -->
<div class="head">
  <div class="headerleft">
    <div class="headertext">My App</div>
  </div>
</div>
```

### ARIA Labels

```html
<header class="head" role="banner" aria-label="Main navigation">
  <nav class="headerleft" aria-label="Primary">
    <!-- content -->
  </nav>

  <ul class="headerright" aria-label="User menu">
    <li><button aria-label="Notifications">🔔</button></li>
    <li><button aria-label="User profile">👤</button></li>
  </ul>
</header>
```

### Keyboard Navigation

```html
<ul class="headerright">
  <li tabindex="0" onkeypress="if(event.key==='Enter') this.click()">
    <span>Profile</span>
  </li>
</ul>
```

## Next Steps

- [Learn Utility Classes](Utility-Classes)
- [View Complete Examples](Examples)
- [Read Font System](Font-System)
  ← [Font-System](Font-System)[Utility-Classes](Utility-Classes) →

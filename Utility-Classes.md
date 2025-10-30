# Utility Classes

Complete reference of all utility classes available in Bob Styles.

## Table of Contents

- [Layout](#layout)
- [Flexbox](#flexbox)
- [Spacing](#spacing)
- [Typography](#typography)
- [Borders](#borders)
- [Shadows](#shadows)
- [Position](#position)
- [Size](#size)
- [Display](#display)
- [Overflow](#overflow)
- [Cursor & Interaction](#cursor--interaction)
- [Opacity](#opacity)
- [Responsive](#responsive)

## Layout

### Display

| Class           | CSS                                     | Description       |
| --------------- | --------------------------------------- | ----------------- |
| `.flex`         | `display: flex`                         | Flexbox container |
| `.flex-col`     | `display: flex; flex-direction: column` | Column flexbox    |
| `.block`        | `display: block`                        | Block element     |
| `.inline-block` | `display: inline-block`                 | Inline block      |
| `.hidden`       | `display: none`                         | Hide element      |

**Example**:

```html
<div class="flex">Flex container</div>
<div class="flex-col">Column layout</div>
<div class="block">Block element</div>
<span class="inline-block">Inline block</span>
<div class="hidden">Hidden element</div>
```

## Flexbox

### Alignment

| Class              | CSS                                                           | Description               |
| ------------------ | ------------------------------------------------------------- | ------------------------- |
| `.items-center`    | `align-items: center`                                         | Center items vertically   |
| `.justify-center`  | `justify-content: center`                                     | Center items horizontally |
| `.justify-between` | `justify-content: space-between`                              | Space between items       |
| `.flex-center`     | `display: flex; align-items: center; justify-content: center` | Center both ways          |

**Example**:

```html
<!-- Center vertically -->
<div class="flex items-center">
  <span>Centered</span>
</div>

<!-- Center horizontally -->
<div class="flex justify-center">
  <span>Centered</span>
</div>

<!-- Space between -->
<div class="flex justify-between">
  <span>Left</span>
  <span>Right</span>
</div>

<!-- Center both ways -->
<div class="flex-center" style="height: 200px;">
  <span>Perfectly centered</span>
</div>
```

### Gap

| Class    | CSS            | Description |
| -------- | -------------- | ----------- |
| `.gap-1` | `gap: 0.25rem` | 4px gap     |
| `.gap-2` | `gap: 0.5rem`  | 8px gap     |
| `.gap-3` | `gap: 0.75rem` | 12px gap    |
| `.gap-4` | `gap: 1rem`    | 16px gap    |
| `.gap-6` | `gap: 1.5rem`  | 24px gap    |

**Example**:

```html
<div class="flex gap-2">
  <button>Button 1</button>
  <button>Button 2</button>
  <button>Button 3</button>
</div>

<div class="flex gap-4">
  <div>Item 1</div>
  <div>Item 2</div>
</div>
```

## Spacing

### Padding

| Class  | CSS                | Description    |
| ------ | ------------------ | -------------- |
| `.p-1` | `padding: 0.25rem` | 4px all sides  |
| `.p-2` | `padding: 0.5rem`  | 8px all sides  |
| `.p-3` | `padding: 0.75rem` | 12px all sides |
| `.p-4` | `padding: 1rem`    | 16px all sides |
| `.p-6` | `padding: 1.5rem`  | 24px all sides |

**Example**:

```html
<div class="p-2">Small padding</div>
<div class="p-4">Medium padding</div>
<div class="p-6">Large padding</div>
```

### Margin

| Class  | CSS               | Description    |
| ------ | ----------------- | -------------- |
| `.m-1` | `margin: 0.25rem` | 4px all sides  |
| `.m-2` | `margin: 0.5rem`  | 8px all sides  |
| `.m-3` | `margin: 0.75rem` | 12px all sides |
| `.m-4` | `margin: 1rem`    | 16px all sides |
| `.m-6` | `margin: 1.5rem`  | 24px all sides |

**Example**:

```html
<div class="m-2">Small margin</div>
<div class="m-4">Medium margin</div>
<div class="m-6">Large margin</div>
```

## Typography

### Font Sizes

| Class        | CSS                   | Size |
| ------------ | --------------------- | ---- |
| `.text-sm`   | `font-size: 0.875rem` | 14px |
| `.text-base` | `font-size: 1rem`     | 16px |
| `.text-lg`   | `font-size: 1.125rem` | 18px |
| `.text-xl`   | `font-size: 1.25rem`  | 20px |
| `.text-2xl`  | `font-size: 1.5rem`   | 24px |
| `.text-3xl`  | `font-size: 1.875rem` | 30px |

**Example**:

```html
<p class="text-sm">Small text</p>
<p class="text-base">Normal text</p>
<p class="text-lg">Large text</p>
<p class="text-xl">Extra large text</p>
<p class="text-2xl">2X large text</p>
<p class="text-3xl">3X large text</p>
```

### Font Weights

| Class            | CSS                | Weight   |
| ---------------- | ------------------ | -------- |
| `.font-light`    | `font-weight: 300` | Light    |
| `.font-normal`   | `font-weight: 400` | Normal   |
| `.font-medium`   | `font-weight: 500` | Medium   |
| `.font-semibold` | `font-weight: 600` | Semibold |
| `.font-bold`     | `font-weight: 700` | Bold     |

**Example**:

```html
<p class="font-light">Light text</p>
<p class="font-normal">Normal text</p>
<p class="font-medium">Medium text</p>
<p class="font-semibold">Semibold text</p>
<p class="font-bold">Bold text</p>
```

### Text Alignment

| Class          | CSS                  | Description    |
| -------------- | -------------------- | -------------- |
| `.text-left`   | `text-align: left`   | Left aligned   |
| `.text-center` | `text-align: center` | Center aligned |
| `.text-right`  | `text-align: right`  | Right aligned  |

**Example**:

```html
<p class="text-left">Left aligned text</p>
<p class="text-center">Centered text</p>
<p class="text-right">Right aligned text</p>
```

### Font Families

#### Individual Fonts

| Class              | Font Family            |
| ------------------ | ---------------------- |
| `.font-inter`      | Inter, sans-serif      |
| `.font-poppins`    | Poppins, sans-serif    |
| `.font-montserrat` | Montserrat, sans-serif |
| `.font-open-sans`  | Open Sans, sans-serif  |

#### Semantic Combinations

| Class              | Properties                           | Use Case              |
| ------------------ | ------------------------------------ | --------------------- |
| `.font-heading`    | Inter, 600, 1.2 line-height          | Page/section headings |
| `.font-subheading` | Inter, 500, 1.3 line-height          | Subheadings           |
| `.font-body`       | Inter, 400, 1.5 line-height          | Body text             |
| `.font-price`      | Inter, 700, 1.2 line-height          | Price displays        |
| `.font-button`     | Inter, 600, uppercase, 0.5px spacing | Button text           |

**Example**:

```html
<h1 class="font-heading">Main Heading</h1>
<h2 class="font-subheading">Subheading</h2>
<p class="font-body">Body paragraph text</p>
<span class="font-price">$29.99</span>
<button class="font-button">Click Me</button>
```

## Borders

### Border Radius

| Class           | CSS                       | Description   |
| --------------- | ------------------------- | ------------- |
| `.rounded`      | `border-radius: 0.25rem`  | 4px rounded   |
| `.rounded-md`   | `border-radius: 0.375rem` | 6px rounded   |
| `.rounded-lg`   | `border-radius: 0.5rem`   | 8px rounded   |
| `.rounded-full` | `border-radius: 9999px`   | Fully rounded |

**Example**:

```html
<div class="rounded p-4" style="border: 1px solid #ddd;">
  Small rounded corners
</div>

<div class="rounded-md p-4" style="border: 1px solid #ddd;">
  Medium rounded corners
</div>

<div class="rounded-lg p-4" style="border: 1px solid #ddd;">
  Large rounded corners
</div>

<img src="avatar.jpg" class="rounded-full" style="width: 50px; height: 50px;" />
```

## Shadows

| Class        | CSS                                               | Description   |
| ------------ | ------------------------------------------------- | ------------- |
| `.shadow`    | `box-shadow: 0 1px 3px 0 rgba(0,0,0,0.1)...`      | Small shadow  |
| `.shadow-md` | `box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1)...`   | Medium shadow |
| `.shadow-lg` | `box-shadow: 0 10px 15px -3px rgba(0,0,0,0.1)...` | Large shadow  |

**Example**:

```html
<div class="shadow p-4 rounded">Small shadow</div>
<div class="shadow-md p-4 rounded">Medium shadow</div>
<div class="shadow-lg p-4 rounded">Large shadow</div>
```

## Position

### Position Types

| Class       | CSS                  |
| ----------- | -------------------- |
| `.relative` | `position: relative` |
| `.absolute` | `position: absolute` |
| `.sticky`   | `position: sticky`   |

### Position Values

| Class       | CSS         |
| ----------- | ----------- |
| `.top-0`    | `top: 0`    |
| `.bottom-0` | `bottom: 0` |
| `.left-0`   | `left: 0`   |
| `.right-0`  | `right: 0`  |

**Example**:

```html
<!-- Sticky header -->
<header class="sticky top-0 z-50">Sticky header</header>

<!-- Absolute positioning -->
<div class="relative">
  <div class="absolute top-0 right-0">Badge</div>
</div>
```

### Z-Index

| Class   | CSS           |
| ------- | ------------- |
| `.z-10` | `z-index: 10` |
| `.z-20` | `z-index: 20` |
| `.z-30` | `z-index: 30` |
| `.z-40` | `z-index: 40` |
| `.z-50` | `z-index: 50` |

**Example**:

```html
<div class="relative z-10">Layer 1</div>
<div class="relative z-20">Layer 2 (above)</div>
```

## Size

### Width

| Class     | CSS           |
| --------- | ------------- |
| `.w-full` | `width: 100%` |
| `.w-auto` | `width: auto` |

### Height

| Class     | CSS            |
| --------- | -------------- |
| `.h-full` | `height: 100%` |
| `.h-auto` | `height: auto` |

**Example**:

```html
<div class="w-full">Full width</div>
<img src="image.jpg" class="w-full h-auto" alt="Responsive image" />
```

## Display

| Class           | CSS                     |
| --------------- | ----------------------- |
| `.block`        | `display: block`        |
| `.inline-block` | `display: inline-block` |
| `.hidden`       | `display: none`         |

**Example**:

```html
<div class="block">Block element</div>
<span class="inline-block">Inline block</span>
<div class="hidden">Hidden element</div>
```

## Overflow

| Class              | CSS                |
| ------------------ | ------------------ |
| `.overflow-hidden` | `overflow: hidden` |
| `.overflow-auto`   | `overflow: auto`   |
| `.overflow-scroll` | `overflow: scroll` |

**Example**:

```html
<div class="overflow-hidden" style="height: 100px;">Content is clipped</div>

<div class="overflow-auto" style="height: 100px;">Scrollable if needed</div>
```

## Cursor & Interaction

### Cursor

| Class             | CSS               |
| ----------------- | ----------------- |
| `.cursor-pointer` | `cursor: pointer` |
| `.cursor-default` | `cursor: default` |

**Example**:

```html
<button class="cursor-pointer">Clickable</button>
<div class="cursor-default">Normal cursor</div>
```

### User Select

| Class          | CSS                 |
| -------------- | ------------------- |
| `.select-none` | `user-select: none` |

**Example**:

```html
<div class="select-none">Can't select this text</div>
```

### Pointer Events

| Class                  | CSS                    |
| ---------------------- | ---------------------- |
| `.pointer-events-none` | `pointer-events: none` |

**Example**:

```html
<div class="pointer-events-none">Not clickable</div>
```

## Opacity

| Class          | CSS             |
| -------------- | --------------- |
| `.opacity-0`   | `opacity: 0`    |
| `.opacity-50`  | `opacity: 0.5`  |
| `.opacity-75`  | `opacity: 0.75` |
| `.opacity-100` | `opacity: 1`    |

**Example**:

```html
<div class="opacity-0">Invisible</div>
<div class="opacity-50">Semi-transparent</div>
<div class="opacity-100">Fully visible</div>
```

## Transitions

| Class         | CSS                          |
| ------------- | ---------------------------- |
| `.transition` | `transition: all 150ms ease` |

**Example**:

```html
<button
  class="transition"
  onmouseover="this.style.transform='scale(1.1)'"
  onmouseout="this.style.transform='scale(1)'"
>
  Hover me
</button>
```

## Responsive

### Mobile (max-width: 640px)

| Class         | Effect           |
| ------------- | ---------------- |
| `.sm\:hidden` | Hidden on mobile |
| `.sm\:block`  | Block on mobile  |
| `.sm\:flex`   | Flex on mobile   |

### Tablet (641px - 768px)

| Class         | Effect           |
| ------------- | ---------------- |
| `.md\:hidden` | Hidden on tablet |
| `.md\:block`  | Block on tablet  |
| `.md\:flex`   | Flex on tablet   |

### Desktop (769px+)

| Class         | Effect            |
| ------------- | ----------------- |
| `.lg\:hidden` | Hidden on desktop |
| `.lg\:block`  | Block on desktop  |
| `.lg\:flex`   | Flex on desktop   |

### Extra Large (1024px+)

| Class         | Effect               |
| ------------- | -------------------- |
| `.xl\:hidden` | Hidden on XL screens |
| `.xl\:block`  | Block on XL screens  |
| `.xl\:flex`   | Flex on XL screens   |

**Example**:

```html
<!-- Mobile menu button (hidden on desktop) -->
<button class="lg:hidden">☰ Menu</button>

<!-- Desktop navigation (hidden on mobile) -->
<nav class="hidden lg:flex">
  <a href="#">Home</a>
  <a href="#">About</a>
  <a href="#">Contact</a>
</nav>

<!-- Responsive layout -->
<div class="flex-col md:flex lg:flex">
  <div>Column on mobile, row on tablet+</div>
  <div>Second item</div>
</div>
```

## Practical Examples

### Card Component

```html
<div class="rounded-lg shadow-md p-6 ui-font">
  <h3 class="font-heading text-xl">Card Title</h3>
  <p class="font-body text-sm m-2">Card description text</p>
  <button class="font-button rounded p-2 transition">Read More</button>
</div>
```

### Flexbox Layout

```html
<div class="flex justify-between items-center p-4">
  <div class="font-heading">Left Content</div>
  <div class="flex gap-2">
    <button class="rounded p-2">Button 1</button>
    <button class="rounded p-2">Button 2</button>
  </div>
</div>
```

### Centered Content

```html
<div class="flex-center" style="height: 100vh;">
  <div class="text-center">
    <h1 class="font-heading text-3xl">Welcome</h1>
    <p class="font-body text-lg m-4">Centered content</p>
  </div>
</div>
```

### Responsive Grid

```html
<div class="flex flex-col md:flex gap-4">
  <div class="w-full md:w-auto p-4 rounded shadow">Item 1</div>
  <div class="w-full md:w-auto p-4 rounded shadow">Item 2</div>
  <div class="w-full md:w-auto p-4 rounded shadow">Item 3</div>
</div>
```

### Sticky Sidebar

```html
<div class="flex gap-6">
  <!-- Sticky sidebar -->
  <aside class="sticky top-0 h-full" style="width: 250px;">
    <nav class="flex flex-col gap-2">
      <a href="#">Link 1</a>
      <a href="#">Link 2</a>
    </nav>
  </aside>

  <!-- Main content -->
  <main class="flex-1">
    <p>Main content here...</p>
  </main>
</div>
```

## Combining Utilities

The real power comes from combining utilities:

```html
<!-- Styled button -->
<button
  class="
  font-button
  flex items-center gap-2
  p-3 px-6
  rounded-lg
  shadow-md
  transition
  cursor-pointer
"
>
  <span>💾</span>
  <span>Save Changes</span>
</button>

<!-- Product card -->
<div
  class="
  flex flex-col
  p-4
  rounded-lg
  shadow-lg
  transition
  cursor-pointer
"
>
  <img src="product.jpg" class="rounded-md w-full h-auto" />
  <h3 class="font-heading text-xl m-2">Product Name</h3>
  <p class="font-body text-sm opacity-75">Description</p>
  <span class="font-price text-2xl m-2">$29.99</span>
  <button class="font-button p-2 rounded transition">Add to Cart</button>
</div>
```

## Next Steps

- [View Complete Examples](Examples)
- [Learn Font System](Font-System)
- [Explore Components](Components)
  ← [Components](Components)[API-Reference](API-Reference) →

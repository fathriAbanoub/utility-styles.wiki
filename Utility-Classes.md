# Utility Classes Reference

Complete reference for all utility classes available in Bob Styles.

## Layout & Flexbox

### Display
```css
.flex              /* display: flex */
.flex-col          /* flex-direction: column */
.flex-center       /* display: flex + center alignment */
.block             /* display: block */
.inline-block      /* display: inline-block */
.hidden            /* display: none */
```

### Alignment
```css
.items-center      /* align-items: center */
.justify-center    /* justify-content: center */
.justify-between   /* justify-content: space-between */
.text-center       /* text-align: center */
.text-left         /* text-align: left */
.text-right        /* text-align: right */
```

## Spacing

### Padding
```css
.p-1               /* padding: var(--space-1) */
.p-2               /* padding: var(--space-2) */
.p-3               /* padding: var(--space-3) */
.p-4               /* padding: var(--space-4) */
.p-6               /* padding: var(--space-6) */
```

### Margin
```css
.m-1               /* margin: var(--space-1) */
.m-2               /* margin: var(--space-2) */
.m-3               /* margin: var(--space-3) */
.m-4               /* margin: var(--space-4) */
.m-6               /* margin: var(--space-6) */
```

### Gap
```css
.gap-1             /* gap: var(--space-1) */
.gap-2             /* gap: var(--space-2) */
.gap-3             /* gap: var(--space-3) */
.gap-4             /* gap: var(--space-4) */
.gap-6             /* gap: var(--space-6) */
```

## Typography

### Font Sizes
```css
.text-sm           /* font-size: var(--font-size-sm) */
.text-base         /* font-size: var(--font-size-base) */
.text-lg           /* font-size: var(--font-size-lg) */
.text-xl           /* font-size: var(--font-size-xl) */
.text-2xl          /* font-size: var(--font-size-2xl) */
.text-3xl          /* font-size: var(--font-size-3xl) */
```

### Font Weights
```css
.font-light        /* font-weight: var(--font-weight-light) */
.font-normal       /* font-weight: var(--font-weight-normal) */
.font-medium       /* font-weight: var(--font-weight-medium) */
.font-semibold     /* font-weight: var(--font-weight-semibold) */
.font-bold         /* font-weight: var(--font-weight-bold) */
```

### Font Families
```css
.font-inter        /* font-family: "Inter", sans-serif */
.font-poppins      /* font-family: "Poppins", sans-serif */
.font-montserrat   /* font-family: "Montserrat", sans-serif */
.font-open-sans    /* font-family: "Open Sans", sans-serif */
```

### E-commerce Typography
```css
.font-heading      /* Inter 600, line-height: 1.2 */
.font-subheading   /* Inter 500, line-height: 1.3 */
.font-body         /* Inter 400, line-height: 1.5 */
.font-price        /* Inter 700, line-height: 1.2 */
.font-button       /* Inter 600, uppercase, letter-spacing */
```

### Alternative Styles
```css
.font-elegant      /* Montserrat family */
.font-friendly     /* Poppins family */
.font-readable     /* Open Sans family */
```

## Borders & Radius

### Border Radius
```css
.rounded           /* border-radius: var(--radius-base) */
.rounded-md        /* border-radius: var(--radius-md) */
.rounded-lg        /* border-radius: var(--radius-lg) */
.rounded-full      /* border-radius: var(--radius-full) */
```

## Shadows
```css
.shadow            /* box-shadow: var(--shadow-base) */
.shadow-md         /* box-shadow: var(--shadow-md) */
.shadow-lg         /* box-shadow: var(--shadow-lg) */
```

## Positioning

### Position
```css
.relative          /* position: relative */
.absolute          /* position: absolute */
.sticky            /* position: sticky */
```

### Positioning Values
```css
.top-0             /* top: 0 */
.bottom-0          /* bottom: 0 */
.left-0            /* left: 0 */
.right-0           /* right: 0 */
```

### Z-Index
```css
.z-10              /* z-index: 10 */
.z-20              /* z-index: 20 */
.z-30              /* z-index: 30 */
.z-40              /* z-index: 40 */
.z-50              /* z-index: 50 */
```

## Sizing

### Width & Height
```css
.w-full            /* width: 100% */
.h-full            /* height: 100% */
.w-auto            /* width: auto */
.h-auto            /* height: auto */
```

## Overflow & Interaction

### Overflow
```css
.overflow-hidden   /* overflow: hidden */
.overflow-auto     /* overflow: auto */
.overflow-scroll   /* overflow: scroll */
```

### Cursor & Selection
```css
.cursor-pointer    /* cursor: pointer */
.cursor-default    /* cursor: default */
.select-none       /* user-select: none */
.pointer-events-none /* pointer-events: none */
```

## Opacity
```css
.opacity-0         /* opacity: 0 */
.opacity-50        /* opacity: 0.5 */
.opacity-75        /* opacity: 0.75 */
.opacity-100       /* opacity: 1 */
```

## Transitions
```css
.transition        /* Smooth transitions for common properties */
```

## Responsive Utilities

### Small Screens (max-width: 640px)
```css
.sm\:hidden        /* display: none on small screens */
.sm\:block         /* display: block on small screens */
.sm\:flex          /* display: flex on small screens */
```

### Medium Screens (641px - 768px)
```css
.md\:hidden        /* display: none on medium screens */
.md\:block         /* display: block on medium screens */
.md\:flex          /* display: flex on medium screens */
```

### Large Screens (min-width: 769px)
```css
.lg\:hidden        /* display: none on large screens */
.lg\:block         /* display: block on large screens */
.lg\:flex          /* display: flex on large screens */
```

### Extra Large Screens (min-width: 1024px)
```css
.xl\:hidden        /* display: none on xl screens */
.xl\:block         /* display: block on xl screens */
.xl\:flex          /* display: flex on xl screens */
```

## Usage Examples

### Card Component
```html
<div class="rounded-lg shadow-md p-4 transition">
  <h3 class="font-heading text-xl">Card Title</h3>
  <p class="font-body text-base opacity-75">Card description</p>
</div>
```

### Responsive Layout
```html
<div class="flex flex-col md:flex lg:flex gap-4 p-4">
  <div class="w-full lg:w-auto">Content</div>
</div>
```

### Button Styles
```html
<button class="font-button rounded shadow transition cursor-pointer p-3">
  Click Me
</button>
```

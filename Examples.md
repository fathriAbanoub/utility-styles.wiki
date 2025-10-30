# Examples

Real-world examples showing how to use Bob Styles in different scenarios.

## Table of Contents

- [Landing Page](#landing-page)
- [E-commerce Product Page](#e-commerce-product-page)
- [Blog Article](#blog-article)
- [Dashboard](#dashboard)
- [Documentation Site](#documentation-site)
- [Login Page](#login-page)
- [Pricing Page](#pricing-page)

## Landing Page

A modern landing page with hero section, features, and CTA.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Landing Page</title>
    <link rel="stylesheet" href="node_modules/bob-styles/dist/index.css" />
    <script src="node_modules/bob-styles/dist/js/font-detection.js"></script>
  </head>
  <body class="ui-font">
    <!-- Header -->
    <header class="head sticky top-0 z-50" style="background: white;">
      <div class="headerleft">
        <div class="font-heading text-xl">MyApp</div>
        <nav class="hidden lg:flex gap-4">
          <a href="#features" class="font-medium">Features</a>
          <a href="#pricing" class="font-medium">Pricing</a>
          <a href="#about" class="font-medium">About</a>
        </nav>
      </div>
      <ul class="headerright">
        <li><a href="#login" class="font-medium">Login</a></li>
        <li>
          <button
            class="font-button rounded-lg p-3 shadow"
            style="background: #007bff; color: white;"
          >
            Get Started
          </button>
        </li>
      </ul>
    </header>

    <!-- Hero Section -->
    <section class="flex-center flex-col p-6" style="min-height: 80vh;">
      <h1 class="font-heading text-3xl text-center" style="max-width: 800px;">
        Build Amazing Products with Bob Styles
      </h1>
      <p
        class="font-body text-lg text-center m-4 opacity-75"
        style="max-width: 600px;"
      >
        A comprehensive CSS utility library with intelligent font management and
        pre-built components.
      </p>
      <div class="flex gap-4 m-4">
        <button
          class="font-button rounded-lg p-4 shadow-lg"
          style="background: #007bff; color: white;"
        >
          Get Started Free
        </button>
        <button class="font-button rounded-lg p-4 shadow">
          View Documentation
        </button>
      </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="p-6" style="background: #f8f9fa;">
      <h2 class="font-heading text-2xl text-center m-6">Features</h2>
      <div
        class="flex flex-col md:flex gap-6"
        style="max-width: 1200px; margin: 0 auto;"
      >
        <div class="flex-1 p-6 rounded-lg shadow bg-white">
          <h3 class="font-heading text-xl">🎨 Smart Fonts</h3>
          <p class="font-body m-2 opacity-75">
            4 curated font categories with automatic fallbacks
          </p>
        </div>

        <div class="flex-1 p-6 rounded-lg shadow bg-white">
          <h3 class="font-heading text-xl">⚡ Fast Setup</h3>
          <p class="font-body m-2 opacity-75">
            Install and use in minutes with zero configuration
          </p>
        </div>

        <div class="flex-1 p-6 rounded-lg shadow bg-white">
          <h3 class="font-heading text-xl">📱 Responsive</h3>
          <p class="font-body m-2 opacity-75">
            Mobile-first utilities for all screen sizes
          </p>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="p-6 text-center" style="background: #222; color: white;">
      <p class="font-body">© 2025 MyApp. All rights reserved.</p>
    </footer>
  </body>
</html>
```

## E-commerce Product Page

Complete product page with images, details, and shopping cart.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Product Page</title>
    <link rel="stylesheet" href="node_modules/bob-styles/dist/index.css" />
    <script src="node_modules/bob-styles/dist/js/font-detection.js"></script>
  </head>
  <body class="ecommerce-font">
    <!-- Header -->
    <header class="head">
      <div class="headerleft">
        <div class="font-heading text-2xl">Premium Store</div>
      </div>
      <ul class="headerright">
        <li><span>🔍 Search</span></li>
        <li><span>❤️ Wishlist (3)</span></li>
        <li><span>🛒 Cart (2)</span></li>
        <li><span>👤 Account</span></li>
      </ul>
    </header>

    <!-- Product Section -->
    <main
      class="flex flex-col lg:flex gap-6 p-6"
      style="max-width: 1400px; margin: 0 auto;"
    >
      <!-- Product Images -->
      <div class="flex-1">
        <img
          src="product-main.jpg"
          class="w-full h-auto rounded-lg shadow-lg"
          alt="Product"
        />
        <div class="flex gap-2 m-4">
          <img
            src="thumb1.jpg"
            class="rounded cursor-pointer"
            style="width: 80px; height: 80px; object-fit: cover;"
          />
          <img
            src="thumb2.jpg"
            class="rounded cursor-pointer"
            style="width: 80px; height: 80px; object-fit: cover;"
          />
          <img
            src="thumb3.jpg"
            class="rounded cursor-pointer"
            style="width: 80px; height: 80px; object-fit: cover;"
          />
        </div>
      </div>

      <!-- Product Details -->
      <div class="flex-1 flex flex-col gap-4">
        <h1 class="font-heading text-3xl">Premium Wireless Headphones</h1>

        <div class="flex items-center gap-2">
          <span>⭐⭐⭐⭐⭐</span>
          <span class="font-body text-sm opacity-75">(328 reviews)</span>
        </div>

        <div class="flex items-center gap-4">
          <span class="font-price text-3xl" style="color: #007bff;"
            >$129.99</span
          >
          <span
            class="font-body opacity-50"
            style="text-decoration: line-through;"
          >
            $199.99
          </span>
          <span
            class="font-button text-sm rounded p-2"
            style="background: #28a745; color: white;"
          >
            35% OFF
          </span>
        </div>

        <p class="font-body opacity-75">
          Experience premium sound quality with our wireless headphones.
          Features active noise cancellation, 30-hour battery life, and
          comfortable over-ear design.
        </p>

        <div class="flex flex-col gap-2">
          <h3 class="font-subheading">Color</h3>
          <div class="flex gap-2">
            <button
              class="rounded-full cursor-pointer"
              style="width: 40px; height: 40px; background: #000; border: 2px solid #007bff;"
            ></button>
            <button
              class="rounded-full cursor-pointer"
              style="width: 40px; height: 40px; background: #fff; border: 1px solid #ddd;"
            ></button>
            <button
              class="rounded-full cursor-pointer"
              style="width: 40px; height: 40px; background: #007bff;"
            ></button>
          </div>
        </div>

        <div class="flex gap-4 m-4">
          <button
            class="font-button rounded-lg p-4 flex-1 shadow-lg"
            style="background: #007bff; color: white;"
          >
            Add to Cart
          </button>
          <button
            class="font-button rounded-lg p-4"
            style="border: 2px solid #007bff; color: #007bff;"
          >
            ❤️
          </button>
        </div>

        <div
          class="flex flex-col gap-2 p-4 rounded-lg"
          style="background: #f8f9fa;"
        >
          <div class="flex items-center gap-2">
            <span>✓</span>
            <span class="font-body">Free shipping on orders over $50</span>
          </div>
          <div class="flex items-center gap-2">
            <span>✓</span>
            <span class="font-body">30-day return policy</span>
          </div>
          <div class="flex items-center gap-2">
            <span>✓</span>
            <span class="font-body">2-year warranty</span>
          </div>
        </div>
      </div>
    </main>

    <!-- Related Products -->
    <section class="p-6" style="background: #f8f9fa;">
      <h2 class="font-heading text-2xl text-center m-6">You May Also Like</h2>
      <div
        class="flex gap-4 overflow-auto"
        style="max-width: 1400px; margin: 0 auto;"
      >
        <div class="rounded-lg shadow p-4 bg-white" style="min-width: 250px;">
          <img src="related1.jpg" class="rounded w-full h-auto" alt="Related" />
          <h3 class="font-subheading m-2">Product Name</h3>
          <span class="font-price">$89.99</span>
        </div>

        <div class="rounded-lg shadow p-4 bg-white" style="min-width: 250px;">
          <img src="related2.jpg" class="rounded w-full h-auto" alt="Related" />
          <h3 class="font-subheading m-2">Product Name</h3>
          <span class="font-price">$79.99</span>
        </div>

        <div class="rounded-lg shadow p-4 bg-white" style="min-width: 250px;">
          <img src="related3.jpg" class="rounded w-full h-auto" alt="Related" />
          <h3 class="font-subheading m-2">Product Name</h3>
          <span class="font-price">$99.99</span>
        </div>
      </div>
    </section>
  </body>
</html>
```

## Blog Article

Clean, readable blog layout.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Blog Article</title>
    <link rel="stylesheet" href="node_modules/bob-styles/dist/index.css" />
    <script src="node_modules/bob-styles/dist/js/font-detection.js"></script>
  </head>
  <body class="blog-font">
    <!-- Header -->
    <header class="head">
      <div class="headerleft">
        <div class="font-heading text-2xl blog-primary-Bold">Tech Blog</div>
        <nav class="hidden lg:flex gap-4">
          <a href="#" class="font-semibold">Articles</a>
          <a href="#" class="font-semibold">Tutorials</a>
          <a href="#" class="font-semibold">About</a>
        </nav>
      </div>
    </header>

    <!-- Article -->
    <article style="max-width: 800px; margin: 0 auto;" class="p-6">
      <!-- Title -->
      <h1 class="blog-primary-Bold text-3xl m-4">
        Getting Started with Modern Web Development
      </h1>

      <!-- Meta -->
      <div class="flex items-center gap-4 m-4 opacity-75">
        <span>By John Doe</span>
        <span>•</span>
        <span>October 28, 2025</span>
        <span>•</span>
        <span>5 min read</span>
      </div>

      <!-- Featured Image -->
      <img
        src="article-cover.jpg"
        class="w-full h-auto rounded-lg shadow-lg m-4"
        alt="Article cover"
      />

      <!-- Content -->
      <div class="blog-primary-Regular">
        <p class="m-4" style="font-size: 1.125rem; line-height: 1.8;">
          Web development has evolved dramatically over the past decade. In this
          comprehensive guide, we'll explore the essential tools and techniques
          you need to build modern web applications.
        </p>

        <h2 class="blog-primary-Bold text-2xl m-4">The Modern Stack</h2>
        <p class="m-4" style="line-height: 1.8;">
          Today's web developers have access to an incredible ecosystem of tools
          and frameworks. From React and Vue to Next.js and TypeScript, the
          options can seem overwhelming at first.
        </p>

        <blockquote
          class="blog-secondary-font m-4 p-4 rounded-lg"
          style="background: #f8f9fa; border-left: 4px solid #007bff;"
        >
          "The best way to learn web development is to build real projects and
          solve actual problems."
        </blockquote>

        <h2 class="blog-primary-Bold text-2xl m-4">Key Concepts</h2>
        <p class="m-4" style="line-height: 1.8;">
          Understanding these fundamental concepts will set you up for success:
        </p>

        <ul class="m-4" style="line-height: 2; padding-left: 2rem;">
          <li>HTML semantics and accessibility</li>
          <li>CSS layouts with Flexbox and Grid</li>
          <li>JavaScript fundamentals and ES6+</li>
          <li>Version control with Git</li>
          <li>Responsive design principles</li>
        </ul>

        <h2 class="blog-primary-Bold text-2xl m-4">Getting Started</h2>
        <p class="m-4" style="line-height: 1.8;">
          The journey begins with mastering the basics. Start with HTML and CSS,
          then gradually add JavaScript to make your pages interactive.
        </p>

        <pre
          class="code-primary-font p-4 rounded-lg m-4 overflow-auto"
          style="background: #282c34; color: #abb2bf;"
        >
<code>// Your first JavaScript program
console.log('Hello, World!');

const greeting = (name) => {
  return `Welcome to web development, ${name}!`;
};

console.log(greeting('Developer'));</code>
      </pre>
      </div>

      <!-- Author Bio -->
      <div
        class="flex items-center gap-4 p-6 rounded-lg m-4"
        style="background: #f8f9fa;"
      >
        <img
          src="author.jpg"
          class="rounded-full"
          style="width: 80px; height: 80px;"
          alt="Author"
        />
        <div>
          <h3 class="blog-primary-Bold">John Doe</h3>
          <p class="blog-secondary-font opacity-75">
            Full-stack developer and technical writer. Passionate about teaching
            web development.
          </p>
        </div>
      </div>

      <!-- Related Articles -->
      <div class="m-6">
        <h3 class="blog-primary-Bold text-xl m-4">Related Articles</h3>
        <div class="flex flex-col gap-4">
          <a
            href="#"
            class="flex gap-4 p-4 rounded-lg transition"
            style="border: 1px solid #ddd;"
          >
            <img
              src="related1.jpg"
              class="rounded"
              style="width: 100px; height: 100px; object-fit: cover;"
              alt="Related"
            />
            <div>
              <h4 class="blog-primary-Bold">JavaScript Best Practices</h4>
              <p class="blog-secondary-font opacity-75 text-sm">
                Learn the essential patterns for writing clean JavaScript...
              </p>
            </div>
          </a>
        </div>
      </div>
    </article>
  </body>
</html>
```

## Dashboard

Admin dashboard with sidebar navigation.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Dashboard</title>
    <link rel="stylesheet" href="node_modules/bob-styles/dist/index.css" />
    <script src="node_modules/bob-styles/dist/js/font-detection.js"></script>
  </head>
  <body class="ui-font" style="margin: 0;">
    <div class="flex" style="height: 100vh;">
      <!-- Sidebar -->
      <aside
        class="flex flex-col p-4"
        style="width: 250px; background: #1e293b; color: white;"
      >
        <div class="font-heading text-xl m-4">Dashboard</div>

        <nav class="flex flex-col gap-2 m-4">
          <a
            href="#"
            class="flex items-center gap-2 p-3 rounded transition"
            style="background: #334155;"
          >
            <span>📊</span>
            <span class="font-medium">Overview</span>
          </a>
          <a
            href="#"
            class="flex items-center gap-2 p-3 rounded transition hover:bg-gray"
          >
            <span>📈</span>
            <span class="font-medium">Analytics</span>
          </a>
          <a href="#" class="flex items-center gap-2 p-3 rounded transition">
            <span>👥</span>
            <span class="font-medium">Users</span>
          </a>
          <a href="#" class="flex items-center gap-2 p-3 rounded transition">
            <span>⚙️</span>
            <span class="font-medium">Settings</span>
          </a>
        </nav>

        <div class="m-4" style="margin-top: auto;">
          <div class="flex items-center gap-2 p-3">
            <img
              src="avatar.jpg"
              class="rounded-full"
              style="width: 40px; height: 40px;"
              alt="User"
            />
            <div>
              <div class="font-semibold text-sm">John Doe</div>
              <div class="text-sm opacity-75">Admin</div>
            </div>
          </div>
        </div>
      </aside>

      <!-- Main Content -->
      <main class="flex-1 flex flex-col" style="overflow-y: auto;">
        <!-- Top Bar -->
        <header
          class="flex justify-between items-center p-6"
          style="border-bottom: 1px solid #e2e8f0;"
        >
          <h1 class="font-heading text-2xl">Overview</h1>
          <div class="flex items-center gap-4">
            <input
              type="search"
              placeholder="Search..."
              class="rounded-lg p-2"
              style="border: 1px solid #e2e8f0;"
            />
            <button class="rounded-full p-2">🔔</button>
          </div>
        </header>

        <!-- Stats Grid -->
        <div class="p-6">
          <div class="flex flex-col md:flex gap-6">
            <div
              class="flex-1 p-6 rounded-lg shadow-lg"
              style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white;"
            >
              <div class="text-sm opacity-75">Total Revenue</div>
              <div class="font-heading text-3xl m-2">$45,231</div>
              <div class="text-sm">↑ 20% from last month</div>
            </div>

            <div
              class="flex-1 p-6 rounded-lg shadow-lg"
              style="background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%); color: white;"
            >
              <div class="text-sm opacity-75">New Users</div>
              <div class="font-heading text-3xl m-2">2,345</div>
              <div class="text-sm">↑ 15% from last month</div>
            </div>

            <div
              class="flex-1 p-6 rounded-lg shadow-lg"
              style="background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%); color: white;"
            >
              <div class="text-sm opacity-75">Active Sessions</div>
              <div class="font-heading text-3xl m-2">573</div>
              <div class="text-sm">Real-time data</div>
            </div>
          </div>

          <!-- Recent Activity -->
          <div class="m-6 p-6 rounded-lg shadow" style="background: white;">
            <h2 class="font-heading text-xl m-4">Recent Activity</h2>

            <div class="flex flex-col gap-4">
              <div
                class="flex justify-between items-center p-4 rounded"
                style="border: 1px solid #e2e8f0;"
              >
                <div class="flex items-center gap-4">
                  <div
                    class="rounded-full flex-center"
                    style="width: 40px; height: 40px; background: #e0e7ff;"
                  >
                    👤
                  </div>
                  <div>
                    <div class="font-semibold">New user registered</div>
                    <div class="text-sm opacity-75">Jane Smith joined</div>
                  </div>
                </div>
                <div class="text-sm opacity-75">2 min ago</div>
              </div>

              <div
                class="flex justify-between items-center p-4 rounded"
                style="border: 1px solid #e2e8f0;"
              >
                <div class="flex items-center gap-4">
                  <div
                    class="rounded-full flex-center"
                    style="width: 40px; height: 40px; background: #dcfce7;"
                  >
                    💰
                  </div>
                  <div>
                    <div class="font-semibold">Payment received</div>
                    <div class="text-sm opacity-75">
                      $249.00 from Order #1234
                    </div>
                  </div>
                </div>
                <div class="text-sm opacity-75">1 hour ago</div>
              </div>

              <div
                class="flex justify-between items-center p-4 rounded"
                style="border: 1px solid #e2e8f0;"
              >
                <div class="flex items-center gap-4">
                  <div
                    class="rounded-full flex-center"
                    style="width: 40px; height: 40px; background: #fef3c7;"
                  >
                    📊
                  </div>
                  <div>
                    <div class="font-semibold">Report generated</div>
                    <div class="text-sm opacity-75">
                      Monthly analytics ready
                    </div>
                  </div>
                </div>
                <div class="text-sm opacity-75">3 hours ago</div>
              </div>
            </div>
          </div>
        </div>
      </main>
    </div>
  </body>
</html>
```

## Documentation Site

Technical documentation with code examples.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Documentation</title>
    <link rel="stylesheet" href="node_modules/bob-styles/dist/index.css" />
    <script src="node_modules/bob-styles/dist/js/font-detection.js"></script>
  </head>
  <body class="ui-font">
    <div class="flex">
      <!-- Sidebar Navigation -->
      <aside
        class="sticky top-0 p-6"
        style="width: 280px; height: 100vh; overflow-y: auto; border-right: 1px solid #e2e8f0;"
      >
        <h2 class="font-heading text-xl m-4">Documentation</h2>

        <nav class="flex flex-col gap-2">
          <div class="font-semibold text-sm opacity-75 m-2">
            Getting Started
          </div>
          <a href="#" class="p-2 rounded" style="background: #f1f5f9;"
            >Installation</a
          >
          <a href="#" class="p-2">Quick Start</a>
          <a href="#" class="p-2">Configuration</a>

          <div class="font-semibold text-sm opacity-75 m-2">Core Concepts</div>
          <a href="#" class="p-2">Font System</a>
          <a href="#" class="p-2">Components</a>
          <a href="#" class="p-2">Utilities</a>

          <div class="font-semibold text-sm opacity-75 m-2">API Reference</div>
          <a href="#" class="p-2">JavaScript API</a>
          <a href="#" class="p-2">SCSS Mixins</a>
        </nav>
      </aside>

      <!-- Main Content -->
      <main class="flex-1 p-6" style="max-width: 900px;">
        <h1 class="font-heading text-3xl m-4">Installation</h1>

        <p class="font-body m-4" style="line-height: 1.8;">
          Get started with Bob Styles in minutes. Follow these simple steps to
          add Bob Styles to your project.
        </p>

        <h2 class="font-heading text-2xl m-4">npm Installation</h2>

        <p class="font-body m-4">Install Bob Styles using npm:</p>

        <pre
          class="code-primary-font p-4 rounded-lg m-4"
          style="background: #282c34; color: #abb2bf; overflow-x: auto;"
        >
<code>npm install bob-styles</code>
      </pre>

        <h2 class="font-heading text-2xl m-4">Basic Usage</h2>

        <p class="font-body m-4">Include Bob Styles in your HTML file:</p>

        <pre
          class="code-primary-font p-4 rounded-lg m-4"
          style="background: #282c34; color: #abb2bf; overflow-x: auto;"
        >
<code>&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;link rel="stylesheet" href="node_modules/bob-styles/dist/index.css"&gt;
  &lt;script src="node_modules/bob-styles/dist/js/font-detection.js"&gt;&lt;/script&gt;
&lt;/head&gt;
&lt;body class="ui-font"&gt;
  &lt;h1 class="font-heading"&gt;Hello World!&lt;/h1&gt;
&lt;/body&gt;
&lt;/html&gt;</code>
      </pre>

        <div
          class="p-4 rounded-lg m-4"
          style="background: #dbeafe; border-left: 4px solid #3b82f6;"
        >
          <div class="font-semibold">💡 Tip</div>
          <div class="text-sm m-2">
            Google Fonts are automatically loaded - no manual setup required!
          </div>
        </div>

        <h2 class="font-heading text-2xl m-4">Next Steps</h2>

        <div class="flex flex-col gap-4 m-4">
          <a
            href="#"
            class="flex items-center gap-4 p-4 rounded-lg shadow transition"
          >
            <span class="text-2xl">📚</span>
            <div>
              <div class="font-semibold">Learn the Font System</div>
              <div class="text-sm opacity-75">
                Understand font categories and fallbacks
              </div>
            </div>
          </a>

          <a
            href="#"
            class="flex items-center gap-4 p-4 rounded-lg shadow transition"
          >
            <span class="text-2xl">🧩</span>
            <div>
              <div class="font-semibold">Explore Components</div>
              <div class="text-sm opacity-75">
                Pre-built UI components ready to use
              </div>
            </div>
          </a>

          <a
            href="#"
            class="flex items-center gap-4 p-4 rounded-lg shadow transition"
          >
            <span class="text-2xl">🎨</span>
            <div>
              <div class="font-semibold">View Examples</div>
              <div class="text-sm opacity-75">
                Real-world implementation examples
              </div>
            </div>
          </a>
        </div>
      </main>
    </div>
  </body>
</html>
```

## Login Page

Modern authentication page.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Login</title>
    <link rel="stylesheet" href="node_modules/bob-styles/dist/index.css" />
    <script src="node_modules/bob-styles/dist/js/font-detection.js"></script>
  </head>
  <body
    class="ui-font flex-center"
    style="min-height: 100vh; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);"
  >
    <div
      class="rounded-lg shadow-lg p-6"
      style="background: white; width: 100%; max-width: 400px;"
    >
      <div class="text-center m-4">
        <h1 class="font-heading text-2xl">Welcome Back</h1>
        <p class="font-body opacity-75">Sign in to your account</p>
      </div>

      <form class="flex flex-col gap-4 m-4">
        <div class="flex flex-col gap-2">
          <label class="font-semibold text-sm">Email</label>
          <input
            type="email"
            placeholder="you@example.com"
            class="p-3 rounded-lg"
            style="border: 1px solid #e2e8f0;"
          />
        </div>

        <div class="flex flex-col gap-2">
          <label class="font-semibold text-sm">Password</label>
          <input
            type="password"
            placeholder="Enter your password"
            class="p-3 rounded-lg"
            style="border: 1px solid #e2e8f0;"
          />
        </div>

        <div class="flex justify-between items-center">
          <label class="flex items-center gap-2 cursor-pointer">
            <input type="checkbox" />
            <span class="text-sm">Remember me</span>
          </label>
          <a href="#" class="text-sm" style="color: #667eea;">
            Forgot password?
          </a>
        </div>

        <button
          type="submit"
          class="font-button p-3 rounded-lg shadow transition"
          style="background: #667eea; color: white;"
        >
          Sign In
        </button>
      </form>

      <div class="text-center m-4">
        <span class="text-sm opacity-75">Don't have an account? </span>
        <a href="#" class="text-sm font-semibold" style="color: #667eea;">
          Sign up
        </a>
      </div>

      <div class="flex items-center gap-4 m-4">
        <div style="flex: 1; height: 1px; background: #e2e8f0;"></div>
        <span class="text-sm opacity-75">OR</span>
        <div style="flex: 1; height: 1px; background: #e2e8f0;"></div>
      </div>

      <div class="flex flex-col gap-2">
        <button
          class="flex items-center justify-center gap-2 p-3 rounded-lg transition"
          style="border: 1px solid #e2e8f0;"
        >
          <span>🔍</span>
          <span class="font-medium">Continue with Google</span>
        </button>
        <button
          class="flex items-center justify-center gap-2 p-3 rounded-lg transition"
          style="border: 1px solid #e2e8f0;"
        >
          <span>📘</span>
          <span class="font-medium">Continue with Facebook</span>
        </button>
      </div>
    </div>
  </body>
</html>
```

## Pricing Page

SaaS pricing table.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Pricing</title>
    <link rel="stylesheet" href="node_modules/bob-styles/dist/index.css" />
    <script src="node_modules/bob-styles/dist/js/font-detection.js"></script>
  </head>
  <body class="ui-font">
    <section class="p-6" style="min-height: 100vh; background: #f8f9fa;">
      <div class="text-center m-6">
        <h1 class="font-heading text-3xl">Choose Your Plan</h1>
        <p class="font-body text-lg opacity-75 m-4">
          Simple, transparent pricing for everyone
        </p>
      </div>

      <div
        class="flex flex-col lg:flex gap-6 m-6"
        style="max-width: 1200px; margin: 0 auto;"
      >
        <!-- Free Plan -->
        <div
          class="flex-1 flex flex-col p-6 rounded-lg shadow-lg"
          style="background: white;"
        >
          <h3 class="font-heading text-xl">Free</h3>
          <div class="m-4">
            <span class="font-price text-3xl">$0</span>
            <span class="font-body opacity-75">/month</span>
          </div>
          <ul class="flex flex-col gap-2 m-4" style="flex: 1;">
            <li class="flex items-center gap-2">
              <span>✓</span>
              <span>Up to 10 projects</span>
            </li>
            <li class="flex items-center gap-2">
              <span>✓</span>
              <span>Basic analytics</span>
            </li>
            <li class="flex items-center gap-2">
              <span>✓</span>
              <span>Community support</span>
            </li>
          </ul>
          <button
            class="font-button p-3 rounded-lg"
            style="border: 2px solid #667eea; color: #667eea;"
          >
            Get Started
          </button>
        </div>

        <!-- Pro Plan -->
        <div
          class="flex-1 flex flex-col p-6 rounded-lg shadow-lg"
          style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; transform: scale(1.05);"
        >
          <div class="flex justify-between items-center">
            <h3 class="font-heading text-xl">Pro</h3>
            <span
              class="font-button text-sm rounded-full p-2"
              style="background: rgba(255,255,255,0.2);"
            >
              POPULAR
            </span>
          </div>
          <div class="m-4">
            <span class="font-price text-3xl">$29</span>
            <span class="font-body opacity-75">/month</span>
          </div>
          <ul class="flex flex-col gap-2 m-4" style="flex: 1;">
            <li class="flex items-center gap-2">
              <span>✓</span>
              <span>Unlimited projects</span>
            </li>
            <li class="flex items-center gap-2">
              <span>✓</span>
              <span>Advanced analytics</span>
            </li>
            <li class="flex items-center gap-2">
              <span>✓</span>
              <span>Priority support</span>
            </li>
            <li class="flex items-center gap-2">
              <span>✓</span>
              <span>Custom domains</span>
            </li>
          </ul>
          <button
            class="font-button p-3 rounded-lg"
            style="background: white; color: #667eea;"
          >
            Get Started
          </button>
        </div>

        <!-- Enterprise Plan -->
        <div
          class="flex-1 flex flex-col p-6 rounded-lg shadow-lg"
          style="background: white;"
        >
          <h3 class="font-heading text-xl">Enterprise</h3>
          <div class="m-4">
            <span class="font-price text-3xl">Custom</span>
          </div>
          <ul class="flex flex-col gap-2 m-4" style="flex: 1;">
            <li class="flex items-center gap-2">
              <span>✓</span>
              <span>Everything in Pro</span>
            </li>
            <li class="flex items-center gap-2">
              <span>✓</span>
              <span>Dedicated support</span>
            </li>
            <li class="flex items-center gap-2">
              <span>✓</span>
              <span>SLA guarantee</span>
            </li>
            <li class="flex items-center gap-2">
              <span>✓</span>
              <span>Custom integrations</span>
            </li>
          </ul>
          <button
            class="font-button p-3 rounded-lg"
            style="border: 2px solid #667eea; color: #667eea;"
          >
            Contact Sales
          </button>
        </div>
      </div>
    </section>
  </body>
</html>
```

## Next Steps

- [Learn about Components](Components)
- [Explore Utility Classes](Utility-Classes)
- [Read Font System Guide](Font-System)
- [Check API Reference](API-Reference)

← [Installation](Installation)[Troubleshooting](Troubleshooting) →

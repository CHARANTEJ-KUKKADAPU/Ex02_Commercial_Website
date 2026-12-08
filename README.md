# Ex02 Commercial Website
## Date: 08-04-2026
## Name : KUKKADAPU CHARAN TEJ
## Reg No : 212224040167

## AIM
To design and develop a commercial website using CSS Flexbox to create a responsive, flexible layout that adapts cleanly across desktop and mobile screen sizes.

## ALGORITHM
### STEP 1
Create an HTML file (`index.html`).

### STEP 2
Create a CSS file (`style.css`).

### STEP 3
Include a Flexbox navigation bar with links to different sections (`Home`, `Products`, `About Us`, `Contact`, `Account`).

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details, and User Account.

### STEP 5
Include social media links at the footer with copyright information and `KUKKADAPU CHARAN TEJ | 212224040167`.

### STEP 6
Define global styles for fonts, minimalistic neutral colors, and layout.

### STEP 7
Style the header, navigation bar, product cards, and sections.

### STEP 8
Use CSS Flexbox (`display: flex`, `flex-wrap`, `flex`, `justify-content`, `align-items`) for responsive layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add optimized SVG product and hero illustrations (`assets/hero.svg`, `assets/prod1.svg`–`prod4.svg`).

### STEP 11
Verify asset alignment and crisp rendering across viewport widths.

### STEP 12
Open `index.html` in a browser to check layout and responsiveness.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub / GitHub Pages for free hosting.

## PROGRAM

### `index.html`
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Ex02 - Atelier Minimal | Commercial Website</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <header class="site-header">
      <div class="container nav-bar">
        <a href="#home" class="brand">
          <span class="tag">EX.02</span>
          <span class="brand-name">Atelier Minimal</span>
        </a>
        <nav class="nav-links" aria-label="Primary">
          <a href="#home">Home</a>
          <a href="#products">Products</a>
          <a href="#about">About Us</a>
          <a href="#contact">Contact</a>
          <a href="#account" class="nav-pill">Account</a>
        </nav>
      </div>
    </header>

    <main>
      <section id="home" class="hero">
        <div class="container hero-flex">
          <div class="hero-copy">
            <p class="eyebrow">Minimal Everyday Goods</p>
            <h1>Calm essentials for home and workspace.</h1>
            <p class="lead">
              Thoughtfully proportioned objects crafted from ceramic, matte steel,
              and natural timber for clutter-free daily routines.
            </p>
            <div class="hero-actions">
              <a href="#products" class="btn-primary">Shop Collection</a>
              <a href="#about" class="btn-secondary">Our Story</a>
            </div>
          </div>
          <div class="hero-visual">
            <img
              src="assets/hero.svg"
              alt="Minimalist home and desk goods showcase"
              width="420"
              height="280"
            />
          </div>
        </div>
      </section>

      <section id="products" class="section">
        <div class="container">
          <div class="section-head">
            <div>
              <p class="eyebrow">Catalog</p>
              <h2>Featured Products</h2>
            </div>
            <span class="section-note">4 minimalist essentials</span>
          </div>

          <div class="products-flex">
            <article class="product-card">
              <img
                src="assets/prod1.svg"
                alt="Pour-Over Kettle"
                class="product-img"
              />
              <div class="product-body">
                <span class="cat-tag">Kitchen</span>
                <h3>Pour-Over Kettle</h3>
                <p class="product-desc">Precision gooseneck spout in matte charcoal steel.</p>
                <div class="product-foot">
                  <span class="price">&#8377;2,499</span>
                  <button type="button" class="btn-cart">Add to Cart</button>
                </div>
              </div>
            </article>

            <article class="product-card">
              <img
                src="assets/prod2.svg"
                alt="Matte Desk Lamp"
                class="product-img"
              />
              <div class="product-body">
                <span class="cat-tag">Workspace</span>
                <h3>Matte Desk Lamp</h3>
                <p class="product-desc">Warm diffused task light with a weighted base.</p>
                <div class="product-foot">
                  <span class="price">&#8377;3,199</span>
                  <button type="button" class="btn-cart">Add to Cart</button>
                </div>
              </div>
            </article>

            <article class="product-card">
              <img
                src="assets/prod3.svg"
                alt="Linen Notebook Set"
                class="product-img"
              />
              <div class="product-body">
                <span class="cat-tag">Stationery</span>
                <h3>Linen Notebook Set</h3>
                <p class="product-desc">Lay-flat stitch binding with 120gsm dot-grid pages.</p>
                <div class="product-foot">
                  <span class="price">&#8377;799</span>
                  <button type="button" class="btn-cart">Add to Cart</button>
                </div>
              </div>
            </article>

            <article class="product-card">
              <img
                src="assets/prod4.svg"
                alt="Oak Monitor Stand"
                class="product-img"
              />
              <div class="product-body">
                <span class="cat-tag">Workspace</span>
                <h3>Oak Monitor Stand</h3>
                <p class="product-desc">Elevated desk shelf designed for clean cable storage.</p>
                <div class="product-foot">
                  <span class="price">&#8377;2,899</span>
                  <button type="button" class="btn-cart">Add to Cart</button>
                </div>
              </div>
            </article>
          </div>
        </div>
      </section>

      <section id="about" class="section">
        <div class="container">
          <div class="card about-flex">
            <div class="about-copy">
              <p class="eyebrow">About Us</p>
              <h2>Designed to last, never to distract</h2>
              <p class="body-text">
                Atelier Minimal creates functional everyday products using honest
                materials and quiet silhouettes. Every item is tested for durability
                and packaged in plastic-free recyclable paper.
              </p>
            </div>
            <div class="services-flex">
              <div class="service-box">
                <h3>Free Shipping</h3>
                <p>Complimentary delivery on orders above &#8377;1,500.</p>
              </div>
              <div class="service-box">
                <h3>2-Year Warranty</h3>
                <p>Guaranteed craft and hardware replacement coverage.</p>
              </div>
              <div class="service-box">
                <h3>Easy Returns</h3>
                <p>Hassle-free 14-day return policy on unused items.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="section">
        <div class="container two-col-flex">
          <div class="card panel">
            <p class="eyebrow">Contact Details</p>
            <h2>Reach Our Studio</h2>
            <p class="body-text">
              Questions about sizing, bulk studio orders, or shipping status?
            </p>
            <ul class="info-list">
              <li><strong>Address:</strong> 42 Anna Salai, Chennai 600002</li>
              <li><strong>Email:</strong> support@atelierminimal.example</li>
              <li><strong>Hours:</strong> Mon – Sat, 10:00 AM – 6:30 PM</li>
            </ul>
            <form class="stack-form" action="#" method="post">
              <input type="text" placeholder="Your name" required />
              <input type="email" placeholder="Email address" required />
              <textarea rows="2" placeholder="Order inquiry or message"></textarea>
              <button type="submit" class="btn-secondary">Send Inquiry</button>
            </form>
          </div>

          <div id="account" class="card panel">
            <p class="eyebrow">User Account</p>
            <h2>Member Sign In</h2>
            <p class="body-text">
              Access your saved items, manage addresses, and track active deliveries.
            </p>
            <form class="stack-form" action="#" method="post">
              <label for="acct-email">Email</label>
              <input
                id="acct-email"
                type="email"
                placeholder="member@example.com"
                required
              />

              <label for="acct-pass">Password</label>
              <input
                id="acct-pass"
                type="password"
                placeholder="Enter password"
                required
              />

              <button type="submit" class="btn-primary">Sign In</button>
            </form>
          </div>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <div class="container footer-flex">
        <span>&copy; 2026 Atelier Minimal. All rights reserved.</span>
        <div class="social-links" aria-label="Social Media">
          <a href="#home">Instagram</a>
          <a href="#home">X</a>
          <a href="#home">GitHub</a>
        </div>
        <span class="footer-identity">KUKKADAPU CHARAN TEJ | 212224040167</span>
      </div>
    </footer>
  </body>
</html>
```

### `style.css`
```css
:root {
  --bg: #f7f7f5;
  --surface: #ffffff;
  --surface-muted: #f1f1ed;
  --border: #e4e4de;
  --text: #18181b;
  --text-muted: #71717a;
  --accent: #18181b;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background-color: var(--bg);
  color: var(--text);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}

.container {
  width: 100%;
  max-width: 1040px;
  margin: 0 auto;
  padding: 0 20px;
}

.site-header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: rgba(247, 247, 245, 0.92);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border);
}

.nav-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 14px 20px;
  flex-wrap: wrap;
}

.brand {
  display: flex;
  align-items: center;
  gap: 8px;
  text-decoration: none;
  color: var(--text);
}

.tag {
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: var(--text-muted);
  border: 1px solid var(--border);
  background: var(--surface);
  padding: 2px 9px;
  border-radius: 999px;
}

.brand-name {
  font-size: 1rem;
  font-weight: 600;
  letter-spacing: -0.01em;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.nav-links a {
  text-decoration: none;
  font-size: 0.9rem;
  color: var(--text-muted);
  padding: 6px 12px;
  border-radius: 999px;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.nav-links a:hover {
  color: var(--text);
  background: var(--surface-muted);
}

.nav-links .nav-pill {
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text);
}

.hero {
  padding: 52px 0 32px;
}

.hero-flex {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 36px;
}

.hero-copy {
  flex: 1;
}

.eyebrow {
  font-size: 0.74rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--text-muted);
  margin-bottom: 8px;
}

.hero h1 {
  font-size: 2.2rem;
  font-weight: 600;
  letter-spacing: -0.03em;
  line-height: 1.15;
  margin-bottom: 14px;
}

.lead {
  font-size: 0.98rem;
  color: var(--text-muted);
  max-width: 480px;
  margin-bottom: 22px;
}

.hero-actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.hero-visual {
  flex: 1;
  display: flex;
  justify-content: flex-end;
}

.hero-visual img {
  width: 100%;
  max-width: 420px;
  height: auto;
  border-radius: 20px;
  border: 1px solid var(--border);
}

.btn-primary,
.btn-secondary,
.btn-cart {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  font-family: inherit;
  font-size: 0.88rem;
  font-weight: 500;
  padding: 10px 18px;
  border-radius: 12px;
  cursor: pointer;
  transition: background-color 0.15s ease, border-color 0.15s ease;
}

.btn-primary {
  background: var(--accent);
  color: #ffffff;
  border: 1px solid var(--accent);
}

.btn-primary:hover {
  background: #27272a;
}

.btn-secondary,
.btn-cart {
  background: var(--surface);
  color: var(--text);
  border: 1px solid var(--border);
}

.btn-secondary:hover,
.btn-cart:hover {
  background: var(--surface-muted);
  border-color: #cfcfc8;
}

.section {
  padding: 26px 0;
}

.section-head {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 18px;
  flex-wrap: wrap;
}

.section h2 {
  font-size: 1.35rem;
  font-weight: 600;
  letter-spacing: -0.02em;
}

.section-note {
  font-size: 0.84rem;
  color: var(--text-muted);
}

.products-flex {
  display: flex;
  flex-wrap: wrap;
  gap: 18px;
}

.product-card {
  flex: 1 1 220px;
  display: flex;
  flex-direction: column;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 18px;
  padding: 14px;
  transition: transform 0.15s ease, box-shadow 0.15s ease;
}

.product-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 24px rgba(24, 24, 27, 0.05);
}

.product-img {
  width: 100%;
  height: auto;
  border-radius: 12px;
  border: 1px solid var(--border);
  margin-bottom: 12px;
}

.product-body {
  display: flex;
  flex-direction: column;
  flex: 1;
  gap: 6px;
}

.cat-tag {
  align-self: flex-start;
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--text-muted);
  background: var(--surface-muted);
  padding: 2px 9px;
  border-radius: 999px;
}

.product-body h3 {
  font-size: 1rem;
  font-weight: 600;
}

.product-desc {
  font-size: 0.85rem;
  color: var(--text-muted);
  margin-bottom: 10px;
}

.product-foot {
  margin-top: auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding-top: 10px;
  border-top: 1px solid var(--border);
}

.price {
  font-size: 0.96rem;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
}

.btn-cart {
  padding: 6px 12px;
  font-size: 0.82rem;
  border-radius: 10px;
}

.card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 18px;
  padding: 26px;
}

.body-text {
  font-size: 0.92rem;
  color: var(--text-muted);
}

.about-flex {
  display: flex;
  flex-direction: column;
  gap: 22px;
}

.services-flex {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
}

.service-box {
  flex: 1 1 200px;
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 14px;
  padding: 16px;
}

.service-box h3 {
  font-size: 0.95rem;
  font-weight: 600;
  margin-bottom: 4px;
}

.service-box p {
  font-size: 0.84rem;
  color: var(--text-muted);
}

.two-col-flex {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.panel {
  flex: 1 1 320px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.info-list {
  list-style: none;
  font-size: 0.88rem;
  display: flex;
  flex-direction: column;
  gap: 4px;
  margin: 4px 0 8px;
}

.stack-form {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: auto;
}

.stack-form label {
  font-size: 0.84rem;
  font-weight: 500;
}

.stack-form input,
.stack-form textarea {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid var(--border);
  border-radius: 10px;
  background: var(--bg);
  color: var(--text);
  font-family: inherit;
  font-size: 0.9rem;
  outline: none;
}

.stack-form input:focus,
.stack-form textarea:focus {
  border-color: var(--accent);
  background: var(--surface);
}

.site-footer {
  margin-top: 32px;
  border-top: 1px solid var(--border);
  padding: 20px 0;
}

.footer-flex {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  flex-wrap: wrap;
  font-size: 0.84rem;
  color: var(--text-muted);
}

.social-links {
  display: flex;
  gap: 14px;
}

.social-links a {
  text-decoration: none;
  color: var(--text-muted);
  transition: color 0.15s ease;
}

.social-links a:hover {
  color: var(--text);
}

.footer-identity {
  font-weight: 500;
  color: var(--text);
  letter-spacing: 0.02em;
}

@media (max-width: 760px) {
  .hero-flex {
    flex-direction: column;
    text-align: center;
  }

  .hero-actions {
    justify-content: center;
  }

  .lead {
    margin-left: auto;
    margin-right: auto;
  }

  .hero-visual {
    justify-content: center;
  }
}
```

## OUTPUT
The responsive Commercial Website renders a sticky Flexbox navigation bar, hero showcase, 4-card Flexbox product grid, About Us & service highlights, side-by-side Contact Details and User Account Sign-In panels, and a Flexbox footer with copyright, social links, and `KUKKADAPU CHARAN TEJ | 212224040167`.

## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.

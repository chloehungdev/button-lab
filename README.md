# 🪩 Button Lab — Interactive Playground for Designers & Developers

> _A cinematic playground where design meets motion. Every button here is a celebration of micro-interactions, color, and emotion._  

**🌐 Live Demo:** [https://chloehungdev.github.io/button-lab/](https://chloehungdev.github.io/button-lab/)

---

## ✨ Overview

Button Lab is a **motion-first UI experiment** — a collection of **high-performance interactive buttons** designed for real-world use in **Shopify**, **landing pages**, and **creative tech** projects.  
Each button is crafted with **vanilla HTML/CSS/JS**, no frameworks, and optimized for delight, accessibility, and performance.

Think of it as your **sandbox of motion design** — where developers can test, remix, and copy pixel-perfect, production-ready interactions.

---

## 🌈 Features at a Glance

| Category | Highlights |
|-----------|-------------|
| 🧩 **Interactive Gallery** | Explore 20+ button variants — solid, glass, neon, ghost, soft, and more. |
| 💥 **Motion Physics** | Hover and click effects trigger confetti bursts, ripple waves, and shine sweeps. |
| 🧠 **Dynamic Filters** | Collapsible sidebar with live filters for styles, shapes, and motion effects. |
| 🌌 **Cinematic Background** | A glowing, particle-based backdrop that adapts to your selected gradient. |
| 🎨 **Custom Themes** | Switch between “Sunrise”, “Candy”, “Ocean”, “Neon”, or pick your own gradient. |
| 📋 **Copy-Ready Code** | Export clean HTML or Shopify Liquid snippets instantly. |
| ⚡ **Magnetic Hover** | Buttons subtly pull toward your cursor — pure motion delight. |
| 📱 **Mobile Optimized** | Collapsible filter drawer and responsive layout for all screens. |

---

## 🧱 How to Use Button Lab in Your Project

You can use Button Lab buttons in **any website, Shopify store, or web app** — no build tools required.  
Each button demo comes with a **“Copy Code”** button that gives you a clean, ready-to-use snippet.

---

### 💡 Step 1 — Copy the Button Code

Pick your favorite button from the playground.  
Click **“Copy Code”** to copy its HTML snippet.

**Example:**
```html
<button class="btn magnetic" data-confetti data-intensity="cta">
  Shop Now
</button>
```

---

### 🧩 Step 2 — Paste It Into Your Site

#### 🪄 Option 1 — Use in a Regular Website
Paste the copied code anywhere inside your HTML file:
```html
<section>
  <h2>Our New Collection</h2>
  <button class="btn magnetic" data-confetti data-intensity="celebrate">
    Explore Now 🎉
  </button>
</section>
```

Make sure you’ve included the Button Lab CSS and JS in your project (you can copy them directly from `index.html`).

---

#### 🛍️ Option 2 — Use in a Shopify Store

1. **Upload Files**  
   Upload both `button-lab.css` and `button-lab.js` to your theme’s `/assets` folder inside the Shopify admin or via your code editor.

2. **Include Assets in Your Theme**  
   Open `layout/theme.liquid` and add the following lines inside the `<head>` tag:

   ```liquid
   <link href="{{ 'button-lab.css' | asset_url }}" rel="stylesheet">
   <script src="{{ 'button-lab.js' | asset_url }}" defer></script>

3. **Add Your Button to a Section or Template**  
   Paste this snippet inside any Shopify section, product, or collection template:

   ```liquid
   {% comment %} Button Lab Snippet {% endcomment %}
   <button class="btn magnetic" data-confetti data-intensity="cta" onclick="window.location.href='/collections/all'">
     {{ 'Shop Now' | escape }}
   </button>

4. **Make It Clickable**  
   Update the `onclick` attribute inside your button with your own destination link — for example:

   ```html
   onclick="window.location.href='/pages/about'"


✅ Done!
Your Button Lab animations (confetti, shine, ripple, hover motion, etc.) will now work seamlessly inside your Shopify theme.


---

### 🎨 Step 3 — Customize the Look
Want to match your brand? Just tweak these variables in your CSS or select colors inside the playground.

| Customization | How to Change |
|----------------|---------------|
| **Gradient Colors** | Change `--cta1` and `--cta2` in your CSS |
| **Confetti Palette** | Edit `--particle-colors` (supports multiple colors) |
| **Button Shape** | Add `shape-pill`, `shape-square`, or `shape-soft` |
| **Effect Strength** | Adjust `data-intensity` to `hover`, `cta`, `small`, or `celebrate` |

Example:
```css
:root {
  --cta1: #ff6ec4;
  --cta2: #7873f5;
  --particle-colors: #ff6ec4, #ffb3f5, #ffffff, #ffd166;
}
```

---

### ⚡ Step 4 — Add More Fun
You can mix multiple effects together:
```html
<button class="btn ripple magnetic" data-confetti data-intensity="celebrate">
  Order Yours 💥
</button>
```
That’s the magic of Button Lab — each class adds a layer of motion and personality.

---

## 🚀 Quick Start

### 🧩 Option 1 — Explore the Live Demo  
👉 **[https://chloehungdev.github.io/button-lab/](https://chloehungdev.github.io/button-lab/)**  
Open, hover, and copy code directly from the browser.

---

### 💻 Option 2 — Run Locally

#### 1️⃣ Clone the Repository
```bash
git clone https://github.com/chloehungdev/button-lab.git
cd button-lab
```

#### 2️⃣ Start a Local Server
Use any of these methods:
```bash
# Python (built-in)
python3 -m http.server 5500

# Node.js
npx http-server -p 5500
```
or open `index.html` directly with VS Code Live Server.  
Then visit → [http://localhost:5500](http://localhost:5500)

---

### 🔁 What You’ll See
- Interactive playground with confetti, gradients, and live filters  
- Collapsible sidebar for mobile users  
- Instant copy-paste button code export (HTML & Shopify)  

---

## 🧠 Technology Stack

| Layer | Description |
|--------|-------------|
| **HTML5 + CSS3** | Modern gradients, glassmorphism, and fluid layouts |
| **JavaScript (Vanilla)** | Handles confetti, hover motion, and magnetic effects |
| **Canvas API** | Floating particles and animated backgrounds |
| **Google Fonts — Sora** | Clean, futuristic typography |
| **ARIA / Reduced Motion** | Accessible and performance-optimized |

---

## 🧭 Hosting on GitHub Pages

1. Go to your repository → **Settings → Pages**  
2. Under **Build and Deployment**, choose:  
   - Source → “Deploy from branch”  
   - Branch → `main`  
   - Folder → `/ (root)`  
3. Click **Save**  

Your Button Lab playground will be live at:  
🔗 `https://YOUR_USERNAME.github.io/button-lab/`

---

## 🧩 Roadmap

- [ ] Add GSAP and Framer Motion variants  
- [ ] Sound + haptic click feedback  
- [ ] Light/Dark mode toggle  
- [ ] Button style generator (custom code export)  
- [ ] Public submissions gallery  

---

## 👩‍🎨 Created By

**Chloe Hung**  
Shopify Designer • CRO Strategist • Motion Design Enthusiast  

> Designing interfaces that **convert beautifully and move emotionally.**

🌐 [GitHub](https://github.com/chloehungdev)  
📧 chloehung.yingxuan@gmail.com

---

## 💖 Support the Project
If you love Button Lab:  
⭐ Star this repo — it really helps!  
🪩 Share it with your creative dev friends.  
🧠 Fork and remix your version — tag it with `#ButtonLab`!

---

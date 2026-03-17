# BIBLIOTHÈQUE — Luxury Bookstore Website

A fully functional, multi-page luxury ecommerce bookstore built with pure HTML, CSS, and vanilla JavaScript. No frameworks, no build tools — just open `index.html` in a browser.

## 📁 Project Structure

```
bookstore/
├── index.html              ← Home page
├── css/
│   └── style.css           ← Shared styles for all pages
├── js/
│   ├── main.js             ← Shared JS (books data, cart, modals, cursor)
│   ├── nav.js              ← Nav/footer injector for pages/ directory
│   └── nav_root.js         ← Nav/footer injector for root (index.html)
└── pages/
    ├── shop.html           ← Full bookstore with sidebar filters
    ├── services.html       ← Services, membership tiers, process
    ├── about.html          ← Story, team, timeline, values
    ├── contact.html        ← Contact form, FAQ accordion
    └── cart.html           ← Full cart + checkout with order confirmation
```

## 🚀 How to Run

**Option 1 — Just open it:**  
Double-click `index.html` in your file explorer.

**Option 2 — Local server (recommended):**
```bash
# Python
python -m http.server 8000

# Node.js
npx serve .

# VS Code
Install "Live Server" extension → right-click index.html → Open with Live Server
```

## 📄 Pages

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Hero, category grid, featured books, testimonials |
| Shop | `pages/shop.html` | Full catalog, sidebar filters (genre, price, rating), search, sort |
| Services | `pages/services.html` | 6 service cards, 4-step process, 3-tier membership |
| About | `pages/about.html` | Story, stats, team, values, timeline |
| Contact | `pages/contact.html` | Contact form, FAQ accordion, location |
| Cart/Checkout | `pages/cart.html` | Cart management, order summary, checkout form |

## 🛒 Features

- **Persistent cart** — stored in `localStorage`, survives page refresh
- **Add to cart** — from book cards, quick-view modal, or detail modal
- **Cart drawer** — slides in from the right on every page
- **Quantity controls** — increase/decrease/remove items
- **Coupon codes** — try `BOOKS10`, `GOLD20`, `WELCOME`
- **Shipping options** — Standard (Free), Express ($15), White-Glove ($45)
- **Full checkout form** — with validation and order confirmation screen
- **Search + filter** — by title, author, ISBN, genre, price range, rating
- **Quick-view modal** — on every book card
- **Custom gold cursor** — with expanding ring on interactive elements
- **Responsive** — works on mobile, tablet, desktop

## 🎨 Design

- **Palette:** Obsidian black + 24-carat gold accents
- **Fonts:** Cormorant (headings) + Cormorant Garamond (body/serif) + Jost (UI)
- **Style:** Rolls-Royce / luxury editorial — refined, dark, minimal

## 📦 Deployment (GitHub Pages)

1. Create a new GitHub repository
2. Upload all files maintaining the folder structure
3. Go to Settings → Pages → Source: `main` branch → root `/`
4. Your site will be live at `https://username.github.io/repo-name/`

## ✏️ Customising Books

Edit the `BOOKS` array in `js/main.js` to add/remove/edit titles:

```javascript
{
  id: 13,
  title: 'Your Book Title',
  author: 'Author Name',
  genre: 'Fiction',          // matches genre filters
  year: 2024,
  isbn: '978-XXXXXXXXXX',
  rating: 4.5,               // 1.0 – 5.0
  pages: 320,
  price: 19.99,
  originalPrice: 24.99,      // null if no discount
  bestseller: true,          // shows "Bestseller" badge
  desc: 'Book description...'
}
```

## 🔑 Coupon Codes (Demo)

| Code | Discount |
|------|----------|
| `BOOKS10` | 10% off |
| `GOLD20` | 20% off |
| `WELCOME` | 15% off |

---

*Built with pure HTML · CSS · JavaScript — no frameworks required*

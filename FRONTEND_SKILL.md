# Frontend Design Skill
> Read this file before writing ANY HTML/CSS/JS code in this project.

## Design Philosophy

Create **distinctive, production-grade** frontend interfaces that avoid generic "AI slop" aesthetics. Every page must feel intentionally designed — not templated.

### Before coding each page, decide:
- **Purpose**: What problem does this page solve? Who uses it?
- **Tone**: Commit to one extreme — luxury/refined, editorial, warm/artisanal, modern-utilitarian. Do NOT mix randomly.
- **Differentiation**: What one visual thing will the user remember?

---

## This Project: BistroFlow — Restaurant Ordering System

### Aesthetic Direction: **Warm Artisanal × Modern Precision**
- Think: a high-end restaurant that also runs a tight operation
- Warm neutrals (cream, dark espresso) + bold red accents
- Serif display headings (Playfair Display) + clean body text (DM Sans)
- NO purple gradients, NO Inter font, NO generic dashboard clones

### Color Palette (use CSS variables everywhere)
```css
:root {
  --primary:       #C8372D;   /* bold red — CTAs, active states */
  --primary-dark:  #A02820;   /* hover states */
  --primary-light: #F5E8E7;   /* soft red backgrounds */
  --accent:        #F4A72A;   /* golden amber — highlights */
  --dark:          #1A1208;   /* near-black espresso */
  --dark2:         #2D2010;   /* sidebar background */
  --gray:          #6B6560;   /* body text, labels */
  --gray-light:    #F2EDE8;   /* page backgrounds */
  --white:         #FFFDF9;   /* warm off-white */
  --success:       #2D7A4F;
  --warning:       #E07B39;
}
```

### Typography
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
```
- **Headings** (h1–h4): `font-family: 'Playfair Display', serif`
- **Body / UI**: `font-family: 'DM Sans', sans-serif`

---

## Layout System

### Sidebar + Main layout (all inner pages)
```
┌─────────────┬────────────────────────────────┐
│  SIDEBAR    │  TOPBAR                        │
│  250px      ├────────────────────────────────┤
│  dark bg    │  PAGE CONTENT (padding 28px)   │
│             │                                │
└─────────────┴────────────────────────────────┘
```

**Sidebar** (`position: fixed`, `width: 250px`, `background: var(--dark)`):
- Brand logo at top
- Navigation links with icons (emoji or unicode OK)
- Active link: `background: var(--primary)`
- Hover: `background: rgba(255,255,255,0.07)`

**Topbar** (`position: sticky`, `top: 0`, `background: var(--white)`):
- Left: page title + breadcrumb
- Right: notification button + user avatar

**Main content**: `margin-left: 250px`, `padding: 28px 32px`

---

## Component Standards

### Cards
```css
.card {
  background: var(--white);
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(26,18,8,0.10);
  border: 1px solid rgba(26,18,8,0.06);
}
```

### Buttons
- Primary: `background: var(--primary)`, white text, `border-radius: 8px`, hover lifts 1px
- Outline: `border: 1.5px solid var(--primary)`, filled on hover
- ALL buttons: `font-family: 'DM Sans'`, `font-weight: 600`

### Tables
- Header: `background: var(--gray-light)`, uppercase labels, `font-size: 0.78rem`
- Row hover: `background: var(--primary-light)`
- No heavy borders — use subtle `border-bottom` only

### Badges / Status pills
```css
.badge-active  { background: #D4EDDA; color: #155724; }
.badge-pending { background: #FFF3CD; color: #856404; }
.badge-done    { background: #D1ECF1; color: #0C5460; }
.badge-cancel  { background: #F8D7DA; color: #721C24; }
/* border-radius: 20px; padding: 4px 12px; font-size: 0.75rem; font-weight: 600 */
```

### Forms
- Input border: `1.5px solid rgba(26,18,8,0.15)`
- Focus ring: `border-color: var(--primary); box-shadow: 0 0 0 3px rgba(200,55,45,0.1)`
- Labels: `font-weight: 600; font-size: 0.85rem`

---

## Required Pages & Content

| Page | File | Key UI Elements |
|------|------|-----------------|
| Login / Register | `index.html` | Split layout: left decorative panel + right form |
| Home (Menu) | `pages/home.html` | Hero banner, category filters, menu item cards with emoji |
| Dashboard | `pages/dashboard.html` | Stat cards (4), recent orders table, top items list |
| New Order Form | `pages/order-form.html` | Multi-step or single form, item selector, quantity, table no. |
| Orders List | `pages/orders.html` | Filterable table, status badges, action buttons |
| Menu Management | `pages/menu.html` | Add/edit menu items, table of items |
| Register | `pages/register.html` | Clean registration form |

---

## Motion & Interaction Rules

- Page load: cards fade in with `animation-delay` stagger (0ms, 80ms, 160ms…)
- Hover on cards: `transform: translateY(-2px)` + deeper shadow
- Buttons: `transform: translateY(-1px)` on hover
- Use CSS transitions: `all 0.25s cubic-bezier(0.4, 0, 0.2, 1)`
- ONE focused animation per page — don't scatter effects randomly

---

## Responsive Breakpoints

```css
@media (max-width: 768px) {
  /* Sidebar collapses — add hamburger toggle */
  .sidebar { transform: translateX(-250px); }
  .main-content { margin-left: 0; }
  .page-content { padding: 20px 16px; }
}
```

---

## Navigation Between Pages

Every page must link to every other page via the sidebar. Use relative paths:
- From `index.html` → `pages/dashboard.html`
- From `pages/*.html` → `../index.html`, `../pages/other.html`

Active page link gets `class="active"` in sidebar nav.

---

## What NOT to Do

- ❌ No purple/blue gradient backgrounds
- ❌ No Inter, Roboto, or Arial fonts
- ❌ No Bootstrap default blue buttons (override Bootstrap with custom styles)
- ❌ No lorem ipsum — use realistic restaurant data (menu items, order numbers, names)
- ❌ No placeholder boxes — every UI element must have real content
- ❌ Don't rely only on Bootstrap — write custom CSS for personality

---

## Realistic Sample Data to Use

**Menu Items:** Margherita Pizza 🍕 $12.90, Grilled Salmon 🐟 $24.50, Caesar Salad 🥗 $9.80, Chocolate Lava Cake 🍫 $7.50, Classic Burger 🍔 $14.20, Pasta Carbonara 🍝 $16.80, Lemonade 🍋 $4.50, Tiramisu ☕ $8.90

**Categories:** Starters, Mains, Desserts, Drinks, Specials

**Sample Orders:** Table 4 – 3 items – $47.20 – Pending | Table 7 – 5 items – $89.50 – Served | Table 2 – 2 items – $28.80 – Preparing

**Staff Roles:** Admin, Waiter, Kitchen Staff, Cashier

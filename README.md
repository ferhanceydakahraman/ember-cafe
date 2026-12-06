# ☕ Ember Café

> A responsive, multi-page website for a fictional student-friendly café, built with **pure HTML5 & CSS3** — no frameworks, no JavaScript.

**🌐 Live demo:** **https://ferhanceydakahraman.github.io/ember-cafe/**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-Mobile%20First-d9822b)
![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-222?logo=github)

---

## 📌 About the Project

Ember Café is a Web Design course project. The goal was to design and build a complete website using modern web design practices: semantic HTML for structure, CSS for appearance and layout, and a responsive design that works on phones, tablets and desktops.

**Target audience:** university students and local residents looking for a place to study, work or meet friends.

## 🗂️ Pages

| Page | File | Content |
|------|------|---------|
| 🏠 Home | [`index.html`](index.html) | Hero section, feature cards, seasonal highlight, call to action |
| 📋 Menu | [`menu.html`](menu.html) | Hot coffee, cold drinks and bakery with prices and dietary tags |
| 📖 About | [`about.html`](about.html) | Story, timeline, values and team |
| 📍 Contact | [`contact.html`](contact.html) | Address, opening hours table and a table-booking form |

## ✨ Features & Techniques

| Technique | Where it is used |
|-----------|------------------|
| **Semantic HTML5** | `header`, `nav`, `main`, `section`, `article`, `footer` on every page |
| **CSS custom properties** | The whole colour scheme is defined once in `:root` |
| **Flexbox** | Navigation bar, buttons, menu item rows |
| **CSS Grid** | Card layouts, two-column menu, contact page, form rows |
| **Responsive design** | Media queries at `900px` (tablet) and `650px` (mobile); fluid type with `clamp()` |
| **CSS-only hamburger menu** | Hidden checkbox + `:checked` selector, no JavaScript |
| **Transitions & hover effects** | Buttons, cards and navigation links |
| **Accessibility** | Form labels, `aria-label`, `aria-current`, `:focus-visible`, good contrast |
| **Native form validation** | `required`, `type="email"`, `type="date"`, `:user-invalid` |
| **SEO basics** | Unique `<title>` and `<meta name="description">` on every page |

## 🎨 Design System

| Role | Colour | Hex |
|------|--------|-----|
| Primary (coffee) | 🟫 | `#3B2418` |
| Background (cream) | ⬜ | `#FAF5EE` |
| Accent (orange) | 🟧 | `#D9822B` |

- **Headings:** Georgia (serif), for a classic, cosy café feeling
- **Body text:** system sans-serif font, for readability on every device

## 📁 Project Structure

```
ember-cafe/
├── index.html      # Home page
├── menu.html       # Menu page
├── about.html      # About page
├── contact.html    # Contact & reservation page
├── css/
│   └── style.css   # Shared stylesheet for all pages
└── README.md
```

## 🚀 Run Locally

No build step is needed. Clone the repository and open `index.html` in any browser:

```bash
git clone https://github.com/ferhanceydakahraman/ember-cafe.git
cd ember-cafe
# open index.html in your browser
```

## 🌍 Deployment

The site is deployed with **GitHub Pages** from the `main` branch (root folder). Every new commit to `main` is published automatically.

## 🔮 Future Improvements

- Connect the reservation form to a form-handling service
- Add real photography of the café and products
- Dark mode with `prefers-color-scheme`
- Turkish language version

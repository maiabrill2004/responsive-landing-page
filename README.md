# NOIR — Specialty Coffee

A modern, responsive specialty coffee website built from scratch as a frontend portfolio project.

NOIR focuses on creating an elegant editorial-style experience for a specialty coffee brand while applying modern frontend development practices, responsive design, accessibility and modular JavaScript architecture.

## ✨ Features

- Responsive design for desktop, tablet and mobile
- Sticky navigation
- Dynamic navigation generated from JavaScript data
- Dynamic menu rendering from structured data
- Menu category filtering
- Coffee origins section with dynamic content
- Coffee origin filtering by continent
- Scroll-based animations using `IntersectionObserver`
- Image hover interactions
- Responsive image gallery
- Semantic HTML structure
- Accessible image descriptions and navigation
- Reduced-motion support
- Modular JavaScript architecture

## 🛠️ Technologies

- HTML5
- CSS3
- JavaScript (ES Modules)
- Git
- GitHub

## 🧩 Project Architecture

The project separates content, presentation and behavior to make the code easier to maintain and extend.

```text
scripts/
│
├── components/
│   ├── navigation.js
│   ├── origins.js
│ 
│
├── data/
│   ├── menu-data.js
│   ├── origins-data.js
│   ├── navigation-data.js
│ 
│
└── scripts.js
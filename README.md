# Web:Core_5.8.2

## About this project

This is a responsive "Services and Support" page, built as a front-end training assignment. The goal was to take a static Figma design and turn it into a working, responsive page — starting from a 320px mobile layout and scaling up to tablet and desktop, without using CSS Grid.

This was a resubmission after my first attempt was rejected for using Grid instead of Flexbox, building desktop-first instead of mobile-first, and having a broken mobile menu. I rebuilt the layout from scratch with those points in mind.

## What I learned

- How to structure a layout mobile-first, using `min-width` media queries instead of `max-width`
- How Flexbox can handle layouts I used to reach for Grid on — wrapping items, lining things up side by side, and letting content resize instead of overflowing
- Why fixed pixel positioning (`position: absolute`) is risky for responsive layouts — it looks pixel-perfect at one screen size but breaks the moment content or screen size changes
- How to debug layout issues using browser DevTools (checking computed styles, testing at different widths, catching caching issues)
- The BEM naming convention, and why consistent class names make CSS easier to read and maintain

## Technologies used

- HTML5
- CSS3 (Flexbox)
- BEM naming methodology
- Self-hosted Roboto font (`.woff2`)

## Responsive breakpoints

| Viewport | Min-width | Container size (Figma) |
|----------|-----------|--------------------------|
| Mobile   | 320px     | 320 × 597                |
| Tablet   | 768px     | 784 × 504                |
| Desktop  | 1024px    | 1121 × 535                |

## Features

- Mobile-first build, styled up from a 320px base layout
- Horizontally scrollable tab menu on mobile
- Layout changes across breakpoints — content stacks on mobile, sits side by side on desktop
- BEM class naming throughout (`block__element--modifier`)

## Project structure
web-core-5.8.2/
├── css/
│ └── style.css
├── font/
│ └── roboto-v51-latin-regular.woff2
├── images/
├── index.html
└── README.md
## Setup

1. Clone or download the repository.
2. Open `index.html` in a browser, or serve it locally with a tool like VS Code Live Server.

## Live demo

[View the live site](#) — replace this link with your GitHub Pages URL once deployed.
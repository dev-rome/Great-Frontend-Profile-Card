# Great Frontend Profile Card

A responsive profile card built as part of a [GreatFrontEnd Projects](https://www.greatfrontend.com/projects) challenge. The project focuses on translating a provided visual design into a clean, reusable frontend component using semantic HTML and CSS.

## Preview

The card shows a profile photo, name, job title, short bio, a "Contact me" button, and a row of social links (GitHub, LinkedIn, Instagram, X), centered on a soft gradient background. Reference designs for mobile, tablet, and desktop are in the [`designs`](designs) folder.

## Built With

- **HTML5** — Semantic structure and content (`main`, `article`, headings, lists)
- **CSS3** — Layout, styling, responsive behavior, and design tokens
- **CSS Custom Properties** — Reusable colors, typography, and the gradient background
- **Flexbox** — Centering the card and stacking its header and footer sections
- **Noto Sans** — Primary typeface, loaded from Google Fonts
- **Remix Icon** — Social media icons, loaded from a CDN

## Implementation Details

CSS custom properties are used to centralize design values pulled directly from the design spec, including:

- Colors (white, indigo, and neutral palette)
- Font sizes and line heights (`sm`, `base`, `xl` scales)
- The diagonal gradient background

The page background uses a diagonal gradient (`#f9fafb` → `#d2d6db`), and the card is centered both horizontally and vertically with a flex container set to `min-height: 100dvh`, so it stays centered on mobile browsers where the address bar changes the viewport height.

The card uses a BEM-style naming convention (`card`, `card__header`, `card__footer`) to keep class names predictable and scoped to the component. It has a fixed `max-width` of `340px` with `width: 100%`, so it fills small screens and stays a consistent size on larger ones.

The social links are icon-only, so each one has an `aria-label` to give screen reader users a readable name for the link.

## Project Structure

```bash
├── README.md
├── css
│   └── style.css
├── designs
│   ├── Desktop.jpg
│   ├── Mobile.jpg
│   └── Tablet.jpg
├── img
│   ├── favicon.ico
│   └── profile.png
└── index.html
```

## What I Focused On

- Extracting design tokens (colors, font sizes, line heights) into reusable CSS custom properties
- Building the card with semantic HTML and a clear BEM-style class structure
- Centering the card reliably across the full viewport on every screen size
- Making icon-only links accessible with `aria-label`
- Keeping the implementation simple and maintainable

## Getting Started

1. Clone the repository

```bash
git clone https://github.com/dev-rome/Great-Frontend-Profile-Card.git
```

2. Navigate to the project

```bash
cd Great-Frontend-Profile-Card
```

3. Open the project

Open `index.html` in your browser or use a local development server such as the VS Code Live Server extension.

## Live Demo

[View Live Site](https://gf-profile-card.netlify.app/)

## Repository

[View Source Code](https://github.com/dev-rome/Great-Frontend-Profile-Card)

## Challenge

This project was completed as part of a GreatFrontEnd Projects frontend challenge.

[GreatFrontEnd Projects](https://www.greatfrontend.com/projects)

## Author

**Dev-Rome**

- GitHub: [@Dev-Rome](https://github.com/dev-rome)
- Portfolio: [jeromehaynes.com](https://jeromehaynes.com/)
- LinkedIn: [Jerome Haynes](https://www.linkedin.com/in/jerome-haynes/)

If you have feedback or suggestions for improving the implementation, feel free to open an issue or reach out.

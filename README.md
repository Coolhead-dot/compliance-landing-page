# Simplifying Compliance For Research Analysts — Landing Page

A pixel-accurate, fully responsive static landing page converted from a Figma design into clean, semantic **HTML5**, **CSS3**, and **Vanilla JavaScript**.

## Live Demo
- **Live Preview:** `https://compliance-landing-page.vercel.app` *(update with your deployed Vercel or GitHub Pages URL)*
- **Repository:** [github.com/Coolhead-dot/compliance-landing-page](https://github.com/Coolhead-dot/compliance-landing-page)

---

## Key Features
- **Responsive Breakpoints:** Tailored layouts and fluid typography scaling across **Desktop (`1440px`)**, **Tablet (`768px`)**, and **Mobile (`375px`)** viewports.
- **Figma Typography System:** Uses Google Fonts **Roboto** (`400`, `500`, `600`, `700`) mapped via CSS custom properties to match exact desktop, tablet, and mobile heading/body sizes and line heights.
- **Interactive Hover States:**
  - Filled primary CTA buttons (`Contact Us`, `Get Started`) invert cleanly to a crisp white background with `#4353D8` border and text on hover.
  - Outlined secondary button (`Book A Consultation`) fills with `#4353D8` on hover.
  - Feature cards (`Regulatory Clarity`, `Hassle-Free Filings Clarity`, `Risk Protection`) highlight both their border and heading in `#4353D8` on hover.
- **Tablet & Mobile Slide-Over Drawer:** Collapses desktop navigation links at `≤ 1024px` into an accessible off-canvas drawer with backdrop overlay, Escape-key support, and icon-paired links.
- **Crisp Vector Graphics:** Inline SVGs for icons, custom underline accents, and illustrations so every element stays sharp at any screen resolution.

---

## Project Structure
```text
compliance-landing-page/
├── index.html      # Semantic HTML5 markup & inline SVG illustrations
├── styles.css      # Design tokens, responsive typography scale, layout & hover states
└── README.md       # Project documentation
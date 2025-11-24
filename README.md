# NeoBrutalist Portfolio Template

A single-page portfolio starter built with Tailwind's CDN, GSAP, and Lenis. The layout leans into a bold neo-brutalist style with cards for experiences, projects, stats, volunteering, skills, and contact details.

## Features
- Custom Tailwind palette with display, body, and accent fonts pre-configured
- Animated marquee, reveal-on-scroll cards, and smooth scrolling via Lenis + GSAP
- Custom cursor treatment and tactile neo-brutalist card shadows
- Fully responsive grid that works great on mobile and desktop
- Two flavors: `portfolio_template1.html` (Lenis + GSAP heavy) and `portfolio_template2.html` (timeline layout)

## Customize It
1. Open either `portfolio_template1.html` or `portfolio_template2.html` and replace the ALL CAPS placeholders (name, email, stats, etc.).
2. Duplicate any `.neo-card`, timeline block, or project card to add more entries.
3. Swap the badge text inside the hero sections to reflect your roles or focus area.
4. Update the contact cards with your email, links, and location.
5. Change colors by using the custom palette tokens (e.g., `bg-neo-pink`, `text-neo-blue`).

## Preview
Simply open `your_updated_portfolio.html` in any browser. No build step or tooling required.

## Notes
- Keep the Tailwind CDN script in the `<head>` so the utility classes render correctly.
- GSAP and Lenis are optional; remove their script tags (and the bottom script) if you want a static version.
- Remember to swap the favicon/meta tags to match your own brand before publishing.

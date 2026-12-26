# Ahmed — Personal Portfolio

A clean, fully responsive one-page portfolio website built with **semantic HTML5** and **plain CSS3** — no frameworks, no build tools, no JavaScript. Created as part of the **Interndom Frontend Development internship**.

## Preview

The page contains a fixed navbar, a hero section, an about section, a skills section with progress bars, two project cards, a contact form with social links, and a footer.

## Features

- **Fully responsive** — optimized for mobile, tablet, and desktop with no horizontal scrolling at any width.
- **Sticky navbar** — stays visible while scrolling; links navigate smoothly to each section via `scroll-behavior: smooth`.
- **Mobile-friendly navigation** — a CSS-only hamburger menu (checkbox toggle) that animates into an "X" when open. No JavaScript required.
- **Semantic HTML** — uses `header`, `nav`, `main`, `section`, `article`, and `footer` elements.
- **Single color palette** — all colors defined as CSS custom properties in `:root`.
- **Two Google Fonts** — Poppins for headings/UI and Open Sans for body copy.
- **Animations & hover effects**:
  - Hero content fades in on page load.
  - Buttons lift with a shadow on hover.
  - Project cards lift, gain a larger shadow, and subtly zoom their image on hover.
  - Skill cards lift, nav links get an animated underline, social icons change color and lift.
- **Accessible touches** — `aria-label`s on icon links, `role="progressbar"` with `aria-valuenow` on skill bars, visible focus styles, and a `prefers-reduced-motion` media query.
- **CSS Grid & Flexbox** layouts throughout.

## Tech Used

| Technology | Purpose |
| --- | --- |
| HTML5 | Semantic page structure |
| CSS3 | Styling, Grid, Flexbox, animations, media queries |
| Google Fonts | Poppins & Open Sans typography |
| Font Awesome 6 (CDN) | Social media and skill icons |
| SVG | Placeholder images (replaceable) |

## Project Structure

```
Task 1/
├── index.html          # Markup for all sections
├── style.css           # All styles, variables, and media queries
├── README.md
└── images/
    ├── profile.svg     # About section profile picture (placeholder)
    ├── project1.svg    # Project card 1 image (placeholder)
    └── project2.svg    # Project card 2 image (placeholder)
```

## How to Run

No installation or build step is required.

1. **Download / clone** the project folder.
2. **Open `index.html`** directly in any modern browser (Chrome, Firefox, Edge, Safari).

Or serve it locally (recommended so relative paths behave exactly like production):

```bash
# Python 3
python -m http.server 8000

# or with Node.js
npx serve .
```

Then visit `http://localhost:8000`.

## Replacing the Images

All images live in the `images/` folder. Replace the placeholders with your own files (`.jpg`, `.png`, or `.webp`) and update the `src` attributes in `index.html`:

| Placeholder | Recommended size | Used in | HTML reference |
| --- | --- | --- | --- |
| `images/profile.svg` | 800 × 800 px (square) | About section | `<img src="images/profile.svg" ...>` |
| `images/project1.svg` | 1200 × 800 px (3:2) | Project card 1 | `<img src="images/project1.svg" ...>` |
| `images/project2.svg` | 1200 × 800 px (3:2) | Project card 2 | `<img src="images/project2.svg" ...>` |

For example, if you add your photo as `images/me.jpg`, change the about image line to:

```html
<img src="images/me.jpg" alt="Portrait of Ahmed" width="400" height="400">
```

Keep the `alt` text descriptive — it improves accessibility and SEO.

## Customizing

- **Colors** — edit the variables inside `:root` at the top of `style.css`.
- **Fonts** — swap the Google Fonts `<link>` in `index.html` and update `--font-heading` / `--font-body`.
- **Skills** — edit the `.skill-card` blocks; update both the visible percentage text and the `--level` custom property (e.g. `style="--level: 90%;"`), plus `aria-valuenow`.
- **Social links** — replace the `href` values in the `.social-links` section:
  - GitHub → `https://github.com/your-username`
  - LinkedIn → `https://www.linkedin.com/in/your-profile`
  - Email → `mailto:your.email@example.com`
- **Contact form** — the form is static and posts to `#`. To receive submissions, connect it to a service like [Formspree](https://formspree.io/) or Netlify Forms by updating the `action` attribute.

## Deploying with GitHub Pages

After pushing to GitHub (see below):

1. Open your repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
4. Choose the `main` branch and the `/ (root)` folder, then click **Save**.
5. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## License

This project is free to use and adapt for personal learning purposes.

---

Built with ❤️ by **Ahmed** during the **Interndom Frontend Development internship**.

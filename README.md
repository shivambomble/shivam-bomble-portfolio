# Shivam Bomble — Portfolio

Personal portfolio site for Shivam Bomble. It looks like a terminal and has these parts:

- A terminal where you can type commands (`help`, `about`, `education`, `experience`, `skills`, `contact`, `resume`, and a few easter eggs).
- Sections for projects, GitHub activity, LinkedIn posts, recommendations, and contact.
- A small Dino game next to the contact form.
- Extras: command palette (Ctrl/Cmd + K), Konami code, custom cursor, and a back-to-top button.

## Tech stack

- [React](https://react.dev/) 19
- [Vite](https://vite.dev/) 8
- [framer-motion](https://www.framer.com/motion/) for animations
- [oxlint](https://oxc.rs/) for linting

## Scripts

```bash
npm install       # install dependencies
npm run dev       # start the dev server
npm run build     # build for production (output in dist/)
npm run preview   # preview the production build
npm run lint      # run oxlint
```

## Project structure

```
src/
  components/     UI sections and extras (Terminal, Projects, DinoGame, ...)
  data/           portfolioData.js — personal info, education, experience, skills
  utils/          shared helpers (isEditable.js)
  App.jsx         page layout
  index.css       base styles
public/           static files (favicon)
```

## Data

Edit `src/data/portfolioData.js` to change the personal info, education, experience, and skills.

The contact form points to Formspree. To use your own form, change the URL in `src/components/Contact.jsx`.

## Deploy

The site is a static build. Run `npm run build` and host the `dist/` folder on any static host (Netlify, Vercel, GitHub Pages, Cloudflare Pages, and others).

# Santhosh — Portfolio

Original editorial portfolio in charcoal, ash, and muted gold. Built with React, TypeScript, and Vite.

## Run

```sh
npm install
npm run dev
npm run build
```

Deploy on Vercel with the Vite preset, build command `npm run build`, output directory `dist`.

## Content

Edit `src/data.ts` for profile URLs, portrait, email, resume, project descriptions, repository links, and demo links. Put portrait and résumé files in `public/`, then set the profile paths, for example `/portrait.webp` and `/resume.pdf`. Unavailable contact and project links are omitted rather than pointing to dummy URLs. Project visuals are original CSS/SVG illustrations, not screenshots or claimed product interfaces.

The current content comes from the owner's saved portfolio brief. The existing portfolio URL could not be reached during implementation. A selected portrait, email, résumé, and individual project URLs still need to be supplied. Education dates reproduce the brief and should be reviewed before publication.

## Interactions

Project category filters; accessible native project dialogs (Escape and backdrop close, focus return); expandable about panels; keyboard-controlled skill tabs; active-section navigation; mobile menu; desktop draggable note; small curiosity easter egg. Reduced-motion preferences simplify effects.

# A S. Eshan — Portfolio refresh

A React + Vite + TypeScript portfolio refresh for `https://eashen144.github.io/eshan.com/`.

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

## Publish to the existing GitHub Pages site
1. Download/extract this project.
2. Put these project files in the root of the existing repository for `eshan.com` (keep the repository name `eshan.com`).
3. Commit and push to the `main` branch.
4. In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
5. The workflow in `.github/workflows/deploy.yml` builds the Vite app and deploys `dist` automatically after every push to `main`.

The Vite base path is already set to `/eshan.com/`, matching the current GitHub Pages project URL.

## Existing portfolio content preserved
The current site's bio, founder role, expertise list, four project descriptions, approach statements, and social profile destinations are carried over. Edit `src/App.tsx` to update text and links.

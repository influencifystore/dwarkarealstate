# PropVista Realty — Standalone Website

A React + Vite + TailwindCSS website for PropVista Realty. Fully independent — no platform lock-in.

## Tech Stack

- **React 19** + TypeScript
- **Vite** (build tool)
- **TailwindCSS** (styling)
- **TanStack Router** (client-side routing)
- **TanStack Query** (data fetching)
- **shadcn/ui** (UI components)
- **Lucide React** (icons)

## Getting Started

```bash
cd src/frontend
pnpm install   # or: npm install / yarn install
pnpm dev       # starts dev server at http://localhost:5173
```

## Build for Production

```bash
cd src/frontend
pnpm build     # outputs to src/frontend/dist/
```

Upload the `dist/` folder to any static hosting:
- **Vercel**: `vercel deploy`
- **Netlify**: drag & drop the `dist/` folder
- **GitHub Pages**: push `dist/` to `gh-pages` branch
- **Cloudflare Pages**: connect your repo and set build command to `cd src/frontend && pnpm build`

## Project Structure

```
src/frontend/
├── src/
│   ├── components/     # Reusable UI components (Header, Footer, etc.)
│   ├── pages/          # Page components (HomePage, StubPages, etc.)
│   ├── data/           # Static data (projects.js, config)
│   ├── hooks/          # Custom React hooks
│   └── lib/            # Utility functions
├── public/             # Static assets (fonts, images)
└── dist/               # Production build output
```

## Customisation

- **Content / Projects**: Edit `src/frontend/src/data/projects.js`
- **Company info**: Edit `src/frontend/src/data/config.js`
- **Colors / branding**: Edit `src/frontend/tailwind.config.js`
- **Pages**: Add routes in `src/frontend/src/App.tsx`

## Hosting Requirements

Static hosting only — no server required. Enable **SPA fallback** (serve `index.html` for all routes):
- Netlify: add `_redirects` file: `/* /index.html 200`
- Apache: enable `.htaccess` rewrite rules
- Nginx: `try_files $uri /index.html`

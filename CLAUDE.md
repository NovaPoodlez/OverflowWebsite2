# overflow-website-main

## What this project is

A website built with React. Think of React as a way to build web pages out of reusable "lego blocks" called components.

## How it's structured

```
overflow-website-main/   ← the project root (where you run commands from)
└── apps/
    └── web/
        └── src/
            ├── pages/       ← each page of the website lives here
            ├── components/  ← reusable UI building blocks (buttons, cards, etc.)
            ├── hooks/       ← reusable logic (think: helper functions that React understands)
            ├── contexts/    ← shared data that multiple pages/components can read
            └── lib/         ← utility functions and config
```

## Key tools used

- **Vite** — the thing that runs the site locally and builds it for deployment. Like a fast oven that bakes your code.
- **Tailwind CSS** — lets you style things by adding class names directly in the HTML-like code (e.g. `className="text-red-500"`).
- **shadcn/ui + Radix UI** — pre-built, accessible UI components (dropdowns, dialogs, tabs, etc.).
- **React Router** — handles navigation between pages without the browser reloading.
- **React Hook Form + Zod** — for building and validating forms.

## How to run the site locally

From the project root (`overflow-website-main/`):

```bash
npm install   # first time only — installs all the packages
npm run dev   # starts the site at http://localhost:5173
```

## How to build for production

```bash
npm run build   # creates a production-ready version in dist/
```

## Deployed on

Vercel (see `vercel.json`). Pushing to the main branch will trigger a deploy.

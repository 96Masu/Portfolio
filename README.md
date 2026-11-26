# Shaikh Masudur Rahman — Portfolio

React + TypeScript + Vite portfolio website with Tailwind CSS and a Supabase-powered contact form.

## Run locally

```bash
npm install
cp .env.example .env
npm run dev
```

On Windows PowerShell, use `npm ci --include=optional` instead of `npm install` after deleting an old `node_modules` folder. This installs the correct native Rollup package for Windows.

Set the Supabase values in `.env` before testing the contact form. See [M_CV.md](./M_CV.md) for the full project structure, database setup, and deployment guide.

## Checks

```bash
npm run typecheck
npm run lint
npm run build
```

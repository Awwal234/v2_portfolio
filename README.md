# Muh-Awwal Fabowale — Portfolio

A personal portfolio for Muh-Awwal Fabowale, a software engineer based in Lagos, Nigeria. The site highlights selected experience, projects, tools, and contact links in a responsive, typography-led layout.

## Features

- Responsive layout for mobile, tablet, and desktop
- Experience entries with website previews
- Animated social links and hobby illustrations
- Thin-line tool icons with brand-color hover states
- Custom desktop cursors, with native touch behavior on mobile
- Accessible keyboard focus and reduced-motion support

## Built with

- Vue 3
- TypeScript
- Vite
- CSS

## Getting started

Requires Node.js `^22.18.0` or `>=24.12.0`.

```sh
npm ci
npm run dev
```

Vite prints the local development URL after the server starts.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run test:unit` | Run unit tests with Vitest |
| `npm run test:e2e` | Run browser tests with Playwright |

## Project structure

```text
src/
  assets/     Fonts and visual assets
  components/ Reusable Vue components
  views/      Portfolio page
public/
  exp/        Experience preview images
  pointer/    Custom desktop cursor images
```

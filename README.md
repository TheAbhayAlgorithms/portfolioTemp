# Cinematic Video Editor & VFX Artist Portfolio (`portfolioTemp`)

Dark, high-contrast editorial portfolio template for a Video Editor & VFX Artist, built with Vite, React, TypeScript, Tailwind CSS, Framer Motion, Lenis, and GSAP.

## Key Features

- **Smooth Scroll & Motion**: Combines Lenis smooth scrolling, GSAP, and Framer Motion animations.
- **Content-Driven**: Portfolio copy and media entries configured in `content.js` and `src/`.

## Tech Stack

- **Frontend**: React 19, TypeScript 5.7, Vite 6, Tailwind CSS 3.4
- **Animation**: Framer Motion, GSAP, Lenis, Lucide React

## Prerequisites

- Node.js 18+ and npm

## Installation & Running

```bash
git clone https://github.com/TheAbhayAlgorithms/portfolioTemp.git
cd portfolioTemp
npm install
npm run dev
```

Available scripts in `package.json`:

- `npm run dev` — Start Vite dev server
- `npm run build` — Typecheck (`tsc -b`) and build with Vite
- `npm run preview` — Preview production build locally

## Folder Structure

```text
.
├── public/         # Static assets
├── src/            # React components, styles, and portfolio sections
├── content.js      # Portfolio content configuration
├── index.html      # Entry HTML
└── vite.config.ts  # Vite configuration
```

## Design Decisions & Known Limitations

- **No lint or test scripts**: `package.json` only defines `dev`, `build`, and `preview`.

## Contributing

1. Fork the repository and create a feature branch.
2. Run `npm run build` before opening a pull request.

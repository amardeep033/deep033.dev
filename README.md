# deep033.dev

Personal portfolio for Amardeep Kumar.

## Local development

Requirements: Node.js 22.23.4+. Node.js 18 is not supported by this version of Astro.

Install [nvm](https://github.com/nvm-sh/nvm#installing-and-updating) if needed, then select the project's Node.js version before installing dependencies:

```bash
nvm install
nvm use
node --version
npm ci
npm run dev
```

Open the local URL shown by Astro (normally `http://localhost:4321`).

If Astro reports an unsupported Node.js version, run `nvm use` in that terminal and restart the dev server. `npm audit fix --force` does not upgrade Node.js and can introduce breaking dependency changes. Run `npm audit` separately to inspect dependency vulnerabilities.

## Production build

```bash
npm run build
npm run preview
```

Astro outputs the static site to `dist/`.

## Cloudflare Pages

Recommended settings:

- Production branch: `main`
- Framework preset: `Astro`
- Build command: `npm run build`
- Build output directory: `dist`
- Root directory: `/`
- Environment variable: `NODE_VERSION=22.23.4` (matches `.nvmrc`)

After the first Pages deployment works on the generated `*.pages.dev` URL, add `deep033.dev` as the custom domain.

## Important links

- Portfolio: https://deep033.dev
- LinkedIn: https://www.linkedin.com/in/amardeep033/
- GitHub: https://github.com/amardeep033
- BarbRelay: https://barbrelay.deep033.dev/
- BarbRelay source: https://github.com/amardeep033/barbrelay

## Editing content

Most content is currently in `src/pages/index.astro`.
Global design tokens/styles are in `src/styles/global.css`.

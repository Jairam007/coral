# Coral Interiors portfolio

Public interior design studio website built with React, TypeScript and Vite. This folder is independent of the internal ERP.

## Development

From `portfolio/`:

```sh
npm ci
npm run dev
npm run build
npm run lint
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for the source layout and conventions. The Vite base path remains `/coral/`, and routes use `HashRouter` for GitHub Pages.

Portfolio and editorial entries are sample content. The consultation, contact and newsletter forms currently provide client-side validation or success states and need a service integration before accepting live enquiries.

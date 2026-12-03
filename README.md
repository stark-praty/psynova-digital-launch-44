# PSYNOVA Digital

**Technology Consulting & Software Engineering**

This repository contains the PSYNOVA Digital corporate website, a React single-page application presenting the company's engineering services, project portfolio, delivery process and consultation channels for startups and SMEs.

## Website features

- Service overview: custom software, ERP and business systems, AI-driven automation, cloud engineering, API integration and technical consulting.
- Project showcase, delivery methodology, technology overview and company information.
- Responsive layout, animated sections and light/dark themes with browser-local preference persistence.
- Consultation links via email and WhatsApp. The contact section opens external communication channels rather than submitting a lead to an application backend.

## Technology stack

| Area | Technology |
| --- | --- |
| Frontend | React 18, TypeScript 5.8 |
| Build tooling | Vite 5, React SWC |
| Styling and UI | Tailwind CSS 3, shadcn/ui, Radix UI, Lucide |
| Animation | Framer Motion |
| Routing | React Router 6 |
| Data-fetching infrastructure | TanStack Query 5 |
| Testing | Vitest, Testing Library |
| Linting | ESLint 9 |

The application is a frontend website; the services advertised on it are not backend modules shipped by this repository.

## Getting started

### Prerequisites

- Git
- Node.js 22 LTS (recommended development baseline, not a repository-pinned requirement)
- npm

### Local development

```bash
git clone https://github.com/stark-praty/psynova-digital-launch-44.git
cd psynova-digital-launch-44
npm ci
npm run dev
```

Open http://localhost:8080. Vite provides hot module replacement and is configured to listen on port 8080.

No API credentials are needed for the inspected landing-page and contact flows. Do not commit secrets or put private credentials in client-side Vite variables.

## Available commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Generate a production build |
| `npm run build:dev` | Build using development mode |
| `npm run preview` | Preview the generated build locally |
| `npm run lint` | Run ESLint |
| `npm test` | Run Vitest once |
| `npm run test:watch` | Run Vitest in watch mode |

## Application structure

Key source files and their responsibilities:

| Path | Responsibility |
| --- | --- |
| `index.html` | HTML entry point, page title and social/SEO metadata |
| `src/main.tsx` | React entry point |
| `src/App.tsx` | Router, query client, theme and notification providers |
| `src/pages/Index.tsx` | Landing-page composition |
| `src/pages/NotFound.tsx` | Catch-all route |
| `src/components/` | Header, hero, services, projects, process, technology, about, contact and footer |
| `src/components/ui/` | Reusable UI primitives |
| `src/components/ThemeProvider.tsx` | Theme state and persistence |
| `vite.config.ts` | Build and development configuration, including the `@/` source alias |
| `package.json` | Dependencies and project scripts |

The root route (`/`) renders the landing page. Unmatched routes render the application's not-found page.

## Production build and deployment

```bash
npm ci
npm run lint
npm test
npm run build
npm run preview
```

Deploy the generated `dist/` directory to a static web host. The following are generic hosting settings, not a claim about the currently configured production infrastructure:

| Setting | Value |
| --- | --- |
| Install command | `npm ci` |
| Build command | `npm run build` |
| Publish directory | `dist` |

Configure the host to serve `index.html` for client-side routes that do not match existing static files, so React Router can handle navigation and not-found pages. Enable HTTPS for public deployments. Use Vite preview only for local verification, not as a production server.

## Maintaining the website

- Update service descriptions in `src/components/Services.tsx`.
- Update project showcases in `src/components/Projects.tsx`.
- Update consultation destinations in `src/components/Contact.tsx`.
- Review page metadata and social preview images in `index.html` before publishing.
- Run lint, tests and a production build before merging changes.

## Contact

For business enquiries: [contact@psynova.digital](mailto:contact@psynova.digital).

---

PSYNOVA Digital — Technology Consulting & Software Engineering.

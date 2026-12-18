# PROJECT_CONTEXT.md

> Portable, agent-agnostic source of truth for this project.
> Read this file before making changes. Keep it concise and update it as development progresses.
> This file is intended to be usable by Kiro, Cursor, Claude Code, Codex, Windsurf, and other coding agents.

---

## 1. Project summary

**Project:** Premium B2B gold-jewellery showcase website  
**Client type:** Small gold-jewellery supplier/wholesaler serving jewellery retailers and trade buyers.  
**Website type:** Static brand showcase and product catalogue; not a consumer checkout store.  
**Primary purpose:** Establish credibility, showcase the client's jewellery designs, and make retailer/wholesale enquiries easy.

### Main outcomes
- Premium, trustworthy brand presentation.
- Fast, responsive jewellery catalogue.
- Clear collection and product browsing.
- Direct wholesale enquiry through WhatsApp, phone, or email.
- Strong visual storytelling without sacrificing usability or performance.

### Explicitly out of scope
- No backend, database, API routes, server actions, admin dashboard, authentication, cart, checkout, payment gateway, or online order processing.
- No live inventory or live pricing.
- No fabricated business claims, product specifications, certifications, addresses, prices, or contact information.
- Do not position the client as a large manufacturer unless the client confirms that description.

---

## 2. Required technology stack

| Layer | Technology | Notes |
|---|---|---|
| Framework | Next.js 16.x App Router | Strict TypeScript |
| UI | React + TypeScript | Server Components by default |
| Styling | Tailwind CSS | Shared tokens via CSS variables |
| Animation | GSAP + ScrollTrigger | Use selectively for scroll choreography |
| Smooth scrolling | Lenis | Optional; only if accessibility and ScrollTrigger sync remain correct |
| 3D | Three.js + React Three Fiber | Optional, lazy-loaded, always provide fallback |
| Icons | `react-icons` | Do not author SVG assets or inline SVG |
| Shared client state | Zustand | Only for genuinely shared UI state |
| Unit/component tests | Vitest + React Testing Library + jsdom | Behaviour-focused tests |
| Linting | ESLint | Run before commits |
| Primary hosting | Cloudflare Pages | Static export |
| Alternative hosting | Vercel | Only use a plan permitted for commercial client work |
| Optional media storage | Cloudflare R2 | Add only if static assets are insufficient |

### Dependency discipline
- Install only dependencies that have a concrete use.
- Check compatibility with Next.js 16 before installing or upgrading.
- Do not add a backend or database.
- Do not add libraries that duplicate existing stack capabilities.
- Keep package versions and scripts in `package.json` as the actual source of truth.

---

## 3. Product and business rules

- This is a B2B supplier/wholesaler showcase for retailers and trade buyers.
- The site should help trade buyers understand the business, browse designs, and make contact.
- Use terms such as “collections”, “design catalogue”, “retailer enquiry”, and “wholesale enquiry” where appropriate.
- Do not assume the business manufactures its own products.
- Product data should be local, typed TypeScript data unless a later approved requirement changes this.
- Product identifiers/design codes should be stable and unique.
- Show weight, purity, price, availability, or other specifications only when the client provides and approves them.
- No public pricing is required by default.
- Enquiry links may open WhatsApp, `mailto:`, or `tel:`. Make it clear that these open an external app; do not claim that the website has submitted or stored an enquiry.

### Client information still to confirm
- Official business/brand name and logo.
- Exact business description and operating model.
- Approved brand colours and typography, if any.
- Actual product categories and product data.
- Product photography and rights to use it.
- Approved product specifications (if displayed).
- Business phone, WhatsApp, email, address, and social links.
- Domain name and who owns/manages it.
- Whether any catalogue content should be private or public.

Use obvious placeholders until confirmed. Never invent these details.

---

## 4. Architecture and code organization

Use Atomic Design with clear dependency direction. Do not force every file into an atomic category.

```text
src/
  app/
    layout.tsx
    page.tsx
    globals.css
    collections/
      page.tsx
      [slug]/
        page.tsx
    about/
      page.tsx
    contact/
      page.tsx
    not-found.tsx

  components/
    atoms/
    molecules/
    organisms/
    templates/

  features/
    catalogue/
      data/
      types/
      utils/
    enquiry/
      utils/

  lib/
    constants/
    utils/

  stores/
  test/
  styles/

public/
  images/
  fonts/

.kiro/
  steering/

PROJECT_CONTEXT.md
```

Create folders only when they contain real code. Adapt the structure when justified by actual features.

### Atomic boundaries
- **Atoms:** Small generic primitives; no business-specific composition.
- **Molecules:** Small combinations of atoms with one UI responsibility.
- **Organisms:** Meaningful page sections composed from smaller components.
- **Templates:** Page composition/layout patterns; receive data through typed props.
- **Pages/routes:** App Router route files, metadata, and composition.

### Dependency direction
- `app` composes templates and organisms.
- `templates` compose organisms and accept typed props.
- `organisms` compose molecules and atoms.
- `molecules` compose atoms.
- `atoms` must not import higher-level components, route files, or feature-specific modules.
- `features` own domain types, local data, and domain utilities.
- Generic components receive data through props; they must not import catalogue data directly.
- Zustand stores are consumed only by client components.

### Implementation rules
- Prefer Server Components. Add `"use client"` only at the smallest interactive boundary.
- Use named exports for reusable components; use default exports where Next.js route conventions require them.
- Use kebab-case file/folder names and PascalCase React component names.
- Explicitly type props. Avoid `any` and unsafe casts.
- Keep components focused; avoid giant files and premature abstractions.
- Use stable slugs/IDs, never array indexes as persistent identity.
- Keep content/data separate from reusable UI.
- Keep animations scoped to the component/section that owns them.

---

## 5. UI, UX, motion, and accessibility

### Visual direction
Premium, restrained, editorial, and product-led. The website should feel like a confident independent jewellery business, not a generic ecommerce template.

Suggested starting palette:
- Warm ivory/off-white.
- Deep charcoal.
- Muted champagne-gold accent.

Confirm final colours and typography with the client. Use generous whitespace, strong image crops, consistent spacing, and clear typography.

Avoid:
- Excessive gold gradients or glowing text.
- Generic ecommerce layouts.
- Overloaded particle effects.
- Too many pinned scroll sections.
- Cursor gimmicks and scroll-jacking.
- Decorative animation that delays access to content.

### Motion rules
- Use GSAP ScrollTrigger for meaningful reveals, restrained parallax, and selected pinned storytelling sections.
- Use Lenis only if it does not break native scrolling, keyboard use, reduced-motion preferences, or ScrollTrigger synchronization.
- Keep content visible and usable if JavaScript/animation fails.
- Kill/revert GSAP timelines, ScrollTriggers, and listeners during cleanup.
- Respect `prefers-reduced-motion`.
- Avoid making core navigation or product information dependent on animation.

### 3D rules
- 3D is optional, not a project requirement.
- Use Three.js/React Three Fiber only when it adds meaningful product value and suitable client-owned/licensed assets exist.
- Lazy-load 3D and show a static image/poster fallback.
- Provide fallback for WebGL failure, reduced motion, and low-powered devices.
- Do not add a 3D scene to every section.

### Accessibility and responsive design
- Mobile-first; verify narrow phones, common phone sizes, tablet, laptop, and wide desktop.
- Use semantic HTML, logical heading order, landmarks, visible focus states, descriptive alt text, and accessible names for icon-only controls.
- All interactions must work with keyboard and touch.
- Do not rely on hover alone.
- Maintain sufficient colour contrast and tap-target size.
- Reserve image dimensions to prevent layout shift.
- Lazy-load non-critical media.

### SVG restriction
- Do not create SVG files, inline SVG markup, SVG illustrations, or custom SVG icon components.
- Use `react-icons` for icons.
- Do not hand-author SVG as a workaround for another requirement.

---

## 6. Static content, routing, and deployment

### Static-first requirements
The initial site must be compatible with Next.js static export:
- Configure `output: "export"` in `next.config.ts`.
- Build output directory is `out`.
- Use local TypeScript data for the catalogue.
- Use static assets or an optional object-storage bucket for media.

### Static export limitations
Do not introduce features requiring a live Next.js server, including:
- Runtime API routes/Route Handlers.
- Server Actions.
- Request-time cookies or headers.
- Middleware/proxy-dependent request logic.
- Runtime image optimization requiring the default Next.js image server.
- Database or server-only secret access.

For dynamic catalogue routes, use `generateStaticParams`. Verify every route is emitted during build.

### Hosting
Primary target: Cloudflare Pages static export.  
Vercel is an alternative only if the chosen plan permits commercial client work. Do not use Vercel Hobby for a paid commercial client site.

Keep domain ownership with the client. Use Cloudflare DNS/CDN/SSL where appropriate. Do not commit credentials, API tokens, `.env` files, or secrets.

---

## 7. Quality gates and mandatory development loop

Every feature or meaningful change must follow this exact sequence:

**Develop feature → Write unit tests → Pass checks → Verify rendering → Atomic commit**

### Detailed workflow
1. Inspect existing code and relevant context before editing.
2. Define the smallest coherent feature scope.
3. Implement the feature without unrelated refactors.
4. Write/update unit or component tests for behaviour and edge cases.
5. Run all relevant checks and fix failures.
6. Verify rendering in a browser at desktop and mobile sizes:
   - Layout and responsive behaviour.
   - Interaction and navigation.
   - Console/runtime errors.
   - Keyboard and focus behaviour.
   - Reduced-motion behaviour where relevant.
7. Review `git diff` and `git status`.
8. Commit one logical change only after checks pass.

Never claim browser verification if it was not actually performed. If browser tooling is unavailable, state that visual verification remains outstanding.

### Required checks
Use scripts from `package.json`. Expected scripts:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "lint": "eslint .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest"
  }
}
```

Before committing, run:

```bash
npm run test
npm run lint
npm run typecheck
npm run build
```

### Test rules
- Vitest + React Testing Library + jsdom.
- Test user-visible behaviour rather than implementation details.
- Cover render states, accessible names, interactions, empty states, and edge cases.
- Mock GSAP/WebGL/browser-only APIs in jsdom tests.
- Keep tests adjacent to the component/module as `*.test.ts` or `*.test.tsx`, unless a shared utility belongs in `src/test`.
- Do not use snapshot-only tests as a replacement for behaviour tests.
- Never delete or weaken tests merely to get a green run.

### Commit rules
Use atomic Conventional Commits:
- `feat(hero): add responsive hero section`
- `test(catalogue): cover product filtering`
- `fix(header): prevent mobile menu overflow`
- `chore(config): configure vitest`

One commit should contain one coherent change. Do not mix unrelated features, formatting, refactors, and dependency upgrades.

---

## 8. Agent operating instructions

When starting a session:
1. Read this file completely.
2. Read relevant `.kiro/steering/` files if present.
3. Inspect the current repository, git status, recent commits, package scripts, and existing tests.
4. Do not assume this document is more current than the actual code. If they conflict, inspect the code and report the discrepancy.
5. Identify the current task and the smallest next step.
6. Do not redo completed work.

When making changes:
- Preserve existing working patterns unless there is a clear reason to change them.
- Inspect a file before editing; do not blindly overwrite complete files.
- Keep changes scoped and minimal.
- Do not introduce requirements or features that the user/client has not approved.
- Ask one concise question only when a missing client decision blocks implementation; otherwise use a clearly marked placeholder.
- Run the quality workflow before commit.

When finishing a session:
1. Update the **Current status** section below.
2. Update the **Completed work** and **Next tasks** lists.
3. Record important decisions, commands/check results, and any blockers.
4. Record the latest commit hash if available.
5. Keep this file factual and concise; remove stale notes rather than accumulating contradictory instructions.

---

## 9. Current status

**Status:** Planning / foundation setup.  
**Last updated:** 2026-12-19.

### Completed
- [x] Agreed on a static B2B jewellery showcase direction.
- [x] Selected Next.js 16 App Router, TypeScript, Tailwind, GSAP/Lenis, optional Three.js/R3F, Zustand, react-icons, Vitest, and ESLint.
- [x] Selected Cloudflare Pages static export as the primary deployment approach.
- [x] Defined Atomic Design boundaries and the feature → tests → checks → render verification → atomic commit workflow.
- [x] Created initial Kiro steering files: `context.md`, `architecture.md`, `ui-ux.md`, `quality-workflow.md`, and `deployment.md`.

### Not yet verified / not yet completed
- [ ] Actual Next.js application scaffold and dependency installation.
- [ ] Vitest, React Testing Library, jsdom, and ESLint configuration in the repository.
- [ ] First passing test, lint, typecheck, and production build.
- [ ] Client brand assets, product images, catalogue data, and contact information.
- [ ] Final visual design and page implementation.
- [ ] Browser verification on desktop and mobile.
- [ ] Domain registration and production deployment.

### Next tasks
1. Inspect the repository and existing files.
2. Scaffold the Next.js 16 App Router project and strict TypeScript configuration.
3. Configure Tailwind, ESLint, Vitest, React Testing Library, and jsdom.
4. Configure static export and verify a clean production build.
5. Create only the initial required Atomic Design folders and minimal examples.
6. Start the first UI feature only after the foundation checks pass.

### Decisions / blockers
- No confirmed client brand name, logo, imagery, product data, or contact details yet.
- No approved domain selected yet.
- Do not implement checkout, backend, admin, authentication, or live stock/pricing without a new explicit requirement.

### Latest verification
- Application checks: Not run; application scaffold is not yet established.
- Browser verification: Not run.
- Latest commit: Not available / not yet recorded.

---

## 10. Change log

Add short entries newest-first when project direction, architecture, or implementation status changes.

- `2026-12-19` — Created initial agent-agnostic project context and handoff instructions.

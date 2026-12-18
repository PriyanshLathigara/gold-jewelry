---
inclusion: always
---

# Architecture & Project Structure

## Architecture rules
Use Next.js 16 App Router with a clear Atomic Design component system:
- Atoms: smallest reusable UI primitives; no business-specific composition.
- Molecules: small combinations of atoms that perform one UI task.
- Organisms: substantial page sections composed from atoms/molecules.
- Templates: page-level layouts and section composition; no route-specific data fetching.
- Pages: App Router route files that compose templates/organisms and provide route metadata.

Do not force every component into an atomic category. Domain-specific data and behaviour belong in feature modules, not inside generic UI primitives.

## Suggested structure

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
      button/
      container/
      heading/
      icon/
      image/
    molecules/
      nav-link/
      product-card/
      section-heading/
      enquiry-link/
    organisms/
      site-header/
      site-footer/
      hero/
      collection-grid/
      craftsmanship-section/
      enquiry-cta/
    templates/
      marketing-layout/
      collection-layout/

  features/
    catalogue/
      data/
        collections.ts
        products.ts
      types/
        catalogue.ts
      utils/
        catalogue-utils.ts
    enquiry/
      utils/
        enquiry-links.ts

  lib/
    constants/
    utils/

  stores/
    ui-store.ts

  styles/
    tokens.css

  test/
    setup.ts

public/
  images/
  fonts/

.kiro/
  steering/
    context.md
    architecture.md
    ui-ux.md
    quality-workflow.md
    deployment.md
```

Adjust only when a real feature requires it. Avoid empty folders and speculative modules.

## Dependency direction
- `app` composes templates and organisms.
- `templates` compose organisms and may receive typed data through props.
- `organisms` compose molecules and atoms.
- `molecules` compose atoms.
- `atoms` must not import from molecules, organisms, templates, app, or feature-specific modules.
- `features` own domain types, static data, and domain utilities.
- Generic components must not import catalogue data directly; pass data through props.
- `stores` may be imported by client components only. Do not use Zustand for server data or static content.

## Component rules
- One component per file unless a tiny private helper is tightly coupled to its parent.
- Use named exports for reusable components; default export only where Next.js route conventions require it.
- Component file and folder names use kebab-case; React component names use PascalCase.
- Props must be explicit, typed, and minimal. Avoid `any`.
- Keep styling close to the component; shared design tokens belong in CSS variables.
- Avoid giant components. Extract a section only when it has a meaningful responsibility or reuse case.
- Keep animation implementation in the component that owns the animated region or a small dedicated hook.
- Use `use client` only at the smallest interactive boundary.

## State
- Prefer component state for local interactions.
- Use Zustand only for shared UI state used by multiple distant client components (for example, mobile navigation state or a shared wishlist if that feature is approved).
- Do not store static catalogue data, derived values, or server-rendered content in Zustand.
- No persistence unless explicitly required and privacy-safe.

## Static content and routes
- Use typed TypeScript data files for collections/products.
- Use stable slugs and product codes; do not derive identity from array position.
- For static dynamic routes, provide `generateStaticParams`.
- Keep route metadata in the route segment.
- No runtime fetches are required for the initial showcase.

## Instruction Precedence

- Project context and steering constraints override
  generic skill recommendations.
- Apply only skills relevant to the current task.
- Ignore recommendations incompatible with static export.
- Do not introduce API routes, server actions,
  authentication, databases or server-dependent features.
- Ignore SVG-related implementation recommendations.
- Do not introduce abstractions without a concrete need.

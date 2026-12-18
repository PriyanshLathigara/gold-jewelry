---
inclusion: always
---

# Project Context

## Product
Build a premium, modern, static showcase website for a small Indian B2B gold-jewellery supplier/wholesaler serving jewellery retailers and trade buyers. This is not a consumer checkout store and the client is not being positioned as a large manufacturer.

## Primary goals
- Establish trust and a polished brand presence.
- Showcase real jewellery collections with clear product references.
- Help retailers browse designs and submit wholesale enquiries.
- Make WhatsApp and direct contact easy.
- Deliver an excellent mobile experience and fast page loads.

## Scope boundaries
- Showcase/catalogue only; no cart, checkout, payment gateway, customer accounts, admin panel, database, API routes, server actions, or custom backend.
- Product content is maintained as typed local data and static assets.
- Enquiry actions use WhatsApp deep links, `mailto:`, and `tel:`. Do not claim an enquiry was submitted to a server.
- Do not invent business name, address, phone, certifications, years in business, purity claims, stock, prices, or product specifications. Use clearly marked placeholders until client-provided facts are available.
- Product price/weight/purity should only appear when supplied and approved by the client. Do not imply live availability.

## Experience direction
Premium, restrained, editorial and product-led. The site may use cinematic hero imagery, scroll-triggered reveals, tasteful parallax, a small number of pinned sections, and one carefully optimized 3D moment if suitable assets exist. Real product photography takes priority over decorative effects.

## Required stack
- Next.js 16.x App Router (Active LTS), React, TypeScript strict mode.
- Tailwind CSS.
- GSAP + ScrollTrigger for scroll choreography; Lenis for smooth scrolling only where it improves usability.
- Three.js + React Three Fiber for optional 3D.
- Zustand for genuinely shared client-side state only.
- `react-icons` for icons.
- Vitest + React Testing Library + jsdom for unit/component tests.
- ESLint for static checks.
- Cloudflare Pages static export as primary hosting target; Vercel only where its plan terms permit the intended use.

## Non-negotiable constraints
- No backend and no database.
- No authored SVG files, inline SVG markup, SVG illustrations, or custom SVG icon components. Use `react-icons` for icons. Do not hand-author SVG.
- Do not add dependencies without a concrete requirement.
- Do not add a library just to solve a problem already handled by the selected stack.
- Do not create abstractions before at least two real use cases justify them.
- Keep client components limited to interactive/animated boundaries. Prefer Server Components by default.
- Keep content, UI, and interaction logic separated.
- Never fabricate client or product facts.

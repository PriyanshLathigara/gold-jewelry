---
inclusion: auto
name: deployment
description: Use when configuring Next.js output, static export, Cloudflare Pages, Vercel, domains, DNS, CDN, environment variables, or production deployment.
---

# Static Deployment

## Primary target
Cloudflare Pages with Next.js static export. This project is a static showcase, not a server-rendered application.

## Next.js configuration
Use `output: "export"` in `next.config.ts` only while all routes and features remain compatible with static export.

Expected build:
- Command: `npx next build`
- Output directory: `out`

For Cloudflare Pages, select the Next.js (Static HTML Export) preset and connect the Git repository. Confirm the current Cloudflare documentation before changing deployment settings.

## Static export constraints
Do not introduce features requiring a running Next.js server:
- API routes/Route Handlers at runtime
- Server Actions
- request-time cookies or headers
- middleware/proxy-dependent request logic
- runtime image optimization using the default Next.js image optimizer
- database access or server-only secrets

Use local/static data and client-side links for contact/enquiries. Use `next/image` only with a compatible static configuration or use a normal image component with explicit dimensions and optimized assets.

## Domain and DNS
- Domain registration and ownership should belong to the client.
- Use Cloudflare DNS/CDN/SSL when the domain is managed through Cloudflare.
- Never put registrar credentials, API tokens, or account secrets in the repository.
- Do not add paid infrastructure unless the client approves the cost.

## Vercel
Vercel Hobby is intended for personal, non-commercial use. Do not deploy a paid client business website to Hobby. Use an eligible commercial plan if choosing Vercel; otherwise use Cloudflare Pages for this static project.

## Deployment checks
- Run tests, lint, typecheck, and production build before deployment.
- Verify all routes, images, fonts, metadata, 404 behaviour, and contact links on the deployed domain.
- Check mobile performance and reduced-motion behaviour.
- Confirm that no environment secrets or private client data are exposed in the static output.

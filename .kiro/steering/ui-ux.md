---
inclusion: auto
name: ui-ux
description: Use when designing or changing page layouts, visual styling, responsive behaviour, accessibility, jewellery product presentation, motion, or 3D interactions.
---

# UI/UX Direction

## Visual principles
- Premium, calm, editorial and product-first; avoid generic ecommerce templates.
- Use a restrained palette: warm ivory/off-white, charcoal, and a muted champagne-gold accent. Confirm final brand colours with the client.
- Use an expressive display serif for selected headlines and a highly readable sans-serif for body/UI.
- Use generous whitespace, disciplined alignment, strong image crops, and consistent spacing.
- Avoid excessive gradients, glassmorphism, glowing gold text, particle overload, and ornamental clutter.
- Use real client jewellery photography wherever possible. Never substitute unrelated stock imagery as if it were the client's products.

## Page experience
- Home: cinematic but fast hero, brand proposition, featured collections, craftsmanship/trust story, retailer enquiry CTA, contact/footer.
- Collections: clear category navigation, responsive product grid, useful filters only when catalogue size warrants them.
- Product detail: large gallery, product code, client-approved specifications, and a clear wholesale enquiry action. Do not show unapproved pricing or availability.
- About/contact: concise, factual, easy to scan, with direct contact actions.

## Motion
- Motion should clarify hierarchy and create polish, not delay access to content.
- Prefer short opacity/transform reveals and restrained stagger.
- Use GSAP ScrollTrigger only for sections that benefit from scroll choreography. Kill/revert animations and observers on unmount.
- Use Lenis only if it coexists correctly with native scrolling, keyboard navigation, reduced-motion preferences, and ScrollTrigger synchronization. Do not hijack scrolling.
- Avoid scroll-jacking, long pinned sequences, cursor gimmicks, autoplay audio, and motion that blocks navigation.
- Respect `prefers-reduced-motion`; provide a no-motion experience.
- Ensure content remains visible and usable if JavaScript or animation fails.

## 3D
- 3D is optional, not a requirement. Use it only when the client has suitable licensed/owned assets and it improves product understanding.
- Lazy-load 3D below the fold; show a high-quality static poster/fallback first.
- Provide a static fallback for low-powered devices, reduced motion, and failed WebGL.
- Keep controls discoverable and keyboard-accessible where interaction exists.
- Avoid a 3D scene in every section. Do not make the hero dependent on WebGL.

## Responsive and accessibility
- Design mobile-first; test narrow phones, common phones, tablets, laptops, and wide screens.
- Use semantic landmarks, correct heading order, descriptive image alt text, visible focus states, and accessible names for icon-only controls.
- All interactive controls must work with keyboard and touch.
- Maintain readable contrast and comfortable tap targets.
- Do not communicate meaning through colour alone.
- Avoid layout shifts: reserve image/video dimensions and lazy-load non-critical media.
- Keep navigation and enquiry actions usable without hover.

## Icons and graphics
- Use `react-icons` for interface icons.
- Do not author SVG markup, SVG files, custom SVG illustrations, or custom SVG icon components.
- Prefer CSS, photography, and HTML for decorative treatments.


---
name: jewellery-art-direction
description: Design distinctive, premium B2B gold jewellery websites using editorial composition, authentic product photography, refined typography, purposeful scroll storytelling, and realistic 3D experiences. Use when designing, implementing, or reviewing jewellery website interfaces and visual experiences.
---

# Jewellery Art Direction

## Brand Intent

- Communicate luxury, craftsmanship, trust, and wholesale credibility.
- Target jewellery retailers, wholesalers, and business buyers.
- Prioritize product discovery and business enquiries over retail conversion.
- Never invent product specifications, certifications, manufacturing claims, or business information.

## Design Process

- Establish a coherent visual concept before implementation.
- Define typography, palette, spacing, imagery, and motion direction.
- Give every section a clear purpose and focal point.
- Explore distinctive compositions instead of defaulting to templates.
- Reuse design tokens and components without making every section look identical.

## Visual Language

- Use refined editorial typography and deliberate whitespace.
- Prefer warm neutrals, ivory, charcoal, and restrained gold accents where appropriate.
- Maintain strong contrast and readable typography.
- Use asymmetric layouts, intentional image crops, and visual rhythm.
- Let jewellery photography dominate the visual hierarchy.
- Avoid excessive gradients, glassmorphism, generic card grids, decorative badges, and unnecessary rounded containers.

## Product Presentation

- Prioritize authentic client-provided jewellery photography.
- Preserve accurate gold colours, textures, proportions, and details.
- Use macro imagery and close-ups to communicate craftsmanship.
- Clearly distinguish placeholders and conceptual visuals from actual products.
- Never misrepresent generated jewellery as the client's inventory.

## Motion Direction

- Use motion to guide attention and communicate product stories.
- Prefer controlled reveals, subtle parallax, masking, and coordinated transitions.
- Use GSAP timelines for meaningful animation sequences.
- Avoid animating every element independently.
- Never hijack scrolling or delay access to essential content.
- Respect prefers-reduced-motion and provide static fallbacks.
- Delegate implementation details to relevant GSAP skills.

## 3D Direction

- Introduce 3D only when it improves product presentation or storytelling.
- Prefer realistic jewellery models, physically based materials, and studio lighting.
- Avoid arbitrary spheres, torus shapes, particles, and decorative 3D objects.
- Preserve accurate product geometry and material appearance.
- Lazy-load expensive scenes and provide image fallbacks.
- Delegate implementation and optimization to relevant Three.js skills.

## Responsive Experience

- Design mobile compositions intentionally rather than shrinking desktop layouts.
- Preserve product visibility and readable content at every breakpoint.
- Simplify expensive motion and 3D experiences on constrained devices.
- Keep navigation and enquiry actions accessible.

## B2B Experience

- Make collections and business enquiries easy to discover.
- Use clear wholesale-oriented calls to action.
- Avoid consumer checkout, shopping carts, fake discounts, and urgency tactics.
- Communicate business credibility using verified information only.

## Project Constraints

- Follow PROJECT_CONTEXT.md and project steering instructions.
- Preserve Next.js static export compatibility.
- Follow the established Atomic Design architecture.
- Do not author SVG files, inline SVG, or custom SVG components.
- Use react-icons for interface icons.
- Avoid unnecessary dependencies and premature abstractions.

## Visual Review Checklist

Before approving a section, verify:

- [ ] Distinctive visual identity rather than generic AI aesthetics.
- [ ] Clear hierarchy, focal point, and intentional composition.
- [ ] Authentic and accurate product presentation.
- [ ] Consistent typography, spacing, and colour usage.
- [ ] Purposeful motion with accessible fallbacks.
- [ ] Responsive layouts across mobile, tablet, and desktop.
- [ ] Appropriate B2B messaging and enquiry actions.
- [ ] No fabricated business or product claims.
- [ ] No unnecessary visual effects or performance overhead.
- [ ] Actual browser rendering reviewed before approval.

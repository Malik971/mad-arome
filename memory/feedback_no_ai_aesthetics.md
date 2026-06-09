---
name: feedback-no-ai-aesthetics
description: Banned visual patterns when designing the Mada Arôme Shopify theme. Anti AI-generated Shopify template aesthetics.
metadata:
  type: feedback
---

For the Mada Arôme Shopify theme (see [[project-mada-arome]]), the following visual patterns are forbidden:

- Decorative em-dashes (—) used systematically in titles or headings (e.g. "Notre maison — depuis 2018")
- Floating or decorative animations: parallax bubbles, particles, animated lines, ambient glow
- Purple/blue gradients typical of AI mockups
- Glassmorphism, frosted glass, blur backdrop effects
- Ultra-rounded corners everywhere. Cap `border-radius` at 2–4px on most surfaces; pills only where functionally required (variant swatches)
- Heavy shadows or luminous glows
- Overcrowded sections (more than 3 content blocks per fold without breathing)
- Generic futuristic icons (Lucide/Heroicons defaults). Prefer custom line icons sized to context.
- Exaggerated SaaS-landing spacing (200px+ vertical padding between sections)
- Auto-playing or auto-rotating carousels
- Micro-animations on every element (fade-in on scroll, scale-on-hover everywhere)
- "Cinematic AI" backgrounds: radial halos, lens flares, atmospheric light, generative cosmic textures

**Why:** the user explicitly listed these on first design review (2026-05-27). The brand is a B2B trade house addressing professional buyers (starred chefs, palace pastry teams), not a lifestyle startup. The site must read as editorial and human, not as a templated Shopify premium store.

**How to apply:** before adding any visual effect, animation, gradient, shadow, or rounded corner, check this list. Default to: flat surfaces, square or near-square corners (0–2px max), motion only when functional (menu open/close, cart drawer slide), restrained spacing (sections 60–100px desktop, 40–60px mobile), custom line icons, no decorative em-dashes in titles or copy.

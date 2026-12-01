# Itsyo-Brand

The app in this repo is "Veo Studio", a Vite + React 19 + TypeScript video generator built on Google's Veo (`@google/genai`). Tailwind is loaded from the CDN in `index.html`. Icons come from `lucide-react`.

- `App.tsx`: app shell and state
- `components/`: `PromptForm`, `VideoResult`, `LoadingIndicator`, `ApiKeyDialog`, `icons`
- `services/geminiService.ts`: Veo/Gemini API calls
- Run: `npm install`, then `npm run dev`. Build: `npm run build`. The app needs `GEMINI_API_KEY` in `.env.local`, and that file is never committed.

## The quality bar: The $10K Checklist

Every UI change in this repo must meet all eight points below. They're from the Metics Media field guide *The $10K Checklist*, which lists what separates a $10K website from a $200 one. Treat them as requirements. Before you call UI work done, check it against the list and say which points it meets and which it doesn't yet.

1. **Point of view, not a template.** Commit to one specific design direction (brutalist, editorial, dark-luxury, retro-modern, or another) and carry it through without hedging. Generic means failing.
   - Write the chosen direction down in `design-system/` (see the ui-ux-pro-max section below) and follow it. Don't let defaults creep back in.

2. **Typography that does work.** Pair a display face with a body face. **Neither one may be Inter or Roboto**, and avoid other default system stacks too. Use scale and weight to carry hierarchy. Headlines should look chosen, not defaulted.

3. **A restrained color system.** Use three to five colors, defined once as tokens (CSS variables or Tailwind theme values) and applied consistently. No rainbow palettes and no one-off hex values inside components. Premium comes from restraint, not decoration.

4. **Hierarchy that breathes.** Use whitespace, scale and contrast to make every screen's primary, secondary and tertiary elements obvious. No flat walls of content and no layouts where everything has equal weight.

5. **Imagery with intent.** No stock-photo defaults that everyone has seen. Use custom photography, generated assets that match the art direction, or curation tight enough that the images look commissioned. Never ship placeholder images.

6. **Motion that whispers.** Micro-interactions and scroll behavior should feel hand-crafted. Don't use generic fade-up-on-scroll animation (the AOS look). The test: a designer would nod, not roll their eyes.
   - Animate only `transform` and `opacity`. Use short, deliberate durations, and make exits faster than entrances.
   - Always respect `prefers-reduced-motion`.

7. **Mobile that's designed, not shrunk.** Make phone layout decisions on their own terms. A compressed desktop layout doesn't count. Build mobile-first.
   - Touch targets must be at least 44×44px. No horizontal scroll, and never disable zoom.
   - Check every change at about 375px wide as well as desktop width.

8. **The invisible expensive stuff.** It loads in under 2 seconds, has WCAG AA contrast (4.5:1 for body text), works fully from the keyboard with visible focus rings, uses semantic HTML landmarks and headings, and has real meta tags (title, description, Open Graph and a favicon).
   - Icon-only buttons need an `aria-label`. Form fields need visible labels.

## Design skills in this repo

These skills are in `.claude/skills/`. Use them for UI work:

- **frontend-design**: setting the design direction (points 1–4).
- **ui-ux-pro-max**: generating and saving a design system, plus UX, accessibility, motion and stack rules (points 2–4 and 6–8). For page or app-wide work, run its `--design-system` search first. Persist the result to `design-system/` with `--persist --output-dir <repo root>`, and read `design-system/*/MASTER.md` before building anything new. Before delivering, go through its pre-delivery checklist in `references/pro-rules.md`.
- **theme-factory**: turning a chosen direction into a theme quickly.
- **canvas-design** / **algorithmic-art**: making custom imagery and art instead of using stock images (point 5).
- **21st-ui**: finding production React/Tailwind components on 21st.dev. Its MCP server in `.mcp.json` needs network access to `21st.dev` and an `API_KEY_21ST` key. Any component pulled from it must be restyled to this repo's design system so it doesn't look like a catalog default.
- **brand-guidelines**: this one applies **Anthropic's** brand. Don't use it for Itsyo.

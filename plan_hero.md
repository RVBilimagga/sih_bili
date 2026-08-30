# NagarAI — Hero Landing Section Plan

Status: **planning only, no code written yet.** This document is the spec to review before I build anything.

**Revision 2** — re-applies `elayadesign/ai-design-skills` (`landing-page-design`) more fully. Confirmed the repo contains exactly one skill (`skills/landing-page-design/SKILL.md`, ~16.5KB) — the same one already summarized below, so this revision is about using more of what it says, not finding new material. Round 1 leaned on it for the visual system (Part B) but under-used Part A's page-structure and objection-handling rules. This round adds the pieces that were missing: real objection handling as its own section, bookend CTAs (top and bottom), a heavier above-the-fold proof signal made *live* instead of static, and a fluid nav with real destinations instead of one lone button.

## 0. What exists today (baseline)

- `/` currently renders `AuthPage.jsx` directly — there is no marketing/landing moment at all. A first-time visitor lands straight on a login form.
- `AuthPage.jsx` already has a decent animated split layout (dark brand panel with floating blurred blobs on the left, tabbed login/signup on the right), built with Framer Motion, Lucide icons, and the current design tokens.
- Design system is locked in `theme.css`: Archivo (display) + IBM Plex Sans (body) + IBM Plex Mono (data), brand green `--color-brand-*` scale, violet `--color-accent-*` as the "predictive/AI" signature color, custom easing vars `--ease-out` / `--ease-in-out`, global `prefers-reduced-motion` handling already wired.
- A 15-scheme live color-switcher already exists (`SchemeContext` + `SchemeSwitcher`), applying CSS custom properties at runtime. Anything the hero builds must read from these same CSS variables (`bg-background`, `text-foreground`, `bg-brand-500`, etc.) — never hardcoded hex — so it repaints correctly when the user swaps schemes.
- Icon system is Lucide-only (emoji fully removed in the last pass). The hero must not introduce emoji or a second icon set.
- Stack confirmed: React 19, Framer Motion 13, Tailwind v4, react-router-dom 7, no image/screenshot assets in the repo — the hero visual has to be built from code (SVG/CSS/Motion), not a product screenshot.
- Checked the server routes: every existing stats endpoint (`GET /api/stats/dashboard`, etc.) is behind `protect` (auth required). There is **no public, unauthenticated endpoint** today. This matters for §6 below — a "live" proof stat is a real but small backend addition, not something already available.

## 1. Reference skills being applied

- **`landing-page-design`** (`elayadesign/ai-design-skills`) — both halves this time:
  - **Part A** (strategy/structure): one primary action, full page structure through objection handling and a final CTA, benefit-first copy, specific non-round numbers.
  - **Part B** (visual system): spacing/type-scale discipline, hero heading treatment, motion choreography (custom cubic-béziers, scroll-triggered reveals via `whileInView`/`IntersectionObserver`, never a raw scroll listener), content-realism rules (no Lorem Ipsum, no AI clichés, no fake round numbers), and the mandatory tagline-reveal section.
  - Deliberately overridden where it conflicts with this project's *already-decided, user-approved* system — the skill's own precedence rule says explicit prior user decisions win: keep **Archivo/IBM Plex Sans** (not Geist/Manrope), keep **Lucide** (not Phosphor/Solar), keep the **existing brand-green/accent-violet palette + the 15-scheme switcher**, and adapt the B5 gradient-heading rule to brand hues instead of literal black/white/gray (see §4).
- **`apple-design`** — interruptibility, response-on-press, momentum/rubber-banding, translucent materials, reduced-motion fallbacks.
- **`emil-design-eng`** — animation decision framework (should this even animate? what easing? how fast?), custom cubic-béziers over default easings, spring config, blur-to-mask transitions, spring-based mouse-tracking for decorative motion.
- **`animation-vocabulary` / `find-animation-opportunities` / `improve-animations`** — used during build/review passes to catalog and refine each motion moment once implemented.

## 2. UX flow decision (unchanged from round 1)

**New route split:**

| Route | Renders | Who sees it |
|---|---|---|
| `/` | New `LandingPage.jsx` (hero + supporting sections) | Anyone, logged out |
| `/login` | Existing `AuthPage.jsx` (unchanged internals, minor visual tie-in) | Anyone, logged out |
| `/student`, `/collector`, `/admin`, `/command` | Unchanged | Authenticated, role-gated |

Routing changes in `App.jsx`:
- `/` → if authenticated, redirect to `/{role}` (same as today); if not, render `LandingPage`.
- `/login` → if authenticated, redirect to `/{role}`; if not, render `AuthPage`.
- `ProtectedRoute`'s unauthenticated fallback changes from `/` to `/login`.

**Why a separate route instead of one long scrolling page with the form at the bottom:** the product is a utility app, not a SaaS with a slow-considered buyer. Repeat visitors want the fastest path to the login form. Hero page sells it once; a persistent CTA jumps straight to `/login`.

**Transition between them:** a plain, fast route-level fade/slide (reuse the existing `TabTransition` cross-fade pattern, ~220ms, `--ease-out`) — not a heavy shared-element morph, per `emil-design-eng`'s frequency rule (an action taken often should animate less, not more).

## 3. Page outline (`LandingPage.jsx`) — expanded per skill Part A2/A4

Layout type: **A, "classic hero plus sections"** (the product is understandable from the hero visual — no need for long-form story or a comparison page). Full structure now follows the skill's above-the-fold / mid-page / bottom-of-page shape instead of stopping short:

**Above the fold**
1. **Floating nav** — logo mark, anchor links ("How it works", "FAQ"), "Sign in" pill CTA, theme toggle. Condenses (shrinks padding, adds a translucent background) once the page scrolls past the hero, per B7's fluid-island pattern — now it has real destinations, not just one static button.
2. **Hero** — headline, subheadline, primary CTA ("Sign in to NagarAI" → `/login`), a **live proof-stat row** (upgraded from a plain caption — see §6), and the animated bin-grid visual (§5).

**Mid page (the argument)**
3. **Tagline reveal** (mandatory, B11) — one big statement, words brightening into full contrast as they scroll into view.
4. **How it works** — three steps (Report/Detect → Predict → Resolve/Reward), matching the actual product loop.
5. **Role strip** — three cards (Citizen / Collector / Admin), each a benefit statement feeding the same CTA.

**Bottom (objection handling — new in this revision)**
6. **FAQ** — 6 real questions addressing actual first-time-user hesitations (§7), not a footnote link. Accordion-style, one open at a time.
7. **Final CTA** — a second, full-width CTA block, same offer and same visual weight as the hero's, per A2 item 12 ("identical to the top"). This is the page's second and last chance to convert someone who scrolled the whole way without acting.
8. **Footer** — wordmark, one-line tagline, sign-in text link. No fake legal/social links (content-realism rule: no dead links) — if a real privacy or terms page doesn't exist yet, the footer says so honestly rather than linking to `#`.

## 4. Copy (real draft, not placeholder)

**Headline:** "Waste, predicted before it piles up."
**Subheadline:** "NagarAI scores every bin and block for overflow risk, dispatches collectors before complaints happen, and rewards citizens for keeping their campus clean."
**Primary CTA:** "Sign in to NagarAI"

**Heading treatment (adapted B5):** the skill mandates a left-to-right gradient on hero heading text — literally white→gray on dark, black→gray on light. Doing that literally would fight the product's actual color identity (brand green + accent violet already carry meaning throughout the app). Adapted version: gradient the heading from `var(--foreground)` into `var(--color-brand-500)` (light mode) / from `var(--foreground)` into `var(--color-brand-400)` (dark mode) using `background-clip: text` — same visual device the skill wants (depth and focus on the headline, gradients used only on text, never on backgrounds), but tied to the palette so it still repaints correctly if the color scheme is swapped.

**Tagline reveal section:** "Most cities react to overflow after residents complain. NagarAI closes the loop before it opens — predicting pressure block by block, so a truck is already on the way."

**How it works:**
1. **Report or detect** — a citizen flags a bin, or an IoT sensor crosses a fill threshold.
2. **Predict and prioritize** — the XGBoost engine scores overflow risk per bin and ranks collection priority.
3. **Resolve and reward** — the nearest collector is dispatched; the reporting citizen earns points toward the eco store.

**Role strip:**
- **Citizen** — "Report an issue, scan a bin, track it to resolution."
- **Collector** — "See your block's priority queue, not a random list."
- **Admin** — "Watch prediction accuracy and staffing load in one command center."

**Final CTA block:** headline repeats the offer plainly — "Ready to see your block's risk?" / subline "Sign in to check today's predictions." / same CTA button as the hero.

All numbers throughout should reflect the *actual* current seed-data counts (bins/blocks tracked) rather than hand-typed marketing figures — see §6 for making the headline proof number genuinely live.

## 5. Hero visual — "predictive bin grid," not a screenshot

No product screenshots exist in the repo, and pasting a static image would fight the "animation-rich" brief. Build a small, self-contained **live-looking SVG/Motion mockup**, mounted client-side only in the hero:

- A loose grid of 18–24 dots representing bins across "blocks," laid out in a soft arc/cluster (abstracted, not a literal map — no real geo data needed).
- Each dot's color animates on a slow independent loop through the real status scale already in the design system: `success` (green) → `signal` (amber) → `danger` (red), using the `--color-success-500` / `--color-signal-500` / `--color-danger-500` tokens so it repaints correctly under every color scheme.
- Every few seconds, one dot "spikes" to red, a thin animated dashed line draws from a "collector" icon toward it (Framer Motion `pathLength` animation), then the dot eases back to green.
- **New — a small hover interaction (desktop only):** hovering a dot pauses its loop and shows a small tooltip with a plausible status line, e.g. "Block C · 71% full · collector en route" — turning what was a purely decorative animation into something a curious visitor can actually poke at, which is the difference between "looks like a demo" and "feels like a real product." Values are drawn from a small static believable pool (not invented on the fly per hover) so they stay consistent across renders.
- **New — cursor-follow spotlight:** a soft `radial-gradient` layer (low opacity, brand-hued) whose center tracks the pointer via a spring-smoothed value (`useSpring` on mouse position, per `emil-design-eng`'s decorative-mouse-tracking pattern — spring, not 1:1 binding, so it trails naturally instead of feeling robotic). Sits behind the bin-grid card, above the blob layer. Disabled on touch devices and under `prefers-reduced-motion`.
- The whole cluster sits inside a glass card (`backdrop-filter: blur()`, translucent surface per `apple-design` §12) that gently tilts toward the cursor (a few degrees max, spring-based, disabled on touch/reduced-motion).
- Behind it: 2–3 large soft blurred blobs in brand/accent colors, slow independent scale/opacity loops (reuse and extend the pattern already in `AuthPage.jsx`'s brand panel).

## 6. Live proof stats — the above-the-fold proof signal, made real

Round 1 planned a static caption line ("Live across 154 monitored bins..."). Skill rule A4 says be specific with real numbers; rule B8 says no round fake numbers. The strongest way to satisfy both, and the single highest-leverage upgrade in this revision: **make the number actually live.**

- **New backend addition (small, scoped):** one new unauthenticated route, e.g. `GET /api/public/stats`, returning only safe aggregate counts — total bins tracked, blocks covered, complaints resolved to date. No per-user data, no auth required, no write access. This is a few lines in a new `publicRoutes.js` + a lightweight controller method reusing existing model counts.
- `LandingPage` fetches it once on mount and feeds the numbers into `AnimatedCounter` (already planned in round 1), which counts up from 0 on first view (`whileInView`, once).
- **Fallback if a public endpoint is out of scope for this pass:** ship the static, hand-verified numbers from round 1 (pulled from the real seed data at build time, not invented), and note in code with a comment that it should be swapped for the live endpoint later. The plan below assumes the live version but the component is written so the fallback is a one-line prop swap, not a rewrite.
- Presentation upgrade: instead of one caption sentence, three small stat chips side by side under the CTA (e.g. "154 bins" / "5 blocks" / "1,208 complaints resolved"), each with its own count-up, each reading from the palette tokens like everything else.

## 7. FAQ — real objection handling (new section)

Per A4 ("treat objections as a section, not a footnote") and A8 (avoid "no clear next step"), six questions a first-time visitor plausibly has, drafted from what the app actually does (cross-check against real behavior before shipping — flagged where a claim needs verification):

1. **Do I need to install anything?** No — it runs in the browser, on any device connected to the campus network.
2. **Is my complaint tied to my name, or anonymous?** *(Verify against actual behavior before shipping — the student flow currently ties complaints to the logged-in profile; if anonymity is ever offered, the FAQ answer must say so accurately, not aspirationally.)*
3. **How accurate are the predictions?** Answer references the live accuracy figure if the ML service exposes one (check `mlServiceClient`/`statsRoutes` for an existing accuracy metric before writing this answer as a hard number — otherwise phrase qualitatively: "scored continuously against real collection outcomes").
4. **What do reward points get me?** Redeemable in the Eco Store for real items — ties directly to the existing store/points system already built.
5. **Who creates collector accounts?** Admins only — citizens self-register, collectors are provisioned by an admin (this one is already confirmed true, straight from `AuthPage.jsx`'s existing copy).
6. **Does this work on a collector's phone in the field?** Yes — collector portal is responsive and built mobile-first for on-the-ground use.

Presentation: simple accordion, one panel open at a time, height-animated with a spring or a `grid-template-rows: 0fr → 1fr` transition (avoids animating `height: auto` directly, which Motion can't tween natively without measurement tricks).

## 8. Motion spec

| Element | Trigger | Motion | Duration / easing |
|---|---|---|---|
| Nav | mount | fade + slight drop-in | 300ms, `--ease-out` |
| Nav | scroll past hero | condense: padding/height shrink, translucent bg fades in | 250ms, `--ease-out` |
| Hero headline | mount | staggered word/line reveal, blur→sharp + translate-y, gradient-clip text | 600–800ms, `--ease-out`, ~40ms stagger per line |
| Hero subheadline + CTA | mount, after headline | fade + translate-y-4 | 400ms, `--ease-out`, ~150ms delay |
| Proof-stat chips | mount, after CTA | fade + translate-y, numbers count up once in view | 500ms fade / ~900ms count, `--ease-out` |
| Primary CTA button (hero + final) | hover | scale 1.02, shadow lift | 160ms, `--ease-out` |
| Primary CTA button | press | scale 0.97 | 100ms (instant feel) |
| Hero visual card | mount | scale 0.96→1 + opacity, never from `scale(0)` | 500ms, `--ease-out`, slight delay after text |
| Hero visual card | pointer move (desktop only) | spring tilt (`rotateX`/`rotateY`, max ~6deg) | spring, damping ~1.0, response ~0.4 |
| Cursor spotlight | pointer move (desktop only) | spring-smoothed radial-gradient position | spring, moderate stiffness/damping (trailing feel) |
| Bin dots | continuous | color-cycle loop, independent per-dot delay | 6–10s loop, `ease-in-out`, freezes to "healthy" green under reduced-motion |
| Bin dot | hover (desktop only) | pause loop, tooltip fade+scale in | 150ms, `--ease-out` |
| Collector dispatch line | continuous, staggered | `pathLength` 0→1 draw, then fade | 900ms draw + 400ms fade, `--ease-in-out` |
| Background blobs | continuous | scale/opacity breathing | 8s loop, `easeInOut`, staggered delays |
| Tagline words | scroll into view | muted (~30% opacity) → full color, per word, reading order | `whileInView`-driven, never a raw scroll listener |
| How-it-works cards | scroll into view | translate-y-16 + blur-md + opacity-0 → resolved | 700–800ms, `--ease-out`, staggered ~100ms per card |
| Role strip cards | hover | lift (translate-y -2px) + border color shift to brand | 200ms, `--ease-out` |
| FAQ item | click | grid-rows 0fr→1fr expand, chevron rotate 180deg | 250ms, `--ease-in-out` |
| Final CTA section | scroll into view | fade + translate-y, same treatment as hero entrance for symmetry | 600ms, `--ease-out` |
| Route change `/` ↔ `/login` | navigation | cross-fade, reuse `TabTransition` pattern | 220ms, `--ease-out` |

Everything animates only `transform`, `opacity`, and (sparingly) `filter: blur()` — never layout properties. All scroll-triggered reveals use Framer Motion's `whileInView` (IntersectionObserver-backed), never `window.addEventListener('scroll')`.

## 9. SEO / AEO (new — per skill A7)

- `/` is evergreen and should be indexed: real `<title>` ("NagarAI — Predictive Municipal Sanitation Intelligence"), meta description matching the subheadline, `og:image`/`og:title`/`og:description` for share previews, favicon (check whether one already exists in `client/public`; add a branded one if not).
- `/login` should be `noindex` — it's a utility page, not a search-intent landing target.
- FAQ section content doubles as AEO material — written in plain question/answer form already (§7), and marked up with `FAQPage` JSON-LD structured data since the content already exists in that shape — effectively free once the section is built.

## 10. Componentization / file plan

New frontend files:
- `client/src/pages/LandingPage.jsx` — page shell, composes the sections below.
- `client/src/components/landing/LandingNav.jsx` — floating island nav, anchor links, scroll-condense, "Sign in" CTA.
- `client/src/components/landing/HeroSection.jsx` — headline, subheadline, CTA, proof-stat chips, cursor spotlight layer.
- `client/src/components/landing/HeroBinGrid.jsx` — animated SVG bin-grid/collector-dispatch visual + hover tooltip (§5).
- `client/src/components/landing/TaglineReveal.jsx` — per-word scroll-brighten section (reusable).
- `client/src/components/landing/HowItWorks.jsx`
- `client/src/components/landing/RoleStrip.jsx`
- `client/src/components/landing/FaqSection.jsx` — new, accordion per §7.
- `client/src/components/landing/FinalCta.jsx` — new, bookend CTA per §3 item 7.
- `client/src/components/landing/LandingFooter.jsx`
- `client/src/components/ui/AnimatedCounter.jsx` — count-up used by the proof-stat chips.
- `client/src/services/publicStats.js` — small API client for `GET /api/public/stats` (with the static-fallback values as the default export if the fetch fails, so the section never renders blank).

New/edited backend files (only if the live-stats upgrade is approved — see §6 fallback):
- `nagarai/server/routes/publicRoutes.js` — new, unauthenticated route.
- `nagarai/server/controllers/publicController.js` — new, reuses existing bin/complaint model counts, returns only aggregate numbers.
- `nagarai/server/server.js` — mount the new router.

Edits:
- `client/src/App.jsx` — add `/` → `LandingPage`, `/login` → `AuthPage`, update `ProtectedRoute` redirect target to `/login`.
- `client/src/pages/AuthPage.jsx` — small tie-in only: add a "← Back to NagarAI" link/logo at the top that routes to `/`. No structural rework.

No new frontend dependencies needed — Framer Motion, Tailwind, and Lucide already cover everything above.

## 11. Responsiveness & accessibility

- Mobile (`<768px`): hero visual stacks below the text; pointer-tilt and cursor-spotlight are skipped entirely (no hover concept on touch); nav anchor links collapse behind a simple menu if they don't fit, "Sign in" stays visible; tagline reveal and FAQ still work since they're not hover-dependent.
- `prefers-reduced-motion: reduce` (already globally enforced in `theme.css`): bin-grid dots settle on "healthy" green instead of looping, background blobs stop breathing, spotlight/tilt are disabled, entrance animations collapse to instant per the existing global rule. The two spring/`requestAnimationFrame`-driven bits (tilt, spotlight, dispatch-line loop) are explicitly gated in JS since a CSS transition-duration override can't reach them on its own.
- Color: every visual element reads CSS variables, so it repaints correctly across all 15 experimental color schemes and both light/dark modes without any hero-specific theme code.
- FAQ accordion and nav anchor links are real keyboard-operable controls (button semantics, visible focus rings) — not click-only `div`s, per the skill's "every interactive element ships hover/active/focus" rule.

## 12. Decisions made now vs. left open

Decided (sensible defaults, not blocking on these):
- Landing lives at `/`, login moves to `/login`, cross-fade (not shared-element morph) between them.
- Hero visual is a code-built animated bin-grid, not a screenshot or stock illustration.
- Keep existing fonts/icons/palette system exactly as already built; adapt the skill's gradient-heading rule to brand hues rather than skipping it.
- Full page structure now includes FAQ and a bookend final CTA, matching the skill's objection-handling and A2 structure rather than a hero-only page.

Left open for you to confirm before or during build:
- **Live stats endpoint (§6):** worth a small backend addition, or ship with the static (but real, seed-data-accurate) numbers from round 1 and revisit later? Default plan assumes live if approved, with a one-line fallback if not.
- **FAQ answers (§7):** two items are marked "verify before shipping" (complaint anonymity, prediction-accuracy claim) — need a factual check against actual behavior/an actual computed metric before the copy goes live, so the page never states something the product doesn't do.
- Whether `AuthPage` gets any deeper visual refresh to match the new hero energy, or stays exactly as-is with just the back-link added (default: leave it alone).

## 13. Build order (once approved)

1. `LandingNav` + route wiring (`/`, `/login`, redirect fix) — gets the skeleton navigable first.
2. `HeroSection` text + CTA + proof-stat chips (static numbers first) — copy and layout locked early.
3. `HeroBinGrid` — the signature animated piece, including hover tooltip, built and tuned in isolation.
4. Cursor spotlight + tilt layered onto the hero (small, additive once the base hero is solid).
5. `TaglineReveal`.
6. `HowItWorks` + `RoleStrip`.
7. `FaqSection` + `FinalCta` + `LandingFooter`.
8. If approved: `publicRoutes.js`/`publicController.js` on the backend, then swap `HeroSection`'s stat chips from static to the live `publicStats.js` fetch.
9. SEO pass: title/meta/OG/favicon on `/`, `noindex` on `/login`, FAQPage JSON-LD.
10. Full-page pass: stagger timing, reduced-motion audit, mobile pass, color-scheme repaint check across a few of the 15 schemes.

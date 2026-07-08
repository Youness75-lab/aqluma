# AQLUMA - Design System

The single source of truth for every visual and motion decision. When a new
component is built or an old one touched, it follows these rules or changes
them here first. Tokens live in `tailwind.config.ts` + `app/globals.css`;
this document is the contract for how they are used.

Register: **brand** - a dark, cinematic, editorial landing. The design IS the
product. Quiet confidence, French micro-typography, one warm light source.

## Color

- **Surface ladder** (darkest → light): `void` #080A0C (canvas) → `obsidian`
  #0B0E11 (chrome: header, modal cards) → `ink` #0F1417 (lifted panels, footer).
  Never invent a fourth near-black.
- **Light surfaces**: `cream` #F7F4EF (type, light slabs) · `paper` #F4F0E7
  (family deck cards) · `studioWall` #ECE7DD.
- **Accents**: `gold` #E8B23A is THE highlight - focal words, kickers, marks,
  the journey orb, focus rings. `clay` #C9612E is the warm counter-accent, and
  the accent ON CREAM (gold fails contrast there). `terracotta`, `brass`,
  `museumWall`, `screen` are world-scoped, used only inside their world.
- **Alpha text tiers on void**: full cream (statements) · `/[0.9]`–`/[0.92]`
  (body that must be read) · `/55`–`/60` (supporting copy) · `/45`–`/[0.5]`
  (microcopy) · `/35` (numbers, ghost labels). Pick the nearest tier; don't
  invent `/63`.
- Raw hex is allowed only inside SVG art, canvas/video treatments, and the
  macOS mimicry components. Everything else uses tokens or `--*-rgb` channels.

## Typography

- **GFS Didot 400** (`font-didot`) - display only, ≥ ~28px, always with
  negative tracking `-0.015em`…`-0.03em` (bigger = tighter) and leading
  1.0–1.2. Never for UI or body.
- **Satoshi** (`font-satoshi`) - everything else. Weights shipped: 400/500/700
  (600 resolves to 700). Body leading `relaxed`; bold + tight tracking for UI
  labels and questions.
- **Caveat** (`font-hand`) - ONLY the pinned paper note.
- **Section titles**: the `.section-title` utility (didot,
  clamp(2.5rem→4.25rem), leading 1.04, tracking −0.022em, balanced). One size
  for every section heading; no per-section clamps.
- **Kickers/eyebrows**: the `<Kicker>` component (Satoshi 700, 0.9rem, tight,
  gold). Sentence case. NEVER wide-tracked caps. Size may be nudged via
  className for full-viewport beats (NarrativeRoom uses 1.05rem); weight,
  tracking and colour stay canon.
- **Numbered labels** (FAQ, gestes, team cards): Satoshi 500–700, 12–13px,
  `tabular-nums tracking-tight`, gold `/70` or muted cream.
- **French copy** always renders through `fr()` (guillemets, thin no-break
  spaces, typographic apostrophes). Never on class names or URLs.
- Body measure ≤ ~52–65ch (`max-w-[46ch]`…`[64ch]`); statements get `text-balance`,
  paragraphs `text-pretty`.

## Grid & containers

- **`.shell`** - the page grid: `max-w-[1600px] px-6 md:px-10`. All normally-
  scrolling sections and the header sit on it, so the left spine at any width
  is one line.
- **Pinned theatres** (La Méthode, FamilyCards) share a centred
  `max-w-[1280px] px-6 md:px-10` stage - one stage width for all pinned
  compositions.
- **Two-column editorial split**: `lg:grid-cols-[0.82fr_1fr] lg:gap-16` with
  the heading column `lg:sticky lg:top-28` (about pages, FAQ uses 0.6/1.4 for
  its list). Reuse these ratios; don't mint new ones without reason.
- Full-bleed is reserved for cinematic media (hero, worlds ribbon, CtaCard's
  slab which floats inside `px-2.5 md:px-4`).

## Spacing rhythm

- **Section padding**: the `.section-y` utility (`py-28 md:py-36`) is the one
  shared rung for every normally-scrolling section - use it, don't re-type the
  literal (the whole site's cadence is tuned from that one rule, the same way
  `.section-title` owns heading size). Exceptions stay explicit: `md:py-40` for
  the closing FAQ, `pt-40 md:pt-48` on the first section to clear the fixed
  header, pinned sections `h-screen` (no padding), static fallbacks `py-24 md:py-32`.
- **Within a section**: kicker → title `mt-6` · title → lede `mt-6`–`mt-8` ·
  lede → body `mt-10`+ · CTA clusters `mt-12`–`mt-14`. Vary deliberately for
  pacing; never below `mt-4` between distinct voices.
- Narrative beats breathe: `min-h-[88vh]` per beat. Emptiness between beats is
  pacing, not waste.

## Hairlines & dividers

Exactly three weights of cream hairline on dark:

- `border-cream/[0.06]` - section seams (`border-t` at section level).
- `border-cream/[0.09]` - interior structure: accordion rows, card borders,
  footer dividers, the scrolled header.
- `border-cream/15` - outlines of controls sitting ON media (play buttons).

On light surfaces the equivalent is `border-black/[0.06]` (paper cards) or
`border-void/25` (buttons on cream). No side-stripe accent borders, ever -
set-apart pulls use a short rule ABOVE (`h-px w-14 bg-clay/70`).

## Radius

From `tailwind.config.ts`, by role - not by taste:

- `rounded-card` 1.25rem - media/image cards (worlds, role cards).
- `rounded-panel` 1.75rem - raised content panels.
- `rounded-slab` 2rem / `slab-lg` 2.75rem - full-width invitation bays,
  negation cards.
- `rounded-frame` 1.6rem / `frame-lg` 2.25rem - concentric inner frames
  (always inset from a slab).
- `rounded-2xl` - the paper deck cards. `rounded-full` - pills, orbs, dots.
- Tiny radii (`[2px]`–`[8px]`) exist only inside macOS/device mimicry.

## Shadow language

One family: soft, long-throw, pure-black, heavily negative spread -
`0 Ypx Bpx -Spx rgba(0,0,0,A)` where B ≈ 2–2.5×Y, S ≈ 0.4–1×Y, A 0.55–0.9.
Bigger surface → longer throw (cards `0_40px_90px_-40px`, slabs
`0_60px_140px_-60px`, header `0_14px_40px_-18px`). No coloured shadows except
the gold glow (below). Nothing tighter than -18px spread; no 2px "elevation"
shadows anywhere.

## Blur & glow

- **Motion blur** pairs with dissolves only: 14px (hero copy), ~10px (card
  hand-offs), 7px (word reveals). Blur never decorates a resting state.
- **Backdrop blur** exists in exactly one place: the loupe's glass. No frosted
  cards.
- **Glow is gold, radial, and rare**: the journey orb
  (`0 0 10px 2px gold/0.3` + radial core), its halo (radial gold/0.12,
  screen blend), the panorama hint pulse. Never glow text or buttons.

## Buttons

- **Primary pill** = `CtaButton` (or the same recipe inline): rounded-full,
  Satoshi 600/700 tight, arrow SVG (stroke 1.4–1.6, round caps) that slides
  `translate-x-[3px]` on hover, `-translate-y-[1px]` lift, and the circular
  `.cta-wipe` inversion growing from the pointer-entry point. Variants:
  `light` (cream on dark) / `dark` (void on cream). Sizes sm/md/lg/xl only.
- **Secondary** (on cream): same geometry, `border-void/25` outline, same wipe.
- Labels: sentence case, no trailing period, always through `fr()`.
- Focus: `focus-visible:ring-2` in the pill's own contrast colour; the global
  gold outline is the safety net elsewhere.

## Cards

- Dark content card: `border-cream/[0.09] bg-cream/[0.02]` (+ panel radius).
- Accent card: solid `bg-cream` with `text-void`, shadow per the formula, no
  border.
- Paper deck card: `bg-paper rounded-2xl border-black/[0.06]` + breathing
  animation.
- Media card: image full-bleed inside `rounded-card`/`rounded-slab` +
  hairline + long shadow, scrim gradient for legibility, caption INSIDE the
  frame reading up from the lower edge.
- Cards never nest.

## Icons

- Inline stroke SVGs, `strokeWidth` 1.4–1.6, `strokeLinecap/join: round`,
  `currentColor`, sized 13–16px in buttons. Outlined, never filled.
- FontAwesome is allowed for social brand glyphs only.
- Icons never sit above headings as decoration.

## Labels & captions

- Gallery/world captions: Satoshi label + didot title glued to the media
  (inside its frame or anchored to the wall), never a detached caption row.
- Status dot (footer): 6px gold dot + Satoshi microcopy.
- Alt text: meaningful French for content images; `alt=""` only when a visible
  caption already describes the image or the art is decorative.

## Hover states

- Colour-only hovers (links): `duration-200`, muted cream → full cream (or →
  gold for icon tiles).
- Composite hovers (buttons, cards): `duration-300 ease-editorial` - lift
  `-translate-y-[1px]` (buttons) / `-2px` (logo), arrow slide, wipe fill.
- Media cards: tilt-to-straighten `duration-500 ease-editorial`.
- Every interactive element keeps a visible `:focus-visible` state; the global
  gold outline (globals.css) is the floor.

## Motion timing

- **Easing**: `ease-editorial` = cubic-bezier(0.16,1,0.3,1) for EVERYTHING
  transition-based (the only exception: `power2/power3` inside GSAP scrubs,
  and `power2.in` for dissolves-out). No bounce, no elastic, no springs.
- **Duration scale**: 200ms colour hovers · 300ms composite hovers · 400–500ms
  chrome/modals/lightbox · 700–900ms entrances (`Reveal` = 0.9s) · 1.4s
  cinematic filter settles · scroll-scrubbed timelines own everything longer.
- **Scroll choreography**: scrub-tied (never time-tied) via ScrollTrigger;
  damped followers use lerp K≈0.22; pins clean up with `ctx.revert()`; both
  pinned and static subtrees stay mounted, toggling `display` only.
- **Reduced motion**: every choreography has a static branch; globals.css
  neutralises transitions; `useReducedMotion` gates JS. Non-negotiable.

## Voice & copy

- French, sentence case, no em dashes, no wide-tracked caps.
- Two conversion doors, each with a FIXED label ↔ action pairing (never mix):
  WhatsApp keyword ADO is always «Recevoir le programme» (`CTA_LABEL` +
  `waLink()`); the cal.com booking is always «Réserver un appel gratuit[ de
  15 minutes]» (`data-cal-link`). One door per surface; CtaCard's two-door
  close is the sanctioned exception.
- Marks (`<Mark>`/`<Marked>`): a **recurring accent, not default styling**. The
  pen shows up across the page - it is part of the signature - but **at most one
  mark per line**, never stacked and never on every noun. The auto-dictionary
  `<Marked>` is kept but **trimmed** (~4-6 focal words per section, not a word on
  every clause); reach first for a **display (didot) statement or heading**, then
  a few keeps through the body. Prefer `underline`; `strike` (always `clay`) for a
  genuine negation, `highlight` for a warm affirmation; `circle`/`dashed`/`bracket`
  are the exceptional accents (keep circles to a handful per page). Rule of thumb:
  a reader should feel the pen recur, not feel annotated at.

## Forms (reserved)

No form fields ship on the live pages today (ContactModal is channel tiles;
the programme form is parked in ProgramModal). When a field ships: obsidian
card, cream/[0.09] hairline input borders, gold focus ring, Satoshi labels
above the field, validation on submit, errors in clay.

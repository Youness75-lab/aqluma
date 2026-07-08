# FABLE working brief: responsiveness and section refinement

A cold-start brief for the Fable model to work on the AQLUMA landing page. Read
sections 0 to 3 fully before touching anything. Then pick tasks from section 5
(responsiveness) or section 6 (other sections). This file is the source of truth
for the CURRENT live site. The older `HANDOFF-responsiveness.md` describes a
previous architecture (ProgramHighlights, WorldGallery, BriefingHero, most now
parked) and is historical only.

---

## 0. How to work here (read first)

- **Polish, not rebuild.** AQLUMA has a strong cinematic signature. Make surgical
  edits. Do not restructure sections or introduce new patterns unless asked.
- **Verify with `tsc` + the dev server, not a prod build.** Run `npx tsc --noEmit`
  after every change. NEVER run `next build` while `next dev` is running on :3000,
  it corrupts the shared `.next` and can wedge the dev server.
- **Leave visual judgement to the user.** For any layout or mobile change, describe
  what changed and ask the user to eyeball it at the target width. Do not claim a
  visual result you have not seen.
- **Copy law: NO em dashes anywhere.** Use commas, colons, semicolons, periods, or
  parentheses. This applies to visible copy AND to this kind of doc. All French
  copy is rendered through `fr()` (see below).
- Work in small, reviewable batches. State clearly what you changed and how you
  verified it.

---

## 1. Project snapshot

- **What it is:** AQLUMA, a French cinematic editorial landing page. The program
  teaches adolescents to think and judge clearly in the age of AI. It is NOT a
  coding course, NOT prompt engineering, NOT a homework service. Audience: Moroccan
  parents and their teens. Copy is French (with a darija sensibility).
- **Stack:** Next.js App Router, React, TypeScript, TailwindCSS, GSAP +
  ScrollTrigger, Lenis smooth scroll, self-hosted fonts via `next/font/local`.
- **Where things live:**
  - `app/page.tsx`: the section order (the whole journey).
  - `app/layout.tsx`: global effect layers (Grid, Ambient, PointerGlow, Grain,
    Loupe, WhatsAppFab, ContactModal) and page metadata.
  - `app/globals.css`: channel vars, `.shell`, `.section-title`, `.kicker`, the
    loupe/ambient/grain styles, and the reduced-motion block.
  - `tailwind.config.ts`: the design tokens (colors, radius scale, easing).
  - `components/*`: one file per section plus shared primitives.
  - `lib/typo.ts`: the `fr()` French micro-typography helper.

---

## 2. Non-negotiable conventions

- **`fr()` for all French copy** (`lib/typo.ts`): it converts straight quotes to
  guillemets and inserts thin no-break spaces before `; : ! ?` and inside `« »`.
  Wrap every human-readable French string in `fr(...)`. Never apply it to class
  names, URLs, or code.
- **`.section-title` for every section heading** (one shared Didot recipe). Do not
  reinvent per-section clamps.
- **Use design tokens, never re-type literals.** Colors come from
  `tailwind.config.ts` or the `--*-rgb` channel vars, not hex strings.
- **Type roles:** GFS Didot is display only (roughly 28px and up). Satoshi is body,
  UI, nav, labels. Caveat is the handwriting note only.
- **Weight over size for emphasis.** Satoshi 400/700 hierarchy, bold keyword lifts.
  No wide letter-spaced uppercase kickers (that reads as AI slop, it was removed on
  purpose site wide). Kickers are sentence case and tight.
- **No cross-section bleed.** Each beat gets its own `<section>`, a border divider,
  and its own padding. Elements must not spill into the neighbouring section.
- **Size supporting visuals to fill the negative space** beside the copy.
- **CTAs are large.** Use `CtaButton` with `size="xl"` for conversion buttons.
- **Cinematic on desktop, intentional static on mobile.** Keep BOTH branches
  mounted via pure CSS classes (`lg:` plus `motion-reduce:`), never a runtime JS
  media-query flip of the rendered tree (see the crash rule in section 3).
- **Reduced-motion parity.** Every scroll effect needs a settled static fallback.
  `lib/useReducedMotion` gates the JS; `globals.css` neutralises transitions under
  `prefers-reduced-motion`.

---

## 3. Critical gotcha: GSAP pin x React removeChild crash

`ScrollTrigger { pin: true }` wraps a React-owned node in a pin-spacer and moves it
in the DOM. If a component ALSO swaps its rendered structure on a client
media-query or reduced-motion flag AFTER mounting, React reconciles the new tree
against the GSAP-moved DOM and throws `NotFoundError: removeChild`. Result: a blank
"Application error" page in production (dev silently recovers, so it is easy to
miss).

**Rules:**
1. Resolve the viewport in an isomorphic layout effect and DEFAULT to the branch
   that avoids a post-pin structure flip (default desktop-pinned to `true`, or keep
   both branches always mounted and toggle with CSS only).
2. Prefer the pure-CSS branch pattern (`lg:hidden` / `hidden lg:block` plus
   `motion-reduce:` variants) with both subtrees in the DOM. `CadreStack` already
   does this correctly, copy its shape.
3. When you touch any pinned or sticky section, grep the browser console for
   `removeChild` at a phone width before declaring it done.

---

## 4. Live section map (order in `app/page.tsx`)

Treatment marked "verify" means confirm on a real device before editing. Files are
in `components/`.

| # | Section | File | Desktop | Mobile today | Motion |
|---|---------|------|---------|--------------|--------|
| 0 | Intro reveal | `IntroReveal.tsx` | black wake + aperture, once per load | same, fluid | one-shot |
| 1 | Header / nav | `Header.tsx` | full nav + CTA | verify: collapses to a sheet below `md` | none |
| 2 | Journey thread | `JourneyThread.tsx` | fixed gold mark flies between anchors | verify hidden/tamed | scroll |
| 3 | Hero (the door) | `ActDoor.tsx` | one DOM, scrubbed opening, no width branch | fluid (clamp) | scrub |
| 4 | Le constat -> la voie | `NarrativeRoom.tsx` | scrollytelling beats; a sticky clause hand-off | fluid grids; verify the clause region + `CopyPasteLoop` (xl+ only) | scroll |
| 5 | La methode | `LaMethode.tsx` | pinned six-gestes reveal | verify static fallback | pin |
| 6 | Les mondes | `Worlds.tsx` (+ `WorldPanel`, `WorldCarousel`, `worlds/*`) | tall world cards, tilt hover | verify; mobile refs exist (see 5) | scroll |
| 7 | Famille | `FamilyCards.tsx` | pinned scatter -> stack morph | `StaticGroup` static fallback; verify | scrub |
| 8 | Pourquoi | `PourquoiNest.tsx` | zig-zag arguments + engravings | fluid; verify image sizing | reveal |
| 9 | Ce qu'AQLUMA n'est pas | `CadreStack.tsx` | sticky card stack -> canvas frame video -> hand-off | pure-CSS static list + `MobileVideoCard` (safe branch) | sticky/scrub |
| 10 | CTA cohort | `CtaCard.tsx` | invitation card, `data-chapter-slab` | fluid | none |
| 11 | Chapter overlap | `ChapterOverlap.tsx` | pins `#cadre`, slides `#groupe` slab over it | verify on mobile | pin |
| 12 | FAQ | `FAQ.tsx` | sticky-left header + accordion (grid-template-rows) | fluid; verify sticky drops to normal flow | reveal |
| 13 | Contact close | `ContactClose.tsx` | closing footer + final CTA | fluid; verify tap targets | none |

Global layers (`app/layout.tsx`): `Grid`, `Ambient`, `PointerGlow` (fine-pointer
only), `Grain`, `Loupe` (replaces the cursor on opted-in sections), `WhatsAppFab`,
`ContactModal`. The user chose to keep all of these.

---

## 5. Workstream A: responsiveness

**Breakpoints (Tailwind defaults):** `sm` 640, `md` 768, `lg` 1024, `xl` 1280,
`2xl` 1536. The cinematic sections gate at `lg` (1024). The content shell is
`max-w-[1600px]` with `px-6 md:px-10` (`.shell`).

**Test at these widths:** 390 (phone), 768 (tablet / the `md` seam), 1024 (the
cinematic gate seam), 1440 (laptop). The gate widths are where things break.

**Mobile reference designs exist:** `public/responsive/briefing/{1,2,3}.jpeg`,
`public/responsive/musee/{1,2,3}.jpeg`, `public/responsive/studio/{1,2,3}.jpeg`.
Use these as the target for the Worlds section on mobile. There are more refs in
`assets/responsivness/`.

**Global checklist (run at every test width):**
- [ ] No horizontal overflow: `document.documentElement.scrollWidth ===
  clientWidth` at several scroll depths. (Retest with Google Translate OFF, it
  produces false overflow reports.)
- [ ] Tap targets are at least 44x44px (nav, CTAs, FAB, accordion rows, links).
- [ ] No clipped or overlapping text; headings wrap cleanly (no orphan words).
- [ ] Images and video fill their box without distortion (`object-cover`, right
  aspect).
- [ ] No cross-section bleed at narrow widths.
- [ ] Reduced-motion renders every section settled and readable (emulate it).
- [ ] No `removeChild` crash on any pinned/sticky section at phone width.

**Per-section responsiveness tasks (fill in status as you go):**
- [ ] `Header.tsx`: confirm the mobile sheet: opens, locks body scroll, closes on
  Escape / nav tap / CTA. 390 and 1280.
- [ ] `ActDoor.tsx`: hero legibility and the scrubbed door on a phone.
- [ ] `NarrativeRoom.tsx`: the sticky clause hand-off and the word-by-word "voie"
  reveal at phone width; confirm `CopyPasteLoop` stays hidden below xl.
- [ ] `LaMethode.tsx`: confirm a real static mobile fallback (no pin crash).
- [ ] `Worlds.tsx`: bring the three world cards to the mobile reference designs in
  `public/responsive/`. This is the biggest mobile-craft item.
- [ ] `FamilyCards.tsx`: confirm `StaticGroup` reads well on a phone.
- [ ] `PourquoiNest.tsx`: engraving/image sizing on narrow.
- [ ] `CadreStack.tsx`: the mobile branch (static list + `MobileVideoCard`) spacing
  and the looping `ourvideo-mobile.mp4`.
- [ ] `FAQ.tsx`: sticky-left header should drop to normal flow on mobile;
  accordion rows are comfortable tap targets.
- [ ] `ContactClose.tsx`: footer stacking and tap targets.

---

## 6. Workstream B: other sections / refinement

Seeded from the recent design review. Add to this list as priorities land.

- [ ] Mobile visual craft per section (intentional spacing, rhythm, image crops,
  not a de-motioned desktop). Overlaps Workstream A.
- [ ] Per-pull optical typography on the big Didot statements (widows, kerning),
  which only shows when rendered.
- [ ] Gold accent micro-tuning: make sure gold reads as one focal beat per section.
- [ ] `metadataBase` in `app/layout.tsx` has a TODO: set the real production domain
  so OG/Twitter image URLs resolve (currently `https://aqluma.com`).
- [ ] (add more here)

---

## 7. Recent state (so nothing surprises you)

Everything below is in the working tree, UNCOMMITTED.

- **CadreStack finale is a CANVAS FRAME SEQUENCE, not a seeking video.** Frames live
  in `public/video/ourvideo-frames/frame-0001.webp ...` (110 x 1600x900). This
  fixed scroll lag. Mobile uses the light `public/video/ourvideo-mobile.mp4`. Full
  detail is in agent memory `cadre-video-cinematic-transition`. Do not reintroduce a
  `video.currentTime` scrub.
- **Heading-fade fix in `CadreStack`:** the section title now clears fast and early
  so it never sits over the legible video frame. Tunable via the `HEAD_FADE` knob at
  the top of the file.
- **Statistics section removed** (`ConstatStats` deleted, references cleaned from
  `NarrativeRoom`).
- **Em dashes removed from copy** (`FAQ`, `FamilyCards`).
- **Accessibility + typography polish:** a global `:focus-visible` safety net,
  `text-wrap: pretty`, and hanging punctuation were added in `globals.css`; a
  failing-contrast eyebrow in `ActDoor` was lifted to `cream/55`.

---

## 8. How to verify

```bash
# Typecheck after every change (fast, safe, does not touch .next):
npx tsc --noEmit

# Run the dev server (do NOT run `next build` while this is up):
npm run dev            # http://localhost:3000
```

- **Responsive:** use the browser device toolbar at 390 / 768 / 1024 / 1440. Check
  the overflow and tap-target items from section 5.
- **Reduced motion:** emulate `prefers-reduced-motion: reduce` to confirm the static
  fallbacks render everything settled (this is also how pinned sections are checked
  without fighting the scroll).
- **Crash check:** at phone width, watch the console for `removeChild`. A blank
  "Application error" page is the GSAP-pin crash from section 3.
- **Headless note:** the `.mp4` support videos render BLACK in headless Chrome, so
  those sections must be eyeballed in a real browser. DOM measurement still works
  headlessly.

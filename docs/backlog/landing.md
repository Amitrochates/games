# Landing page — direction and GSAP brief

Priority is scoped to this file. `LP-01` being P0 means "do it before other landing work",
not "the cafe is losing money" — that's what the backend P0s mean. Don't merge the lists.

## Where the landing page is today

`src/app/page.tsx` imports nine components and renders one (`<Hero/>`). `AuroraBackground`,
`ResendBackground`, `BackgroundGradientAnimation`, `Spotlight`, `StaticNavbar`, `Navbar`,
`HeroText` and `Demo` are all imported and unused — several of them are heavy client
components pulled into the bundle for nothing.

`Hero` renders `SplineScene`, which streams a remotely-hosted scene from
`prod.spline.design` through `@splinetool/runtime`. It is by a wide margin the heaviest
thing on the page.

`gsap@3.12.5` is installed and used in exactly one place: a `repeat: -1` tween inside
`SplineScene.tsx:32`, called from a bare `setTimeout` with no `useEffect` and no cleanup.
It leaks on unmount and runs forever. Alongside it, `framer-motion` does the actual page
animation. Two animation libraries, one of them a leak, neither doing much.

`src/components/ui/Temp.txt` is a scratch file of PearAI marketing markup. Delete it.

## Licensing — settled, and it matters

GSAP has been **free for commercial use since 3.13**, under the Standard "No Charge" GSAP
License effective 2025-04-30, following the Webflow acquisition. That includes everything
that used to sit behind Club GreenSock: **SplitText, MorphSVG, DrawSVG, ScrollSmoother,
Inertia, MotionPath, Observer, Flip**.

This is what makes the brief below viable at zero cost. Latest is 3.15.0; this repo is on
3.12.5 with no `@gsap/react`, so the first ticket is simply catching up.

---

## The direction: COLD START

One idea, carried the whole way down: **scroll position is the cabinet's boot clock.**

The visitor doesn't scroll *through* a page describing an arcade — they scroll a machine
into life. Section by section: power reaches the board, the system checks itself, the
floor lights up, a screen is selected, the cable connects, the high scores load, a coin
drops, and the machine asks whether to continue. Scrolling back down powers it down again,
because everything is scrubbed rather than triggered.

That constraint is what keeps a maximalist GSAP build from turning into a showreel of
unrelated tricks. Every effect has to answer "where in the boot sequence is this?"

### Palette

Commit to what the console already uses rather than inventing a second identity.

| Token | Value | Role |
| --- | --- | --- |
| Cabinet Black | `#000000` | Ground. Already the app's background. |
| Coin Red | `#FF0000` → `#8B0000` | Primary. The existing card glow and CTA gradient. |
| Phosphor Amber | `#FFB000` | Numerals, counters, scores. CRT amber, used *only* for numbers. |
| Trace Cyan | `#00E5FF` | Connected / powered states. Appears only after S4. |

Amber for digits and cyan for "connected" gives the page two signals that mean something
consistently, which is what stops eight animated sections reading as noise.

### The eight sections

| | Section | Scroll does | Primary tool |
| --- | --- | --- | --- |
| S0 | COLD START | Black. A single power-LED ember brightens; CRT scanline sweep resolves the wordmark from noise | SplitText, custom scanline |
| S1 | SYSTEM CHECK | POST-style diagnostic lines type out and self-tick — `SCREENS: 12 OK`, `RATES: LOADED` | SplitText, ScrollTrigger scrub |
| S2 | THE FLOOR | Isometric floor plan draws itself in; screens illuminate in sequence | DrawSVG, stagger |
| S3 | SELECT YOUR SCREEN | Horizontal pinned carousel of screen types; the selected card morphs into the console's ActivityCard | Flip, pinned ScrollTrigger |
| S4 | THE CABLE | A cable draws from the cabinet to the controller along a path; on connection everything shifts cyan | MotionPath, DrawSVG |
| S5 | HIGH SCORES | Counters roll up — hours played, sessions run, screens live | ScrollTrigger + counter tween |
| S6 | COIN SLOT | A coin drops on scrub and lands on the CTA; the CTA is the slot | MotionPath, Inertia |
| S7 | CONTINUE? | A `10…9…8` countdown that pauses at 3 and waits. The CTA is "INSERT COIN" | SplitText, scrub |

S3 is the one that earns its place: **Flip morphing the selected card into the real
ActivityCard** is the moment the landing page stops being decoration and starts showing the
product. If only one ambitious section gets built, build that one.

---

## Tickets

| ID | Title | Prio | Effort |
| --- | --- | --- | --- |
| LP-01 | Upgrade GSAP, add `@gsap/react`, register plugins once | P0 | S |
| LP-02 | Delete Spline; replace with a scrubbable frame sequence | P0 | M |
| LP-03 | Remove the unused imports from `page.tsx` | P0 | S |
| LP-04 | ScrollSmoother shell and the section scaffold | P0 | M |
| LP-05 | S0 COLD START | P1 | M |
| LP-06 | S1 SYSTEM CHECK | P1 | M |
| LP-07 | S2 THE FLOOR | P1 | L |
| LP-08 | S3 SELECT YOUR SCREEN — the Flip morph | P1 | L |
| LP-09 | S4 THE CABLE | P2 | M |
| LP-10 | S5 HIGH SCORES | P2 | S |
| LP-11 | S6 COIN SLOT | P2 | M |
| LP-12 | S7 CONTINUE? | P2 | M |
| LP-13 | Reduced-motion and mobile fallbacks | P0 | M |
| LP-14 | Performance budget and verification | P0 | M |

---

### LP-01 — Upgrade GSAP, add `@gsap/react`, register plugins once

- **Problem**: On 3.12.5, so all the plugins that went free in 3.13 are unavailable. No
  `@gsap/react`, so animations aren't tied to React's lifecycle — which is exactly why
  `SplineScene.tsx:32` leaks.
- **Goal**: Current GSAP, correct React integration, plugins registered in one place.
- **Approach**:

  ```bash
  npm i gsap@latest @gsap/react
  ```

  ```ts
  // src/lib/gsap.ts
  'use client'
  import { gsap } from 'gsap'
  import { useGSAP } from '@gsap/react'
  import { ScrollTrigger } from 'gsap/ScrollTrigger'
  import { ScrollSmoother } from 'gsap/ScrollSmoother'
  import { SplitText } from 'gsap/SplitText'
  import { Flip } from 'gsap/Flip'
  import { DrawSVGPlugin } from 'gsap/DrawSVGPlugin'
  import { MotionPathPlugin } from 'gsap/MotionPathPlugin'

  gsap.registerPlugin(useGSAP, ScrollTrigger, ScrollSmoother, SplitText, Flip,
                      DrawSVGPlugin, MotionPathPlugin)

  export { gsap, useGSAP, ScrollTrigger, ScrollSmoother, SplitText, Flip }
  ```

  Every animation from here on goes inside `useGSAP`, which reverts on unmount:

  ```ts
  useGSAP(() => {
    gsap.to('.thing', { ... })
  }, { scope: containerRef })
  ```

  Any handler created inside that also needs `contextSafe()`.
- **Acceptance criteria**:
  - [ ] `gsap` is ≥ 3.13 and `@gsap/react` is installed.
  - [ ] Plugins are registered in exactly one module.
  - [ ] No `gsap.to` outside a `useGSAP` scope.
  - [ ] Navigating away from the landing page leaves no running tweens.

---

### LP-02 — Delete Spline; replace with a scrubbable frame sequence

- **Problem**: `SplineScene` streams a remote scene through `@splinetool/runtime` — the
  heaviest asset on the page by a large margin, on a landing page whose job is to load
  fast. It also can't participate in the scroll narrative: it's a self-contained canvas
  with its own render loop, so scroll position cannot drive it. And it currently animates
  via a leaking `repeat: -1` tween fired from a bare `setTimeout`.
- **Goal**: The hero object is scroll-driven, and the page is dramatically lighter.
- **Approach**: Don't lazy-load it — **delete it**. Pre-render a 60-frame turntable of the
  controller to WebP (roughly 400 KB total at landing-hero size) and scrub it on a canvas:

  ```ts
  const state = { frame: 0 }
  gsap.to(state, {
    frame: FRAMES - 1,
    snap: 'frame',
    ease: 'none',
    scrollTrigger: { trigger: heroRef.current, scrub: 0.5, start: 'top top', end: '+=100%' },
    onUpdate: () => drawFrame(state.frame),
  })
  ```

  Smaller, scroll-linked, no WebGL context, no runtime, works on low-end Android. The
  turntable is *better* for the narrative than the free-spinning Spline object, because the
  visitor turns it.

  Then remove `@splinetool/react-spline` and `@splinetool/runtime` from `package.json`, and
  delete `SplineScene.tsx` and `loader.tsx`.
- **Acceptance criteria**:
  - [ ] No `@splinetool` dependency remains.
  - [ ] The hero object rotates under scroll and holds position when scrolling stops.
  - [ ] Frames are preloaded before the sequence is scrollable.
  - [ ] Total sequence weight under 500 KB.

---

### LP-03 — Remove the unused imports from `page.tsx`

- **Problem**: Nine imports, one rendered. `AuroraBackground`,
  `BackgroundGradientAnimation`, `ResendBackground` and `Spotlight` are animated client
  components being pulled into the bundle and rendered nowhere.
- **Goal**: The page imports what it renders.
- **Approach**: Strip `page.tsx` to what's used. Then decide per orphaned component whether
  it's a candidate for the sections below or dead — `AuroraBackground` and `Spotlight` may
  be useful in S0/S2; `ResendBackground` and `Demo` almost certainly aren't. Delete what
  isn't. Delete `Temp.txt` regardless.
- **Acceptance criteria**:
  - [ ] Every import in `page.tsx` is rendered.
  - [ ] `Temp.txt` is gone.
  - [ ] Bundle size for `/` is recorded before and after.

---

### LP-04 — ScrollSmoother shell and the section scaffold

- **Problem**: There's no structure to hang eight scroll-linked sections on.
- **Goal**: A working smooth-scroll shell with all eight sections stubbed, so each can be
  built independently.
- **Approach**: ScrollSmoother needs the standard wrapper/content pair:

  ```tsx
  <div id="smooth-wrapper">
    <div id="smooth-content">
      {SECTIONS.map(s => <Section key={s.id} {...s} />)}
    </div>
  </div>
  ```

  ```ts
  useGSAP(() => {
    ScrollSmoother.create({ wrapper: '#smooth-wrapper', content: '#smooth-content',
                            smooth: 1.2, effects: true })
  })
  ```

  Two things to get right now rather than later: `ScrollTrigger.refresh()` after fonts and
  the frame sequence load, or every trigger position is wrong on first paint; and
  `ScrollTrigger.normalizeScroll(true)` for iOS address-bar behaviour.

  Give each section a fixed scroll length in `end: '+=100%'` terms so the total page
  height is predictable and the boot sequence has even pacing.
- **Acceptance criteria**:
  - [ ] All eight sections stub out and scroll smoothly.
  - [ ] Triggers stay correct after a resize and after font load.
  - [ ] Smooth scrolling is disabled under `prefers-reduced-motion`.

---

### LP-05 to LP-12 — the sections

Each follows the same shape: a pinned `ScrollTrigger` with `scrub`, its animation built in
a `useGSAP` scope, and its own `end` distance. Build them in order — S0 and S3 carry the
concept, the rest are elaboration.

- **LP-05 · S0 COLD START** — Start fully black. A power-LED ember brightens on scrub, then
  a scanline sweeps down and resolves the wordmark out of noise. `SplitText` by character
  with a randomised `from` offset, `stagger: { amount: 0.6, from: 'random' }`. This is the
  first thing anyone sees; it should feel like a CRT finding sync, not like a fade-in.

- **LP-06 · S1 SYSTEM CHECK** — Diagnostic lines type on scrub and tick themselves off:
  `SCREENS: 12 OK`, `RATES: LOADED`, `TILL: READY`. `SplitText` with `type: 'chars'` and a
  `steps()` ease so it reads as a terminal rather than a fade. Real numbers from the actual
  cafe make this land; invented ones make it a mockup.

- **LP-07 · S2 THE FLOOR** — An isometric floor plan draws itself with `DrawSVG`
  (`drawSVG: '0%' → '100%'`), then screens illuminate in a stagger. Heaviest section to
  produce because it needs a real SVG floor plan drawn first.

- **LP-08 · S3 SELECT YOUR SCREEN** — Pinned horizontal carousel of screen types. On
  selection, `Flip.fit()` morphs the selected card into the actual console `ActivityCard`
  component — same markup, real countdown, real menu. **This is the centrepiece.** Capture
  state with `Flip.getState()` before the DOM change, animate after. Budget the most time
  here.

- **LP-09 · S4 THE CABLE** — A cable draws from cabinet to controller along a bezier
  (`DrawSVG` for the line, `MotionPath` for the connector head). On connect, the palette
  shifts from red to Trace Cyan across the section — the one moment the page changes colour
  identity, so it should be unmissable.

- **LP-10 · S5 HIGH SCORES** — Counters roll up on scrub in Phosphor Amber, monospace,
  tabular figures so digits don't jitter. Cheapest section here; do it when you want a win.

- **LP-11 · S6 COIN SLOT** — A coin falls along a `MotionPath` on scrub and lands in the
  CTA, which is drawn as a slot. Give the coin a slight `Inertia` overshoot on landing so it
  settles rather than stops.

- **LP-12 · S7 CONTINUE?** — `10…9…8…` counting down on scrub, pausing at `3` and holding.
  The CTA reads INSERT COIN. Arcade convention doing the work of a call to action.

---

### LP-13 — Reduced-motion and mobile fallbacks

- **Problem**: A scrub-linked, pinned, eight-section page is hostile on a low-end phone and
  genuinely unusable for anyone with vestibular sensitivity. Every existing animation in the
  repo — the `animate-[spin]` in `CTAButton`, the framer-motion in `Hero` — already ignores
  `prefers-reduced-motion`.
- **Goal**: The page works, and communicates the same thing, without motion.
- **Approach**: `gsap.matchMedia()` is the right tool — it handles setup and teardown per
  breakpoint and per media query:

  ```ts
  const mm = gsap.matchMedia()

  mm.add('(prefers-reduced-motion: no-preference) and (min-width: 768px)', () => { /* full */ })
  mm.add('(prefers-reduced-motion: no-preference) and (max-width: 767px)', () => { /* reduced set */ })
  mm.add('(prefers-reduced-motion: reduce)', () => { /* static, final states only */ })
  ```

  Reduced-motion should show each section's *end* state — the wordmark resolved, the floor
  plan drawn, the counters at final value. Not a blank page.

  On mobile, drop the pinning. Pinned horizontal sections and touch scrolling fight each
  other; S3 should become a normal swipeable carousel.
- **Acceptance criteria**:
  - [ ] With reduced-motion on, all content is present and readable with no scrub.
  - [ ] No pinned horizontal section on touch devices.
  - [ ] The page is fully navigable by keyboard.

---

### LP-14 — Performance budget and verification

- **Problem**: A maximalist GSAP page is exactly the kind of thing that ships at 4 MB and
  janks at 20fps, and the current page already carries an unused-component tax plus Spline.
- **Goal**: Stated budgets, verified, not hoped for.
- **Approach**: Set the budget before building, not after:

  | Metric | Budget |
  | --- | --- |
  | JS transferred (`/`) | < 300 KB gzipped |
  | Total page weight | < 1.5 MB |
  | LCP (mobile, throttled) | < 2.5 s |
  | Scroll frame rate, mid-range Android | ≥ 50 fps |

  What actually keeps it there: animate only `transform` and `opacity`; `will-change` on
  pinned sections and nowhere else; lazy-load each section's assets via `ScrollTrigger`
  callbacks so S5's assets aren't fetched at S0; and `gsap.ticker.lagSmoothing()` left at
  its default rather than disabled.

  Verify on a real mid-range Android over throttled network. Desktop Chrome on a dev
  machine will tell you nothing useful about this page.
- **Acceptance criteria**:
  - [ ] Budgets above are met and recorded.
  - [ ] No layout-triggering property is animated.
  - [ ] Verified on a physical mid-range device, not just DevTools throttling.

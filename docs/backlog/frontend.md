# Console backlog

The dashboard — what staff actually stand in front of. Priority is scoped to this file.

| ID | Title | Prio | Effort | Depends on |
| --- | --- | --- | --- | --- |
| FE-03 | Derive the countdown from server `endAt` | P0 | M | — |
| FE-41 | Disable the Bill button while billing is in flight | P0 | S | — |
| FE-11 | Stop resetting the timer when billing fails | P0 | S | — |
| FE-42 | Roll back optimistic add-time when `setTime` fails | P0 | S | — |
| FE-04 | Arm the alerts from session state, not `timerStarted` | P0 | M | FE-03 |
| FE-17 | One store per screen | P1 | M | FE-03 |
| FE-40 | Replace `alert()` with a real bill confirmation | P1 | M | — |
| FE-43 | Render controllers from a count | P1 | S | BE-11 |
| FE-24 | Urgency states on the card | P1 | M | FE-03 |
| FE-44 | Fix the invisible scrollbar | P2 | S | — |
| FE-45 | Ship the Array fonts or drop them from the config | P2 | S | — |
| FE-46 | Fix `<Link>` nested inside `<button>` | P2 | S | — |

---

### FE-03 — Derive the countdown from server `endAt`

- **Problem**: `Timer.tsx` fetches remaining seconds once on mount and then counts down
  purely in client state. Nothing re-syncs. A reload, a second tab, or a laptop that slept
  gives a different number than the database holds, and the number on screen is the one
  staff quote to the customer.

  Two compounding bugs in the same file: the interval effect depends on `time`, the state
  it sets (`Timer.tsx:44`), so it tears down and recreates the interval every single tick
  — which drifts, because each cycle costs slightly more than zero. And `initialTotalTime`
  is seeded from *remaining* seconds at mount (`:19`), so the progress bar reads 100% on a
  session that's already half over.
- **Goal**: The displayed time is a function of the server's `endAt`. The client renders
  it; it does not own it.
- **Approach**: Fetch `endAt` as an absolute timestamp rather than a remaining-seconds
  count, and derive on every tick:

  ```ts
  const remaining = Math.max(0, Math.floor((endAt.getTime() - Date.now()) / 1000))
  ```

  The interval then only forces a re-render — it never *holds* the value, so drift is
  impossible and a stale tab self-corrects. Depend on `endAt`, not on `time`:

  ```ts
  useEffect(() => {
    if (!endAt) return
    const i = setInterval(() => setNow(Date.now()), 1000)
    return () => clearInterval(i)
  }, [endAt])
  ```

  `fetchTime` should return `endAt` and `startAt` (`BE`-side change), and the progress bar
  should compute against `endAt - startAt`, which is the real denominator.

  Re-poll on window focus. A tab left open overnight should not need a manual reload.
- **Acceptance criteria**:
  - [ ] Two tabs on the same screen show the same remaining time.
  - [ ] A reload mid-session shows correct remaining time and correct progress.
  - [ ] The interval is created once per session, not once per second.
  - [ ] Sleeping the machine for 10 minutes and waking it shows the right time.

---

### FE-41 — Disable the Bill button while billing is in flight

- **Problem**: `ActivityCard.tsx:147` has no disabled state and no pending state. Two
  clicks fire two `generateBill` calls, which is exactly the race that bills a session
  twice.
- **Goal**: One click, one bill, with the button visibly doing something in between.
- **Approach**: A `isBilling` state, set before the await and cleared in a `finally`.
  Disable the button on it and change the label to something honest.

  ```tsx
  <button disabled={isBilling} className="... disabled:opacity-50 disabled:cursor-not-allowed">
    {isBilling ? 'Billing…' : 'Bill'}
  </button>
  ```

  This is the client half of `BE-02`. Do both — the button guard prevents the common case,
  the server guard prevents the actual race. Neither is sufficient alone.
- **Acceptance criteria**:
  - [ ] The button is disabled from click until response.
  - [ ] Rapid double-click produces exactly one request.
  - [ ] The disabled state is visually obvious, not just functionally present.

---

### FE-11 — Stop resetting the timer when billing fails

- **Problem**: `generateBillHandler` calls `resetTimer()` on all three paths — success,
  server-returned failure (`:38`), and thrown exception (`:42`). So a network blip clears
  the countdown on screen while the session is still very much active in the database. The
  staff member now has no idea how much time the customer has left, and the customer is
  still playing.
- **Goal**: The timer clears only when the session is genuinely closed.
- **Approach**: Move `resetTimer()` inside the success branch, and only there. On failure,
  keep the timer running and surface the error — a toast, not an `alert()`, and not a
  silent `console.log`.

  With `BE-02` landed there's a third case worth handling explicitly: `ALREADY_BILLED`
  should clear the timer and show the existing bill, because the session really is closed.
- **Acceptance criteria**:
  - [ ] A failed bill leaves the countdown running and unchanged.
  - [ ] The failure is visible on screen.
  - [ ] `ALREADY_BILLED` clears the timer and shows the existing total.

---

### FE-42 — Roll back optimistic add-time when `setTime` fails

- **Problem**: `Countdown.tsx:13` adds the time to local state *before* awaiting the
  server, and the catch at `:17` only does `console.log(e)`. If the call fails, the screen
  shows an hour that the database never recorded — and it will keep showing it until
  someone reloads.
- **Goal**: An optimistic update that fails is visibly undone.
- **Approach**: Keep the optimism — it's the right call for a counter UI where the staff
  member is standing in front of a customer. Just complete it:

  ```ts
  const handler = async (id: number, seconds: number) => {
    addTime(seconds)
    try {
      const res = await setTime(id, seconds)
      if (!res.success) throw new Error(res.error)
    } catch (e) {
      addTime(-seconds)                     // undo
      toast.error('Could not add time — try again')
    }
  }
  ```

  Once `FE-03` lands and time is derived from server `endAt`, this becomes a re-fetch
  rather than an arithmetic undo, which is more robust. Either is fine; doing nothing is
  not.
- **Acceptance criteria**:
  - [ ] A failed `setTime` returns the display to its prior value.
  - [ ] The failure is visible to the staff member.
  - [ ] No `console.log`-only error paths remain in the component.

---

### FE-04 — Arm the alerts from session state, not `timerStarted`

- **Problem**: The 10-minute warning and time-up alarm are gated on `timerStarted`, which
  is only ever set in `handleAddTime` (`ActivityCard.tsx:88`). So for any session that
  already existed when the page loaded — every session, after any reload — `timerStarted`
  is `false` and **no alert can fire at all**. Staff get no warning on precisely the
  sessions they didn't personally start in that browser tab.

  Two further bugs stacked on top. The two alerts share one `toastShownRef` latch, so the
  time-up check at `:67` is unreachable — the 10-minute alert has already set the latch
  and it's only cleared above 600 seconds. And the reset at `:77` fires only when
  `totalSeconds > 600`, so extending a session by 5 minutes never re-arms anything.

  Third: the checks are equality comparisons (`totalSeconds === 600`). A dropped tick, a
  backgrounded tab, or a browser throttling `setInterval` skips the exact value and the
  alert never fires.
- **Goal**: Alerts fire for any active session, once each, and re-arm when time is added.
- **Depends on**: FE-03 — this is much simpler once remaining time is derived rather than
  counted.
- **Approach**: Drop `timerStarted` entirely; an active session *is* the condition. Track
  each threshold separately, and cross a boundary rather than equal a value:

  ```ts
  const firedRef = useRef<Set<number>>(new Set())
  const THRESHOLDS = [600, 0]

  useEffect(() => {
    for (const t of THRESHOLDS) {
      if (remaining <= t && !firedRef.current.has(t)) {
        firedRef.current.add(t)
        notify(t)
      }
    }
  }, [remaining])

  // re-arm only thresholds now above the remaining time
  useEffect(() => {
    for (const t of [...firedRef.current]) if (remaining > t) firedRef.current.delete(t)
  }, [remaining])
  ```

  Also: `new Audio(...).play()` will be blocked by autoplay policy until the page has been
  interacted with. On a console that sits open all shift that's usually fine, but it fails
  silently on a fresh load, so the visual state from `FE-24` needs to carry the warning on
  its own.
- **Acceptance criteria**:
  - [ ] Reloading the page mid-session still produces the 10-minute warning.
  - [ ] Both the 10-minute and time-up alerts fire, in that order.
  - [ ] Adding 5 minutes to an expiring session re-arms the warning.
  - [ ] Alerts fire even if the tab was backgrounded across the threshold.

---

### FE-17 — One store per screen

- **Problem**: A screen's state is scattered across four components with no owner.
  `menuBill` and `controllerCount` live in `ActivityCard`, per-item counters live in each
  `Menuitem`, and they're resynchronised through a `freshstate` number passed down and
  written back up. `Menuitem`'s effect depends on `[freshstate, counter]` and writes
  `setMenuBill(0)` from inside every child — so with N menu items, a reset runs N times
  and the order of those writes is whatever React decides.
- **Goal**: One source of truth per screen, with the components rendering it.
- **Depends on**: FE-03.
- **Approach**: A reducer in `ActivityCard` holding `{ items, controllerCount, endAt,
  isBilling }`, passed down with dispatch. `freshstate` disappears — resetting is
  `dispatch({ type: 'BILLED' })` in one place.

  Once `BE-16` lands, items belong to the server anyway and the local state becomes a
  cache of it rather than the truth. Worth doing this refactor with that shape already in
  mind so it isn't done twice.
- **Acceptance criteria**:
  - [ ] `freshstate` is gone.
  - [ ] No child component writes parent totals.
  - [ ] Billing resets item counters exactly once.

---

### FE-40 — Replace `alert()` with a real bill confirmation

- **Problem**: The bill is delivered via `alert(\`Total amount: ${response.billAmount}\`)`
  (`ActivityCard.tsx:31`). It's a raw number with no currency symbol, no breakdown, and it
  blocks the entire browser. Failures use `alert()` too. There is nothing to hand the
  customer and nothing to check against the till.
- **Goal**: A bill the staff member can read to the customer with confidence.
- **Approach**: A modal showing the breakdown, not a number: screen and system type,
  session duration with start and end times, hourly rate, controller surcharge, itemised
  food, any adjustments, then the total in `₹0.00` format via the `BE-01` formatter.

  Two actions worth having on it: print, and close. Printing is what makes this replace
  the paper process rather than sit alongside it.

  `react-toastify` is already a dependency and already used for the time warnings — use it
  for errors here too rather than adding a second notification pattern.
- **Acceptance criteria**:
  - [ ] No `alert()` remains in `src/`.
  - [ ] The bill shows an itemised breakdown, not just a total.
  - [ ] All money renders as `₹` with two decimals.
  - [ ] The modal is dismissible by keyboard.

---

### FE-43 — Render controllers from a count

- **Problem**: `ActivityCard.tsx:119-122` hardcodes four `<IconGameController>`, each
  handed the same `controllerCount` and the same setter. Four sibling components sharing
  one number is not four controllers — every icon reflects the total, so what the staff
  member sees does not map to what they clicked. A screen that supports two controllers,
  or six, cannot be represented.
- **Goal**: Controller count is data, and the UI renders it.
- **Depends on**: BE-11 — `controllerCount` moves onto the session there.
- **Approach**: Put `maxControllers` on `Setup` (defaulting to 4), render
  `Array.from({ length: maxControllers })`, and have each icon own its index:

  ```tsx
  {Array.from({ length: setup.maxControllers }, (_, i) => (
    <IconGameController key={i} active={i < controllerCount}
      onClick={() => setControllerCount(i + 1 === controllerCount ? i : i + 1)} />
  ))}
  ```

  Clicking the last active one deselects it, which is the behaviour people expect from a
  row of toggles.
- **Acceptance criteria**:
  - [ ] Icon count comes from the setup, not a literal.
  - [ ] Each icon reflects its own state.
  - [ ] Controller count survives a reload.

---

### FE-24 — Urgency states on the card

- **Problem**: Every card looks identical whether the screen is idle, has two hours left,
  or ran out ten minutes ago. The only signal that a session is ending is a toast that
  disappears after 20 seconds — and per `FE-04`, often never fires. A staff member glancing
  at the wall of cards cannot tell which screen needs them.
- **Goal**: The state of the floor is readable from across the room.
- **Depends on**: FE-03.
- **Approach**: Four visual states driven off remaining time:

  | State | Condition | Treatment |
  | --- | --- | --- |
  | Idle | no active session | Dimmed, muted border, "Free" |
  | Running | > 10 min | Current red border |
  | Ending | ≤ 10 min | Amber border, pulsing time |
  | Expired | ≤ 0 | Solid red fill, "TIME UP" |

  The existing red glow is already the design language — this extends it rather than
  replacing it. The card border is the right carrier because it's the largest element and
  reads at distance.

  Keep the pulse slow (roughly 2s) and respect `prefers-reduced-motion`. A wall of fast
  pulsing cards is worse than no signal at all.

  This is also the fallback when audio is blocked, so it must be sufficient on its own.
- **Acceptance criteria**:
  - [ ] Four states are visually distinct at 3 metres.
  - [ ] Expired sessions remain visible until billed — they never silently reset.
  - [ ] Animation is disabled under `prefers-reduced-motion`.

---

### FE-44 — Fix the invisible scrollbar

- **Problem**: `globals.css:2-22` sets `::-webkit-scrollbar` to `1px` wide with a `#000`
  thumb on a `#000` track. The food menu is `h-36 overflow-y-auto` on a black card
  (`ActivityCard.tsx:139`), so the scrollbar is a black line on black. There is no
  indication the list scrolls, and menu items below the fold are effectively invisible.

  The rules also contradict each other — `*::-webkit-scrollbar` sets `20px`, the rule four
  lines later sets `1px`. And they sit between `@tailwind base` and `@tailwind components`,
  which is asking for trouble.
- **Goal**: Scrollable regions look scrollable.
- **Approach**: Delete the global scrollbar block and style the one place it matters —
  something like a `.scroll-dim` utility with a visible thumb (`#555` on `#000`), 8px wide,
  plus `scrollbar-width: thin; scrollbar-color:` for Firefox, which none of the current
  rules touch at all.

  A fade mask at the bottom of the menu list is worth adding too — it signals "more below"
  even before the user notices a scrollbar.
- **Acceptance criteria**:
  - [ ] The food menu scrollbar is visible against the black card.
  - [ ] Firefox shows a styled scrollbar.
  - [ ] The contradictory global rules are gone.

---

### FE-45 — Ship the Array fonts or drop them from the config

- **Problem**: `tailwind.config.ts:43-44` declares `arrayRegular` and `arrayBold`. No
  `.woff`, `.woff2`, `.ttf` or `.otf` exists anywhere in the repo. Every use has been
  silently falling back to `sans-serif` since the config was written — the declared
  typography has never once rendered.

  `Countdown.tsx` also references `font-Cormorant` and `font-manrope`, neither of which is
  defined in the Tailwind config at all.
- **Goal**: The fonts on screen are the fonts that were chosen.
- **Approach**: Decide first, because both answers are legitimate. If Array is the intended
  face, add the files under `src/app/fonts/`, load via `next/font/local` (which handles
  preload and `font-display` correctly), and wire the CSS variable into the Tailwind
  config. If it isn't, delete the two lines and the dead `font-Cormorant`/`font-manrope`
  classes.

  What's not acceptable is leaving it — right now the config asserts something false, and
  anyone reading it believes the design is shipping when it isn't.
- **Acceptance criteria**:
  - [ ] Every `font-*` class in `src/` resolves to a defined family.
  - [ ] If fonts are added, they're self-hosted and preloaded.
  - [ ] No font family is declared without a backing file.

---

### FE-46 — Fix `<Link>` nested inside `<button>`

- **Problem**: `CTAButton.tsx:6-12` renders a `<Link>` (an `<a>`) inside a `<button>`.
  That's invalid HTML — interactive elements cannot nest. Browsers recover from it
  inconsistently, and it's ambiguous to assistive technology, which sees two overlapping
  controls where there is one.
- **Goal**: One element, one role.
- **Approach**: It's a link that looks like a button, so make it a link. Move the classes
  onto the `Link` and drop the `<button>`:

  ```tsx
  <Link href={href} className="relative inline-flex h-12 overflow-hidden rounded-full p-[1px] ...">
    <span className="absolute inset-[-1000%] animate-[spin_2s_linear_infinite] ..." />
    <span className="inline-flex h-full w-full items-center justify-center ...">{children}</span>
  </Link>
  ```

  Note `{...props}` is destructured at `:4` and never spread onto anything — either apply
  it or remove it. And the spinning conic-gradient runs forever on the landing page; it
  should respect `prefers-reduced-motion`.
- **Acceptance criteria**:
  - [ ] No interactive element nests inside another.
  - [ ] The component is keyboard-focusable exactly once.
  - [ ] The spin animation stops under `prefers-reduced-motion`.

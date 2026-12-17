# Backend backlog

Priority is scoped to this file. `P0` here means the cafe is losing money or is exposed
today.

| ID | Title | Prio | Effort | Depends on |
| --- | --- | --- | --- | --- |
| BE-41 | Rotate the Postgres credential, purge `.env` from history | P0 | S | — |
| BE-42 | Authenticate `/dashboard` and the server actions | P0 | M | — |
| BE-23 | One Prisma client for the process | P0 | S | — |
| BE-45 | Mark the dashboard dynamic so `next build` stops prerendering it | P0 | S | — |
| BE-01 | Represent money as integer paise | P0 | M | — |
| BE-43 | Extend from `max(now, endAt)`, not `endAt` | P0 | S | — |
| BE-44 | One active session per screen, enforced by the database | P0 | S | — |
| BE-02 | Make `generateBill` atomic and idempotent | P0 | M | BE-44 |
| BE-16 | Reinstate line items as `SessionItem` | P0 | M | — |
| BE-11 | Compute the food bill server-side | P0 | M | BE-16, BE-30 |
| BE-30 | Discounts, comps and voids | P1 | M | BE-16 |
| BE-46 | Decide and implement: bill time played or time booked | P1 | S | BE-01 |
| BE-47 | Audit trail on every money-moving action | P1 | M | BE-42 |
| BE-48 | Delete the commented-out order code | P2 | S | BE-16 |

---

### BE-41 — Rotate the Postgres credential, purge `.env` from history

- **Problem**: A live `postgresql://` URL sits in `.env` in at least three commits of a
  repository that has been public since 2024. See
  [verified-defects.md](../verified-defects.md#6-live-database-credentials-are-in-public-git-history).
- **Goal**: The credential in history is dead, and the working credential has never been
  committed.
- **Approach**: Rotate first — everything else is cleanup and does not un-leak a string
  that has been public for months.

  1. Change the Postgres role's password. Update the deployment environment.
  2. Confirm the app works on the new credential.
  3. `git rm --cached .env` and confirm `.env` is in `.gitignore` (it is).
  4. `git filter-repo --path .env --invert-paths`, then force-push.
  5. Commit a `.env.example` with the key names and no values.
  6. Turn on GitHub secret scanning and push protection so step 4 never comes up again.

  If the repo does not need to be public, making it private is worth doing anyway — but
  it is not a substitute for rotation.
- **Acceptance criteria**:
  - [ ] The password present in history no longer authenticates.
  - [ ] `git log --all -- .env` returns nothing.
  - [ ] `.env.example` exists and lists `DATABASE_URL` with a placeholder.
  - [ ] Push protection is enabled on the repository.

---

### BE-42 — Authenticate `/dashboard` and the server actions

- **Problem**: `/dashboard` has no auth. Neither do the three server actions. `"use server"`
  functions are independently addressable POST endpoints — not private helpers — so
  `generateBill` is callable by anyone who can reach the host, with any arguments they
  like. Combined with `BE-11`, that means billing a session for ₹0.
- **Goal**: Only a signed-in staff member can view the console or move money.
- **Approach**: A session cookie and a `middleware.ts` matcher is enough for a
  single-location cafe; there's no need for a full identity provider here.

  ```ts
  // middleware.ts
  export const config = { matcher: ['/dashboard/:path*'] }
  ```

  Middleware protects the *page*, not the actions. Each action must check for itself:

  ```ts
  export const generateBill = async (...) => {
    const staff = await requireStaff()   // throws if no valid session cookie
    ...
  }
  ```

  Do not skip the per-action check on the grounds that the UI is already behind
  middleware. The action endpoint is reachable without ever loading the page.
- **Acceptance criteria**:
  - [ ] `GET /dashboard` unauthenticated redirects to a login page.
  - [ ] A direct POST to each server action unauthenticated is rejected.
  - [ ] The authenticated staff identity is available to `BE-47`.

---

### BE-23 — One Prisma client for the process

- **Problem**: `new PrismaClient()` is constructed on every call in `session.ts:7`, `:46`,
  `:86`, and again in `dashboard/page.tsx`. Each instance opens its own connection pool
  and none of them are disconnected. Under any real concurrency this exhausts Postgres
  connections.
- **Goal**: One client per process, reused, surviving dev hot-reload.
- **Approach**: The standard singleton.

  ```ts
  // src/lib/prisma.ts
  import { PrismaClient } from '@prisma/client'

  const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient }

  export const prisma = globalForPrisma.prisma ?? new PrismaClient()

  if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
  ```

  Then replace every `new PrismaClient()` with an import. There are four.
- **Acceptance criteria**:
  - [ ] `grep -rn "new PrismaClient" src/` returns only `src/lib/prisma.ts`.
  - [ ] Connection count in `pg_stat_activity` stays flat across repeated billing.

---

### BE-45 — Mark the dashboard dynamic so `next build` stops prerendering it

- **Problem**: `next build` fails with `Error occurred prerendering page "/dashboard"`
  because the page queries Prisma and carries no dynamic marker. The build needs a live
  database, which is wrong on its own, and a successful prerender would freeze the screen
  list at build time.
- **Goal**: The dashboard renders per-request and the build does not touch the database.
- **Approach**: One line at the top of `src/app/dashboard/page.tsx`:

  ```ts
  export const dynamic = 'force-dynamic'
  ```

  Give the default export a name while you're in there — `export default async function ()`
  is anonymous, which makes every stack trace through it useless.
- **Acceptance criteria**:
  - [ ] `next build` succeeds with `DATABASE_URL` pointing at nothing.
  - [ ] Build output marks `/dashboard` as dynamic (`ƒ`), not static (`○`).

---

### BE-01 — Represent money as integer paise

- **Problem**: `Menu.price` is `Float`, `Session.totalAmount` is `Int`, and the
  computation between them runs through JS floats. A ₹37.50 bill stores as `37` —
  verified. See
  [verified-defects.md](../verified-defects.md#1-money-is-silently-truncated).
- **Goal**: One canonical money unit that cannot lose a paisa, used everywhere.
- **Approach**: Integer paise. Not `Float`, and not `Decimal` either — Prisma's `Decimal`
  round-trips through `number` too easily in a codebase that does arithmetic in
  components, and one careless `Number(...)` puts you back where you started. An integer
  count of the smallest unit cannot be got wrong by accident.

  ```prisma
  model Menu {
    id          Int    @id @default(autoincrement())
    name        String
    pricePaise  Int
  }

  model Session {
    ...
    totalPaise  Int    @default(0)
  }

  model Price {
    ...
    baseRatePaise Int   // per hour
    addRatePaise  Int   // per extra controller per hour
  }
  ```

  Migration multiplies existing values by 100 and rounds. Rates are already whole rupees
  so they convert exactly; `Menu.price` is a float and needs `ROUND(price * 100)`.

  Add a formatting helper and use it at every render site:

  ```ts
  export const formatPaise = (p: number) =>
    `₹${(p / 100).toLocaleString('en-IN', { minimumFractionDigits: 2 })}`
  ```

  Rounding rule: compute the whole bill in paise with integer arithmetic, round once at
  the end, round half up. Never round intermediate line items.
- **Acceptance criteria**:
  - [ ] No `Float` remains in `schema.prisma`.
  - [ ] A 45-minute session at ₹50/hr stores `3750` and displays `₹37.50`.
  - [ ] No `.toFixed()` or `parseFloat` on a money value anywhere in `src/`.

---

### BE-43 — Extend from `max(now, endAt)`, not `endAt`

- **Problem**: `session.ts:16` extends from the stored `endAt` even when that moment has
  passed, so adding time to an expired-but-unbilled session moves the end time backwards.
  Verified: +30 min on a session that expired 40 min ago yields −10 min.
- **Goal**: Adding time always adds time.
- **Approach**:

  ```ts
  const base = new Date(Math.max(Date.now(), sessionExist.endAt.getTime()))
  const endAt = new Date(base.getTime() + seconds * 1000)
  ```

  There is a product question underneath this: should an expired session even be
  extendable, or should it be billed and a new one started? Extending is the friendlier
  default for a walk-up cafe — the customer says "another hour" two minutes after time
  ran out — so extend, but treat it as a decision, not an accident.

  Note the shadowed name at `:16`: the variable is called `startAt` but holds an end
  time. Rename it while fixing.
- **Acceptance criteria**:
  - [ ] Extending a live session adds to its remaining time.
  - [ ] Extending a session that expired 40 minutes ago leaves exactly the added duration.
  - [ ] Test covers both branches.

---

### BE-44 — One active session per screen, enforced by the database

- **Problem**: `setTime` branches on `findFirst({ active: true })` with nothing enforcing
  that invariant. Two concurrent "+1h" clicks produced two active sessions on one screen —
  verified.
- **Goal**: The database refuses to hold two active sessions for a screen, so the race
  cannot happen regardless of what application code does.
- **Approach**: A partial unique index. Prisma can't express this, so it goes in a manual
  migration:

  ```sql
  CREATE UNIQUE INDEX "session_one_active_per_setup"
    ON "Session" ("setupId")
    WHERE "active";
  ```

  Then the create path handles the conflict rather than assuming it won't happen — catch
  Prisma's `P2002` and re-read, treating it as "someone else just started this session".

  Clean up existing duplicates before adding the index or the migration will fail. That
  cleanup is a judgement call about real money, so surface the rows rather than
  auto-resolving them.
- **Acceptance criteria**:
  - [ ] The index exists in a checked-in migration.
  - [ ] Ten concurrent `setTime` calls on one idle screen produce exactly one session.
  - [ ] The losing caller gets a sensible result, not a raw Prisma error.

---

### BE-02 — Make `generateBill` atomic and idempotent

- **Problem**: Read-then-write with no transaction and no `active` guard on the update
  (`session.ts:73-76`). Billed twice in 5 of 5 concurrent trials.
- **Goal**: Billing a session twice is impossible, and the second attempt says so.
- **Depends on**: BE-44.
- **Approach**: Make the state transition itself the concurrency control. A guarded
  `updateMany` returns a count, and only the caller that sees `1` actually billed:

  ```ts
  const result = await prisma.$transaction(async (tx) => {
    const session = await tx.session.findFirst({
      where: { setupId, active: true },
      include: { setup: { include: { price: true } } },
    })
    if (!session) return { success: false, error: 'NO_ACTIVE_SESSION' } as const

    const totalPaise = computeTotalPaise(session, ...)

    const { count } = await tx.session.updateMany({
      where: { id: session.id, active: true },   // <- the guard
      data: { totalPaise, active: false, billedAt: new Date() },
    })
    if (count === 0) return { success: false, error: 'ALREADY_BILLED' } as const

    return { success: true, totalPaise } as const
  })
  ```

  `ALREADY_BILLED` is a normal outcome, not an exception — a staff member double-clicking
  should see the bill, not an error. Have the client fetch and display the existing bill
  in that case.
- **Acceptance criteria**:
  - [ ] Two concurrent `generateBill` calls: one bills, one returns `ALREADY_BILLED`.
  - [ ] Test asserts this across 5 consecutive runs, not one.
  - [ ] `totalPaise` after the race equals what a single call would have produced.

---

### BE-16 — Reinstate line items as `SessionItem`

- **Problem**: The `Order` model was written, then commented out
  (`schema.prisma:48-55`) and dropped by migration `20250108161754_undo_order_logic`.
  Ninety lines of dead `setOrder`/`fetchOrder` remain commented in `session.ts:112-199`.
  With no line items, what the customer ate exists only in React state on one browser tab
  and is gone the moment it's billed.
- **Goal**: Food ordered against a session is persisted, itemised, and survives a reload.
- **Approach**: Bring the model back under a clearer name, and — critically — snapshot the
  price at order time so re-pricing the menu never rewrites yesterday's bills:

  ```prisma
  model SessionItem {
    id         Int      @id @default(autoincrement())
    sessionId  Int
    menuId     Int
    qty        Int
    pricePaise Int      // snapshot at order time, NOT a join to Menu
    createdAt  DateTime @default(now())

    session    Session  @relation(fields: [sessionId], references: [id])
    menu       Menu     @relation(fields: [menuId], references: [id])

    @@unique([sessionId, menuId])
    @@index([sessionId])
  }
  ```

  Then an `upsertSessionItem(sessionId, menuId, qty)` action, and `qty: 0` deletes the row.

  The original was dropped rather than fixed. Worth understanding why before rebuilding —
  if it was dropped because ordering felt slow at the counter, that's a UI problem and
  rebuilding the model won't fix it.
- **Acceptance criteria**:
  - [ ] Items added to a session survive a page reload.
  - [ ] Changing a menu price does not change the total of an already-billed session.
  - [ ] The commented-out `Order` model and actions are deleted (`BE-48`).

---

### BE-11 — Compute the food bill server-side

- **Problem**: `generateBill(controllerCount, menuBill, id)` takes the food total as a
  client-supplied number and bills it verbatim. `controllerCount` too. Since server
  actions are public endpoints, anyone who can reach them bills any amount they choose —
  including zero, including negative.
- **Goal**: The server derives every rupee from its own data. The client sends intent, not
  amounts.
- **Depends on**: BE-16.
- **Ship with**: BE-30 — see below.
- **Approach**: Change the signature to `generateBill(setupId)` and derive everything:

  ```ts
  const items = await tx.sessionItem.findMany({ where: { sessionId: session.id } })
  const foodPaise = items.reduce((sum, i) => sum + i.pricePaise * i.qty, 0)

  const controllers = session.controllerCount   // persisted on the session, not passed in
  const ratePaise = price.baseRatePaise + Math.max(0, controllers - 1) * price.addRatePaise
  ```

  `controllerCount` needs to move onto the `Session` row as part of this — it's currently
  client state that exists nowhere else, which is also why it silently resets on reload.

  **The sequencing matters.** Today staff can adjust a bill by typing a different food
  total. It's the wrong mechanism, but it is the *only* mechanism they have for a
  goodwill discount or a comped drink. Removing it without shipping `BE-30` in the same
  release takes away a capability they use daily and will be experienced as the software
  getting worse. Ship them together.
- **Acceptance criteria**:
  - [ ] No money amount is a parameter of any server action.
  - [ ] A crafted POST cannot change the billed total.
  - [ ] `controllerCount` persists on the session and survives reload.
  - [ ] BE-30 ships in the same release.

---

### BE-30 — Discounts, comps and voids

- **Problem**: There is no first-class way to reduce a bill. Staff currently do it by
  editing the food total, which is invisible to any report and disappears once `BE-11`
  lands.
- **Goal**: Adjusting a bill is an explicit, recorded action with a reason attached.
- **Depends on**: BE-16.
- **Approach**: An adjustment row rather than a mutable field on the session — you want
  the original total *and* what happened to it:

  ```prisma
  model SessionAdjustment {
    id         Int      @id @default(autoincrement())
    sessionId  Int
    kind       String   // DISCOUNT | COMP | VOID
    amountPaise Int     // always negative
    reason     String
    staffId    String
    createdAt  DateTime @default(now())

    session    Session  @relation(fields: [sessionId], references: [id])
  }
  ```

  Final total is `totalPaise + sum(adjustments)`. A `VOID` zeroes the bill and keeps the
  row, so a voided session is still visible in the day's history rather than vanishing.

  `reason` should be required. An unexplained discount is indistinguishable from theft
  three weeks later.
- **Acceptance criteria**:
  - [ ] Staff can apply a discount, a comp, or a void with a reason.
  - [ ] The original total remains readable after adjustment.
  - [ ] Adjustments appear in the audit trail (`BE-47`).

---

### BE-46 — Decide and implement: bill time played or time booked

- **Problem**: `session.ts:70` bills `endAt - startAt` — the time *booked*. A customer who
  buys an hour and leaves after twenty minutes is billed for the hour, and a session left
  un-billed keeps accruing nothing extra because `endAt` is fixed.
- **Goal**: An explicit, deliberate billing basis rather than an incidental one.
- **Depends on**: BE-01.
- **Approach**: This is a business decision, not a technical one, and it should be made by
  whoever runs the floor. Two coherent answers:

  **Bill what was booked** (current behaviour). Prepaid, simple, defensible at the
  counter — "you bought an hour". Keep it, but make it explicit in the code and say so in
  the UI.

  **Bill what was played** — `min(now, endAt) - startAt`, rounded up to some granularity.
  Fairer, but it needs a stated rounding rule (to the next 15 minutes is usual) and a
  minimum charge, or a five-minute session bills for pennies.

  Whichever is chosen, put it behind one named function so the rule lives in exactly one
  place:

  ```ts
  export const billableSeconds = (session: Session, now: Date): number => { ... }
  ```
- **Acceptance criteria**:
  - [ ] The rule is documented in this file and implemented in one function.
  - [ ] Rounding granularity and minimum charge are explicit constants.
  - [ ] Tests cover: ended early, ran over, exactly on time.

---

### BE-47 — Audit trail on every money-moving action

- **Problem**: Nothing records who did what. No `createdAt`/`updatedAt` on any model, no
  staff identity, no record of a bill being generated. If the till is short at close,
  there is nothing to reconcile against.
- **Goal**: Every money-moving action is attributable to a person and a time.
- **Depends on**: BE-42.
- **Approach**: Add `createdAt`/`updatedAt` to every model first — it's nearly free and
  immediately useful. Then an append-only log:

  ```prisma
  model AuditEvent {
    id        Int      @id @default(autoincrement())
    kind      String   // SESSION_START | TIME_ADDED | BILL_GENERATED | ADJUSTMENT | ...
    sessionId Int?
    staffId   String
    payload   Json
    createdAt DateTime @default(now())

    @@index([createdAt])
    @@index([sessionId])
  }
  ```

  Write from inside the same transaction as the action, so a logged event and a real
  change can't diverge.

  A day-close report reading off this table is the thing that makes it valuable — the log
  alone is only useful if someone reads it.
- **Acceptance criteria**:
  - [ ] Every model has `createdAt` and `updatedAt`.
  - [ ] Bills, adjustments and time additions all write an `AuditEvent`.
  - [ ] A day-close view lists every session and every adjustment for a date.

---

### BE-48 — Delete the commented-out order code

- **Problem**: `session.ts:112-199` is 88 lines of commented-out `setOrder`/`fetchOrder`.
  `schema.prisma:48-55` holds a commented-out `Order` model, plus commented relation
  fields at `:34` and `:45`. It's all in git history already.
- **Goal**: The file contains only live code.
- **Depends on**: BE-16 — keep it as reference until the replacement is written.
- **Approach**: Delete it. Also worth clearing while you're there: `express` and `axios`
  are in `package.json` and imported nowhere, and `src/app/dashboard/[id].tsx` returns
  `"hi"` from a path the App Router doesn't route (it would need to be `[id]/page.tsx`).
- **Acceptance criteria**:
  - [ ] No commented-out blocks remain in `session.ts` or `schema.prisma`.
  - [ ] `express` and `axios` removed from `package.json`.
  - [ ] `src/app/dashboard/[id].tsx` deleted.

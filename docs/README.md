# Level Max — engineering docs

Working documentation for the gaming-zone session tracker. Everything here was written
against commit `7b2f25c` and re-verified against the tree before being committed.

## Contents

| Doc | What it is |
| --- | --- |
| [verified-defects.md](./verified-defects.md) | Six defects reproduced against a real Postgres, with the method and the observed output. Evidence, not opinion. |
| [backlog/backend.md](./backlog/backend.md) | Backend and data-model work items. |
| [backlog/frontend.md](./backlog/frontend.md) | Console (dashboard) work items. |
| [backlog/landing.md](./backlog/landing.md) | Landing page direction and GSAP brief. |

## How to read the backlog

Every ticket has **Problem / Goal / Approach / Acceptance criteria**, plus `Depends on`
and `Effort` where they matter.

**Priority is scoped within its track, not across tracks.** A landing-page P0 means "do
this before other landing work". A backend P0 means "the cafe can be robbed today".
Don't sort the three files into one list.

### About the ticket IDs

This is a reconstructed critical slice, not the full original set. The earlier pass
produced ~109 tickets across the three tracks; those files were lost before they were
committed anywhere durable. The IDs that carried over (`BE-01`, `BE-02`, `BE-11`,
`BE-16`, `BE-23`, `BE-30`, `FE-03`, `FE-04`, `FE-11`, `FE-17`, `FE-24`) mean the same
thing they did then. Tickets numbered `BE-41+` and `FE-40+` are written fresh here and
do not correspond to originals with those numbers.

What's deliberately not here is the long tail of P2/P3 polish. It was breadth rather
than leverage, and it's cheap to re-derive. Everything in these files is either
revenue-critical, security-critical, or a correctness bug with a customer-visible
symptom.

## The sequence

Do them in this order. The dependencies are real.

**Day 0 — before anything else**

1. `BE-41` Rotate the Postgres password. The old one is in public git history.
2. `BE-42` Auth in front of `/dashboard`. Right now anyone who can reach the box can bill ₹0.

**Day 1 — stop losing money**

3. `BE-23` Prisma singleton. Trivial, and everything else runs on top of it.
4. `BE-45` `force-dynamic` on the dashboard. Unblocks `next build`.
5. `BE-01` Money in integer paise. Migration; do it before more code depends on the columns.
6. `BE-43` Fix `setTime` extending from a stale `endAt`.
7. `BE-44` Partial unique index — one active session per screen.
8. `BE-02` Make `generateBill` atomic and idempotent.

**Day 2 — close the trust boundary**

9. `BE-16` Reinstate line items as `SessionItem`.
10. `BE-11` Compute the food bill server-side. **Ship with `BE-30`** or staff lose their only way to comp a bill.
11. `BE-30` Discounts, comps, voids.
12. `FE-03` Derive the countdown from server `endAt`.
13. `FE-11` / `FE-41` / `FE-42` The billing-flow correctness trio.

Everything after that is improvement rather than repair.

## State of the code today

`npx tsc --noEmit` exits clean. The migrations replay against a fresh Postgres without
error. Every defect below is a design or runtime defect — none of it is the type checker
being ignored.

# Verified defects

Six defects reproduced rather than inferred. Method: a throwaway Postgres 16 in Docker
on port 55433, this repo's own migrations applied with `prisma migrate deploy`, the real
action code exercised against it, container destroyed afterwards.

This file is evidence. The fixes live in [backlog/backend.md](./backlog/backend.md).

---

## 1. Money is silently truncated

**Where:** `prisma/schema.prisma:42` (`totalAmount Int`), `:33` (`Menu.price Float`),
`src/app/actions/session.ts:71`.

`generateBill` computes `totalAmount` as a JS float, then writes it to an `INTEGER`
column.

```ts
const totalAmount = durationInHours * (priceDetails.baseRate + (controllerCount ? controllerCount - 1 : 0) * priceDetails.addRate) + menuBill
```

**Observed:** a bill computing to `37.5` was accepted by the write and stored as `37`.
No error, no warning. The loss is silent, happens on every fractional bill, and always
favours the customer.

A 45-minute session at ₹50/hr is ₹37.50. That's not an edge case, that's the common case.

**Fixed by:** `BE-01`.

---

## 2. `setTime` extends from a stale `endAt`

**Where:** `src/app/actions/session.ts:16-17`.

```ts
const startAt = sessionExist.endAt          // the OLD end time, not now
const endAt = new Date(startAt.getTime() + seconds * 1000);
```

When a session is still running, extending from `endAt` is correct — that's what "add an
hour" means. When the session has already expired and nobody has billed it yet, it is
not: the new end time is computed from a moment in the past.

**Observed:** adding 30 minutes to a session that expired 40 minutes ago produced an
`endAt` **ten minutes before now**. The customer paid for half an hour and received
negative time. `fetchTime` clamps at `Math.max(0, ...)`, so the console shows `0` and the
staff member has no idea why.

**Fixed by:** `BE-43`.

---

## 3. The same session can be billed twice

**Where:** `src/app/actions/session.ts:48-76`.

`generateBill` reads the active session, computes, then writes — with no transaction and
no `active` guard on the update:

```ts
await prisma.session.update({
    where: { id: session.id },          // no `active: true` in the predicate
    data: { totalAmount, active: false }
});
```

**Observed:** with two calls whose reads both completed before either write, the session
was billed twice in **5 of 5 trials**. A double-click on the Bill button is enough, and
the button has no disabled state (`ActivityCard.tsx:147`).

The second bill overwrites the first, so the damage isn't just a duplicate — it's that
the stored `totalAmount` is whichever write landed last.

**Fixed by:** `BE-02`, and `FE-41` on the client side.

---

## 4. One screen can hold two active sessions

**Where:** `src/app/actions/session.ts:9-41`, `prisma/schema.prisma:37-46`.

`setTime` does a `findFirst({ active: true })` and branches on the result. There is no
unique constraint backing that branch.

**Observed:** two concurrent "+1h" clicks on the same screen both took the `else` branch
and created a session, leaving **two active sessions for one screen**. From then on every
`findFirst` is a coin flip about which one it finds, and billing closes one while the
other keeps running.

**Fixed by:** `BE-44` (partial unique index), reinforced by `BE-02`.

---

## 5. `/dashboard` is statically prerendered, so `next build` fails

**Where:** `src/app/dashboard/page.tsx` — an async server component that calls Prisma with
no `force-dynamic` and no `noStore()`.

Next tries to prerender it at build time, which means hitting the database during the
build.

**Observed:**

```
Error occurred prerendering page "/dashboard"
Export encountered errors on following paths:
	/dashboard/page: /dashboard
```

The build hard-fails without a reachable database. Worse, if it ever *does* succeed, the
screen list is frozen at build time.

**Fixed by:** `BE-45`.

---

## 6. Live database credentials are in public git history

The repository is public and has been since 2024. A real `postgresql://` connection
string appears in `.env` in at least three commits (`5ce6acd`, `a5592a8`, `0e386be`). It
is absent from the current tree, but removing a file from HEAD does nothing about the
objects still in history.

Credential *values* are deliberately not reproduced here.

Rotating the password is the remediation. Rewriting history afterwards is cleanup — it
does not un-leak anything already cloned or indexed.

**Fixed by:** `BE-41`.

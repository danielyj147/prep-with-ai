# REST API → Algorithm: The Essentials

After the fetch, **95% of problems are one of five templates.** Master these and you're done.

---

## Decision tree (read the prompt, pick the row)

| Prompt says... | Template | Core data structure |
|---|---|---|
| "total / count / average per X" | **Aggregate** | `Map` |
| "top N", "most/least", "highest" | **Aggregate → Top-K** | `Map` + sort |
| "combine", "for each user attach…" | **Join** | Two `Map`s |
| "missing", "unmatched", "reconcile" | **Diff** | `Set` |
| "within X minutes", "rolling N", "any window" | **Sliding window** | Two pointers |

That's the whole decision space. Pattern-match first, code second.

---

## Template 1 — Aggregate by key

```ts
const totals = new Map<string, number>();
for (const tx of items) {
  totals.set(tx.userId, (totals.get(tx.userId) ?? 0) + tx.amount);
}
```

**The line to burn into muscle memory:**
```ts
m.set(key, (m.get(key) ?? 0) + value);
```

**Variations:**
- Count → `+ 1` instead of `+ tx.amount`
- Group by day → key is `tx.timestamp.slice(0, 10)` (ISO format makes this trivial)
- Multiple metrics per key → value is an object `{ count, sum, max }`

---

## Template 2 — Top-K (always follows aggregate)

```ts
const top3 = [...totals.entries()]
  .sort((a, b) => b[1] - a[1])   // descending
  .slice(0, 3);
```

**Comparator rules:**
- `b - a` → descending
- `a - b` → ascending
- **Never call `.sort()` on numbers without a comparator.** `[10, 2, 1].sort()` returns `[1, 10, 2]` because JS sorts as strings by default.

---

## Template 3 — Join two endpoints

```ts
const [users, orders] = await Promise.all([
  fetch("/users").then(r => r.json()),
  fetch("/orders").then(r => r.json()),
]);

// Build lookup map
const ordersByUser = new Map<string, Order[]>();
for (const o of orders) {
  if (!ordersByUser.has(o.userId)) ordersByUser.set(o.userId, []);
  ordersByUser.get(o.userId)!.push(o);
}

// Join
const joined = users.map(u => ({
  ...u,
  orders: ordersByUser.get(u.id) ?? [],
}));
```

**Two moves to call out loud:**
1. `Promise.all` → "I'm fetching in parallel since they don't depend on each other"
2. Lookup map → makes the join O(n + m) instead of O(n × m)

---

## Template 4 — Diff (reconciliation)

```ts
const idsInB = new Set(listB.map(x => x.id));
const onlyInA = listA.filter(x => !idsInB.has(x.id));
```

**For both directions:**
```ts
const idsInA = new Set(listA.map(x => x.id));
const idsInB = new Set(listB.map(x => x.id));

const onlyInA = listA.filter(x => !idsInB.has(x.id));
const onlyInB = listB.filter(x => !idsInA.has(x.id));
```

`Set` gives O(1) lookup. `Set.has` filtering is your reconciliation hammer.

---

## Template 5 — Sliding window

The shape, every time:
```
left = 0
for right in 0..n:
  expand window (add arr[right])
  while window violates condition:
    shrink window (remove arr[left]; left++)
  record answer using current window
```

**Two pointers. `right` always advances. `left` advances only when the window is invalid.**

### Variant A — Time-based window (most fintech-relevant)

When the window is bounded by **time elapsed**, not item count.

Example: *"Find any user who made more than 5 transactions in any 60-second window."*

```ts
type Tx = { userId: string; timestamp: string };

async function findRapidUsers(): Promise<string[]> {
  const txs: Tx[] = await (await fetch("/transactions")).json();

  // Group timestamps by user
  const byUser = new Map<string, number[]>();
  for (const tx of txs) {
    const ts = new Date(tx.timestamp).getTime();
    if (!byUser.has(tx.userId)) byUser.set(tx.userId, []);
    byUser.get(tx.userId)!.push(ts);
  }

  const flagged: string[] = [];
  for (const [userId, timestamps] of byUser) {
    timestamps.sort((a, b) => a - b);

    let left = 0;
    for (let right = 0; right < timestamps.length; right++) {
      // Shrink window until it fits within 60 seconds
      while (timestamps[right] - timestamps[left] > 60_000) {
        left++;
      }
      // Window size = right - left + 1
      if (right - left + 1 > 5) {
        flagged.push(userId);
        break;
      }
    }
  }
  return flagged;
}
```

Three things to call out loud:
1. **Sort first** — sliding window only works on sorted data
2. **Window size = `right - left + 1`** (off-by-one trap)
3. **`while` not `if`** when shrinking — the window may need multiple shrinks per step

### Variant B — Fixed-size window

When the window has a **fixed item count**, not a time bound.

Example: *"Maximum sum of any 7 consecutive days."*

```ts
let sum = 0;
for (let i = 0; i < 7; i++) sum += arr[i];   // initial window
let max = sum;

for (let i = 7; i < arr.length; i++) {
  sum += arr[i] - arr[i - 7];   // add new, subtract old
  max = Math.max(max, sum);
}
```

The trick: **don't recompute the sum** each window. Add the entering element, subtract the leaving element. O(n) total.

### Variant C — Variable-size window with constraint

Example: *"Longest streak of days where total stayed under $10K."*

```ts
let left = 0, sum = 0, longest = 0;
for (let right = 0; right < arr.length; right++) {
  sum += arr[right];
  while (sum > 10_000) {
    sum -= arr[left];
    left++;
  }
  longest = Math.max(longest, right - left + 1);
}
```

Same shape: expand right, shrink left while invalid, record best.

---

## The 5 lines you must own

If you can write these from memory, you're ready:

```ts
// 1. Counting / summing into a map
m.set(k, (m.get(k) ?? 0) + 1);

// 2. Grouping items into lists
if (!m.has(k)) m.set(k, []);
m.get(k)!.push(item);

// 3. Numeric sort (descending)
arr.sort((a, b) => b - a);

// 4. Top-K from a map
[...m.entries()].sort((a, b) => b[1] - a[1]).slice(0, k);

// 5. Set-based filter
const set = new Set(arr.map(x => x.id));
arr2.filter(x => !set.has(x.id));
```

And the sliding window skeleton (more than one line, but worth muscle-memorizing):
```ts
let left = 0;
for (let right = 0; right < arr.length; right++) {
  // expand: include arr[right]
  while (/* window invalid */) {
    // shrink: exclude arr[left]
    left++;
  }
  // record answer using window [left..right]
}
```

---

## Practice problem 1 — Filter + Aggregate + Top-K

**Prompt:** Fetch from `/transactions` (returns `{ userId, amount, timestamp }[]`). Return the top 3 users by total spend in the last 7 days.

```ts
type Tx = { userId: string; amount: number; timestamp: string };

async function top3Recent(): Promise<Array<[string, number]>> {
  const res = await fetch("/transactions");
  const txs: Tx[] = await res.json();

  const cutoff = Date.now() - 7 * 24 * 60 * 60 * 1000;
  const totals = new Map<string, number>();

  for (const tx of txs) {
    if (new Date(tx.timestamp).getTime() < cutoff) continue;
    totals.set(tx.userId, (totals.get(tx.userId) ?? 0) + tx.amount);
  }

  return [...totals.entries()]
    .sort((a, b) => b[1] - a[1])
    .slice(0, 3);
}
```

---

## Practice problem 2 — Sliding window (the Verse Medical type)

**Prompt:** Fetch from `/transactions` (returns `{ userId, amount, timestamp }[]`). Return all users who made more than 5 transactions within any 60-second window.

```ts
type Tx = { userId: string; amount: number; timestamp: string };

async function findRapidUsers(): Promise<string[]> {
  const txs: Tx[] = await (await fetch("/transactions")).json();

  const byUser = new Map<string, number[]>();
  for (const tx of txs) {
    const ts = new Date(tx.timestamp).getTime();
    if (!byUser.has(tx.userId)) byUser.set(tx.userId, []);
    byUser.get(tx.userId)!.push(ts);
  }

  const flagged: string[] = [];
  for (const [userId, timestamps] of byUser) {
    timestamps.sort((a, b) => a - b);

    let left = 0;
    for (let right = 0; right < timestamps.length; right++) {
      while (timestamps[right] - timestamps[left] > 60_000) {
        left++;
      }
      if (right - left + 1 > 5) {
        flagged.push(userId);
        break;
      }
    }
  }
  return flagged;
}
```

This combines **group-by-key** (Template 1) with **sliding window** (Template 5). It's exactly the fraud/rate-limiting flavor HIFI is likely to ask. Drill it until you can write it in 6–7 minutes from a blank file.

---

## The one question to always ask

> *"Is the response paginated, or is it the full data?"*

If paginated: wrap fetch in a `do-while` cursor loop.
If not: single fetch.

---

## TL;DR

1. Most problems are **filter → aggregate → top-K**, or a subset.
2. **Map** for aggregate. **Set** for membership. **Sort with a comparator.**
3. **`Promise.all`** for parallel fetches. Lookup map for joins.
4. **Sliding window**: sort first, two pointers, `while` (not `if`) when shrinking, window size = `right - left + 1`.
5. **Burn this line in:** `m.set(k, (m.get(k) ?? 0) + v)`

That's the entire playbook.
# Week 4: Async and APIs

## The Problem: JS is Single-Threaded

JavaScript runs on one thread. Network calls, file reads, and timers can't block the thread — they go on a queue and run via the **event loop** when the thread is free.

## Promises

A `Promise<T>` is a box that will eventually contain a `T` (or an error).

```ts
const p: Promise<string> = fetch("/api/user")
  .then(res => res.json())
  .then(data => data.name);

p.catch(err => console.error(err));
```

`.then()` chains transform the resolved value. `.catch()` handles rejections.

## async / await

Syntactic sugar over promises — reads like synchronous code:

```ts
async function getUser(id: number): Promise<User> {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json() as Promise<User>;
}
```

Rules:
- `await` can only appear inside an `async` function.
- `async` functions always return a `Promise`, even if you `return "hello"`.
- Any error thrown inside (or rejected `await`) propagates unless caught.

## Error Handling

```ts
async function loadTasks(): Promise<Task[]> {
  try {
    const res = await fetch("/api/tasks");
    if (!res.ok) throw new Error(`Server error: ${res.status}`);
    return await res.json();
  } catch (err) {
    console.error("Failed to load tasks:", err);
    return [];   // graceful fallback
  }
}
```

## Promise.all — parallel requests

```ts
const [users, tasks] = await Promise.all([
  fetch("/api/users").then(r => r.json()),
  fetch("/api/tasks").then(r => r.json()),
]);
```

Both fetches run *concurrently* — faster than awaiting them sequentially.

## Key mental model

`await` pauses *your function*, not the whole program. Other callbacks/timers keep running. Think of `await` as "hand back control until this resolves, then resume here."

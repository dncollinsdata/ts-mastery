# Week 1: JS Fundamentals

## Variables

Three ways to declare: `var` (avoid), `let` (reassignable), `const` (one-time bind).

```ts
const name = "Alice";   // can't reassign
let score = 0;          // can reassign
score = 10;             // fine
```

Prefer `const` by default; reach for `let` only when you need to reassign.

## Functions

```ts
function greet(name: string): string {
  return `Hello, ${name}`;
}
```

Arrow function shorthand — same result, no `function` keyword:

```ts
const greet = (name: string): string => `Hello, ${name}`;
```

## Arrays

Ordered, zero-indexed lists. Key operations:

```ts
const tasks = ["write tests", "deploy", "review PR"];
tasks.push("standup");          // add to end
tasks[0];                       // "write tests"
tasks.length;                   // 4
```

Iterating:

```ts
for (const task of tasks) {
  console.log(task);
}
```

## Objects

Key-value pairs — the core building block of most real data:

```ts
const user = {
  name: "Alice",
  age: 30,
  active: true,
};

user.name;         // dot access
user["age"];       // bracket access — useful when key is dynamic
```

## Loops

`for...of` — iterate values of an array (use this most often):

```ts
for (const item of items) { ... }
```

`for...in` — iterate *keys* of an object:

```ts
for (const key in obj) { ... }
```

Classic `for` loop — when you need the index:

```ts
for (let i = 0; i < arr.length; i++) { ... }
```

`while` — when the stop condition isn't count-based:

```ts
while (queue.length > 0) { ... }
```

## Key mental model

Everything in JS is either a **primitive** (string, number, boolean, null, undefined) or an **object** (including arrays and functions). Objects are passed by reference; primitives by value.

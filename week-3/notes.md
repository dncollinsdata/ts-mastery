# Week 3: TypeScript Types

## Type Annotations

TypeScript adds a `: Type` annotation after any variable, parameter, or return value:

```ts
const age: number = 30;
const name: string = "Alice";
const active: boolean = true;
```

In practice, TypeScript *infers* types from the right-hand side — you don't need to annotate every variable. Annotate function signatures; let inference handle local variables.

## Interfaces

Define the shape of an object:

```ts
interface Task {
  id: number;
  title: string;
  done: boolean;
}

function complete(task: Task): Task {
  return { ...task, done: true };
}
```

## Type Aliases

Like interfaces but more flexible — can name any type, not just objects:

```ts
type ID = string | number;
type Status = "pending" | "active" | "done";  // union of literals
```

`interface` vs `type`: use `interface` for object shapes (it's extendable); use `type` for unions, intersections, and aliases of primitives.

## Union Types

A value that can be one of several types:

```ts
type Result = string | null;

function find(id: number): Task | undefined { ... }
```

## Optional Fields

Mark a field with `?` to make it optional:

```ts
interface User {
  name: string;
  email?: string;   // may be undefined
}
```

## Generics (intro)

Write logic that works for *any* type:

```ts
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

first([1, 2, 3]);      // inferred as number | undefined
first(["a", "b"]);     // inferred as string | undefined
```

## Key mental model

TypeScript types only exist at compile time — they're erased before code runs. The goal is to make impossible states unrepresentable: if you model your data well, an entire class of runtime bugs becomes a compile error.

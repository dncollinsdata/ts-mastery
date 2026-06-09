# Week 6: Debugging and Shipping

## Reading TypeScript Errors

TS errors have two parts: what failed and why. Read bottom-up — the root cause is usually the last line.

```
Argument of type 'string | undefined' is not assignable to
parameter of type 'string'.
  Type 'undefined' is not assignable to type 'string'.
```

Translation: you're passing something that might be `undefined` where a plain `string` is required. Fix: narrow the type before passing it.

## Narrowing

Narrowing is TS's term for "proving" a type is more specific in a given branch:

```ts
function printLength(val: string | number) {
  if (typeof val === "string") {
    // TS knows val is string here
    console.log(val.length);
  } else {
    // TS knows val is number here
    console.log(val.toFixed(2));
  }
}
```

Common guards: `typeof`, `instanceof`, `in`, truthiness checks, custom type guards (`value is Type`).

## Common Bug Patterns

**Mutation side effects** — spreading creates shallow copies:
```ts
const next = { ...state, items: [...state.items, newItem] }; // correct
const next = { ...state };
next.items.push(newItem); // bug: items still points to same array
```

**Optional chaining vs assertion**:
```ts
user?.profile?.avatar  // safe — returns undefined if any link is null
user!.profile!.avatar  // assertion — crashes at runtime if wrong
```

Prefer `?.` over `!`. Use `!` only when you can guarantee non-null and can't express it in the type.

## Refactoring Checklist

1. Does removing this code break any tests?
2. Does the public interface (function signature, props) stay the same?
3. Is the new code easier to read and change?
4. Are edge cases still handled?

## Shipping Checklist

- [ ] `npm run check` — zero type errors
- [ ] `npm run test` — all tests pass
- [ ] No `console.log` left in production paths
- [ ] Error states handled (API failures, empty data, null users)
- [ ] Tested in the browser, not just unit tests

## Key mental model

Debugging is hypothesis testing: form a theory, find the smallest reproduction, verify. Don't stare at code — add a `console.log`, run it, update the theory. Type errors are your first line of defense; runtime errors are the edge cases TS couldn't see.

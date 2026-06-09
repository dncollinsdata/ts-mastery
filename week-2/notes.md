# Week 2: Functions and Array Methods

## Arrow Functions

```ts
// classic
function double(n: number): number { return n * 2; }

// arrow — implicit return when body is a single expression
const double = (n: number): number => n * 2;

// multi-line arrow
const clamp = (n: number, min: number, max: number): number => {
  if (n < min) return min;
  if (n > max) return max;
  return n;
};
```

Arrow functions don't have their own `this` — important in callbacks and class methods.

## map / filter / reduce

All three return a new array (or value) without mutating the original.

```ts
const prices = [10, 25, 5, 40];

// map — transform every element
const doubled = prices.map(p => p * 2);          // [20, 50, 10, 80]

// filter — keep elements that pass a test
const expensive = prices.filter(p => p >= 20);   // [25, 40]

// reduce — fold array down to a single value
const total = prices.reduce((acc, p) => acc + p, 0); // 80
```

Chain them: `prices.filter(p => p > 5).map(p => p * 2)`

## Destructuring

Pull values out of arrays or objects into named variables:

```ts
// array destructuring
const [first, second, ...rest] = [1, 2, 3, 4];

// object destructuring
const { name, age, role = "user" } = profile;  // default value for role

// in function params
function greet({ name, age }: { name: string; age: number }) { ... }
```

## Spread Operator

Expand an iterable into individual elements:

```ts
const a = [1, 2, 3];
const b = [...a, 4, 5];          // [1, 2, 3, 4, 5]

const base = { x: 0, y: 0 };
const point = { ...base, z: 1 }; // { x: 0, y: 0, z: 1 }
```

Later properties override earlier ones: `{ ...base, x: 99 }` gives `x = 99`.

## Key mental model

`map`/`filter`/`reduce` replace almost every `for` loop that builds a new collection. If you find yourself writing `const result = []; for (...) { result.push(...) }` — that's a `map` or `filter` waiting to happen.

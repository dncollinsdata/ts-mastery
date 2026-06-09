# Week 5: React + TypeScript Patterns

## Typing Props

Define a `Props` type or interface and annotate the component parameter:

```tsx
interface ButtonProps {
  label: string;
  onClick: () => void;
  disabled?: boolean;
}

function Button({ label, onClick, disabled = false }: ButtonProps) {
  return <button onClick={onClick} disabled={disabled}>{label}</button>;
}
```

## useState

TypeScript infers the type from the initial value. Annotate when the initial value doesn't reflect the full type:

```tsx
// inferred as number
const [count, setCount] = useState(0);

// annotate when initial value is null/undefined
const [user, setUser] = useState<User | null>(null);
```

## Event Types

Events have specific types — hover over the event handler in your editor to discover them:

```tsx
function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
  setValue(e.target.value);
}

function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
  e.preventDefault();
  // ...
}

function handleClick(e: React.MouseEvent<HTMLButtonElement>) {
  // ...
}
```

## Children

```tsx
interface CardProps {
  title: string;
  children: React.ReactNode;  // anything renderable
}
```

## useRef

```tsx
const inputRef = useRef<HTMLInputElement>(null);

// accessing the DOM node:
inputRef.current?.focus();
```

## Key mental model

React components are just functions: `Props → JSX`. TypeScript types the inputs (props) and the internal state. If a prop or state transition doesn't type-check, the component is likely modeling state incorrectly — fix the model, not the types.

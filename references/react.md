# references/react.md — React One-Shot Reference

> **Scope:** React 18+ applications using functional components and hooks. Covers conventions, patterns, state management, testing, and pitfalls as used in this framework. Assumes TypeScript.
> **Not covered:** React Native, Next.js/SSR specifics, or build tooling internals.
> **Sources:** [React docs](https://react.dev/), [React Testing Library docs](https://testing-library.com/docs/react-testing-library/intro/)

---

## Project structure

```
src/
├── main.tsx              ← Entry point — ReactDOM.createRoot
├── App.tsx               ← Root component, router, top-level providers
├── components/
│   └── [ComponentName]/
│       ├── index.tsx     ← Component definition
│       ├── [ComponentName].test.tsx
│       └── [ComponentName].module.css   ← Scoped styles (optional)
├── pages/               ← Route-level components (one per page/view)
│   └── [PageName]/
│       ├── index.tsx
│       └── [PageName].test.tsx
├── hooks/               ← Custom hooks (useXxx.ts)
├── services/            ← API call functions — no React imports here
├── store/               ← Global state (context or external store)
├── types/               ← Shared TypeScript types and interfaces
└── utils/               ← Pure functions, formatters, validators
```

Keep components small and single-purpose. If a component exceeds ~150 lines, extract sub-components.

---

## Component conventions

Always use functional components with TypeScript. Define props as an explicit interface.

```tsx
// Good
interface UserCardProps {
  userId: string;
  onSelect: (userId: string) => void;
  isSelected?: boolean;
}

export function UserCard({ userId, onSelect, isSelected = false }: UserCardProps) {
  return (
    <button
      onClick={() => onSelect(userId)}
      aria-pressed={isSelected}
    >
      ...
    </button>
  );
}
```

- Default-export only from `index.tsx`; named-export from the component file itself. Keeps imports clean and tree-shaking friendly.
- Avoid anonymous arrow function components — they produce unnamed components in React DevTools.

---

## State management

**Local state first.** Use `useState` and `useReducer` before reaching for global state.

**Lifting state:** If two sibling components need the same state, lift it to their closest common ancestor. Do this before introducing a store.

**Global state:** Use React Context for low-frequency updates (auth, theme, user preferences). For high-frequency updates (large forms, real-time data), use a dedicated store (Zustand is preferred for its simplicity; Redux if the project spec requires it).

```tsx
// Context pattern — low-frequency, stable values
const AuthContext = createContext<AuthState | null>(null);

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  return <AuthContext.Provider value={{ user, setUser }}>{children}</AuthContext.Provider>;
}

export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error('useAuth must be used within AuthProvider');
  return ctx;
}
```

---

## Data fetching

Use a data-fetching library (`React Query` / `TanStack Query`) rather than raw `useEffect` + `useState` combinations for server state. Server state (fetched data) is different from UI state.

```tsx
// With React Query
const { data: users, isLoading, error } = useQuery({
  queryKey: ['users'],
  queryFn: () => userService.getAll(),
});

if (isLoading) return <Spinner />;
if (error) return <ErrorMessage error={error} />;
```

If using raw `useEffect` for fetching, always handle loading, error, and empty states — never assume data is present:

```tsx
const [state, setState] = useState<{ data: User[] | null; loading: boolean; error: Error | null }>({
  data: null, loading: true, error: null,
});
```

---

## Custom hooks

Extract non-trivial logic from components into custom hooks. A custom hook is a function whose name starts with `use` and may call other hooks.

```tsx
// hooks/useUserSearch.ts
export function useUserSearch(initialQuery = '') {
  const [query, setQuery] = useState(initialQuery);
  const debouncedQuery = useDebounce(query, 300);
  const { data, isLoading } = useQuery(['users', 'search', debouncedQuery], () =>
    userService.search(debouncedQuery),
  );
  return { query, setQuery, results: data ?? [], isLoading };
}
```

---

## Forms

Use a form library (`React Hook Form` is preferred) for anything beyond a single input. Never manage complex form state manually.

```tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const schema = z.object({ email: z.string().email(), password: z.string().min(8) });
type FormData = z.infer<typeof schema>;

export function LoginForm({ onSubmit }: { onSubmit: (data: FormData) => Promise<void> }) {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<FormData>({
    resolver: zodResolver(schema),
  });

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email')} aria-describedby="email-error" />
      {errors.email && <span id="email-error" role="alert">{errors.email.message}</span>}
      <button type="submit" disabled={isSubmitting}>Login</button>
    </form>
  );
}
```

---

## Testing

Use `React Testing Library` (RTL). Test behaviour, not implementation.

```tsx
// UserCard.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { UserCard } from './index';

test('calls onSelect with userId when clicked', async () => {
  const onSelect = jest.fn();
  render(<UserCard userId="u1" onSelect={onSelect} />);

  await userEvent.click(screen.getByRole('button'));

  expect(onSelect).toHaveBeenCalledWith('u1');
});
```

Rules for RTL:
- Query by role first (`getByRole`), then by label (`getByLabelText`), then by text (`getByText`). Never by `data-testid` unless nothing else works.
- Use `userEvent` not `fireEvent` — it simulates real user interactions more accurately.
- Test the component in its realistic context — wrap in providers it requires.
- Never test component internals (state values, private functions). Test what the user sees and does.

Mock API calls at the service layer (not fetch/axios directly) using `jest.mock`.

---

## Accessibility

- Every interactive element must be keyboard-navigable and have an accessible name.
- Use semantic HTML (`<button>`, `<nav>`, `<main>`, `<section>`) — avoid `<div onClick>`.
- Every form input needs a `<label>` or `aria-label`.
- Dynamic content updates need `aria-live` regions.
- Test with `axe-core`: `@axe-core/react` in development, `jest-axe` in tests.

```tsx
test('has no accessibility violations', async () => {
  const { container } = render(<LoginForm onSubmit={jest.fn()} />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

---

## Common pitfalls

| Pitfall | Fix |
|---|---|
| `useEffect` with missing dependencies | Run `eslint-plugin-react-hooks`; fix all warnings |
| Mutating state directly (`state.items.push(...)`) | Always return new objects/arrays |
| Putting derived data in state | Compute derived values during render; only put source-of-truth in state |
| Index as key in lists (`key={index}`) | Use a stable unique ID (`key={item.id}`) |
| Raw `fetch` in components | Use a service function; components should not know about HTTP |
| Testing implementation details | Test behaviour; if the test breaks when you refactor without changing behaviour, the test is wrong |
| Forgetting loading and empty states | Every async data fetch has three states: loading, error, data. Design and test all three. |
| Prop drilling more than 2 levels | Lift to context or extract a compound component pattern |

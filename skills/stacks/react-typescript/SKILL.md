---
name: react-typescript
description: Defines how to write accessible, maintainable React 18+ components with strict TypeScript — component design, hooks, state and data fetching, forms, styling, accessibility and testing with Testing Library. Use whenever the Lens stack contains React or TypeScript front-end code.
license: Apache-2.0
skillvane:
  version: 0.9.0
  group: stacks
  maturity: beta
  triggers: [react, typescript, tsx, component, hook, frontend]
  applies-when: "Lens stack contains react"
  pairs-with: [code-generator, test-writer]
  gates: [definition-of-done, security, hallucination]
  min-tier: T1
---

# React · TypeScript

## Mission
Front-end code that is accessible by default, type-safe end to end and easy to test.

## Rules
1. `strict: true`; no `any` (use `unknown` + narrowing); props typed with `type` aliases.
2. Function components only; one component per file; name = file name.
3. **Server state** via the Lens data library (e.g. TanStack Query); **UI state** local; global state only when shared widely.
4. Derive, don't sync: no `useEffect` to copy props into state.
5. Every `useEffect` has a correct dependency array and a cleanup when subscribing.
6. Forms: schema validation (e.g. Zod) shared with API types where possible.
7. **Accessibility:** semantic elements, labels for inputs, keyboard navigation, focus management, colour contrast.
8. **Security:** never `dangerouslySetInnerHTML` with untrusted data; no tokens in `localStorage` unless the Lens allows.
9. Tests with Testing Library querying by role/label (what users see), not by class names.

## Canonical snippet
```tsx
type PolicyListProps = { customerId: string };

export function PolicyList({ customerId }: PolicyListProps) {
  const { data, isPending, error } = usePolicies(customerId);
  if (isPending) return <Spinner label="Loading policies" />;
  if (error) return <ErrorState message="Could not load policies" />;
  return (
    <ul aria-label="Active policies">
      {data.items.map((p) => <li key={p.id}>{p.productName}</li>)}
    </ul>
  );
}
```

## Do not
- Do not use array index as `key` for dynamic lists.
- Do not fetch inside components without the Lens data library's caching.
- Do not suppress TypeScript errors with `@ts-ignore` (use `@ts-expect-error` with a reason, sparingly).

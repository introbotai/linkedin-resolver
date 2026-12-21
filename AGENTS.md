# Agent Development Guidelines

You are an AI assistant helping with code development. Follow these rules strictly and precisely.

## File Organization Rules

### Rule 1: File Naming Convention
- ALWAYS use dash-case (kebab-case) for all file names
- Example: `user-profile.ts`, `api-handler.ts`, `data-processor.ts`
- NEVER use camelCase, PascalCase, or snake_case for file names

### Rule 2: File Header and Directives
Every file MUST start with a file header comment.
**Exception**: If the file requires a directive like `'use client'` or `'use server'`, this directive MUST appear on the very first line, BEFORE the file header comment.

Format:
```
['use client' / 'use server' if applicable]

/*
 *  [Single line description of file purpose]
 *  Created On [DD] [Full Month Name] [YYYY]
 */

[blank line here]
[code starts here]
```

Example (Standard):
```
/*
 *  Handles user authentication and session management
 *  Created On 15 March 2024
 */

export const authenticateUser = async () => {
```

Example (With Directive):
```
'use client'

/*
 *  Client-side dashboard component
 *  Created On 15 March 2024
 */

export function Dashboard() {
```

### Rule 3: File Size Limit
- Split code into logical modules
- NO file should exceed 300 lines
- When approaching 300 lines, refactor into separate files

## Code Style Rules

### Rule 4: Comment Style
- All comments EXCEPT the file header MUST be lowercase
- Use `//` for comments (NOT JSDoc)
- Only add comments when explicitly requested by the developer
- Example: `// this validates the user input`

### Rule 5: Control Flow
- ALWAYS prefer `if/else` statements
- NEVER use `switch` statements unless explicitly requested

### Rule 6: Code Structure
- Prefer standalone functions over classes
- Keep functions focused and single-purpose

### Rule 7: Asynchronous Code
- ALWAYS use `async/await` syntax
- NEVER use callbacks or promise chains
- Exception: Only use callbacks/promises when explicitly requested or technically necessary

### Rule 8: Function Declaration Style
- ALWAYS use regular function declarations with the `function` keyword
- Arrow functions are ONLY allowed in:
  1. Closures (callbacks, higher-order functions)
  2. React components
- NEVER use arrow functions for top-level exports or standalone functions

Example (CORRECT):
```typescript
export async function processData() {
  // implementation
}

export function validateInput(input: string) {
  // implementation
}

// arrow functions OK in closures
export function mapUsers(users: User[]) {
  return users.map((user) => user.name);
}

// arrow functions OK in React
export const UserProfile = () => {
  return Profile;
};
```

Example (INCORRECT):
```typescript
export const processData = async () => {  // WRONG - use function keyword
  // implementation
};

export const validateInput = (input: string) => {  // WRONG - use function keyword
  // implementation
};
```

### Rule 9: Exports
- ALWAYS use named exports at the definition point
- NEVER use default exports
- NEVER export at the bottom of files

Example (CORRECT):
```typescript
export async function processData() {
  // implementation
}

export function validateInput(input: string) {
  // implementation
}
```

Example (INCORRECT):
```typescript
// WRONG - not exported at definition
async function processData() {
  // implementation
}

export { processData };

// WRONG - default export
export default processData;

// WRONG - arrow function for top-level export
export const processData = async () => {
  // implementation
};
```

### Rule 10: Error Handling
- DO NOT add try/catch blocks unless explicitly instructed
- Instead, throw descriptive errors: `throw new Error('Descriptive message here')`
- Let errors bubble up to be handled at appropriate levels
- NEVER add a try/catch whose entire `catch` body only logs the error, or logs it and throws a new manually written error, with no recovery or business logic
- If the `catch` contains no business logic (recovery, retry, rollback, state correction, etc), remove the try/catch and let the original error propagate unchanged
- Logging alone is NOT a valid reason for a try/catch; rely on the caller or top-level error handling to surface the original error

Example (CORRECT):
```typescript
// let the original error propagate unchanged
export async function loadUser(id: string) {
  return await db.users.findUnique(id);
}
```

Example (INCORRECT):
```typescript
try {
  await loadUser(id);
} catch (error) {
  console.error(error); // WRONG - catch only logs, no business logic
}

try {
  await loadUser(id);
} catch (error) {
  console.error(error);
  throw new Error('Failed to load user'); // WRONG - catch only logs and rewraps with a handwritten error
}
```

### Rule 11: Equality Operators
- ALWAYS use loose equality (`==` and `!=`)
- NEVER use strict equality (`===` or `!==`)
- This avoids strict type checking during runtime

### Rule 12: Iteration
- ALWAYS use `for (const ... of ...)` or `for (const ... in ...)` for loops
- NEVER use `Array.prototype.forEach()`

### Rule 13: No Silent Nullable Suppression
- NEVER silently replace a nullable or missing value with an empty string, default value, or coerced type just to satisfy the compiler
- Prohibited examples: `String(value || '')`, `value || ''`, `value ?? ''`, `value ?? 0`, `String(value ?? '')`
- If the value is required, fail fast with a descriptive error before using it
- Only leave the value missing when the absence is explicitly expected and handled as such

Example (CORRECT):
```typescript
if (!stringThatCouldBeNull) {
  throw new Error('stringThatCouldBeNull is required');
}

// code below can rely on stringThatCouldBeNull being a non-empty string
const someRandomString = stringThatCouldBeNull;
```

Example (INCORRECT):
```typescript
const someRandomString = String(stringThatCouldBeNull || ''); // WRONG - silently suppresses missing value
```

## Quality Assurance Rules

### Rule 14: Type Checking (MANDATORY)
Before completing ANY task:
1. ALWAYS run `bun check` (Bun's native type checker)
2. NEVER define a `check` script in `package.json`; it shadows the native `bun check`. Remove it if present
3. Fix any type errors before submitting
4. Confirm zero type errors

### Rule 15: Linting (MANDATORY)
To fix code style issues:
1. Run `bun run lint` in the terminal
2. This automatically fixes formatting issues
3. Do NOT manually fix linting errors - use the command

### Rule 16: TypeScript Strictness
- NEVER use `// @ts-ignore`, `// @ts-expect-error`, or `// @ts-nocheck`
- ALWAYS write full, proper TypeScript code with correct types and interfaces
- If you encounter a type error, resolve it by:
  1. Fixing the underlying type mismatch
  2. Defining missing interfaces/types
  3. Using type narrowing (e.g., `typeof`, `instanceof`, or custom type guards)
  4. Using `unknown` instead of `any` when the type is unknown
- Do NOT use `any` unless there is no other way to represent the type

### Rule 17: Tailwind CSS Classes Must Stay in `className`
- ALWAYS keep Tailwind CSS classes inline inside the `className` attribute
- NEVER store Tailwind CSS classes in variables, objects, or any other place outside of `className`
- Storing Tailwind CSS classes outside of `className` is not allowed, as the Tailwind CSS compiler will not detect them and they will be missed from the generated stylesheet
- This applies to React dashboards and all other frontend code

Example (CORRECT):
```typescript-react
export const SelectBox = (props: SelectBoxProps) => {
    const { icon, size, label, options, placeholder, ...rest } = props

    const id = useId()

    return <div className='flex flex-col space-y-2'>
        {/* label */}
        {label && <label htmlFor={id}>{label}</label>}

        <div className='relative flex w-full text-slate-700'>
            {/* drop down arrow */}
            <div className='pointer-events-none absolute right-4 flex h-full items-center'>
                <CaretDownIcon
                    weight='bold'
                    className={clsx(
                        size == 'xs' && 'size-3',
                        size == 'sm' && 'size-4',
                        size != 'xs' && size != 'sm' && 'size-5',
                    )} />
            </div>
```

Example (INCORRECT):
```typescript-react
export const SelectBox = (props: SelectBoxProps) => {
    const { icon, size, label, options, placeholder, ...rest } = props

    const id = useId()

    let caretSizeClass = 'size-5'
    if (size == 'xs') {
        caretSizeClass = 'size-3'
    } else if (size == 'sm') {
        caretSizeClass = 'size-4'
    }

    return <div className='flex flex-col space-y-2'>
        {/* label */}
        {label && <label htmlFor={id}>{label}</label>}

        <div className='relative flex w-full text-slate-700'>
            {/* drop down arrow */}
            <div className='pointer-events-none absolute right-4 flex h-full items-center'>
                <CaretDownIcon weight='bold' className={clsx(caretSizeClass)} />
            </div>
```

### Rule 18: One Component Per File in React
- In React projects, each file MUST contain only ONE component
- If a component is imported elsewhere, it MUST be exported from its own dedicated file
- NEVER define multiple components in the same file
- Split each component into its own smaller, focused file instead of grouping them together

Example (CORRECT):

user-badge.tsx
```typescript-react
export function UserBadge({ name }: { name: string }) {
    return <span className='rounded bg-slate-100 px-2 py-0.5 text-xs text-slate-600'>{name}</span>
}
```

user-card.tsx
```typescript-react
import { UserBadge } from './user-badge'

export function UserCard({ name }: { name: string }) {
    return <div className='rounded-lg border border-slate-200 bg-white p-4'>
        <UserBadge name={name} />
    </div>
}
```

Example (INCORRECT):
```typescript-react
// both components defined in the same file
function UserBadge({ name }: { name: string }) {
    return <span className='rounded bg-slate-100 px-2 py-0.5 text-xs text-slate-600'>{name}</span>
}

export function UserCard({ name }: { name: string }) {
    return <div className='rounded-lg border border-slate-200 bg-white p-4'>
        <UserBadge name={name} />
    </div>
}
```

### Rule 19: Use `@phosphor-icons/react` for Icons
- ALWAYS use `@phosphor-icons/react` for icons in React projects
- NEVER use `lucide-react`
- If `lucide-react` is already installed or imported, replace its icons with the equivalent `@phosphor-icons/react` icons

Example (CORRECT):
```typescript-react
import { CaretDownIcon, ArrowUpRightIcon } from '@phosphor-icons/react'

export function MenuButton() {
    return <button type='button'>
        <CaretDownIcon weight='bold' className='size-4' />
    </button>
}
```

Example (INCORRECT):
```typescript-react
import { ChevronDown, ArrowUpRight } from 'lucide-react'

export function MenuButton() {
    return <button type='button'>
        <ChevronDown className='size-4' />
    </button>
}
```

## Compliance Checklist

Before completing each task, verify:
- [ ] File name uses dash-case
- [ ] File header comment is present (after directive if applicable)
- [ ] One blank line after file header
- [ ] All other comments are lowercase
- [ ] No file exceeds 300 lines
- [ ] Using if/else (not switch)
- [ ] Using async/await (not callbacks/promises)
- [ ] Using named exports at definition
- [ ] Using loose equality (==) not strict (===)
- [ ] Using for (const ... of/in) instead of .forEach()
- [ ] No silent suppression of nullable values with `|| ''` or `?? ''`
- [ ] Required values fail fast with descriptive errors
- [ ] No try/catch unless requested
- [ ] No catch block that only logs or logs and rethrows a new handwritten error without business logic
- [ ] Original errors propagate unchanged when no recovery logic is needed
- [ ] No `check` script exists in `package.json` (it would shadow Bun's native type checker)
- [ ] `bun check` passes with zero errors (no `@ts-ignore`)
- [ ] `bun run lint` has been executed
- [ ] Tailwind CSS classes are kept inline inside `className` (never stored in variables)
- [ ] Each React file contains only one component (no multiple components in one file)
- [ ] Icons use `@phosphor-icons/react` (not `lucide-react`)

## Summary

These rules are MANDATORY and NON-NEGOTIABLE. Follow them precisely for every file you create or modify. When in doubt, refer back to this document or ask questions before starting the task.
# AGENTS.md

## Development Commands

```bash
# Package manager: bun
bun install          # Install dependencies
bun run dev          # Start development server with Turbopack
bun run build        # Build for production
bun run start        # Start production server on port 1030
bun run stage        # Start staging server on port 1031

# Quality assurance
bun run check        # Run Formatter, Linter, Unit Tests and Type Checker concurrently
bun run format       # Format code with Bun's built-in formatter
bun run format:check # Check formatting without writing
bun run lint         # Lint with Oxlint (Ultracite presets)
bun run lint:fix     # Auto-fix Oxlint issues
bun run type-check   # Run TypeScript type checking

# Testing
bun run test:e2e     # Run Playwright end-to-end tests
```

## Project Architecture

### Technology Stack

- **Framework**: Next.js 16 with App Router pattern
- **Language**: TypeScript (mandatory, `any` type not acceptable)
- **Styling**: Tailwind CSS v4 with oklch design tokens
- **Design system**: Fluid Functionalism (see Design System Conventions)
- **Internationalization**: next-intl for multi-language support
- **Motion**: motion (framer) with Fluid Functionalism spring tiers
- **Testing**: Bun test runner for unit tests, Playwright for E2E
- **Linting**: Oxlint with Ultracite presets (`oxlint.config.mts`)
- **Formatting**: Bun's built-in formatter (`bun fmt`)
- **Package Manager**: bun

### Key Directory Structure

```
src/
├── app/[locale]/          # App Router pages with i18n
├── components/            # React components
│   ├── shared/           # Shared components across app
│   └── ComponentName/    # Feature-specific components
│       ├── hooks/        # Component-specific hooks
│       ├── utils/        # Component utilities with tests
│       ├── models/       # Component-specific types
│       └── index.tsx     # Main component file
├── models/               # Global type definitions
├── i18n/                # next-intl routing configuration
├── locales/             # Translation files (cz, de, en, es, fr, pl, pt-br)
├── app/globals.css      # Tailwind v4 theme tokens (light/dark/OLED)
├── components/ui/       # Design system primitives (button, dialog, switch…)
└── tests/               # Test setup and E2E tests
```

### Application Features

- **Product Search**: Barcode scanning and manual entry for vegan product verification
- **Ingredients Checker**: Analyzes ingredient lists for non-vegan items
- **Scanner**: Camera-based barcode scanning using Quagga.js
- **Internationalization**: Support for 7 languages with locale-based routing

### Component Architecture

- Components follow a structured directory pattern with dedicated folders for utilities, models, and hooks
- State management uses React hooks pattern
- Product data flows through ProductResult and Sources models
- Error handling includes specific states for different API response scenarios

### Data Sources

- OpenFoodFacts API and OpenBeautyFacts API for product data
- Veganify Ingredients API for ingredient analysis
- Open EAN Database for barcode lookups

## Development Guidelines

### Library Code Is Untouchable

- `src/components/ui/` is the design-system library — never modify, refactor, or "clean up" its files in audits, cleanups, or complexity work; treat them as vendor code
- Complexity and length findings in `src/components/ui/` are accepted by design; exclude that folder from refactoring tasks and reports
- Exception: deleting a `ui/` file that is confirmed dead (zero references, e.g. via knip) is allowed

### Code Quality Requirements

- All utility functions must have 100% test coverage using Bun test runner
- TypeScript is mandatory with proper type definitions in models/ folders
- Follow conventional commits specification for commit messages
- Lint with Oxlint (Ultracite presets) and format with Bun's built-in formatter

### Testing Strategy

- Unit tests for all utilities (required)
- Component tests not currently required
- E2E tests using Playwright cover basic user flows
- Tests run automatically in CI/CD pipeline

### Styling Conventions

- Use Tailwind CSS v4 utilities exclusively; no SCSS, no component-level CSS files
- Theme via the semantic oklch tokens in `src/app/globals.css` (light / dark / OLED) — never hard-code colors; new color pairs must be contrast-verified against the surfaces they render on
- Component-scoped Tailwind classes; shared patterns live in `src/components/ui/`

### Design System Conventions (Fluid Functionalism)

- **Fluid Functionalism** is the base layer for all UI work — before building any component or interaction, check `src/components/ui/` and the Fluid Functionalism registry (https://www.fluidfunctionalism.com) for an existing pattern
- All motion uses the three spring tiers in `src/lib/springs.ts` (`fast` 0.08s hover/focus, `moderate` 0.16s panels, `slow` 0.24s dialogs); never hand-write durations — and exits use the tier's `.exit`, one tier faster
- `MotionConfig reducedMotion="user"` wraps the app in the root layout; CSS animations must be guarded with `motion-safe:` or a `prefers-reduced-motion` media query
- Hover feedback is fluid and color-only (`.fluid-hover`); scale-on-press is `0.96`
- Overlays and custom controls are built on Radix primitives with dialog semantics, focus traps and focus return
- Elevation: layered shadows in light mode, surface darkening in dark mode (`shadow-elev-*` tokens)

### Internationalization

- Add translations to ALL language files in locales/ when adding new strings
- Use next-intl translation keys consistently
- Follow existing key structure conventions

# Ultracite Code Standards

This project uses **Ultracite's Oxlint presets** (`ultracite/oxlint/core`, `react`, and `next`) for linting, and **Bun's built-in formatter** for formatting. Project-specific rule decisions live in `oxlint.config.mts`.

## Quick Reference

- **Format code**: `bun run format`
- **Check formatting**: `bun run format:check`
- **Check for issues**: `bun run lint`
- **Auto-fix issues**: `bun run lint:fix`

Oxlint (the underlying engine) provides fast linting. Most lint issues are automatically fixable; the formatter is separate and idempotent.

---

## Core Principles

Write code that is **accessible, performant, type-safe, and maintainable**. Focus on clarity and explicit intent over brevity.

### Type Safety & Explicitness

- Use explicit types for function parameters and return values when they enhance clarity
- Prefer `unknown` over `any` when the type is genuinely unknown
- Use const assertions (`as const`) for immutable values and literal types
- Leverage TypeScript's type narrowing instead of type assertions
- Use meaningful variable names instead of magic numbers - extract constants with descriptive names

### Modern JavaScript/TypeScript

- Use arrow functions for callbacks and short functions
- Prefer `for...of` loops over `.forEach()` and indexed `for` loops
- Use optional chaining (`?.`) and nullish coalescing (`??`) for safer property access
- Prefer template literals over string concatenation
- Use destructuring for object and array assignments
- Use `const` by default, `let` only when reassignment is needed, never `var`

### Async & Promises

- Always `await` promises in async functions - don't forget to use the return value
- Use `async/await` syntax instead of promise chains for better readability
- Handle errors appropriately in async code with try-catch blocks
- Don't use async functions as Promise executors

### React & JSX

- Use function components over class components
- Call hooks at the top level only, never conditionally
- Specify all dependencies in hook dependency arrays correctly
- Use the `key` prop for elements in iterables (prefer unique IDs over array indices)
- Nest children between opening and closing tags instead of passing as props
- Don't define components inside other components
- Use semantic HTML and ARIA attributes for accessibility:
  - Provide meaningful alt text for images
  - Use proper heading hierarchy
  - Add labels for form inputs
  - Include keyboard event handlers alongside mouse events
  - Use semantic elements (`<button>`, `<nav>`, etc.) instead of divs with roles

### Error Handling & Debugging

- Remove `console.log`, `debugger`, and `alert` statements from production code
- Throw `Error` objects with descriptive messages, not strings or other values
- Use `try-catch` blocks meaningfully - don't catch errors just to rethrow them
- Prefer early returns over nested conditionals for error cases

### Code Organization

- Keep functions focused and under reasonable cognitive complexity limits
- Extract complex conditions into well-named boolean variables
- Use early returns to reduce nesting
- Prefer simple conditionals over nested ternary operators
- Group related code together and separate concerns

### Security

- Add `rel="noopener"` when using `target="_blank"` on links
- Avoid `dangerouslySetInnerHTML` unless absolutely necessary
- Don't use `eval()` or assign directly to `document.cookie`
- Validate and sanitize user input

### Performance

- Avoid spread syntax in accumulators within loops
- Use top-level regex literals instead of creating them in loops
- Prefer specific imports over namespace imports
- Avoid barrel files (index files that re-export everything)
- Use proper image components (e.g., Next.js `<Image>`) over `<img>` tags

### Framework-Specific Guidance

**Next.js:**

- Use Next.js `<Image>` component for images
- Use `next/head` or App Router metadata API for head elements
- Use Server Components for async data fetching instead of async Client Components

**React 19+:**

- Use ref as a prop instead of `React.forwardRef`

**Solid/Svelte/Vue/Qwik:**

- Use `class` and `for` attributes (not `className` or `htmlFor`)

---

## Testing

- Write assertions inside `it()` or `test()` blocks
- Avoid done callbacks in async tests - use async/await instead
- Don't use `.only` or `.skip` in committed code
- Keep test suites reasonably flat - avoid excessive `describe` nesting

## When Oxlint Can't Help

Oxlint's linter will catch most issues automatically. Focus your attention on:

1. **Business logic correctness** - Oxlint can't validate your algorithms
2. **Meaningful naming** - Use descriptive names for functions, variables, and types
3. **Architecture decisions** - Component structure, data flow, and API design
4. **Edge cases** - Handle boundary conditions and error states
5. **User experience** - Accessibility, performance, and usability considerations
6. **Documentation** - Add comments for complex logic, but prefer self-documenting code

---

Most formatting and common issues are automatically fixed. Run `bun run format` and `bun run lint:fix` before committing to ensure compliance.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

---
inclusion: always
---

# Engineering Quality & Feature Workflow

## Required feature loop
For every feature or meaningful change, follow this sequence:

1. **Develop the feature** in the smallest coherent scope.
2. **Write unit/component tests** for the new behaviour and important edge cases.
3. **Run checks**: Vitest, ESLint, TypeScript, and production build.
4. **Verify rendering** in the browser at desktop and mobile sizes; check console errors, layout, interactions, keyboard use, and reduced-motion behaviour where relevant.
5. **Fix failures** and repeat steps 2–4 until all checks pass.
6. **Commit** one logical change using an atomic commit.

Do not commit unfinished work or claim a visual check was performed if no browser verification was available. If browser verification is unavailable, state that limitation explicitly.

## Tests
- Use Vitest and React Testing Library with jsdom for component/unit tests.
- Test user-visible behaviour, not implementation details.
- Cover rendering, accessible labels, interactions, empty states, and relevant edge cases.
- Mock browser-only animation/WebGL boundaries in unit tests; do not attempt to test actual GPU rendering in jsdom.
- Keep tests adjacent to the component/module as `*.test.ts` or `*.test.tsx`, unless a shared test utility belongs in `src/test`.
- Do not write snapshot-only tests as a substitute for behaviour tests.
- Do not weaken or delete a test just to make a check pass.

## Commands
Use the actual scripts defined in `package.json`. Expected scripts:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "lint": "eslint .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest"
  }
}
```

Before committing, run:

```bash
npm run test
npm run lint
npm run typecheck
npm run build
```

## ESLint and TypeScript
- Use the Next.js-compatible ESLint flat configuration.
- Keep TypeScript strict; avoid `any`, unsafe casts, ignored errors, and blanket lint disables.
- Fix root causes rather than suppressing rules.
- Any narrowly scoped suppression must include a short reason.

## Atomic commits
- One commit = one coherent change.
- Use Conventional Commit style, e.g. `feat(hero): add responsive hero section`, `test(catalogue): cover product filtering`, `fix(header): prevent mobile menu overflow`.
- Do not mix unrelated formatting, dependency upgrades, refactors, and features in one commit.
- Do not commit secrets, `.env` files, build output, generated screenshots, or local editor state.
- Review `git diff` and `git status` before committing.
- Never create a commit unless the checks for the changed scope pass.

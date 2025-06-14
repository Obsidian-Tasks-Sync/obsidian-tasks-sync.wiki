# Development Guide

## Overview

This page describes the technical foundation of the Obsidian Tasks Sync plugin. It includes details on the folder structure, development setup, tools used, and testing practices.

The plugin is written in **TypeScript** and built with **ESBuild**, with testing powered by **Vitest**. CI is handled via **GitHub Actions**.

---

## Folder Structure

```
obsidian-tasks-sync/
├── src/
│   ├── commands/          # Command Palette functions
│   ├── features/          # Feature modules (sync, adapter, etc.)
│   ├── infrastructure/    # Google API integration, storage
│   ├── models/            # Type definitions, data models
│   ├── plugin.ts          # Plugin entry point
├── test/                  # Unit tests with mocks
│   └── __mock__/obsidian.ts
├── .github/               # Issue and PR templates
├── esbuild.config.mjs     # Build configuration
├── vitest.config.ts       # Test configuration
├── package.json           # Project metadata and scripts
```

---

## Build and Run

To develop locally:

```bash
pnpm install
pnpm run dev
```

This uses `esbuild` to bundle the plugin and watches for changes. Output will be displayed in the terminal.

If you encounter errors:

```bash
pnpm add -D builtin-modules
pnpm run dev
```

---

## Command Palette Registration

New plugin features are exposed through the Command Palette using `addCommand`. Example:

```ts
plugin.addCommand({
  id: 'turn-into-google-task',
  name: 'Turn into Google Task',
  callback: () => { ... }
});
```

These commands are invoked by name or keybinding.

---

## Code Style & Linting

* Linter: [[ESLint](https://github.com/eslint/eslint)](https://github.com/eslint/eslint)
* Formatter: [[Prettier](https://github.com/prettier/prettier)](https://github.com/prettier/prettier)
* Hook manager: [[Husky](https://github.com/typicode/husky)](https://github.com/typicode/husky)

Run locally:

```bash
pnpm lint
pnpm format
```

Pre-commit hooks ensure consistent formatting and error prevention.

---

## Testing

We use [[Vitest](https://vitest.dev/)](https://vitest.dev/) for fast, Vite-native unit testing.

### Mocking Obsidian

Since Obsidian is not available outside the app, tests use a mocked interface:

```ts
// test/__mock__/obsidian.ts
export class Notice {
  constructor(msg: string) {
    console.log('Mock Notice:', msg);
  }
}
```

Test files import this version instead of the real Obsidian API.

### Running Tests

```bash
pnpm test
```

### Example Test

```ts
describe('TurnIntoGoogleTaskCommand', () => {
  it('creates a task', () => {
    const result = turnIntoGoogleTask('Write blog post');
    expect(result).toContain('[ ]');
  });
});
```

---

## CI with GitHub Actions

On every pull request:

* Install dependencies
* Lint
* Run tests
* Block merge if tests fail

Workflow file: `.github/workflows/test.yml`

---

## Contribution Setup

To contribute:

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Make changes
4. Run tests & lint
5. Open a Pull Request with description and link to relevant issue

See [[Contributing Guide](https://github.com/hong-sile/obsidian-tasks-sync/wiki/Contributing)](https://github.com/hong-sile/obsidian-tasks-sync/wiki/Contributing) for more.
---
name: ts-module-setup
description: "Set up a new TypeScript module project for npm publishing from the elzup/template-js-module template. Use when the user wants to create a new TypeScript module, start a new TS/JS library project, scaffold a dual ESM/CJS npm package, or says 'ts-module-setup', 'new ts module', 'create typescript module'. Template source is at ~/.ghq/github.com/elzup/template-js-module (GitHub elzup/template-js-module)."
---

# TypeScript Module Setup

Set up a new TypeScript module project from `elzup/template-js-module`. The template provides:

- Dual ESM + CJS build via TypeScript compiler
- TypeScript type declarations
- Vitest test suite with v8 coverage
- GitHub Actions CI (Node 18/20/22 matrix)
- pnpm, oxlint, Prettier, Renovate, Codecov

## Workflow

1. Gather project info from the user
2. Create the project (GitHub template or local copy)
3. Customize files (edit directly, no external script needed)
4. Install dependencies and verify

### Step 1: Gather Project Info

Ask the user for:

- **npm name**: npm package name (e.g. `my-lib`)
- **GitHub repo**: e.g. `elzup/my-lib`
- **Description**: one-line description
- **Author**: defaults to `elzup`
- **License**: defaults to `MIT`

### Step 2: Create the Project

**Option A: GitHub template** (recommended when user wants a new GitHub repo)

```bash
gh repo create <github-repo> --template elzup/template-js-module --public --clone
# Then move to ghq-managed path if needed:
ghq get <github-repo>
```

**Option B: Local copy** (when user wants offline setup or no GitHub repo yet)

```bash
cp -r ~/.ghq/github.com/elzup/template-js-module <target-dir>
cd <target-dir>
rm -rf .git .swc .claude node_modules lib coverage
git init
```

### Step 3: Customize

Edit the following files directly in the project directory. The template uses `TODO` as placeholders.

#### 3-1. `package.json`

Replace the following fields:

- `name` → npm name
- `version` → `0.0.0`
- `description` → description
- `author` → author
- `license` → license
- `repository` → `<github-repo>`
- `bugs.url` → `https://github.com/<github-repo>/issues`
- `homepage` → `https://github.com/<github-repo>#readme`

#### 3-2. `src/index.ts`

Replace with:

```ts
export {} from './unit.js'
```

#### 3-3. `src/unit.ts`

Clear the file (empty). User will write their own code here.

#### 3-4. `src/__test__/index.test.ts`

Replace with:

```ts
import { describe, expect, it } from 'vitest'

// import { } from '../index.js'

describe('TODO', () => {
  it.todo('implement tests')
})
```

#### 3-5. `readme.md`

Replace with:

```md
# <npm-name>

> <description>

## Install

\`\`\`
$ npm install <npm-name>
\`\`\`

## Usage

\`\`\`ts
import { } from '<npm-name>'
\`\`\`

## License

<license>
```

#### 3-6. `.gitignore`

Ensure the file contains at least:

```
node_modules
coverage
lib
```

### Step 4: Verify Setup

```bash
cd <project-dir>
pnpm install
pnpm test
pnpm build
```

Build and test will pass with the template structure. Inform the user of next steps:

1. Write TypeScript code in `src/unit.ts`
2. Export from `src/index.ts`
3. Write tests in `src/__test__/index.test.ts`
4. Run `pnpm build && pnpm test` to verify

## Key Files Reference

| File                         | Purpose                                    |
| ---------------------------- | ------------------------------------------ |
| `src/index.ts`               | Entry point (re-exports from modules)      |
| `src/unit.ts`                | TypeScript source code                     |
| `src/__test__/index.test.ts` | Vitest test suite                          |
| `tsconfig.json`              | TypeScript config (extends @elzup/tsconfig)|
| `vitest.config.ts`           | Vitest + v8 coverage config                |
| `package.json`               | npm package config (dual ESM/CJS exports)  |
| `.github/workflows/node.yml` | CI pipeline                                |

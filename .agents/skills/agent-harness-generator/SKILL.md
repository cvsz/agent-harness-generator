```markdown
# agent-harness-generator Development Patterns

> Auto-generated skill from repository analysis

## Overview
This skill provides guidance on contributing to the `agent-harness-generator` TypeScript codebase. It covers coding conventions, commit patterns, testing practices, and key workflows—especially for managing dependencies across a monorepo structure. The repository does not use a specific framework, but follows clear organizational and code style rules to ensure maintainability and consistency.

## Coding Conventions

- **File Naming:**  
  Use camelCase for file names.  
  _Example:_  
  ```
  agentHarnessGenerator.ts
  dependencyManager.test.ts
  ```

- **Import Style:**  
  Use relative imports for internal modules.  
  _Example:_  
  ```typescript
  import { updateDependencies } from './dependencyManager';
  ```

- **Export Style:**  
  Use named exports for functions and constants.  
  _Example:_  
  ```typescript
  // dependencyManager.ts
  export function updateDependencies() { ... }
  ```

- **Commit Messages:**  
  Follow [Conventional Commits](https://www.conventionalcommits.org/) with prefixes like `chore`.  
  _Example:_  
  ```
  chore: update vitest to v0.34.0 in all packages
  ```

## Workflows

### Multi-Package Dependency Upgrade
**Trigger:** When you need to update a dependency version (e.g., `vitest`, `vite`, `esbuild`) across all relevant packages in the monorepo.  
**Command:** `/upgrade-dependency-all`

1. **Identify** the dependency to upgrade (e.g., `vitest`, `vite`, `esbuild`).
2. **Update** the version in each affected `package.json` (and `package-lock.json` if present):
    - Root `package.json`
    - Each `packages/*/package.json`
    - Each `apps/*/package.json`
    - Corresponding `package-lock.json` files
3. **Repeat** for each relevant subdirectory/package.
4. **Commit** all updated `package.json` and lock files together with a summary of dependency changes.
    - _Example commit message:_  
      ```
      chore: upgrade vitest to v0.34.0 in root, apps, and packages
      ```
5. **Push** your changes and open a pull request if required.

#### Example: Upgrading `vitest` to `0.34.0`
```bash
# Manually update all relevant package.json files:
# - root/package.json
# - packages/*/package.json
# - apps/*/package.json

# Update lock files:
npm install

# Commit changes:
git add package.json package-lock.json packages/*/package.json apps/*/package.json apps/*/package-lock.json
git commit -m "chore: upgrade vitest to v0.34.0 in root, apps, and packages"
```

## Testing Patterns

- **Test File Naming:**  
  Test files follow the pattern `*.test.*` (e.g., `dependencyManager.test.ts`).

- **Framework:**  
  The specific testing framework is not detected, but tests are likely written in TypeScript and may use tools like `vitest` or `jest`.

- **Example Test File:**
  ```typescript
  // dependencyManager.test.ts
  import { updateDependencies } from './dependencyManager';

  describe('updateDependencies', () => {
    it('updates the correct package.json files', () => {
      // test implementation
    });
  });
  ```

## Commands

| Command                | Purpose                                                        |
|------------------------|----------------------------------------------------------------|
| /upgrade-dependency-all| Upgrade a dependency across all packages and apps in the monorepo |

```

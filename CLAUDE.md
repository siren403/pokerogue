<!--
SPDX-FileCopyrightText: 2024-2025 Pagefault Games

SPDX-License-Identifier: CC-BY-NC-SA-4.0
-->

# PokéRogue - AI Assistant Developer Guide

This document provides comprehensive guidance for AI assistants working on the PokéRogue codebase. It covers architecture, conventions, workflows, and best practices specific to this project.

## Table of Contents

- [Project Overview](#project-overview)
- [Language Guidelines](#language-guidelines)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Development Environment](#development-environment)
- [Code Organization](#code-organization)
- [Development Workflows](#development-workflows)
- [Testing Conventions](#testing-conventions)
- [Code Quality & Style](#code-quality--style)
- [Common Patterns](#common-patterns)
- [Git Workflow](#git-workflow)
- [Important Files](#important-files)
- [Best Practices for AI Assistants](#best-practices-for-ai-assistants)

---

## Project Overview

**PokéRogue** is a browser-based Pokémon fangame heavily inspired by the roguelite genre. It's built with TypeScript using the Phaser game framework and features endless battles, item collection, biome exploration, trainer battles, and more.

### Key Facts
- **License**: AGPL-3.0-only (source code), CC-BY-NC-SA-4.0 (documentation)
- **Version**: 1.11.3
- **Node Version**: >=24.9.0
- **Package Manager**: pnpm 10.x
- **Main Branch**: `beta`
- **Target Platform**: Browser (desktop and mobile)

---

## Language Guidelines

### For Korean-Speaking Users

When working with Korean-speaking developers:
- **AI responses**: Provide responses in Korean (한국어로 답변)
- **Commit messages**: Write in Korean (커밋 메시지 한국어 작성)
- **Code and comments**: Keep in English for international consistency
- **Documentation files**: Keep in English (CLAUDE.md, README.md, etc.)
- **Only user-facing responses**: Switch to Korean for explanations and conversations

This maintains code consistency with the international codebase while providing accessible communication for Korean developers.

**Example:**
```typescript
// ✅ Code and comments remain in English
/**
 * Applies burn status effect to the target Pokemon
 */
function applyBurn(target: Pokemon): boolean {
  // English comments
}
```

```bash
# ✅ Commit message in Korean for Korean-speaking users
git commit -m "[기능] 화상 상태 효과 적용 로직 추가"
```

**AI Response to Korean user:** "이 함수는 대상 포켓몬에게 화상 상태를 적용합니다. 코드는 영어로 작성하되, 설명은 한국어로 드리겠습니다."

### For All Users (Default)

- **Code**: English only
- **Comments**: English only (TSDoc format)
- **Commit messages**: English (Korean for Korean-speaking users)
- **Documentation**: English only
- **PR descriptions**: English only
- **Issue discussions**: English (unless in localization context)

The project uses i18next for internationalization. All user-facing text should use translation keys, not hardcoded strings.

**Note**: Korean-speaking contributors may write commit messages in Korean for their personal branches, but should use English for public PRs to the main repository.

---

## Tech Stack

### Core Technologies
- **TypeScript** (ES2023, target ES2022)
- **Phaser** 3.90.0 (game framework)
- **Vite** 7.x (build tool and dev server)
- **Vitest** 4.x (testing framework)

### Development Tools
- **Biome** 2.3.8 (linting and formatting)
- **Lefthook** 2.0.9 (git hooks)
- **dependency-cruiser** (dependency validation)
- **TypeDoc** (documentation generation)
- **ls-lint** (file naming validation)

### Key Libraries
- **i18next** (internationalization)
- **phaser3-rex-plugins** (UI utilities)
- **jsdom** (DOM testing)
- **msw** (API mocking)

---

## Repository Structure

```
pokerogue/
├── .devcontainer/          # Dev container configuration
├── .github/
│   ├── workflows/          # CI/CD workflows
│   │   ├── linting.yml     # Biome, typecheck, dependency-cruiser
│   │   ├── tests.yml       # Vitest tests (5 shards)
│   │   ├── deploy.yml      # Deployment workflows
│   │   └── github-pages.yml # TypeDoc generation
│   └── test-filters.yml    # Path filters for test runs
├── assets/                 # Game assets (git submodule)
├── docs/                   # Developer documentation
│   ├── comments.md         # TSDoc commenting guidelines
│   ├── linting.md          # Biome usage
│   ├── localization.md     # i18n guidelines
│   ├── enemy-ai.md         # AI move selection
│   └── podman.md           # Container setup
├── locales/                # Translations (git submodule)
├── scripts/                # Build and utility scripts
├── src/                    # Source code (see details below)
├── test/                   # Test files (mirrors src/ structure)
├── typedoc/                # Generated documentation
├── biome.jsonc             # Linting/formatting rules
├── lefthook.yml            # Git hooks configuration
├── tsconfig.json           # TypeScript configuration
├── vite.config.ts          # Vite build configuration
├── vitest.config.ts        # Vitest test configuration
└── package.json            # Dependencies and scripts
```

### Source Code Structure (`src/`)

```
src/
├── @types/                 # TypeScript type definitions
├── configs/
│   └── inputs/             # Controller and keyboard configurations
├── constants/              # Game constants
├── data/                   # Game data and mechanics
│   ├── abilities/          # Pokémon abilities
│   ├── balance/            # Balance configuration
│   ├── moves/              # Move implementations
│   ├── mystery-encounters/ # Mystery encounter system
│   ├── pokemon/            # Pokémon data
│   ├── pokemon-forms/      # Alternate forms
│   ├── trainers/           # Trainer configurations
│   └── ...
├── enums/                  # Enumerations (MoveId, AbilityId, etc.)
├── field/                  # Battle field mechanics
├── global-vars/            # Global variables
├── modifier/               # Item and modifier system
├── phases/                 # Battle phase system
├── plugins/                # Vite and API plugins
├── queues/                 # Queue systems
├── sprites/                # Sprite handling
├── system/                 # Save system, settings, migrations
├── ui/                     # UI components and handlers
│   ├── battle-info/        # Battle UI elements
│   ├── containers/         # UI containers
│   ├── handlers/           # UI event handlers
│   ├── settings/           # Settings UI
│   └── utils/              # UI utilities
├── utils/                  # Utility functions
├── battle-scene.ts         # Main battle scene
├── overrides.ts            # Testing overrides (IMPORTANT!)
└── main.ts                 # Application entry point
```

---

## Development Environment

### Prerequisites
1. **Node.js** >=24.9.0
2. **pnpm** 10.x
3. Forked and cloned repository

### Setup Commands
```bash
# Install dependencies
pnpm install

# Start development server (runs at localhost:8000)
pnpm start:dev

# For devcontainer/podman environments
pnpm start:podman
```

### Development Scripts
```bash
# Development
pnpm start:dev          # Dev mode with hot reload
pnpm start:beta         # Beta mode
pnpm start:prod         # Production mode

# Building
pnpm build              # Production build
pnpm build:dev          # Development build
pnpm build:beta         # Beta build

# Testing
pnpm test               # Run all tests
pnpm test:silent        # Run tests (suppress passing)
pnpm test:watch         # Watch mode with coverage
pnpm test:create        # Create new test file

# Code Quality
pnpm biome              # Lint changed files
pnpm biome:all          # Lint all files
pnpm biome:staged       # Lint staged files (pre-commit)
pnpm typecheck          # Type checking
pnpm depcruise          # Dependency validation

# Documentation
pnpm typedoc            # Generate TypeDoc

# Submodules
pnpm update-locales     # Update locales submodule
pnpm update-assets      # Update assets submodule
pnpm update-submodules  # Update both
```

---

## Code Organization

### Path Aliases (tsconfig.json)

The project uses TypeScript path aliases for cleaner imports:

```typescript
import { AbilityId } from "#enums/ability-id";
import { MoveId } from "#enums/move-id";
import { SpeciesId } from "#enums/species-id";
import type { Pokemon } from "#field/pokemon";
import type { Move } from "#data/move";
```

**Path Mapping:**
- `#abilities/*` → `src/data/abilities/`
- `#api/*` → `src/plugins/api/`
- `#balance/*` → `src/data/balance/`
- `#constants/*` → `src/constants/`
- `#enums/*` → `src/enums/`
- `#field/*` → `src/field/`
- `#modifiers/*` → `src/modifier/`
- `#moves/*` → `src/data/moves/`
- `#mystery-encounters/*` → `src/data/mystery-encounters/`
- `#phases/*` → `src/phases/`
- `#sprites/*` → `src/sprites/`
- `#system/*` → `src/system/`
- `#trainers/*` → `src/data/trainers/`
- `#types/*` → `src/@types/`
- `#ui/*` → `src/ui/`
- `#utils/*` → `src/utils/`
- `#data/*` → `src/data/`
- `#test/*` → `test/`
- `#app/*` → `src/`

**Always use these aliases** instead of relative imports.

---

## Development Workflows

### Making Code Changes

1. **Read Before Modifying**
   - NEVER propose changes to code you haven't read
   - Use the Read tool to understand existing implementation
   - Check related test files to understand expected behavior

2. **Use Overrides for Testing**
   - Modify `src/overrides.ts` to test scenarios
   - Example:
   ```typescript
   const overrides = {
     ABILITY_OVERRIDE: AbilityId.DROUGHT,
     ENEMY_MOVESET_OVERRIDE: MoveId.WATER_GUN,
     ENEMY_LEVEL_OVERRIDE: 5,
   } satisfies Partial<InstanceType<typeof DefaultOverrides>>;
   ```
   - **IMPORTANT**: Never commit changes to `src/overrides.ts`!

3. **Manual Testing**
   - Start dev server: `pnpm start:dev`
   - Use overrides to create test scenarios
   - Test edge cases and interactions
   - Use dev save file: `test/test-utils/saves/everything.prsv`

4. **Write Tests**
   - Create test file: `pnpm test:create`
   - Tests should be deterministic (no random failures)
   - Write unit tests (one concept per test)
   - Test edge cases
   - Follow existing test patterns

5. **Run Quality Checks**
   ```bash
   pnpm test:silent          # Run all tests
   pnpm typecheck            # Type checking
   pnpm biome                # Lint changed files
   ```

---

## Testing Conventions

### Test Structure

Tests use **Vitest** and follow this pattern:

```typescript
import { GameManager } from "#test/test-utils/game-manager";
import Phaser from "phaser";
import { afterEach, beforeAll, beforeEach, describe, expect, test } from "vitest";

describe("Feature Name", () => {
  let phaserGame: Phaser.Game;
  let game: GameManager;

  beforeAll(() => {
    phaserGame = new Phaser.Game({
      type: Phaser.HEADLESS,
    });
  });

  afterEach(() => {
    game.phaseInterceptor.restoreOg();
  });

  beforeEach(() => {
    game = new GameManager(phaserGame);
    game.override
      .battleStyle("single")
      .enemyLevel(5)
      .enemySpecies(SpeciesId.MAGIKARP)
      .enemyAbility(AbilityId.BALL_FETCH);
  });

  test("specific behavior", async () => {
    await game.classicMode.startBattle([SpeciesId.PIKACHU]);

    game.move.select(MoveId.TACKLE);
    await game.toEndOfTurn();

    expect(game.field.getEnemyPokemon().hp).toBeLessThan(game.field.getEnemyPokemon().getMaxHp());
  });
});
```

### Testing Best Practices

1. **Deterministic Tests**
   - Force random outcomes when needed
   - Override abilities/moves to ensure specific behavior
   - Never rely on RNG for test outcomes

2. **Test Organization**
   - Mirror source file structure in `test/` directory
   - Group related tests in `describe` blocks
   - Use clear, descriptive test names

3. **Test Coverage**
   - Test edge cases
   - Test error conditions
   - Test interactions between systems
   - Use `it.todo` for planned tests

4. **Running Tests**
   - `pnpm test` - All tests
   - `pnpm test:silent` - Suppress passing tests
   - `pnpm test:silent <keyword>` - Filter by keyword
   - Tests run in 5 shards on CI

---

## Code Quality & Style

### Linting with Biome

**Biome** is the project's linter and formatter (replaces ESLint + Prettier).

#### Key Rules
- **Formatting**: 120 char line width, 2-space indentation, double quotes
- **Imports**: Auto-organize, use `import type` for types
- **No unused variables/imports** (error level)
- **No double equals** - Use `===` and `!==`
- **Use explicit length checks** - `arr.length > 0` instead of `arr.length`
- **No non-null assertions** in non-test files (warn level)
- **No void** (warn level, transitioning to error)
- **No namespace imports** for performance

#### Running Biome
```bash
pnpm biome              # Check changed files
pnpm biome:all          # Check all files
pnpm biome:staged       # Check staged files (pre-commit hook)
pnpm exec biome check --write --changed  # Fix issues
```

### TypeScript Configuration

- **Target**: ES2023
- **Module**: ES2022
- **Strict Mode**: Partial (transitioning to full)
- **strictNullChecks**: Enabled
- **Source Maps**: Disabled for performance

### Commenting Guidelines (TSDoc)

Use **TSDoc** for all public APIs:

```typescript
/**
 * Brief description of the function
 * @param user - The {@linkcode Pokemon} using the move
 * @param target - The {@linkcode Pokemon} being targeted
 * @param move - The {@linkcode Move} being used
 * @returns `true` if successful, `false` otherwise
 */
function applyEffect(user: Pokemon, target: Pokemon, move: Move): boolean {
  // Implementation
}
```

**Rules:**
- Document all functions, classes, methods, properties
- Use `{@linkcode Type}` for type references
- Use dashes (` - `) between parameter names and descriptions
- Explain **why**, not **what** (code explains what)
- Don't over-comment obvious code
- Mark unclear code as TODO, don't guess

### Licensing

All source files must include SPDX headers:

```typescript
/*
 * SPDX-FileCopyrightText: 2024-2025 Pagefault Games
 *
 * SPDX-License-Identifier: AGPL-3.0-only
 */
```

Markdown files:
```markdown
<!--
SPDX-FileCopyrightText: 2024-2025 Pagefault Games

SPDX-License-Identifier: CC-BY-NC-SA-4.0
-->
```

---

## Common Patterns

### Battle Phase System

PokéRogue uses a **phase-based architecture** for battle flow:

- `phases/` directory contains all battle phases
- Each phase extends `BattlePhase` or a specialized base class
- Phases execute sequentially
- Use `game.phaseInterceptor` in tests to control phase flow

### Ability & Move Implementation

```typescript
// Abilities extend AbAttr classes
export class MyCustomAbilityAttr extends AbAttr {
  /**
   * Description of what the ability does
   */
  apply(pokemon: Pokemon, ...args): boolean {
    // Implementation
  }
}

// Moves use MoveAttr classes
export class MyCustomMoveAttr extends MoveEffectAttr {
  /**
   * Description of move effect
   */
  apply(user: Pokemon, target: Pokemon, move: Move, args: any[]): boolean {
    // Implementation
  }
}
```

### Enums

Large enums (MoveId, AbilityId, SpeciesId) don't use enum initializers for brevity:

```typescript
export enum MoveId {
  NONE,
  POUND,
  KARATE_CHOP,
  // ...
}
```

### Data Organization

- **Static Data**: `src/data/` (moves, abilities, Pokémon stats)
- **Enums**: `src/enums/` (IDs and constants)
- **Balance**: `src/data/balance/` (tuning values)
- **Modifiers**: `src/modifier/` (items, berries, held items)

---

## Git Workflow

### Branch Strategy
- **Main branch**: `beta`
- Feature branches: `feature/description`
- Hotfix branches: `hotfix*`

### Commit Messages
- Follow existing style (check `git log`)
- Be descriptive but concise
- Format: `[Category] Brief description (#PR_NUMBER)`
- Categories: Balance, Ability, Move, UI/UX, Battle, Deps, etc.

### Pre-commit Hooks (Lefthook)

Automatically runs on `git commit`:
1. `pnpm biome:staged` - Lints and formats staged files
2. `pnpm exec ls-lint` - Validates file naming

**Hook will block commit if errors exist.** Fix errors or use `git commit --no-verify` (not recommended).

### Pull Requests

1. Fork the repository
2. Create feature branch
3. Make changes with tests
4. Ensure all checks pass:
   - Linting (Biome)
   - Type checking (tsc)
   - Dependency validation (dependency-cruiser)
   - Tests (Vitest)
   - REUSE compliance
5. Submit PR to `beta` branch
6. Respond to review feedback

---

## Important Files

### Configuration Files
- **biome.jsonc**: Linting and formatting rules
- **tsconfig.json**: TypeScript configuration and path aliases
- **vite.config.ts**: Build configuration
- **vitest.config.ts**: Test configuration
- **lefthook.yml**: Git hooks configuration
- **.dependency-cruiser.cjs**: Dependency validation rules

### Documentation
- **CONTRIBUTING.md**: Contributor guidelines
- **docs/comments.md**: TSDoc commenting standards
- **docs/linting.md**: Biome usage guide
- **docs/localization.md**: i18n guidelines
- **docs/enemy-ai.md**: AI move selection system

### Development Files
- **src/overrides.ts**: Testing overrides (NEVER commit changes!)
- **test/test-utils/saves/everything.prsv**: Dev save file
- **package.json**: Scripts and dependencies

---

## Best Practices for AI Assistants

### Do's ✅

1. **Always read files before modifying**
   - Use Read tool first
   - Understand context and existing patterns
   - Check related tests

2. **Use path aliases consistently**
   - `#enums/move-id` not `../../enums/move-id`
   - Follow tsconfig.json mappings

3. **Write deterministic tests**
   - Override random behavior
   - Force specific outcomes
   - Test edge cases

4. **Follow existing patterns**
   - Match code style of surrounding code
   - Use similar structures for similar features
   - Extend existing base classes

5. **Add TSDoc comments**
   - Document public APIs
   - Use `{@linkcode}` for type references
   - Explain why, not what

6. **Keep changes minimal**
   - Only change what's necessary
   - Don't refactor unrelated code
   - Avoid premature abstractions

7. **Test thoroughly**
   - Manual testing with overrides
   - Automated tests for new features
   - Run `pnpm test:silent` before committing

8. **Respect licenses**
   - Include SPDX headers in new files
   - Follow AGPL-3.0 for source
   - Follow CC-BY-NC-SA-4.0 for docs

### Don'ts ❌

1. **Never commit `src/overrides.ts` changes**
   - This file is for local testing only
   - Keep it empty in commits

2. **Don't use relative imports**
   - Use path aliases instead
   - Example: `#enums/move-id` not `../enums/move-id`

3. **Don't skip type checking**
   - Run `pnpm typecheck` before committing
   - Fix all TypeScript errors

4. **Don't ignore linting errors**
   - Fix Biome errors, don't disable rules
   - Use disable comments sparingly

5. **Don't over-engineer**
   - Keep solutions simple
   - Don't add unnecessary abstractions
   - Don't add features not requested

6. **Don't write non-deterministic tests**
   - Override RNG
   - Force specific outcomes
   - Never rely on luck

7. **Don't modify unrelated code**
   - Stay focused on the task
   - Don't refactor surrounding code
   - Don't add "improvements" not requested

8. **Don't break backwards compatibility**
   - Consider save file compatibility
   - Don't change public APIs without coordination
   - Test with existing saves

### Security Considerations

- **No command injection**: Sanitize user input in scripts
- **No XSS**: Escape HTML in UI components
- **No SQL injection**: Not applicable (no database)
- **Validate data**: Check save file data before use
- **No secrets**: Never commit API keys or credentials

### Performance Considerations

- **Bundle size**: Keep imports minimal, avoid namespace imports
- **String operations**: Concatenation (`+`) is faster than templates
- **Delete operator**: Avoid `delete`, use `undefined` assignment
- **Event handlers**: Clean up listeners to prevent memory leaks

---

## Getting Help

When stuck or unsure:

1. Check existing similar implementations
2. Review test files for usage examples
3. Check documentation in `docs/` folder
4. Look at TypeDoc: `pnpm typedoc` then open `typedoc/index.html`
5. Search issues on GitHub
6. Ask in **#dev-corner** on Discord

---

## Quick Reference Card

```bash
# Setup
pnpm install && pnpm start:dev

# Development
pnpm start:dev              # Start dev server
pnpm test:silent <filter>   # Run tests
pnpm typecheck              # Check types
pnpm biome                  # Lint/format

# Testing
# Edit src/overrides.ts for manual testing
# Use test/test-utils/saves/everything.prsv for unlocks
pnpm test:create            # Create new test

# Pre-commit
pnpm biome:staged           # Runs automatically
pnpm test:silent            # Run before committing
```

**Most Common Commands:**
1. `pnpm start:dev` - Start development
2. `pnpm test:silent` - Run tests
3. `pnpm biome` - Fix linting
4. `pnpm typecheck` - Check types

---

## Version Information

- **Last Updated**: 2025-12-10
- **PokéRogue Version**: 1.11.3
- **Node Version**: >=24.9.0
- **pnpm Version**: 10.24.0
- **TypeScript**: 5.9.3
- **Biome**: 2.3.8

For the most up-to-date information, always check:
- package.json for versions
- CONTRIBUTING.md for contribution guidelines
- docs/ folder for detailed documentation

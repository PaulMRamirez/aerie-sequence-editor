# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PlanDev Sequence Editor is a web-based editor for creating and editing sequences used in NASA's PlanDev mission planning system. It provides a dual-pane interface with a custom sequence language editor (top) and a Seq JSON preview (bottom), supporting real-time conversion between the two formats.

## Tech Stack

- **Framework**: SvelteKit 1.x with static adapter
- **Language**: TypeScript (strict mode)
- **Build Tool**: Vite
- **Editor**: CodeMirror 6 with custom sequence language support
- **UI**: @nasa-jpl/stellar design system
- **Testing**: Playwright (e2e), Vitest (unit)
- **Linting**: ESLint + Prettier

## Project Structure

```
src/
├── routes/           # SvelteKit routes (+page.svelte is the main editor)
├── lib/              # Svelte components (tooltips)
├── utilities/        # Core logic for sequence processing
│   ├── command-dictionary.ts   # AMPCS command dictionary parsing
│   ├── from-seq-json.ts        # Seq JSON to sequence conversion
│   ├── to-seq-json.ts          # Sequence to Seq JSON conversion
│   ├── sequence-completion.ts  # Autocomplete for sequence editor
│   ├── sequence-linter.ts      # Linting for sequence editor
│   ├── sequence-tooltip.ts     # Tooltips for sequence editor
│   └── seq-json-linter.ts      # Linting for Seq JSON editor
└── css/              # Stylesheets

codemirror-lang-sequence/   # Custom CodeMirror language package (local)
├── src/
│   ├── index.ts              # Language definition entry point
│   └── sequence.grammar      # Lezer grammar for sequence language
└── test/                     # Grammar tests

tests/                # Playwright e2e tests
```

## Common Commands

```bash
# Development
npm install          # Install dependencies
npm run dev          # Start dev server

# Quality checks
npm run check        # TypeScript type checking
npm run lint         # ESLint + Prettier check
npm run format       # Auto-format with Prettier

# Testing
npm run test         # Run Playwright e2e tests
npm run test:unit    # Run Vitest unit tests

# Build
npm run build        # Production build
npm run preview      # Preview production build
```

## Key Dependencies

- `@nasa-jpl/plandev-ampcs`: AMPCS command dictionary parsing library
- `@nasa-jpl/seq-json-schema`: Seq JSON schema definitions
- `@nasa-jpl/stellar`: NASA JPL design system components
- `codemirror-lang-sequence`: Local package defining the custom sequence language grammar

## Code Style

- Prettier config: single quotes, no semicolons at statement end, 120 char line width, trailing commas
- Use `<svelte:options immutable={true} />` in Svelte components
- TypeScript strict mode is enabled
- Svelte files use `lang="ts"` in script blocks

## Architecture Notes

- The main editor component (`src/routes/+page.svelte`) creates two CodeMirror instances:
  - Top pane: Sequence editor with custom language, linting, completion, and tooltips
  - Bottom pane: Read-only Seq JSON preview with JSON linting
- Command dictionary is optional; when loaded, it enables enhanced autocomplete, validation, and tooltips
- Changes in the sequence editor are debounced (250ms) before updating the Seq JSON preview
- The custom sequence grammar is defined in `codemirror-lang-sequence/src/sequence.grammar` using Lezer

# Claude Code Standards

Template for optimizing Claude Code projects with automated tools and architecture guidelines.

## What's Included

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Architecture rules Claude Code reads automatically every session |
| `.eslintrc.json` | JavaScript code quality rules |
| `.prettierrc` | Consistent code formatting |
| `.editorconfig` | Editor-level formatting consistency |
| `.github/workflows/ci.yml` | Auto-run lint + validation on push/PR |
| `.github/workflows/lighthouse.yml` | Performance & accessibility audits |
| `.github/dependabot.yml` | Auto-update dependencies weekly |
| `.github/PULL_REQUEST_TEMPLATE.md` | Standardized PR format |

## How to Use

### Option 1: Copy into existing project
```bash
# From your project root:
cp -r /path/to/claude-code-standards/{CLAUDE.md,.eslintrc.json,.prettierrc,.editorconfig,.github,.gitignore} .
npm install --save-dev eslint prettier
```

### Option 2: Use as template for new projects
1. Click "Use this template" on GitHub
2. Create your new repo
3. Start coding with standards enforced

## Standards Enforced

### Architecture (CLAUDE.md)
- SOLID principles
- Clean Architecture layers
- Single Responsibility per file
- ES6 modules, no globals
- Max 300 lines per file, 30 lines per function

### Code Quality (ESLint)
- No `var`, prefer `const`
- Strict equality (`===`)
- No unused variables
- No `console.log` in production
- Complexity limits

### Formatting (Prettier)
- Single quotes
- 2-space indentation
- Trailing commas
- 100 character line width

### CI/CD (GitHub Actions)
- ESLint + Prettier check on every push
- HTML validation
- Lighthouse performance audits
- Dependabot for dependency updates

## Commands

```bash
npm run lint        # Check for code issues
npm run lint:fix    # Auto-fix code issues
npm run format      # Format all files
npm run validate    # Run all checks
```

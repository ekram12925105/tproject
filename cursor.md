# Cursor

This project uses Cursor for development.

## Project

- Workspace: `tproject`
- Runtime: Node.js
- Language: TypeScript
- Module system: ES modules (`"type": "module"`)
- Package manager: npm

## Tech stack

| Layer | Choice |
| --- | --- |
| Runtime | Node.js (LTS) |
| Language | TypeScript |
| Execution | `tsx` for local run / watch |
| Build | `tsc` (TypeScript compiler) |
| Linting | ESLint |
| Formatting | Prettier |
| Testing | Vitest |
| HTTP (when needed) | Fastify |
| Env | `dotenv` + typed config |
| Validation | Zod |

## Conventions

- Source lives in `src/`
- Compiled output in `dist/`
- Prefer typed APIs, no implicit `any`
- Use `async`/`await` over raw callbacks
- Keep secrets in `.env`, never commit them

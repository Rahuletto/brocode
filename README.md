# Bro Code.
Encode your secrets to a dishwasher sound. Literally lol

## Demo
https://github.com/user-attachments/assets/ff22512f-ddcb-4800-9624-f3d55c4e9823

## Encoded Audio
https://github.com/user-attachments/assets/a6054fc1-bf3a-4bd5-b7bd-24f8e6c8d917


## Development

Install dependencies with `bun install`, then use the Oxc toolchain:

- `bun run lint` — lint with oxlint
- `bun run lint:fix` — apply oxlint autofixes
- `bun run format` — format with oxfmt
- `bun run format:check` — verify formatting with oxfmt

The legacy `.eslintrc.cjs` and ESLint devDependencies are retained (no scripts or CI reference
them anymore, but removing them is outside this tooling migration). Existing build, dev, start,
and typecheck scripts are unchanged.

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Repo Notes

- Use Bun. Do not introduce npm, yarn, or pnpm lockfiles.
- Apps live in `apps/meterbardev`, `apps/macsweepdev`,
  `apps/opentvtrackerdev`, and `apps/openfocusdev`.
- Shared page code lives in `packages/landing`; shared shadcn/ui components live in `packages/ui`.
- Keep landing pages visually consistent by changing product content in
  `packages/landing/src/products/`: one file per product (`meterbar.ts`,
  `macsweep.ts`, `openfocus.ts`, `opentv.ts`), plus `shared.ts` for copy shared
  across products and `index.ts` as the barrel.
- Run shadcn from one app directory, for example `cd apps/meterbardev && bunx --bun shadcn@latest add card`.

## Claude model routing

- Standard implementation: Claude Sonnet 5.5.
- Big implementation (large or cross-cutting changes) and planning: Claude Opus 5.5 or newer.
- Audits, major or minor: the latest Claude Opus (5.5 today). Councils: Claude Opus 5.5, Gemini 4 Neon and GPT-6.3 Astra. Auditors never implement or edit code.

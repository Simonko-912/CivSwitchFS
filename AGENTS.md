# AGENTS.md

Repository instructions for contributors and agents working on CivSwitch FS.

## Layout

- `src/core.js` + `src/core/` — payload source. `payload.js` at the root is built output, do not hand-edit it.
- `tools/` — build and delivery scripts (`build.mjs`, `bundle.mjs`, `check.mjs`, `send.mjs`, `persist*.mjs`).
- `persist/` — persistence-stage modules shipped alongside the payload.
- `examples/` — follow-up payload examples using the `globalThis.fspSrv` handle.

## Commands

- `npm run build` — rebuild `payload.js` from `src/` (esbuild).
- `npm run check` — validate the built payload.
- `npm run send` — deliver payload to a connected Switch.
- Requires Node >= 20. No other runtime dependencies.

## Conventions

- After changing anything under `src/`, run `npm run build` and commit the regenerated `payload.js` in the same commit.
- Keep follow-up payloads small and idempotent; the Switch can drop `fspSrv` between boots.
- Update `HOW_IT_WORKS.md` when loader timing or session-promotion behavior changes.

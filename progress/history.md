# Bitácora histórica (append-only)

> Cada vez que se cierra una sesión, su resumen se añade aquí.
> No edites entradas anteriores. Solo añades al final.

---

## 2026-07-05 — Bootstrap del harness React + opencode

- **Agente:** humano + opencode (modo build, sin rol leader).
- **Cambios:** migración del harness desde Python+Claude Code a
  React+Vite+TypeScript+opencode. Eliminados `src/*.py`, `tests/*.py`,
  `CLAUDE.md`, `.opencode/package.json`, `.opencode/node_modules/`.
  Renombrado `.opencode/agents/` → `.opencode/agent/`. Añadidos
  `opencode.json`, `package.json`, `tsconfig.json`, `vite.config.ts`,
  `eslint.config.js`, `index.html`, `src/main.tsx`, `src/App.tsx`
  (placeholder), `tests/setup.ts`, `tests/smoke.test.ts`. Reescritos
  `init.sh`, `AGENTS.md`, `CHECKPOINTS.md`, `feature_list.json`,
  `docs/architecture.md`, `docs/conventions.md`, `docs/verification.md`,
  `.opencode/agent/{leader,implementer,reviewer}.md`,
  `.opencode/settings.json`, `.gitignore`, `README.md`.
- **Resultado:** `./init.sh` debe terminar verde. Smoke test (1 caso)
  debe pasar. `npm run dev` debe abrir la app mostrando "harness ready".

## 2026-07-05 — Skill `frontend-design` añadida al implementer

- **Agente:** humano.
- **Cambios:** añadida `.opencode/skill/frontend-design/SKILL.md` con la
  skill de anthropics (dirección estética, tipografía, color, motion,
  composición, complejidad proporcional a la visión). `skill: true`
  activado en el frontmatter de `implementer.md` y en
  `opencode.json::agent.implementer.tools`. `implementer.md` ahora
  carga la skill cuando la feature toca UI. `leader.md` sabe que el
  implementer la tiene y la menciona al delegar. `AGENTS.md` y
  `README.md` actualizados para reflejar la nueva carpeta
  `.opencode/skill/`.
- **Resultado:** `./init.sh` sigue verde. La skill está disponible
  para features con superficie visible.

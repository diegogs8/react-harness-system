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

## 2026-07-12 — Skills migradas a `.agents/skills/` (vercel + frontend-design oficiales)

- **Agente:** humano.
- **Cambios:** la skill `.opencode/skill/frontend-design/` creada en la
  sesión anterior fue eliminada por el humano. En su lugar se adoptan las
  skills oficiales en `.agents/skills/`:
  - `.agents/skills/vercel-react-best-practices/SKILL.md` (+ `AGENTS.md`
    con la guía completa de 70+ reglas: waterfalls, bundle, re-renders,
    rendering, JS perf).
  - `.agents/skills/frontend-design/SKILL.md` (anthropics, sin mi envoltorio).
  
  `implementer.md` reescrito para cargar `vercel-react-best-practices`
  siempre que la feature toque código React, y `frontend-design` cuando
  además haya superficie visible nueva. `leader.md` actualizado para
  indicar al implementer qué skills cargar según la tarea. `AGENTS.md`
  y `README.md` apuntan ahora a `.agents/skills/`. Eliminada la carpeta
  vacía `.opencode/skill/`.
- **Resultado:** `./init.sh` debe seguir verde; las skills se descubren
  automáticamente desde `.agents/skills/`.

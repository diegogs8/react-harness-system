# CHECKPOINTS — Evaluación del estado final

> En sistemas multi-agente no se evalúa el camino, se evalúa el destino.
> Estos son los checkpoints objetivos que un juez (humano o IA) puede usar
> para decidir si el proyecto está sano.

## C1 — El arnés está completo

- [ ] Existen los archivos base: `AGENTS.md`, `init.sh`, `feature_list.json`,
      `progress/current.md`, `opencode.json`, `package.json`.
- [ ] Existen los docs: `docs/architecture.md`, `docs/conventions.md`,
      `docs/verification.md`.
- [ ] Existen los subagentes: `.opencode/agent/{leader,implementer,reviewer}.md`.
- [ ] `./init.sh` termina con exit code 0.

## C2 — El estado es coherente

- [ ] Como mucho una feature en `in_progress` en `feature_list.json`.
- [ ] Toda feature `done` tiene tests asociados que pasan.
- [ ] `progress/current.md` está vacío o describe la sesión activa
      (no contiene basura de sesiones anteriores).

## C3 — El código respeta la arquitectura

- [ ] `src/` solo contiene carpetas previstas en `docs/architecture.md`
      (`components/`, `hooks/`, `services/`, `domain/`).
- [ ] `package.json` no tiene dependencias no documentadas. Toda dep nueva
      debe aparecer en `feature_list.json` con justificación.
- [ ] No hay `console.log` sueltos para debug, ni TODOs sin contexto.

## C4 — La verificación es real

- [ ] `tests/` tiene al menos un test por módulo / componente público de `src/`.
- [ ] Los tests usan queries accesibles de `@testing-library/react`.
- [ ] `npm test` muestra > 0 tests y todos verdes.
- [ ] `npx tsc --noEmit` no reporta errores.
- [ ] `npm run lint` pasa sin warnings.

## C5 — La sesión se cerró bien

- [ ] No hay archivos sin trackear sospechosos (`*.tmp`, `dist/`,
      `node_modules/` fuera del `.gitignore`).
- [ ] `progress/history.md` tiene una entrada por la última sesión.
- [ ] La última feature trabajada está reflejada en su estado correcto.

---

**Cómo usar este archivo:** un agente revisor (`.opencode/agent/reviewer.md`)
recorre cada checkbox, marca `[x]` o `[ ]`, y rechaza el cierre de sesión
si quedan boxes vacíos en C1-C5.

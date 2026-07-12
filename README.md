# react-harness-template

Plantilla reutilizable de **Harness Engineering** para proyectos
**React + Vite + TypeScript** orquestados con **[opencode](https://opencode.ai)**.

> El código de la aplicación es deliberadamente mínimo (un placeholder).
> Lo importante de este repo no es **qué** hace, sino **cómo** está
> estructurado para que un agente de IA pueda trabajar sobre él de forma
> autónoma y verificable. Clónalo cuando arranques un nuevo proyecto
> React, bórralo todo en `src/` excepto el patrón, y empieza.

## Cómo está organizado el arnés

| Pilar | Manifestación en este repo |
|-------|----------------------------|
| **1. El repositorio ES el sistema** | `AGENTS.md`, `init.sh`, `feature_list.json`, `progress/`, `docs/` |
| **2. Orquestación multi-agente**    | `opencode.json`, `.opencode/agent/leader.md`, `implementer.md`, `reviewer.md` |
| **3. Supervisión y mejora**         | `CHECKPOINTS.md`, hooks en `.opencode/settings.json`, `tests/` |
| **4. Skills especializados**        | `.agents/skills/vercel-react-best-practices/`, `.agents/skills/frontend-design/` |

## Para empezar

```bash
./init.sh
```

Si todo está verde, abre `AGENTS.md` y sigue desde ahí.

## Para usar la app (humanos)

```bash
npm run dev
# Abre http://localhost:5173 → muestra "harness ready"
```

## Probarlo tú mismo con opencode

Si te descargas el repo y abres opencode en la raíz, ya estás dentro del
arnés: `opencode.json` configura al `leader` como agente por defecto y
lo obliga a orquestar, no a editar.

Receta rápida:

1. `./init.sh` — debe terminar verde.
2. Abre `feature_list.json` y añade tu primera feature con
   `status: "pending"` (ver `docs/architecture.md` para el formato).
3. Lanza opencode en la raíz del repo: `opencode`.
4. Pídele literalmente: **«implementa la siguiente feature pendiente»**.

Lo que verás en el TUI:

- El **leader** anuncia el plan, lanza un `implementer` y luego un `reviewer`.
- Por chat **no pasa código** — solo referencias del tipo
  `done -> progress/impl_<feature>.md`. Esa es la regla anti-teléfono-descompuesto.

Dónde queda la traza de cada subagente (esto es la "visualización" persistente):

| Archivo                          | Quién lo escribe | Qué contiene                                        |
|----------------------------------|------------------|-----------------------------------------------------|
| `progress/current.md`            | leader           | Plan vivo de la sesión                              |
| `progress/impl_<feature>.md`     | implementer      | Archivos tocados + output de los tests              |
| `progress/review_<feature>.md`   | reviewer         | Checklist contra `docs/` y `CHECKPOINTS.md`         |
| `feature_list.json`              | implementer      | `pending` → `in_progress` → `done`                  |
| `progress/history.md`            | leader           | Resumen append-only al cerrar la sesión             |

Abre `progress/` en tu editor mientras opencode trabaja: cada informe
aparece en cuanto el subagente termina. Así puedes auditar paso a paso
quién decidió qué — el contenido no circula por chat, vive en disco y
queda versionado.

## Skills

Las skills viven en `.agents/skills/` y se auto-descubren al arrancar
opencode. El `implementer` las carga según la naturaleza de la feature:

- **`vercel-react-best-practices`** — 70+ reglas de Vercel Engineering
  para React/Next.js. Cubre waterfalls, bundle, re-renders, rendering,
  JS perf y patrones avanzados. Se carga en **toda** feature que
  escriba código React/TS.
- **`frontend-design`** — Principios de diseño de anthropics para UI
  distintiva: dirección estética, tipografía deliberada, color con
  variables CSS, motion intencional, complejidad proporcional a la
  visión. Se carga cuando la feature introduce o rediseña superficie
  visible.

## MCPs

El harness integra un MCP local de Playwright (`@playwright/mcp@latest`)
configurado en `opencode.json` y restringido por el campo `tools` al
`reviewer` únicamente:

- **`playwright_*`** — Browser automation para verificar features de
  UI en navegador real. El `reviewer` lo usa tras una implementación:
  levanta `dist/` o el dev server que dejó el `implementer`, ejercita
  el happy path y los edge cases (estado vacío, errores,
  accesibilidad, responsive, persistencia) y reporta bugs con
  severidad y screenshot. `leader` e `implementer` **no** tienen
  acceso a este MCP.

## Estructura

```
.
├── AGENTS.md              # Mapa para agentes (divulgación progresiva)
├── CHECKPOINTS.md         # Criterios de "estado final correcto"
├── opencode.json          # Config principal de opencode
├── feature_list.json      # Alcance: una feature a la vez
├── init.sh                # Verificación e inicialización
├── progress/
│   ├── current.md         # Sesión activa (estado vivo)
│   └── history.md         # Bitácora append-only
├── docs/
│   ├── architecture.md    # Qué significa "buen trabajo" en React
│   ├── conventions.md     # Estilo, nombres, errores
│   └── verification.md    # Cómo demostrar que funciona
├── .opencode/
│   ├── agent/             # Definiciones de líder, implementador, revisor
│   ├── node_modules/      # Runtime de opencode (ignorado)
│   ├── package.json       # Dependencia del plugin de opencode
│   └── settings.json      # Hooks que automatizan la verificación
├── .agents/
│   └── skills/            # Skills auto-descubiertas (vercel, frontend-design)
├── src/
│   ├── main.tsx           # Entry point
│   └── App.tsx            # Componente placeholder (canario de build)
└── tests/
    ├── setup.ts           # Setup de Vitest + jest-dom
    └── smoke.test.ts      # Test de infraestructura
```

## Aprendizajes que ilustra este proyecto

- **Divulgación progresiva** en `AGENTS.md`: el agente no recibe todas las
  reglas de golpe, recibe un mapa para buscarlas bajo demanda.
- **Una feature a la vez** validado por `init.sh` (rechaza más de un
  `in_progress` en `feature_list.json`).
- **Estado en disco**, no en chat: `progress/current.md` y `history.md`
  sobreviven a reinicios y context windows reventadas.
- **Verificación ejecutable**: `init.sh` corre los tests reales, no se fía
  de lo que diga el agente.
- **Patrón Líder-Trabajador-Revisor**: el líder no implementa, el
  implementador no se autoaprueba, el revisor no edita código.
- **Anti teléfono-descompuesto**: los subagentes escriben sus resultados
  en archivos y solo devuelven una referencia ligera.

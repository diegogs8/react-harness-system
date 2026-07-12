# Arquitectura — Qué significa "hacer un buen trabajo"

> Este documento define el estándar de calidad. Los agentes revisores
> evalúan código contra este archivo. Si no está aquí, no es un requisito.

## Principios

1. **Tres concerns claros.** El código se divide en:
   - `src/components/` — UI: componentes presentacionales y contenedores.
   - `src/hooks/` — Lógica reutilizable con estado y efectos (`use*`).
   - `src/services/` — IO, persistencia, llamadas externas (p. ej. `storage.ts`).
   - `src/domain/` — Tipos, errores y reglas de negocio puras.
   
   No introducir librerías de UI (MUI, Chakra), estado (Zustand, Redux)
   ni frameworks de datos (TanStack Query) hasta que haya una razón
   concreta documentada en `feature_list.json`.

2. **TypeScript estricto.** `tsconfig.json` usa `strict: true`. Cero `any`
   implícitos. Los tipos del dominio viven en `src/domain/`.

3. **Errores explícitos.** Las funciones que pueden fallar lanzan clases
   de error nombradas en `src/domain/errors.ts` (ver `docs/conventions.md`).
   Nunca devolver `null` o `undefined` para señalar un fallo.

4. **Inmutabilidad por defecto.** Estado derivado con `useReducer` o
   helpers puros. Evitar mutaciones in-place sobre props o state.

5. **Tests donde vive la lógica.** Componentes con lógica → `*.test.tsx`
   con React Testing Library. Hooks → `*.test.ts` con `renderHook`.
   Servicios → `*.test.ts` con stubs/mocks de IO. Regla: ningún archivo
   nuevo en `src/` queda sin su test correspondiente.

6. **Persistencia atómica.** Toda escritura a `localStorage` (o similar)
   se hace primero serializando el estado completo, luego reemplazando
   la clave. Nunca dejar el storage a medio escribir.

## Flujo de datos

```
usuario → componente
            │
            ├─ estado local (useState) o hook (useNotes, useAuth, ...)
            │
            └─→ service (storage, fetch)
                     │
                     └─→ localStorage / API / etc.
```

## Qué NO hacer

- No usar `console.log` para debug. Si necesitas loguear, usa `console.warn`
  con un prefijo claro y elimínalo antes de cerrar la feature.
- No meter lógica de IO dentro de componentes. Extrae a `hooks/` o `services/`.
- No usar `data-testid` salvo que no haya query accesible alternativa.
- No añadir un sistema de configuración global. La configuración se pasa
  explícitamente o se define como constante en el módulo que la usa.
- No usar `default export`. Exporta siempre con nombre (`export function Foo`)
  para que el refactor con rename sea seguro.

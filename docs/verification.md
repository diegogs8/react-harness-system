# Verificación — Cómo demostrar que el trabajo funciona

> Regla de oro: **el agente no dice "funciona", lo demuestra**.
> Toda feature termina con evidencia ejecutable, no con afirmaciones.

## Niveles de verificación

### Nivel 1 — Tests unitarios (obligatorio)

Toda función pública, hook o componente tiene al menos un test:

1. Cubre el camino feliz.
2. Cubre al menos un camino de error si puede fallar.

Comando:
```bash
npm test
```

### Nivel 2 — Tests de integración (obligatorio para features de UI)

Componentes con efectos o interacciones complejas se verifican con
React Testing Library + `userEvent`:

```tsx
import { render, screen } from "@testing-library/react"
import userEvent from "@testing-library/user-event"
import { NoteForm } from "./NoteForm"

it("submits with the entered title", async () => {
  const onSubmit = vi.fn()
  render(<NoteForm onSubmit={onSubmit} />)
  await userEvent.type(screen.getByRole("textbox"), "hola")
  await userEvent.click(screen.getByRole("button", { name: /add/i }))
  expect(onSubmit).toHaveBeenCalledWith({ title: "hola" })
})
```

### Nivel 3 — Type-check y lint (obligatorio antes de `done`)

```bash
npx tsc --noEmit
npm run lint
```

`tsc` no debe reportar errores. ESLint debe pasar sin warnings.

### Nivel 4 — Smoke test manual (opcional pero recomendado)

Antes de cerrar la sesión, arranca el dev server y verifica el flujo
end-to-end en el navegador:

```bash
npm run dev
# Abre http://localhost:5173
```

## Anti-patrones (no hacer)

- ❌ "He añadido el componente, debería funcionar." → falta test ejecutable.
- ❌ Test que solo verifica que no lanza excepción. → tiene que comprobar
  el resultado concreto.
- ❌ `data-testid` cuando hay query accesible alternativa.
- ❌ Marcar la feature como `done` sin pasar `./init.sh` en verde.

## Verificación final antes de cerrar

```bash
./init.sh           # debe terminar con [OK] Entorno listo
```

Si `./init.sh` está rojo, **no** marques nada como `done`. Anota el bloqueo
en `progress/current.md` con estado `blocked` en `feature_list.json`.

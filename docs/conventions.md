# Convenciones de código

> Homogeneidad extrema. La IA predice mejor cuando el repositorio se parece
> a sí mismo en todas partes.

## Estilo TypeScript

- **Versión:** TypeScript 5.5+, target ES2022.
- **Formato:** Prettier (config en `.prettierrc`). Líneas máximo 100 caracteres.
- **Linter:** ESLint 9 flat config con `@typescript-eslint`,
  `eslint-plugin-react-hooks` y `eslint-plugin-react-refresh`. Cero warnings.
- **Imports:** externos primero, luego internos. Un import por línea.
- **Strings:** comillas dobles `"..."`. Template literals cuando hay
  interpolación.
- **Exports:** siempre nombrados. Nunca `export default`.

## Nombres

| Tipo               | Convención       | Ejemplo              |
|--------------------|------------------|----------------------|
| Componentes        | `PascalCase`     | `NoteList`           |
| Hooks              | `use*`           | `useNotes`           |
| Funciones / vars   | `camelCase`      | `loadNotes`          |
| Tipos / interfaces | `PascalCase`     | `Note`               |
| Constantes         | `SCREAMING_SNAKE`| `DEFAULT_STORAGE_KEY`|
| Archivos           | `PascalCase.tsx` para componentes, `camelCase.ts` para el resto |

## Estructura de archivo

Cada componente en `src/components/`:

```tsx
import { useState } from "react"

type Props = {
  title: string
}

export function NoteList({ title }: Props) {
  const [items, setItems] = useState<string[]>([])
  return <div>{title}</div>
}
```

- Un componente por archivo. Nombre del archivo = nombre del componente.
- `index.ts` solo cuando hay un barrel claro que aporta (no por defecto).
- Hooks van en `src/hooks/`, exportados como `use*`.
- Errores del dominio en `src/domain/errors.ts`.

## Tests

- Un archivo de test por módulo: `Component.test.tsx` o `module.test.ts`.
- Estructura `describe` / `it` / `expect` (Vitest con `globals: true`).
- Queries accesibles de `@testing-library/react`. Nunca `data-testid`
  salvo justificación documentada.
- Para interacciones: `@testing-library/user-event` con `await`.
- Nombres de test descriptivos: `it("renders the empty state")`.

## Manejo de errores

Clases de error del dominio en `src/domain/errors.ts`:

```ts
export class DomainError extends Error {
  constructor(message: string) {
    super(message)
    this.name = "DomainError"
  }
}

export class NotFoundError extends DomainError {
  constructor(id: string) {
    super(`Resource not found: ${id}`)
    this.name = "NotFoundError"
  }
}
```

Los hooks y services lanzan estas clases. Los componentes las capturan
en un `ErrorBoundary` o validan input antes de llamar. Nunca propagan
`Error` genérico desde el dominio.

## Comentarios

Por defecto **no** se escriben. Solo cuando explican un *por qué* no
obvio (workaround documentado, invariante sutil). Los nombres hacen el resto.

# SPEC 01 — MVP visual: todas las pantallas de Arcade Vault

> **Estado:** Borrador
> **Depende de:** ninguna
> **Fecha:** 2026-12-13
> **Objetivo:** Portar las 5 pantallas de `references/templates/` (biblioteca, detalle, reproductor, acceso y salón de la fama) a rutas reales de Next.js con datos mock, sin implementar ningún juego.

---

## Por qué existe esta spec

La plantilla de `references/templates/` es un prototipo HTML con React por CDN, Babel en el navegador y navegación por estado en el hash. Esta spec lo convierte en una app Next 16 (App Router) conservando el aspecto 1:1 y fijando las decisiones de arquitectura (rutas, estilos, sesión, datos) antes de escribir código.

---

## Alcance

**Dentro:**

- 5 pantallas como rutas reales: `/`, `/juegos/[id]`, `/jugar/[id]`, `/acceso`, `/salon`.
- Barra de navegación (con menú móvil) y footer compartidos en el layout raíz.
- Port de `references/templates/styles.css` a `app/globals.css`, sin reescribir clases.
- Datos mock tipados en `lib/games.ts` (8 juegos, `CATS`, `seededScores()`).
- Sesión mock en `localStorage` (clave `av_user`) con contexto cliente.
- Filtro por búsqueda y categoría en la biblioteca.
- Reproductor estático: arena CRT decorativa, HUD con valores fijos, overlay de pausa y modal de fin de juego solo visuales.
- 404 para ids de juego inexistentes.

**Fuera de alcance (specs futuras):**

- Cualquier juego jugable o lógica de juego (puntaje simulado, vidas, niveles).
- Persistir puntajes (`av_scores` de la plantilla no se implementa).
- Autenticación real, validación de credenciales, OAuth Google/GitHub (los botones son decorativos).
- Backend, base de datos, API routes o Server Actions.
- Tests automatizados (el proyecto no tiene runner).
- Internacionalización: la UI queda solo en español.

---

## Modelo de datos

```ts
// lib/games.ts
export type Category = "ARCADE" | "PUZZLE" | "SHOOTER" | "VERSUS";
export type GameColor = "cyan" | "magenta" | "yellow" | "green";

export type Game = {
  id: string;          // slug de la URL, p. ej. "bloque-buster"
  title: string;
  short: string;
  long: string;
  cat: Category;
  cover: string;       // clase CSS, p. ej. "cover-bricks"
  color: GameColor;
  best: number;
  plays: string;       // texto ya formateado, p. ej. "12.4K"
};

export type ScoreRow = { rank: number; name: string; score: number; date: string };

export const GAMES: Game[];                       // los 8 juegos de data.jsx
export const CATS: ["TODOS", ...Category[]];
export function seededScores(seed: number, count?: number): ScoreRow[]; // determinista
export function getGame(id: string): Game | undefined;
```

```ts
// components/session-provider.tsx (cliente)
export type User = { name: string };              // máx. 10 caracteres, mayúsculas
// Contexto: { user: User | null, login(u: User | null), signOut() }
// Persistencia: localStorage["av_user"] = JSON de User; ausente = invitado.
```

Convenciones:

- Números con `toLocaleString("es-ES")`, igual que la plantilla.
- `seededScores` debe ser puro y determinista (misma semilla, mismo resultado) para evitar errores de hidratación.
- La sesión se lee de `localStorage` en un efecto, nunca durante el render.

---

## Plan de implementación

1. **Estilos y shell.** Reemplazar `app/globals.css` por el contenido de `references/templates/styles.css` conservando `@import "tailwindcss"` al inicio. Mapear `--pixel` y `--mono` a `var(--font-press-start)` y `var(--font-jetbrains-mono)` (ya definidas en `app/layout.tsx`). Reemplazar `app/page.tsx` por un placeholder. Verificación: `npm run dev` muestra fondo con grilla y scanlines.
2. **Datos mock.** Crear `lib/games.ts` con el modelo anterior, portando `data.jsx` a TypeScript. Verificación: `npx tsc --noEmit` sin errores.
3. **Sesión, nav y footer.** Crear `components/session-provider.tsx`, `components/nav.tsx` (cliente: `usePathname` para activo, panel móvil, botón de sesión/cierre) y `components/footer.tsx`. Montarlos en `app/layout.tsx`. Verificación: la barra aparece en `/` y el menú hamburguesa abre y cierra en ancho móvil.
4. **Biblioteca (`/`).** Crear `components/game-card.tsx` (cliente, efecto tilt) y `components/library.tsx` (cliente, búsqueda y chips), usados desde `app/page.tsx`. Cada tarjeta enlaza a `/juegos/[id]`. Verificación: filtrar por "PUZZLE" deja solo CAÍDA; una búsqueda sin coincidencias muestra "NO HAY RESULTADOS".
5. **Detalle (`/juegos/[id]`).** Crear `app/juegos/[id]/page.tsx` con `generateStaticParams` sobre `GAMES` y `notFound()` si el id no existe. Incluye cover, tags, stats, ranking top 10 y botones a `/jugar/[id]` y `/`. Verificación: `/juegos/caida` renderiza; `/juegos/xyz` da 404.
6. **Acceso (`/acceso`).** Crear `app/acceso/page.tsx` y `components/auth-form.tsx` (cliente): pestañas entrar/crear cuenta, campo correo solo en registro, enviar guarda `av_user` y navega a `/`, "Jugar como invitado" limpia la sesión y navega a `/`. Verificación: tras entrar, la nav muestra el nombre en mayúsculas; recargar lo conserva.
7. **Salón de la fama (`/salon`).** Crear `app/salon/page.tsx` y `components/hall-of-fame.tsx` (cliente): tabs por juego, podio top 3, tabla de 12 filas, bloque "tu mejor marca" solo con sesión, botón a `/`. Verificación: cambiar de tab cambia podio y tabla; el bloque amarillo aparece solo con sesión.
8. **Reproductor (`/jugar/[id]`).** Crear `app/jugar/[id]/page.tsx` y `components/game-player.tsx` (cliente): HUD con valores fijos, arena CRT decorativa, PAUSA alterna el overlay "EN PAUSA", FIN abre el modal "FIN DEL JUEGO" con puntaje fijo, "JUGAR DE NUEVO" cierra el modal, "VOLVER AL VAULT" navega a `/`, SALIR navega a `/juegos/[id]`. "GUARDAR PUNTUACIÓN" solo muestra el aviso "PUNTUACIÓN GUARDADA_" sin persistir. Verificación: el flujo detalle → jugar → FIN → volver funciona.
9. **Limpieza.** Quitar assets del scaffold de `public/` que ya no se usen. Verificación: `npm run lint`, `npx tsc --noEmit` y `npm run build` sin errores.

---

## Criterios de aceptación

- [ ] `npm run build` termina sin errores y `npm run lint` y `npx tsc --noEmit` pasan.
- [ ] Existen las rutas `/`, `/juegos/[id]`, `/jugar/[id]`, `/acceso` y `/salon`, y cada una renderiza sin errores en consola ni de hidratación.
- [ ] `/juegos/xyz` y `/jugar/xyz` devuelven 404.
- [ ] La biblioteca muestra 8 tarjetas; el chip "SHOOTER" deja 2 (INVASORES y ROCAS).
- [ ] Buscar "zzz" en la biblioteca muestra "NO HAY RESULTADOS".
- [ ] Clic en una tarjeta o en su botón JUGAR navega a `/juegos/[id]` del juego correcto.
- [ ] El detalle muestra 10 filas de ranking; la primera tiene la clase `top1`.
- [ ] Entrar en `/acceso` con usuario "luis" muestra "LUIS ▾" en la nav y sobrevive a recargar.
- [ ] Clic en el nombre de usuario en la nav cierra la sesión y vuelve a mostrar "Iniciar Sesión".
- [ ] "Jugar como invitado" navega a `/` sin sesión.
- [ ] La pestaña "CREAR CUENTA" muestra el campo de correo; "INICIAR SESIÓN" lo oculta.
- [ ] En `/salon`, cada tab de juego muestra podio y 12 filas; el bloque "TU MEJOR MARCA" aparece solo con sesión.
- [ ] En `/jugar/[id]`, PAUSA muestra y oculta el overlay "EN PAUSA"; FIN abre el modal; "JUGAR DE NUEVO" lo cierra.
- [ ] Ninguna pantalla escribe `av_scores` en `localStorage`.
- [ ] En ancho ≤ 768 px aparece el botón hamburguesa y el panel lateral abre y cierra.
- [ ] El enlace activo de la nav se resalta en `/`, `/juegos/*`, `/jugar/*` (Biblioteca) y `/salon`.
- [ ] No hay referencias a React/Babel por CDN ni a `window.GAMES` en el código.

---

## Decisiones

- **Sí:** rutas reales del App Router. URLs compartibles y uso nativo de `<Link>`, `params` y `notFound()`.
- **No:** una sola ruta con estado en el hash, como la plantilla. Va contra el modelo de Next.
- **Sí:** portar `styles.css` a `app/globals.css` tal cual. Garantiza fidelidad visual 1:1 con costo mínimo.
- **No:** reescribir con Tailwind o CSS Modules. Costo alto y riesgo de perder fidelidad; Tailwind queda disponible para specs futuras.
- **Sí:** sesión mock en `localStorage["av_user"]`. Es solo visual y replica la plantilla.
- **No:** cookie con Server Action. Sobreingeniería sin backend.
- **Sí:** reproductor estático con overlays visuales. Permite revisar todos los estados de la plantilla sin lógica de juego.
- **No:** puntaje simulado con intervalo aleatorio ni guardado en `av_scores`. Se decidió dejarlo para la spec del primer juego real.
- **Sí:** mock en `lib/games.ts`, tipado y determinista. Evita errores de hidratación.
- **No:** archivo JSON de datos separado. Más archivos sin beneficio.
- **Sí:** componentes de servidor por defecto; `"use client"` solo donde hay estado o efectos (nav, biblioteca, tarjeta, auth, salón, reproductor).

---

## Riesgos

| Riesgo | Mitigación |
| --- | --- |
| `cacheComponents: true` cambia la semántica de render dinámico y de `params` | Leer `node_modules/next/dist/docs/` antes del paso 5; usar `generateStaticParams` en las rutas con `[id]`. |
| Error de hidratación al leer `localStorage` | Leer la sesión solo en `useEffect`; el primer render es siempre "sin sesión". |
| Nombres de fuente de la plantilla (`"Press Start 2P"`) no coinciden con las variables de `next/font` | Paso 1 mapea `--pixel` y `--mono` a `--font-press-start` y `--font-jetbrains-mono`. |
| El tilt de las tarjetas manipula `style.transform` directamente | Mantenerlo con `ref` dentro de `game-card.tsx` cliente, sin estado de React. |
| `<div id="root">` del layout actual es innecesario en Next | Mantenerlo solo si el CSS lo referencia (`html, body, #root { height: 100% }`); si no, quitarlo. |

---

## Lo que **no** está en esta spec

- Ningún juego jugable ni puntaje simulado.
- Persistencia de puntajes.
- Autenticación real u OAuth.
- Backend, base de datos o API.
- Tests automatizados.
- Internacionalización.

Cada uno, si se aborda, va en su propia spec.

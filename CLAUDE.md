# Bali Harian

Asistente personal para el día a día en Bali: agenda y lista de la compra. Proyecto
personal, ligado al traslado.

## Cómo está montado

Sin build y sin `package.json`: `index.html`, `app.html`, `sw.js`,
`manifest.webmanifest`. Es una PWA.

- **`npm`/`node` solo para servirlo**: `.claude/launch.json` arranca
  `node _serve.mjs` en el puerto 4173.
- **`build-artifact.mjs`** genera la versión Artifact de la app. Si la app se publica como
  Artifact, ese script es la frontera: el código de aquí es la fuente, el Artifact es la
  publicación.

## Dos detalles que se olvidan

- **La rama es `master`, no `main`.** Pasa también en `..\unyx-react`, `..\unyx-nacho` y
  `..\launchpad-marketing`.
- Hay un worktree viejo de una sesión anterior en
  `.claude\worktrees\happy-poitras-9205fb`. Si ya no sirve, límpialo con
  `git worktree prune` antes de que otra cuenta se encuentre ramas fantasma.

## Hay dos cuentas de Claude

Desde el 30 de noviembre de 2026 hay **dos cuentas de Claude** trabajando sobre los
mismos proyectos. Lo que comparten es este repositorio
(`Ponchardoklk/bali-harian`, privado); lo que **no** comparten es la memoria de Claude,
que vive en el ordenador atada a la cuenta y a la ruta. Lo que haga falta saber, se
escribe aquí.

Al escribir este fichero el repositorio estaba **limpio**, con el último commit del 11 de
septiembre de 2026.

Una rama por cuenta cuando trabajen a la vez, nunca `git add -A`, y antes de `git push`,
`git log --oneline origin/master..HEAD`. El protocolo completo está fuera del repositorio,
en `..\cuenta-nueva-claude\COMO-TRABAJAR-CON-DOS-CUENTAS.md`.

Como es un proyecto personal y no tiene datos de clientes, es candidato a compartir la
memoria automática por enlace de carpeta (junction): está en el punto 4 de ese protocolo.

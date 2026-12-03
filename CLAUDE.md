# Mi Cava — reglas para Claude

- Toda la app vive en `index.html` (React 18 UMD + Babel Standalone, sin build). `app.js` es un resto antiguo y no se carga.
- Se publica con GitHub Pages desde `main`: cada push a `main` queda en producción en `juanenriquesalas.github.io/MiCava` en ~1 minuto.
- Firebase SDK **compat** v10: `snap.exists` es propiedad, no función. No usar `enablePersistence()` ni `experimentalForceLongPolling`.
- Firestore: colección `cavas`, un documento por `uid`, todo el estado serializado como string en el campo `data` (`stateToDoc` / `docToState`).
- Colores siempre desde el tema activo `T` (nunca hex fijos en el JSX).
- Los `id` de `MARIDAJES`, `WINE_TYPES` y `SHAPES` están guardados en las cavas de los usuarios: se pueden agregar o renombrar etiquetas, pero no cambiar ni borrar un `id`.
- Nunca eliminar funciones existentes al agregar nuevas. Antes de hacer push, verificar que el bloque `<script type="text/babel">` tenga llaves y paréntesis balanceados.
- Commits en español, directos a `main`, con un mensaje que diga qué cambió para el usuario.

# S3 User Story #2 — Migración de datos

**Objetivo:** Migrar los productos existentes desde JSON a SQLite sin duplicar datos.

- **Código:** `#main-s3-us2`
- **Nombre:** Migrar productos desde JSON a SQLite

## Detalle

Como líder del Equipo de Desarrollo, quiero que los productos existentes en `products.json` se migren automáticamente a la base de datos.

## Requerimientos

- Crear script `migrate.js`.
- Leer `products.json`.
- Insertar todos los productos en la tabla `products`.
- Ejecutar el script una sola vez.

## Validación

- Los datos están en SQLite.
- El JSON puede eliminarse.
- No se duplican datos si se ejecuta dos veces (usar `INSERT OR IGNORE`).

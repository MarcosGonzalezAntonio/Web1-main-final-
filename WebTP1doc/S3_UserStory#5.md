# S3 User Story #5 — Normalización de IDs con base de datos

**Objetivo:** Validar IDs numéricos y existentes en la base de datos para evitar errores silenciosos.

- **Código:** `#main-s3-us5`
- **Nombre:** Validación de IDs contra la base

## Detalle

Como líder del Equipo de Desarrollo, quiero que los IDs se validen contra la base de datos para evitar errores silenciosos.

## Requerimientos

- `normalizeId()` debe:
  - validar que el ID es numérico
  - validar que el producto existe en la base
  - devolver 400 o 404 según corresponda

## Validación

- No hay rutas que acepten IDs inválidos.
- Los errores se manejan con 400/404.

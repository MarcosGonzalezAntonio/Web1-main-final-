# S3 User Story #3 — Servicio de productos con SQLite

**Objetivo:** Reemplazar la lógica de productos para que utilice SQLite en lugar de JSON.

- **Código:** `#main-s3-us3`
- **Nombre:** Reemplazar lógica de productos por SQL

## Detalle

Como líder del Equipo de Desarrollo, quiero que el servicio de productos utilice SQL en lugar de JSON.

## Requerimientos

- `productsService.js` debe:
  - obtener todos los productos desde SQLite
  - obtener un producto por ID
  - filtrar por categoría
  - buscar por nombre
  - ordenar por precio
  - obtener productos relacionados
  - obtener productos sugeridos

## Validación

- Ninguna función del servicio usa JSON.
- Los controladores siguen funcionando sin cambios.
- Las vistas muestran datos reales desde la base.

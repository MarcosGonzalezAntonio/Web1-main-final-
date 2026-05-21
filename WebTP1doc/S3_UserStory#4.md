# S3 User Story #4 — Servicio de carrito con SQLite (parcial)

**Objetivo:** Usar datos reales de productos en SQLite para validar y calcular el carrito.

- **Código:** `#main-s3-us4`
- **Nombre:** Carrito con datos desde SQLite

## Detalle

El carrito sigue viviendo en la sesión, pero ahora debe obtener los datos reales del producto desde SQLite.

## Requerimientos

- `cartService.js` debe:
  - validar que el producto existe en la base
  - obtener precio real desde la base
  - calcular totales usando datos reales

## Validación

- No se usa JSON.
- El carrito funciona igual que antes.
- No se guarda información sensible en la sesión.

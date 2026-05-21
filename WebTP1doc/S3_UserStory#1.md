# S3 User Story #1 — Configuración de la base de datos

**Objetivo:** Inicializar correctamente la base de datos SQLite para reemplazar la persistencia en archivos.

- **Código:** `#main-s3-us1`
- **Nombre:** Crear base de datos SQLite

## Detalle

Como líder del Equipo de Desarrollo, quiero que el proyecto cuente con una base de datos SQLite inicializada correctamente, para reemplazar la persistencia en archivos.

## Requerimientos

- Crear carpeta `/db`.
- Crear archivo `database.js` que exporte la conexión de `better-sqlite3`.
- Crear script SQL inicial (`schema.sql`) con:
  - tabla `products`
  - tabla `categories` (opcional)
  - tabla `users` (vacía por ahora)
  - tabla `orders` (vacía por ahora)
  - tabla `order_items` (vacía por ahora)

## Validación

- La base se crea sin errores.
- El proyecto arranca sin romper nada.
- No se usa JSON en esta etapa.

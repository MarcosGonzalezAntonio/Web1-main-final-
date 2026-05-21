# Sprint 3: Base de datos SQLite para el ecommerce

En el Sprint 2 construimos una aplicación que **piensa**, **recuerda** y **responde**. Pero todavía tiene un límite: **los datos viven en archivos JSON**. Eso está bien para prototipos, pero no para sistemas reales.

En este sprint vamos a dar el salto hacia una **base de datos real**, manteniendo la simplicidad y sin introducir complejidad innecesaria.

SQLite es perfecta para este momento:

- No requiere servidor.
- No requiere credenciales.
- Es rápida.
- Es portable.
- Es ideal para enseñar el paso de “archivo → base de datos”.

Y **better-sqlite3** nos permite trabajar con SQLite de forma directa, sin callbacks, sin promesas, sin distracciones.

---

## Requerimientos del Sprint

Tu aplicación debe:

1. Crear una base de datos SQLite con las tablas necesarias.
2. Migrar los datos del JSON a la base de datos.
3. Modificar los servicios para que lean y escriban desde SQLite.
4. Eliminar completamente la dependencia de JSON.
5. Mantener la lógica interna y las vistas funcionando sin cambios visibles para la persona usuaria.
6. Preparar el proyecto para autenticación real en el Sprint 4.

Para dar cumplimiento a estas tareas y lograr el objetivo del sprint sin perder de vista nuestro enfoque en las personas usuarias, vamos a trabajar con *User Stories* que nos ayudarán a cumplir estos requisitos funcionales.

> ⚠️ Es importante que, cada persona en conjunto con su equipo, estime el tiempo de trabajo requerido en cada User Story para poder evaluar, durante el ciclo de trabajo y al finalizar el Sprint, cómo fue la estimación.
>
> ⚠️ En las US que mencionan la creación de un **servicio**, podés optar por integrar esa lógica en los **controllers**.

---

## User Story #1 — Configuración de la base de datos

**Objetivo:** Inicializar correctamente la base de datos SQLite para reemplazar la persistencia en archivos.

- **Código:** `#main-s3-us1`
- **Nombre:** Crear base de datos SQLite

### Detalle

Como líder del Equipo de Desarrollo, quiero que el proyecto cuente con una base de datos SQLite inicializada correctamente, para reemplazar la persistencia en archivos.

### Requerimientos

- Crear carpeta `/db`.
- Crear archivo `database.js` que exporte la conexión de `better-sqlite3`.
- Crear script SQL inicial (`schema.sql`) con:
  - tabla `products`
  - tabla `categories` (opcional)
  - tabla `users` (vacía por ahora)
  - tabla `orders` (vacía por ahora)
  - tabla `order_items` (vacía por ahora)

### Validación

- La base se crea sin errores.
- El proyecto arranca sin romper nada.
- No se usa JSON en esta etapa.

---

## User Story #2 — Migración de datos

**Objetivo:** Migrar los productos existentes desde JSON a SQLite sin duplicar datos.

- **Código:** `#main-s3-us2`
- **Nombre:** Migrar productos desde JSON a SQLite

### Detalle

Como líder del Equipo de Desarrollo, quiero que los productos existentes en `products.json` se migren automáticamente a la base de datos.

### Requerimientos

- Crear script `migrate.js`.
- Leer `products.json`.
- Insertar todos los productos en la tabla `products`.
- Ejecutar el script una sola vez.

### Validación

- Los datos están en SQLite.
- El JSON puede eliminarse.
- No se duplican datos si se ejecuta dos veces (usar `INSERT OR IGNORE`).

---

## User Story #3 — Servicio de productos con SQLite

**Objetivo:** Reemplazar la lógica de productos para que utilice SQLite en lugar de JSON.

- **Código:** `#main-s3-us3`
- **Nombre:** Reemplazar lógica de productos por SQL

### Detalle

Como líder del Equipo de Desarrollo, quiero que el servicio de productos utilice SQL en lugar de JSON.

### Requerimientos

- `productsService.js` debe:
  - obtener todos los productos desde SQLite
  - obtener un producto por ID
  - filtrar por categoría
  - buscar por nombre
  - ordenar por precio
  - obtener productos relacionados
  - obtener productos sugeridos

### Validación

- Ninguna función del servicio usa JSON.
- Los controladores siguen funcionando sin cambios.
- Las vistas muestran datos reales desde la base.

---

## User Story #4 — Servicio de carrito con SQLite (parcial)

**Objetivo:** Usar datos reales de productos en SQLite para validar y calcular el carrito.

- **Código:** `#main-s3-us4`
- **Nombre:** Carrito con datos desde SQLite

### Detalle

El carrito sigue viviendo en la sesión, pero ahora debe obtener los datos reales del producto desde SQLite.

### Requerimientos

- `cartService.js` debe:
  - validar que el producto existe en la base
  - obtener precio real desde la base
  - calcular totales usando datos reales

### Validación

- No se usa JSON.
- El carrito funciona igual que antes.
- No se guarda información sensible en la sesión.

---

## User Story #5 — Normalización de IDs con base de datos

**Objetivo:** Validar IDs numéricos y existentes en la base de datos para evitar errores silenciosos.

- **Código:** `#main-s3-us5`
- **Nombre:** Validación de IDs contra la base

### Detalle

Como líder del Equipo de Desarrollo, quiero que los IDs se validen contra la base de datos para evitar errores silenciosos.

### Requerimientos

- `normalizeId()` debe:
  - validar que el ID es numérico
  - validar que el producto existe en la base
  - devolver 400 o 404 según corresponda

### Validación

- No hay rutas que acepten IDs inválidos.
- Los errores se manejan con 400/404.

---

## User Story #6 — Eliminación de JSON

**Objetivo:** Eliminar definitivamente la persistencia en archivos JSON y cualquier referencia obsoleta.

- **Código:** `#main-s3-us6`
- **Nombre:** Eliminar persistencia en archivos

### Detalle

Como líder del Equipo de Desarrollo, quiero que el proyecto deje de depender de archivos JSON.

### Requerimientos

- Eliminar `products.json`.
- Eliminar cualquier referencia a archivos.
- Eliminar código muerto.

### Validación

- El proyecto funciona sin JSON.
- No hay errores en consola.
- No hay rutas rotas.

---

## User Story #7 — Preparación para autenticación real

**Objetivo:** Preparar la tabla `users` en la base de datos como base para el Sprint 4.

- **Código:** `#main-s3-us7`
- **Nombre:** Preparar tabla de usuarios

### Detalle

Como líder del Equipo de Desarrollo, quiero que la base de datos tenga la tabla `users` lista para el Sprint 4.

### Requerimientos

- Crear tabla `users` con:
  - id
  - name
  - email
  - password_hash
  - created_at

### Validación

- La tabla existe.
- No se implementa login todavía.
- No se implementa hashing todavía.

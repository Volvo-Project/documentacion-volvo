# Capturas de Swagger — producto-service

Peticiones reales hechas desde Swagger UI contra producto-service en local (`http://localhost:8082`), el 30/11/2026.
Cada imagen tiene borde negro, como pide el Anexo 1. Los tokens que aparecen en los curl son de **desarrollo** y no sirven en AWS.

Tokens usados:
- **ADMIN**: token con `"rol": "ADMIN"`.
- **CLIENTE**: token con `"rol": "CLIENTE"`.
- **Inválido**: el texto `token.inventado.123`.

| Figura | Archivo | Título | Nota |
|---|---|---|---|
| 1 | `00-swagger-general.png` | Documentación Swagger de producto-service | Vista general con los endpoints de Categorías y Productos, el selector de servidor (local / AWS) y el botón Authorize para pegar el token JWT. |
| 2 | `01-get-productos-200.png` | Listar productos (200) | `GET /api/v1/productos` sin token. Es público y devuelve los 23 juegos activos. |
| 3 | `02-get-producto-id-200.png` | Buscar producto por id (200) | `GET /api/v1/productos/1`. Devuelve Warframe con `esGratis: true`, porque su precio es 0. |
| 4 | `03-get-producto-id-404.png` | Producto inexistente (404) | `GET /api/v1/productos/999`. Responde `"PRODUCTO CON EL ID 999 NO ENCONTRADO"`. |
| 5 | `04-get-productos-categoria-200.png` | Productos por categoría (200) | `GET /api/v1/productos/categoria/5`. Solo devuelve los juegos de Terror. |
| 6 | `05-post-producto-admin-201.png` | Crear producto como ADMIN (201) | `POST /api/v1/productos` con token ADMIN. Se crea Hades con id 24. |
| 7 | `06-post-producto-sin-nombre-400.png` | Crear producto sin nombre (400) | Falta el campo `nombre`. La validación responde `"EL NOMBRE ES OBLIGATORIO"`. |
| 8 | `07-post-producto-duplicado-409.png` | Código duplicado (409) | Se intenta crear un producto con el código `WFRM-01`, que ya existe. Responde `"YA EXISTE UN REGISTRO CON ESOS DATOS"`. |
| 9 | `08-post-producto-cliente-403.png` | Crear producto como CLIENTE (403) | El token es válido, pero el rol CLIENTE no puede crear. Responde `"NO TIENES PERMISOS PARA REALIZAR ESTA ACCIÓN"`. |
| 10 | `09-post-producto-sin-token-403.png` | Crear producto sin token (403) | Sin header `Authorization`, la petición no tiene rol y se rechaza. |
| 11 | `10-post-producto-token-invalido-403.png` | Crear producto con token inválido (403) | El `JwtFilter` no puede verificar el token y la petición sigue sin rol. |
| 12 | `11-put-producto-admin-200.png` | Actualizar producto como ADMIN (200) | `PUT /api/v1/productos/24`. Hades baja a $9.990 y stock 45. |
| 13 | `12-delete-producto-admin-200.png` | Eliminar producto como ADMIN (200) | `DELETE /api/v1/productos/24`. Es un borrado lógico (`activo = false`). |
| 14 | `13-get-producto-eliminado-404.png` | Producto eliminado (404) | Después del borrado lógico, `GET /api/v1/productos/24` ya no lo encuentra. |
| 15 | `14-get-categorias-200.png` | Listar categorías (200) | `GET /api/v1/categorias` sin token. Devuelve las categorías activas con su `filtro`. |
| 16 | `15-post-categoria-admin-201.png` | Crear categoría como ADMIN (201) | `POST /api/v1/categorias` crea "Indie" con filtro `ind`. |
| 17 | `16-post-categoria-sin-filtro-400.png` | Crear categoría sin filtro (400) | Falta `filtro`. Responde `"EL FILTRO ES OBLIGATORIO"`. |
| 18 | `17-put-categoria-admin-200.png` | Actualizar categoría como ADMIN (200) | `PUT /api/v1/categorias/{id}` cambia el nombre a "Indie y Pixel Art". |
| 19 | `18-delete-categoria-admin-200.png` | Eliminar categoría como ADMIN (200) | `DELETE /api/v1/categorias/{id}`. Borrado lógico. |
| 20 | `19-get-categoria-id-404.png` | Categoría inexistente (404) | `GET /api/v1/categorias/999`. Responde `"CATEGORIA CON EL ID 999 NO ENCONTRADO"`. |

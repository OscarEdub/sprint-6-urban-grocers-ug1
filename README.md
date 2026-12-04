# Sprint 6 - Urban Grocers (UG-1)

Pruebas de API y validación en base de datos para el flujo de paquetes (`grocery-bundles`) de Urban Grocers.

## Archivos del proyecto

- `docs/Proyecto Sprint 6 Urban Grocers.xlsx`: casos de prueba (`UG-1-TC-01` a `UG-1-TC-07`), consultas SQL para revisar datos y reporte de bugs (`UG-1-BUG-01` a `UG-1-BUG-03`).
- `postman/Sprint 6 - Urban Grocers.postman_collection.json`: colección de Postman (v2.1) con los pasos de setup y los 7 casos de prueba.

## Variables en Postman

Antes de correr las peticiones, configure estas variables en su environment:

- `base_url`: `https://urban-grocers-es.up.railway.app`
- `token`: token que devuelve la creación de usuario
- `groceryBundleId`: id del paquete creado en el setup

## Orden para probar

1. Importa `postman/Sprint 6 - Urban Grocers.postman_collection.json` en Postman y activa tu environment.
2. Corre `Setup - Creando usuario` y guarda el `authToken` en `token`.
3. Corre `Setup - Creando Paquete de prueba` y pon el id devuelto en `groceryBundleId`.
4. Ejecuta de `UG-1-TC-01` a `UG-1-TC-07` y revisa respuestas, consultas SQL y los resultados documentados en el Excel.

## Qué se probó

- Agregar productos válidos (`200`), 30 productos (`200`) y 31 productos (`400`).
- ID de producto inexistente (`400`), ID de paquete inexistente (`404`) y body mal formado (`400`).
- Crear un paquete enviando el header `Authorization: Bearer {{token}}` (`201`) y revisar su relación en base de datos.
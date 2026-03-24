# Plan de Pruebas - Proyecto Películas

## 1. Plan de Pruebas
- **Objetivo:** Validar la conexión a la base de datos local y el manejo de APIs externas.
- **Alcance:** Archivos `index.html`, `api/db.php` y `api/externo.php`.
- **Ambiente:** InfinityFree / Render.

## 2. Criterios de Aceptación
- El sistema debe recuperar el título de la película de la BD MySQL.
- El sistema debe mostrar un error controlado si la API externa falla.
- No se deben mostrar cuadros de imagen vacíos en la consulta local.

## 3. Matriz de Resultados
| ID | Prueba | Resultado Esperado | Resultado Obtenido | Estado |
|---|---|---|---|---|
| 01 | Consulta Local | Título desde MySQL | Título mostrado correctamente | PASADO |
| 02 | Consulta API | Datos de OMDb | Bloqueo de servidor (Manejado) |  NO PASADO POR FALTA DEL PLAN PREMIUM DE INFINITYFREE |

---
## 4. Evidencias de Ejecución

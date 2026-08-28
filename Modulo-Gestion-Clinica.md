# 🩺 Módulo de Gestión Clínica
Este módulo es el núcleo operacional de la clínica. Permite a los veterinarios registrar los diagnósticos de las consultas, recetar tratamientos/medicamentos y solicitar exámenes médicos de laboratorio.
---
## 🗄️ Modelos de Datos (Entidades)
### 1. Consulta Clínica (`ConsultaClinica`)
Guarda la ficha e historial de una consulta realizada.
| Atributo | Tipo | Descripción | Requerido |
| :--- | :--- | :--- | :--- |
| `idAtencion` | `string` | Identificador único de la atención clínica | Sí |
| `diagnostico` | `string` | Diagnóstico médico detallado | Sí |
| `fechaConsulta` | `Date` | Fecha en la que se realizó la consulta | Sí |
| `fechaProxConsulta` | `Date` | Fecha tentativa para el siguiente control | No |
| `fechaProxVacuna` | `Date` | Fecha de vencimiento/aplicación de la próxima vacuna | No |
| `fechaProxExamenes` | `Date` | Fecha sugerida para realizar nuevos chequeos | No |
| `mascotaId` | `string` | ID de la mascota atendida | Sí |
| `veterinarioId` | `string` | ID del veterinario que realizó la atención | Sí |
| `recetaId` | `string` | ID de la receta emitida en esta consulta (si aplica) | No |
### 2. Orden de Examen (`OrdenExamen`)
Genera la solicitud para la toma de exámenes clínicos.
| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `string` | Identificador único de la orden de examen |
| `fechaEmision` | `Date` | Fecha en que se emitió la orden de laboratorio |
| `consultaId` | `string` | Identificador de la consulta de origen |
### 3. Examen (`Examen`)
Detalle específico de cada examen dentro de una orden.
| Atributo | Tipo | Descripción | Requerido |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Identificador único del examen | Sí |
| `nombreExamen` | `string` | Nombre o tipo de examen (ej. Hemograma, Ecografía) | Sí |
| `resultado` | `string` | Conclusiones o resultados obtenidos | No |
| `estado` | `string` | Estado del proceso (ej. `Pendiente`, `Completado`) | Sí |
| `ordenId` | `string` | ID de la orden de examen (`OrdenExamen`) asociada | Sí |
### 4. Receta Médica (`Receta`)
Prescripción de medicamentos generados durante la consulta médica.
| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `string` | Identificador único de la receta |
| `dosis` | `string` | Cantidad/Dosis del medicamento (ej. "5ml", "1 tableta") |
| `frecuencia` | `string` | Frecuencia de toma (ej. "Cada 8 horas") |
| `duracion` | `string` | Duración total del tratamiento (ej. "7 días") |
| `fechaEmision` | `Date` | Fecha en la que se generó la prescripción |
| `consultaId` | `string` | ID de la consulta asociada |
| `productosPrescritosIds`| `string[]` | Lista de IDs de productos del catálogo prescritos en la receta |
---
## 🔌 Rutas y Endpoints (`/api/v1/gestion-clinica`)
### Consultas
*   `GET /gestion-clinica/consultas` - Obtener el historial completo de consultas registradas.
*   `POST /gestion-clinica/consultas` - Registrar una nueva consulta clínica.
*   `GET /gestion-clinica/consultas/:id` - Obtener información detallada de una consulta médica.
*   `PUT /gestion-clinica/consultas/:id` - Modificar datos de una consulta (diagnóstico, próximas fechas).
*   `DELETE /gestion-clinica/consultas/:id` - Eliminar una consulta.
### Exámenes y Órdenes
*   `GET /gestion-clinica/examenes` - Listar todos los exámenes ordenados.
*   `POST /gestion-clinica/examenes` - Crear un nuevo examen/orden de laboratorio.
*   `GET /gestion-clinica/examenes/:id` - Detalle de un examen individual.
*   `PUT /gestion-clinica/examenes/:id` - Registrar resultados o cambiar el estado (ej. de Pendiente a Completado).
*   `DELETE /gestion-clinica/examenes/:id` - Cancelar/eliminar un examen.
### Recetas
*   `GET /gestion-clinica/recetas` - Listar todas las recetas emitidas.
*   `POST /gestion-clinica/recetas` - Emitir una receta médica.
*   `GET /gestion-clinica/recetas/:id` - Detalle de una receta (dosis, productos prescritos).
*   `PUT /gestion-clinica/recetas/:id` - Modificar las instrucciones o productos de una receta.
*   `DELETE /gestion-clinica/recetas/:id` - Anular una receta.
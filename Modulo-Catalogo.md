# 📦 Módulo de Catálogo
Este módulo administra los servicios ofrecidos en la veterinaria (tanto clínicos como de estética/baño) y el inventario de productos de farmacia o alimentos.
---
## 🗄️ Modelos de Datos (Entidades)
### 1. Producto y Servicio Base (`ProductoServicio`)
Es una clase abstracta que define las propiedades comunes para productos físicos y servicios.
| Atributo | Tipo | Descripción | Ejemplo |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Identificador único | `PROD-001` |
| `nombre` | `string` | Nombre comercial del producto o servicio | `Vacuna Antirrábica` |
| `tipo` | `string` | Discriminante: `Producto` o `Servicio` | `Servicio` |
| `descripcion` | `string` | Detalles del producto o servicio | `Vacuna obligatoria anual` |
| `marca` | `string` | Laboratorio, marca o proveedor | `Pfizer` |
| `precio` | `number` | Precio venta público sin descuento | `15000` |
| `especie` | `string` | Especie animal compatible | `Todos` / `Perro` |
| `rangoEdad` | `string` | Rango de edad de la mascota compatible | `Todos` / `Cachorro` |
| `descuento` | `number` | Porcentaje de descuento aplicado (0 a 100) | `10` |
| `cantidad` | `number` | Cantidad total en catálogo | `100` |
| `fichaTecnica` | `string` | Instrucciones, compuestos o ficha técnica | `Mantener refrigerado...` |
| `stock` | `number` | Stock actual disponible en inventario | `45` |

### 2. Producto (`Producto`)
Hereda de **ProductoServicio** y añade el control de inventario:
| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `stock` | `number` | Cantidad física real disponible en bodega/estantes |
### 3. Servicio (`Servicio`)
Hereda de **ProductoServicio** y añade consejos adicionales de salud:
| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `consejosSalud` | `string` | Consejos preventivos previos o posteriores al servicio |
---
## 🔌 Rutas y Endpoints (`/api/v1/catalogo`)
### Catálogo General
*   `GET /catalogo` - Obtener todos los ítems (productos y servicios reunidos) que correspondan al catálogo.
*   `GET /catalogo/compatible` - Obtener todos los ítems (productos y servicios reunidos) que correspondan al catálogo.

### Productos
*   `GET /catalogo/productos` - Listar todos los productos disponibles en stock.
*   `POST /catalogo/productos` - Registrar un nuevo producto al catálogo.
*   `GET /catalogo/productos/:id` - Consultar detalles y stock de un producto específico.
*   `PUT /catalogo/productos/:id` - Actualizar información o stock del producto.
*   `DELETE /catalogo/productos/:id` - Dar de baja un producto del inventario.
### Servicios
*   `GET /catalogo/servicios` - Listar todos los servicios activos (consultas, baños, desparasitaciones).
*   `POST /catalogo/servicios` - Registrar un nuevo servicio ofrecido.
*   `GET /catalogo/servicios/:id` - Consultar la ficha y consejos de salud de un servicio.
*   `PUT /catalogo/servicios/:id` - Modificar la descripción, precio o restricciones del servicio.
*   `DELETE /catalogo/servicios/:id` - Suspender un servicio del catálogo.

## 🔄 DTO's de Entrada y Salida 
### Productos 
#### DTO Entrada: create-producto.dto
| Atributo | Tipo | Descripción | Requerido |
| :--- | :--- | :--- | :--- |
| `nombre` | `string` | Nombre comercial del producto o servicio | Sí |
| `descripcion` | `string` | Detalles del producto o servicio | Sí |
| `marca` | `string` | Laboratorio, marca o proveedor | Sí |
| `precio` | `number` | Precio venta público sin descuento | Sí |
| `especie` | `string` | Especie animal compatible | Sí |
| `rangoEdad` | `string` | Rango de edad de la mascota compatible | Sí |
| `descuento` | `number` | Porcentaje de descuento aplicado (0 a 100) | No |
| `cantidad` | `number` | Cantidad total en catálogo | Sí |
| `fichaTecnica` | `string` | Instrucciones, compuestos o ficha técnica | Sí |
| `stock` | `number` | Stock actual disponible en inventario | Sí |

Metodos Asociados:
*   `POST /catalogo/productos` - Registrar un nuevo producto al catálogo.
*   `PUT /catalogo/productos/:id` - Actualizar información o stock del producto.

#### DTO Salida: get-producto.dto
| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `string` | Identificador único |
| `nombre` | `string` | Nombre comercial del producto o servicio |
| `descripcion` | `string` | Detalles del producto o servicio |
| `marca` | `string` | Laboratorio, marca o proveedor |
| `precio` | `number` | Precio venta público sin descuento |
| `especie` | `string` | Especie animal compatible |
| `rangoEdad` | `string` | Rango de edad de la mascota compatible |
| `descuento` | `number` | Porcentaje de descuento aplicado (0 a 100) |
| `cantidad` | `number` | Cantidad total en catálogo |
| `fichaTecnica` | `string` | Instrucciones, compuestos o ficha técnica |
| `stock` | `number` | Stock actual disponible en inventario |

Metodos Asociados:
*   `GET /catalogo/productos` - Listar todos los productos disponibles en stock.
*   `POST /catalogo/productos` - Registrar un nuevo producto al catálogo.
*   `GET /catalogo/productos/:id` - Consultar detalles y stock de un producto específico.
*   `PUT /catalogo/productos/:id` - Actualizar información o stock del producto.
*   `GET /catalogo` - Obtener todos los ítems (productos y servicios reunidos) que correspondan al catálogo.
*   `GET /catalogo/compatible` - Obtener todos los ítems (productos y servicios reunidos) que correspondan al catálogo.

### Servicios
#### DTO Entrada: create-servicio.dto
| Atributo | Tipo | Descripción | Requerido |
| :--- | :--- | :--- | :--- |
| `nombre` | `string` | Nombre comercial del producto o servicio | Sí |
| `descripcion` | `string` | Detalles del producto o servicio | Sí |
| `marca` | `string` | Laboratorio, marca o proveedor | Sí |
| `precio` | `number` | Precio venta público sin descuento | Sí |
| `especie` | `string` | Especie animal compatible | Sí |
| `rangoEdad` | `string` | Rango de edad de la mascota compatible | Sí |
| `descuento` | `number` | Porcentaje de descuento aplicado (0 a 100) | No |
| `cantidad` | `number` | Cantidad total en catálogo | Sí |
| `fichaTecnica` | `string` | Instrucciones, compuestos o ficha técnica | Sí |
| `consejosSalud` | `string` | Consejos preventivos previos o posteriores al servicio | Sí |

Metodos Asociados:
*   `POST /catalogo/servicios` - Registrar un nuevo servicio ofrecido.
*   `PUT /catalogo/servicios/:id` - Modificar la descripción, precio o restricciones del servicio.

#### DTO Salida: get-servicio.dto
| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `string` | Identificador único |
| `nombre` | `string` | Nombre comercial del producto o servicio |
| `descripcion` | `string` | Detalles del producto o servicio |
| `marca` | `string` | Laboratorio, marca o proveedor |
| `precio` | `number` | Precio venta público sin descuento |
| `especie` | `string` | Especie animal compatible |
| `rangoEdad` | `string` | Rango de edad de la mascota compatible |
| `descuento` | `number` | Porcentaje de descuento aplicado (0 a 100) |
| `cantidad` | `number` | Cantidad total en catálogo |
| `fichaTecnica` | `string` | Instrucciones, compuestos o ficha técnica |
| `consejosSalud` | `string` | Consejos preventivos previos o posteriores al servicio |

Metodos Asociados:
*   `GET /catalogo/servicios` - Listar todos los servicios activos (consultas, baños, desparasitaciones).
*   `POST /catalogo/servicios` - Registrar un nuevo servicio ofrecido.
*   `GET /catalogo/servicios/:id` - Consultar la ficha y consejos de salud de un servicio.
*   `PUT /catalogo/servicios/:id` - Modificar la descripción, precio o restricciones del servicio.
*   `GET /catalogo` - Obtener todos los ítems (productos y servicios reunidos) que correspondan al catálogo.
*   `GET /catalogo/compatible` - Obtener todos los ítems (productos y servicios reunidos) que correspondan al catálogo.
# 🐾 Petlove Backend - Wiki del Proyecto

¡Bienvenido a la wiki del backend de **Petlove**! Este repositorio contiene la API RESTful para la gestión de clínicas veterinarias, catálogo de productos/servicios y administración de usuarios (dueños, mascotas, veterinarios y citas). 

El proyecto está construido sobre el framework **NestJS** utilizando **TypeScript** y documentado interactivamente con **Swagger**.

---

## 🏗️ Arquitectura del Proyecto

El proyecto sigue la arquitectura modular recomendada por NestJS, donde cada dominio de negocio se encapsula en su propio módulo. Cada módulo contiene:

*   **Controllers (`.controller.ts`)**: Encargados de recibir las peticiones HTTP, mapear las rutas y retornar las respuestas correspondientes.
*   **Services (`.service.ts`)**: Contienen la lógica de negocio y se encargan de manipular los datos.
*   **Entities (`.entity.ts`)**: Definen las estructuras de datos y modelos del dominio.
*   **DTOs (`dto/`)**: Data Transfer Objects para validar y estructurar los datos de entrada y salida de las peticiones.

### Estructura de Directorios Principal

```text
src/
├── main.ts                     # Punto de entrada de la aplicación y configuración global
├── app.module.ts               # Módulo raíz que unifica todos los submódulos
├── app.controller.ts           # Controlador base
├── app.service.ts              # Servicio base
│
├── usuarios/                   # Módulo de administración de usuarios y citas
│   ├── dto/                    # Esquemas de validación de datos
│   ├── entities/               # Modelos de Mascota, Dueño, Veterinario, Cita
│   ├── citas.*                 # Controlador y servicio de citas médicas
│   ├── duenios.*               # Controlador y servicio de dueños de mascotas
│   ├── mascotas.*              # Controlador y servicio de mascotas (pacientes)
│   ├── veterinarios.*          # Controlador y servicio del personal médico
│   └── usuarios.module.ts      # Definición del módulo de usuarios
│
├── gestion-clinica/            # Módulo de operaciones médicas
│   ├── dto/                    # Esquemas de entrada/salida de consultas y exámenes
│   ├── entities/               # Modelos de Consulta, Examen, Receta, OrdenExamen
│   ├── consultas.*             # Registro de atenciones médicas
│   ├── examenes.*              # Gestión de exámenes médicos
│   ├── recetas.*               # Emisión de recetas y prescripciones
│   └── gestion-clinica.module.ts
│
└── catalogo/                   # Módulo de inventario y ofertas
    ├── dto/                    # DTOs de productos y servicios
    ├── entities/               # Modelos de Producto y Servicio
    ├── productos.*             # Gestión del catálogo de productos físicos
    ├── servicios.*             # Gestión de los servicios ofrecidos por la veterinaria
    ├── catalogo.*              # Controlador y servicio general del catálogo
    └── catalogo.module.ts

# 🐾 Bienvenidos a la Wiki de Petlove Backend

¡Hola! Esta es la wiki oficial del desarrollo de la API de **Petlove (Grupo 3)**. Aquí encontrarás toda la documentación técnica sobre la arquitectura de la aplicación, guías de instalación, detalles de los endpoints de la API y las buenas prácticas del proyecto.

---

## 🚀 Sobre el Proyecto

**Petlove** es un sistema integral para clínicas veterinarias que permite gestionar el flujo completo de atención de mascotas, desde el agendamiento de citas hasta la prescripción de medicamentos y órdenes de exámenes.

### 🛠️ Stack Tecnológico
*   **Framework:** [NestJS](https://nestjs.com/) (Node.js)
*   **Lenguaje:** [TypeScript](https://www.typescriptlang.org/)
*   **Documentación:** [Swagger / OpenAPI](https://swagger.io/)
*   **Estilo y Calidad:** ESLint & Prettier

---

## 📂 Contenido de la Wiki

Para facilitar la navegación, puedes utilizar el menú de la derecha (o de la barra lateral) o acceder a las secciones clave directamente desde aquí:

### 🧩 Módulos del Sistema
*   **[Módulo de Usuarios](Modulo-Usuarios):** Administración de dueños de mascotas, pacientes veterinarios (mascotas), personal médico (veterinarios) y agenda de citas.
*   **[Módulo de Gestión Clínica](Modulo-Gestion-Clinica):** Registro detallado de consultas clínicas, exámenes de laboratorio y recetas médicas.
*   **[Módulo de Catálogo](Modulo-Catalogo):** Inventario de productos físicos en venta y catálogo de servicios veterinarios/estéticos.

### ⚙️ Desarrollo y Despliegue
*   **[Diagrama de clases](Diagrama):** Diagrama de clases inicial para el proyecto en base a User Histories y Sitemap
*   **[Guía de Instalación y Ejecución](Guia-de-Desarrollo):** Comandos rápidos para levantar el entorno de desarrollo y testing local.
*   **[Estándares de Código](Estandares-de-Codigo):** Reglas para mantener un código limpio, uso de DTOs y formateadores.
*   Documentación de Endpoints(Documentacion-API): ([http://localhost:3000/api/](http://localhost:3000/api/))

### Versionamiento y Desarrollo colaborativo
*   **[Estrategia adoptada](Gitflow):** La estrategia adoptada será GitFlow, utilizando Git como sistema de control de versiones y GitHub como plataforma de alojamiento y colaboración.

---

## ⚡ Inicio Rápido en Local

Si acabas de clonar el proyecto, ejecuta estos comandos en tu terminal para iniciar la aplicación:

```bash
# 1. Instalar dependencias
npm install

# 2. Compilacion de proyecto de TypeScript a JavaScript
npm run build

# 3. Iniciar en modo desarrollo
npm run start:dev

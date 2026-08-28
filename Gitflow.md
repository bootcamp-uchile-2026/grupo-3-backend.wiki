# 👥 Módulo de Usuarios y Citas
El presente documento establece la estrategia de versionamiento y el flujo de ramas que se utilizará durante el desarrollo colaborativo del proyecto PetLove.
El objetivo es definir una metodología común que permita organizar el desarrollo, facilitar la colaboración entre los integrantes del equipo, mantener un historial claro de cambios y controlar la incorporación de nuevas funcionalidades y correcciones.

---
## 🗄️ Alcance
Esta estrategia será aplicada de manera independiente a los dos componentes principales del proyecto:
•	Frontend: aplicación encargada de la interfaz y experiencia de usuario.
•	Mobile: aplicación encargada de la interfaz y experiencia de usuario en dispositivos móviles.
•	Backend: API encargada de la lógica de negocio, persistencia de datos y exposición de servicios.
Cada componente contará con su propio repositorio Git y, por lo tanto, tendrá su propio conjunto de ramas.
La existencia de repositorios independientes permite que los equipos puedan desarrollar, revisar y versionar sus respectivos componentes sin necesidad de mezclar directamente el código de frontend y mobile con el código de backend.


### 1. Persona (Base común)
Es una clase abstracta de la cual heredan los Dueños y Veterinarios.
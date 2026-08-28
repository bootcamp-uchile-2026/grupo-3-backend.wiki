# Módulo de Usuarios y Citas
El presente documento establece la estrategia de versionamiento y el flujo de ramas que se utilizará durante el desarrollo colaborativo del proyecto PetLove.
El objetivo es definir una metodología común que permita organizar el desarrollo, facilitar la colaboración entre los integrantes del equipo, mantener un historial claro de cambios y controlar la incorporación de nuevas funcionalidades y correcciones.

---
## Alcance
Esta estrategia será aplicada de manera independiente a los dos componentes principales del proyecto:
*	Frontend: aplicación encargada de la interfaz y experiencia de usuario.
*	Mobile: aplicación encargada de la interfaz y experiencia de usuario en dispositivos móviles.
*	Backend: API encargada de la lógica de negocio, persistencia de datos y exposición de servicios.
Cada componente contará con su propio repositorio Git y, por lo tanto, tendrá su propio conjunto de ramas.
La existencia de repositorios independientes permite que los equipos puedan desarrollar, revisar y versionar sus respectivos componentes sin necesidad de mezclar directamente el código de frontend y mobile con el código de backend.


## Decisión adoptada
Se ha decidido utilizar GitFlow como estrategia de branching para organizar el desarrollo colaborativo.
La estructura principal estará compuesta por:
* main
* develop
* feature/*
* release/*
* hotfix/*
La estrategia será aplicada tanto en el repositorio de frontend, mobile como en el repositorio de backend.
Por lo tanto, estos proyectos seguirán una metodología de trabajo equivalente, pero las ramas pertenecerán exclusivamente a su respectivo repositorio.

![alt](https://help.lieberlieber.com/LemonTree/attachments/LemonTree%20and%20GitFlow/GitFlow.png)

## Estructura de repositorio
Repositorio Backend
Contendrá el código relacionado con:
* API REST.
* Lógica de negocio.
* Acceso a datos.
* Autenticación y autorización.
* Validaciones.
* Persistencia de datos.
* Documentación de los servicios mediante Swagger/OpenAPI.

## Estructura de ramas
### main
La rama main contendrá únicamente versiones consideradas estables del proyecto.
No se permitirá desarrollar directamente sobre esta rama.
Las modificaciones llegarán a main mediante el proceso definido para las ramas release y hotfix.

Ejemplo:
 * main
      * v1.0.0
      * v1.1.0
      * v1.1.1

### develop
La rama develop será la rama principal de integración del desarrollo.
Las funcionalidades completadas serán incorporadas a esta rama mediante Pull Requests.

Ejemplo:
 * feature/productos -> Pull Request -> develop

La rama develop podrá contener funcionalidades que todavía no formen parte de una versión estable.

### feature/*
Las ramas feature serán utilizadas para desarrollar nuevas funcionalidades.
Cada funcionalidad deberá contar con su propia rama.

Formato:

feature/<nombre-funcionalidad>

Ejemplos:

* feature/Usuarios
* feature/Agenda
* feature/Catalogo
* feature/Servicios
* feature/ConsultasVeterinarias
* feature/Examenes
* feature/Recetario

El flujo será:
 * develop -> feature/Usuarios -> desarrollo -> Pull Request -> develop

Una vez integrada la funcionalidad y completado el proceso de revisión, la rama podrá ser eliminada.

### release/*
Las ramas release serán utilizadas para preparar una nueva versión estable del proyecto.

Formato:

release/<version>

Ejemplo:
 * release/1.0.0

El flujo será:
 * develop -> release/1.0.0 -> pruebas - correcciones - documentación -> main -> v1.0.0

Una vez aprobada la versión, será incorporada a main y se generará el correspondiente tag de versión.
La rama release también deberá integrarse nuevamente a develop para conservar las correcciones realizadas durante el proceso de preparación de la versión.

### hotfix/*

Las ramas hotfix estarán destinadas a solucionar errores críticos encontrados en versiones estables.

Formato:

hotfix/<nombre-error>

Ejemplo:
 * hotfix/login-error

El flujo será:
 * main -> hotfix/login-error -> correccion -> main -> develop

Esto permitirá corregir una versión estable sin esperar al desarrollo de una nueva versión completa.

###


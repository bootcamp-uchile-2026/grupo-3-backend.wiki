# Verisionamiento Gitflow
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

feature/\<nombre-funcionalidad\>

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

release/\<version\>

Ejemplo:
 * release/1.0.0

El flujo será:
 * develop -> release/1.0.0 -> pruebas - correcciones - documentación -> main -> v1.0.0

Una vez aprobada la versión, será incorporada a main y se generará el correspondiente tag de versión.
La rama release también deberá integrarse nuevamente a develop para conservar las correcciones realizadas durante el proceso de preparación de la versión.

### hotfix/*

Las ramas hotfix estarán destinadas a solucionar errores críticos encontrados en versiones estables.

Formato:

hotfix/\<nombre-error\>

Ejemplo:
 * hotfix/login-error

El flujo será:
 * main -> hotfix/login-error -> correccion -> main -> develop

Esto permitirá corregir una versión estable sin esperar al desarrollo de una nueva versión completa.

### Flujo general de trabajo
El flujo de desarrollo será:

* main -> release/* -> develop -> feature/* (Desarrollo) -> Pull Request -> develop 

Para modificaciones urgentes:
* main -> hotfix/* -> main / develop

### Pull Requests y revisión de código
Para mantener un desarrollo colaborativo y reducir la incorporación de errores, las ramas develop y main deberán estar protegidas.
Los integrantes del equipo no deberán realizar modificaciones directamente sobre estas ramas.

El flujo esperado será:
* Feature -> Commit -> Push -> Pull Request -> Revisión de código -> Validación / pruebas -> Merge -> Develop

Los Pull Requests deberán indicar claramente:
* Funcionalidad o problema abordado.
* Descripción de los cambios.
* Relación con la tarea o issue correspondiente.
* Evidencia de pruebas cuando corresponda.
* Posibles impactos sobre otros componentes.

### Convención de nombres
Se utilizarán nombres descriptivos para las ramas.

Nuevas funcionalidades
feature/\<nombre\>
Ejemplo:
* feature/Usuarios-login

Correcciones
bugfix/\<nombre\>
Ejemplo:
* bugfix/product-validation

Preparación de versiones
release/\<version\>
Ejemplo:
* release/1.0.0

Correcciones urgentes
hotfix/\<nombre\>
Ejemplo:
* hotfix/payment-error

Los nombres deberán utilizar preferentemente minúsculas y guiones para separar palabras.

### Coordinación de cambios en la API
Aunque frontend, mobile y backend tengan repositorios independientes, deberán coordinar los cambios que afecten el contrato de la API.
Por ejemplo, si el backend modifica:
* GET /usuarios/mascotas
y cambia la estructura de su respuesta, este cambio deberá ser comunicado al equipo frontend y mobile antes de ser integrado en una versión que pueda afectar la aplicación.
Se buscará evitar cambios incompatibles sin coordinación previa.
En caso de requerirse cambios importantes, podrán evaluarse estrategias como:

* /api/v1/usuarios
* /api/v2/usuarios

permitiendo una transición controlada entre versiones.

### Responsabilidades
Como Equipo Backend, seremos responsables de:

*	Mantener el repositorio backend.
*	Implementar la API.
*	Mantener actualizada la documentación Swagger/OpenAPI.
*	Informar cambios en los contratos de los servicios.
*	Mantener la estabilidad de las versiones publicadas.

### Conclusión

La adopción de GitFlow permitirá mantener un flujo de trabajo ordenado y predecible para el desarrollo colaborativo del proyecto.
La estrategia contempla repositorios independientes para frontend, mobile y backend, ramas específicas para funcionalidades, mecanismos de revisión mediante Pull Requests, preparación controlada de releases y gestión de correcciones urgentes.
La integración entre ambos componentes se realizará a través de la API y su documentación, evitando mezclar directamente ramas o código entre los repositorios.
De esta manera, se logra separar claramente dos responsabilidades:
GitFlow controlará cómo evolucionarán y se versionarán los proyectos.
La API y su contrato OpenAPI/Swagger controlan cómo se comunicarán frontend, mobile y backend.


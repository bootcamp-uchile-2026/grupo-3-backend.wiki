# 👥 Módulo de Usuarios y Citas
Este módulo gestiona la información de todos los actores del sistema (dueños de mascotas, veterinarios), los perfiles clínicos de las mascotas y la agenda de citas médicas.
---
## 🗄️ Modelos de Datos (Entidades)
### 1. Persona (Base común)
Es una clase abstracta de la cual heredan los Dueños y Veterinarios.
| Atributo | Tipo | Descripción | Requerido |
| :--- | :--- | :--- | :--- |
| `id` | `string` | Identificador único | Sí |
| `nombre` | `string` | Nombre de la persona | Sí |
| `apellidos` | `string` | Apellidos de la persona | Sí |
| `edad` | `number` | Edad de la persona | Sí |
| `direccion` | `string` | Dirección física | Sí |
| `correoElectronico`| `string` | Correo electrónico de contacto | Sí |
| `password` | `string` | Contraseña de la cuenta | No |
### 2. Dueño de Mascota (`DuenioMascota`)
Hereda directamente todos los atributos de **Persona**. Representa al cliente de la clínica.
### 3. Veterinario (`Veterinario`)
Hereda de **Persona** y añade:
| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `especialidad` | `string` | Especialidad médica del veterinario (ej. Cardiología, Fisioterapia) |
### 4. Ficha de Mascota (`FichaMascota`)
Representa al paciente animal.
| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `string` | Identificador único de la mascota |
| `nombre` | `string` | Nombre de la mascota |
| `especie` | `string` | Especie (ej. Perro, Gato, Conejo) |
| `raza` | `string` | Raza de la mascota |
| `fechaNacimiento` | `Date` | Fecha de nacimiento |
| `edad` | `number` | Edad de la mascota en años |
| `peso` | `number` | Peso de la mascota en kg |
| `sexo` | `string` | Sexo de la mascota (M/F o Macho/Hembra) |
| `foto` | `string` | URL o ruta de la foto de la mascota |
| `duenioId` | `string` | Identificador del dueño asociado |
### 5. Agenda de Citas (`AgendaCitas`)
Controla la reserva de turnos de atención.
| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `string` | Identificador único de la cita |
| `fechaCita` | `Date` | Fecha y hora programada de la cita |
| `duenioId` | `string` | Identificador del dueño que solicita |
| `veterinarioId` | `string` | Identificador del veterinario asignado |
---
## 🔌 Rutas y Endpoints (`/api/v1/usuarios`)
### Dueños de Mascotas
*   `GET /usuarios/duenios` - Obtener lista de dueños.
*   `POST /usuarios/duenios` - Crear un nuevo dueño.
*   `GET /usuarios/duenios/:id` - Obtener información detallada de un dueño por ID.
*   `PUT /usuarios/duenios/:id` - Modificar información de un dueño.
*   `DELETE /usuarios/duenios/:id` - Eliminar un dueño del sistema.
### Mascotas (Fichas)
*   `GET /usuarios/mascotas` - Obtener lista de mascotas registradas.
*   `POST /usuarios/mascotas` - Registrar una mascota.
*   `GET /usuarios/mascotas/:id` - Obtener ficha médica de una mascota por ID.
*   `PUT /usuarios/mascotas/:id` - Actualizar datos de la mascota (peso, edad, foto, etc.).
*   `DELETE /usuarios/mascotas/:id` - Eliminar registro de una mascota.
### Veterinarios
*   `GET /usuarios/veterinarios` - Listar el personal médico activo.
*   `POST /usuarios/veterinarios` - Registrar un nuevo veterinario con su especialidad.
*   `GET /usuarios/veterinarios/:id` - Obtener ficha del veterinario por ID.
*   `PUT /usuarios/veterinarios/:id` - Modificar datos del veterinario.
*   `DELETE /usuarios/veterinarios/:id` - Eliminar veterinario del directorio.
### Agenda de Citas
*   `GET /usuarios/citas` - Listar todas las citas programadas.
*   `POST /usuarios/citas` - Reservar una nueva cita veterinaria.
*   `GET /usuarios/citas/:id` - Consultar detalles de una cita.
*   `PUT /usuarios/citas/:id` - Reprogramar o modificar los datos de una cita.
*   `DELETE /usuarios/citas/:id` - Cancelar una cita.
*   `GET /usuarios/citas/duenio/:duenioId` - Consultar citas de un dueño.
*   `GET /usuarios/citas/veterinario/:veterinarioId` - Consultar citas de un veterinario.

## 🔄 DTO's de Entrada y Salida 
### Dueños de Mascotas
#### DTO Entrada: create-duenio.dto
| Atributo | Tipo | Descripción | Requerido |
| :--- | :--- | :--- | :--- |
| `nombre` | `string` | Nombre de la persona | Sí |
| `apellidos` | `string` | Apellidos de la persona | Sí |
| `edad` | `number` | Edad de la persona | Sí |
| `direccion` | `string` | Dirección física | Sí |
| `correoElectronico`| `string` | Correo electrónico de contacto | Sí |
| `password` | `string` | Contraseña de la cuenta | Sí |

Metodos Asociados:
*   `POST /usuarios/duenios` - Crear un nuevo dueño.
*   `PUT /usuarios/duenios/:id` - Modificar información de un dueño.


#### DTO Salida: get-duenio.dto

| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `string` | Identificador único |
| `nombre` | `string` | Nombre de la persona |
| `apellidos` | `string` | Apellidos de la persona |
| `edad` | `number` | Edad de la persona |
| `direccion` | `string` | Dirección física |
| `correoElectronico`| `string` | Correo electrónico de contacto |

Metodos Asociados:
*   `GET /usuarios/duenios` - Obtener lista de dueños.
*   `POST /usuarios/duenios` - Crear un nuevo dueño.
*   `GET /usuarios/duenios/:id` - Obtener información detallada de un dueño por ID.
*   `PUT /usuarios/duenios/:id` - Modificar información de un dueño.

### Mascotas (Fichas)
#### DTO Entrada: create-mascota.dto
| Atributo | Tipo | Descripción | Requerido |
| :--- | :--- | :--- | :--- |
| `nombre` | `string` | Nombre de la mascota | Sí |
| `especie` | `string` | Especie (ej. Perro, Gato, Conejo) | Sí |
| `raza` | `string` | Raza de la mascota | Sí |
| `fechaNacimiento` | `Date` | Fecha de nacimiento | Sí |
| `edad` | `number` | Edad de la mascota en años | Sí |
| `peso` | `number` | Peso de la mascota en kg | Sí |
| `sexo` | `string` | Sexo de la mascota (M/F o Macho/Hembra) | Sí |
| `foto` | `string` | URL o ruta de la foto de la mascota | Sí |
| `duenioId` | `string` | Identificador del dueño asociado | Sí |

Metodos Asociados:
*   `POST /usuarios/mascotas` - Registrar una mascota.
*   `PUT /usuarios/mascotas/:id` - Actualizar datos de la mascota (peso, edad, foto, etc.).

#### DTO Salida: get-mascota.dto
| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `string` | Identificador único de la mascota |
| `nombre` | `string` | Nombre de la mascota |
| `especie` | `string` | Especie (ej. Perro, Gato, Conejo) |
| `raza` | `string` | Raza de la mascota |
| `fechaNacimiento` | `Date` | Fecha de nacimiento |
| `edad` | `number` | Edad de la mascota en años |
| `peso` | `number` | Peso de la mascota en kg |
| `sexo` | `string` | Sexo de la mascota (M/F o Macho/Hembra) |
| `foto` | `string` | URL o ruta de la foto de la mascota |
| `duenioId` | `string` | Identificador del dueño asociado |

Metodos Asociados:
*   `GET /usuarios/mascotas` - Obtener lista de mascotas registradas.
*   `POST /usuarios/mascotas` - Registrar una mascota.
*   `GET /usuarios/mascotas/:id` - Obtener ficha médica de una mascota por ID.
*   `PUT /usuarios/mascotas/:id` - Actualizar datos de la mascota (peso, edad, foto, etc.).

### Veterinarios
#### DTO Entrada: create-veterinario.dto
| Atributo | Tipo | Descripción | Requerido |
| :--- | :--- | :--- | :--- |
| `nombre` | `string` | Nombre de la persona | Sí |
| `apellidos` | `string` | Apellidos de la persona | Sí |
| `edad` | `number` | Edad de la persona | Sí |
| `direccion` | `string` | Dirección física | Sí |
| `correoElectronico`| `string` | Correo electrónico de contacto | Sí |
| `password` | `string` | Contraseña de la cuenta | Sí |
| `especialidad` | `string` | Especialidad médica del veterinario (ej. Cardiología, Fisioterapia) | No |

Metodos Asociados:
*   `POST /usuarios/veterinarios` - Registrar un nuevo veterinario con su especialidad.
*   `PUT /usuarios/veterinarios/:id` - Modificar datos del veterinario.


#### DTO Salida: get-veterinario.dto
| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `string` | Identificador único |
| `nombre` | `string` | Nombre de la persona |
| `apellidos` | `string` | Apellidos de la persona |
| `edad` | `number` | Edad de la persona |
| `direccion` | `string` | Dirección física |
| `correoElectronico`| `string` | Correo electrónico de contacto |
| `especialidad` | `string` | Especialidad médica del veterinario (ej. Cardiología, Fisioterapia) |

Metodos Asociados:
*   `GET /usuarios/veterinarios` - Listar el personal médico activo.
*   `POST /usuarios/veterinarios` - Registrar un nuevo veterinario con su especialidad.
*   `GET /usuarios/veterinarios/:id` - Obtener ficha del veterinario por ID.
*   `PUT /usuarios/veterinarios/:id` - Modificar datos del veterinario.

### Agenda de Citas
#### DTO Entrada: create-cita.dto
| Atributo | Tipo | Descripción | Requerido |
| :--- | :--- | :--- | :--- |
| `fechaCita` | `Date` | Fecha y hora programada de la cita | Sí |
| `duenioId` | `string` | Identificador del dueño que solicita | Sí |
| `veterinarioId` | `string` | Identificador del veterinario asignado | Sí |

Metodos Asociados:
*   `POST /usuarios/citas` - Reservar una nueva cita veterinaria.
*   `PUT /usuarios/citas/:id` - Reprogramar o modificar los datos de una cita.

#### DTO Salida: create-cita.dto
| Atributo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `string` | Identificador único de la cita |
| `fechaCita` | `Date` | Fecha y hora programada de la cita |
| `duenioId` | `string` | Identificador del dueño que solicita |
| `veterinarioId` | `string` | Identificador del veterinario asignado |

Metodos Asociados:
*   `GET /usuarios/citas` - Listar todas las citas programadas.
*   `POST /usuarios/citas` - Reservar una nueva cita veterinaria.
*   `GET /usuarios/citas/:id` - Consultar detalles de una cita.
*   `PUT /usuarios/citas/:id` - Reprogramar o modificar los datos de una cita.
*   `GET /usuarios/citas/duenio/:duenioId` - Consultar detalles de una cita.
*   `GET /usuarios/citas/veterinario/:veterinarioId` - Consultar detalles de una cita.
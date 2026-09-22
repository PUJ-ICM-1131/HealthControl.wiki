# Diagrama de clases

<div align="center">
<img width="750"  alt="WhatsApp Image 2026-09-21 at 9 40 50 PM" src="https://github.com/user-attachments/assets/9514faac-29fe-4998-8c1e-644b3a2332c2" />
</div>


---

## Visión general

El modelo de dominio de HealthControl se organiza en dos paquetes:

- **`data.model`** — las entidades del dominio: `Persona`, `PerfilUsuario`, `PersonaVinculada`, `Cita` y `Medicamento`, junto con sus enumeraciones asociadas.
- **`data.repository`** — los repositorios que exponen operaciones CRUD sobre esas entidades. En esta entrega **no hay backend ni base de datos real**: cada repositorio es un objeto único (`object` de Kotlin) que guarda los datos en una lista en memoria.

---

## Entidades

### `Persona`

Representa a un familiar o persona asociada cuya salud sigue un usuario.

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | String | Identificador único |
| `nombre` | String | Nombre |
| `apellido` | String | Apellido |
| `telefono` | String | Teléfono de contacto |
| `nombreCompleto` | String *(calculado)* | `"$nombre $apellido"` |

### `PerfilUsuario`

El perfil de salud del usuario que inició sesión. Se arma en el onboarding.

| Atributo | Tipo | Descripción |
|---|---|---|
| `nombreCompleto` | String | Nombre capturado en registro/login |
| `fechaNacimientoMillis` | Long? | Fecha de nacimiento |
| `genero` | Genero? | Ver enumeración |
| `contacto` | String | Correo o teléfono de contacto |
| `contactoEmergencia` | String | Contacto de emergencia |
| `condicionRelevante` | String | Condición de salud relevante |
| `permisoUbicacion` / `notificacionesActivas` | Boolean | Permisos del dispositivo |
| `codigoVinculacion` | String? | Código que se comparte para vincular a otra persona |
| `acompanantes` | List\<PersonaVinculada\> | Personas vinculadas a este perfil |
| `personaVinculada` | PersonaVinculada? | Persona a la que este perfil sigue, si aplica |
| `configurado` | Boolean | Define si al iniciar sesión se va al onboarding o directo al home |

> No tiene un campo de rol/tipo fijo — ver la nota de diseño al final de la página.

### `PersonaVinculada`

Representa el otro extremo de una vinculación entre dos perfiles.

| Atributo | Tipo |
|---|---|
| `nombre` | String |
| `relacion` | String |
| `codigo` | String |

### `Cita`

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | String | Identificador único |
| `personaId` | String? | `null` = cita propia; con valor = cita de una `Persona` asociada |
| `tipo` | TipoCita | Ver enumeración |
| `especialidad` | String | Solo aplica si `tipo = ESPECIALISTA` |
| `motivo` | String | Motivo de la consulta |
| `fechaMillis`, `hora`, `minuto` | Long / Int / Int | Fecha y hora agendada |
| `modalidad` | ModalidadCita | Ver enumeración |
| `institucion`, `direccion` | String | Datos para citas presenciales |
| `enlaceVirtual` | String | Dato para citas virtuales |
| `nombreMedico` | String | Médico tratante |
| `notas` | String | Notas adicionales |
| `soporteUri` | String? | Referencia a un archivo adjunto (orden, autorización) |

### `Medicamento`

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | String | Identificador único |
| `personaId` | String? | `null` = medicamento propio; con valor = de una `Persona` asociada |
| `nombre` | String | Nombre del medicamento |
| `forma` | FormaMedicamento | Ver enumeración |
| `dosis`, `unidad`, `cantidadPorToma` | String | p. ej. `50 mg`, `1` pastilla |
| `horarios` | List\<String\> | p. ej. `["8:00 AM", "8:00 PM"]` |
| `fechaInicioMillis` / `fechaFinMillis` | Long / Long? | `fechaFinMillis = null` si el tratamiento es permanente |
| `tratamientoPermanente` | Boolean | |
| `indicaciones` | String | Indicaciones de uso |
| `ordenMedicaUri` | String? | Referencia a la orden médica adjunta |

---

## Enumeraciones

| Enum | Valores |
|---|---|
| `Genero` | `MASCULINO`, `FEMENINO`, `OTRO`, `SIN_ESPECIFICAR` |
| `TipoCita` | `MEDICINA_GENERAL`, `ESPECIALISTA`, `ODONTOLOGIA`, `EXAMENES` |
| `ModalidadCita` | `PRESENCIAL`, `VIRTUAL` |
| `FormaMedicamento` | `PASTILLA`, `JARABE`, `GOTAS`, `INYECCION` |

---

## Repositorios (mocks)

| Repositorio | Gestiona | Operaciones principales |
|---|---|---|
| `SesionRepository` | `PerfilUsuario` (0..1) de la sesión activa | `validarCredenciales()`, `cerrarSesion()`, expone `perfilConfigurado` |
| `PersonaRepository` | `Persona` (0..1) | `obtenerPersonasAsociadas()`, `obtenerPorId()` |
| `CitaRepository` | `Cita` (0..*) | `registrar()`, `actualizar()`, `obtenerTodas()`, `obtenerPropias()`, `obtenerPorPersona()`, `obtenerPorId()`, `eliminar()` |
| `MedicamentoRepository` | `Medicamento` (0..*) | `registrar()`, `actualizar()`, `obtenerTodos()`, `obtenerPropios()`, `obtenerPorPersona()`, `obtenerPorId()`, `eliminar()` |

---

## Relaciones clave

| Relación | Multiplicidad |
|---|---|
| `PersonaRepository` ↔ `Persona` | 0..1 |
| `Persona` ↔ `PerfilUsuario` | 0..1 |
| `Persona` ↔ `Medicamento` | 0..* |
| `Persona` ↔ `Cita` | 0..* |
| `MedicamentoRepository` ↔ `Medicamento` | 0..* |
| `CitaRepository` ↔ `Cita` | 0..* |
| `SesionRepository` ↔ `PerfilUsuario` | 0..1 |
| `PerfilUsuario` ◆— `PersonaVinculada` (composición) | 0..* |

Cada entidad depende además de sus enumeraciones asociadas: `PerfilUsuario` de `Genero`; `Cita` de `TipoCita` y `ModalidadCita`; `Medicamento` de `FormaMedicamento`.

---

## Notas de diseño

- El enunciado pide **mocks para autenticación y backend** en esta entrega: por eso todos los repositorios y `SesionRepository.validarCredenciales()` trabajan en memoria, sin red ni persistencia real.
- `PerfilUsuario` se vincula con otros perfiles a través de `PersonaVinculada` (composición 0..*), sin distinguir roles fijos en el modelo.

### Sobre el modelo sin roles fijos (Titular/Acompañante)

Este diagrama refleja una **decisión de diseño ya tomada**: eliminar la idea de roles fijos (`Titular` / `Acompañante`) del modelo de dominio, para que cualquier perfil pueda vincularse con otro y monitorear su información de forma simétrica — tal como lo pide HU-02 ("sin que la app nos asigne roles fijos y no sea confuso").

La implementación actual del código (entrega 1) todavía conserva, como remanente de una iteración anterior del diseño, el enum `TipoPerfil` (`TITULAR`/`ACOMPANANTE`) y la lógica de navegación que depende de él. Esto es intencional y esperado en esta etapa: como esta entrega solo evalúa **diseño de interfaz y navegación con mocks**, ese código heredado no afecta lo que se está calificando. Con la siguiente entrega, cuando se implemente el backend real, el código se actualizará para que coincida con este diagrama: se retirará `TipoPerfil` y la vinculación entre perfiles funcionará de forma simétrica, sin un rol fijo asignado por la app.
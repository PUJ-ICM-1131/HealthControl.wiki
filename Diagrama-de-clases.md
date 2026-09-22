
# Diagrama de clases (Fase de diseño)
<div align="center">
<img width="750" alt="Diagrama de clases de HealthControl" src="https://github.com/user-attachments/assets/cdb0edb8-f89b-4778-959f-8bce8859a189" />
</div>

---

## Visión general

El modelo de dominio de HealthControl se organiza en dos paquetes:

- **`data.model`** — las entidades del dominio: `Persona`, `PerfilUsuario`, `PersonaVinculada`, `Cita` y `Medicamento`, junto con sus enumeraciones asociadas.
- **`data.repository`** — los repositorios que exponen operaciones CRUD sobre esas entidades. En esta entrega **no hay backend ni base de datos real**: cada repositorio es un objeto único (`object` de Kotlin) que guarda los datos en una lista en memoria, simulando lo que en una siguiente entrega sería una fuente de datos persistente.

---

## Entidades

### `Persona`

Representa a un familiar o persona asociada cuya salud sigue un **Titular** o un **Acompañante**.

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | String | Identificador único |
| `nombre` | String | Nombre |
| `apellido` | String | Apellido |
| `telefono` | String | Teléfono de contacto |
| `nombreCompleto` | String *(calculado)* | `"$nombre $apellido"` |

### `PerfilUsuario`

El perfil de salud del usuario que inició sesión. Se arma en el onboarding y define si la app se comporta como Titular o Acompañante.

| Atributo | Tipo | Descripción |
|---|---|---|
| `nombreCompleto` | String | Nombre capturado en registro/login |
| `fechaNacimientoMillis` | Long? | Fecha de nacimiento |
| `genero` | Genero? | Ver enumeración |
| `contacto` | String | Correo o teléfono de contacto |
| `contactoEmergencia` | String | Contacto de emergencia |
| `tipoPerfil` | TipoPerfil | TITULAR o ACOMPAÑANTE |
| `condicionRelevante` | String | Condición de salud relevante |
| `permisoUbicacion` / `notificacionesActivas` | Boolean | Permisos del dispositivo |
| `codigoVinculacion` | String? | Código que un Titular comparte para vincular acompañantes |
| `acompanantes` | List\<PersonaVinculada\> | Acompañantes vinculados (vista Titular) |
| `personaVinculada` | PersonaVinculada? | Titular al que sigue (vista Acompañante) |
| `configurado` | Boolean | Define si al iniciar sesión se va al onboarding o directo al home |

### `PersonaVinculada`

Representa el otro extremo de una vinculación Titular–Acompañante.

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
| `TipoPerfil` | `TITULAR`, `ACOMPANANTE` |
| `Genero` | `MASCULINO`, `FEMENINO`, `OTRO`, `SIN_ESPECIFICAR` |
| `TipoCita` | `MEDICINA_GENERAL`, `ESPECIALISTA`, `ODONTOLOGIA`, `EXAMENES` |
| `ModalidadCita` | `PRESENCIAL`, `VIRTUAL` |
| `FormaMedicamento` | `PASTILLA`, `JARABE`, `GOTAS`, `INYECCION` |

---

## Repositorios (mocks)

Todos siguen el mismo patrón: un `object` (singleton) que guarda una `MutableList` privada con datos de ejemplo precargados, y expone operaciones de alta, edición, consulta y borrado.

| Repositorio | Gestiona | Operaciones principales |
|---|---|---|
| `SesionRepository` | `PerfilUsuario` (0..1) de la sesión activa | `validarCredenciales()`, `cerrarSesion()`, expone `perfil` y `perfilConfigurado` |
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
| `PerfilUsuario` ↔ `PersonaVinculada` (acompañantes) | 0..* |
| `PerfilUsuario` ↔ `PersonaVinculada` (personaVinculada) | 0..1 |

Además, cada entidad depende de sus enumeraciones asociadas: `PerfilUsuario` de `TipoPerfil` y `Genero`; `Cita` de `TipoCita` y `ModalidadCita`; `Medicamento` de `FormaMedicamento`.

---

## Notas de diseño

- El enunciado pide **mocks para autenticación y backend** en esta entrega: por eso todos los repositorios y `SesionRepository.validarCredenciales()` trabajan en memoria, sin red ni persistencia real.
- El modelo **Titular / Acompañante** es el eje del dominio: un `TITULAR` gestiona su propia salud y puede compartir un `codigoVinculacion` para que un `ACOMPANANTE` monitoree su información sin compartir credenciales.
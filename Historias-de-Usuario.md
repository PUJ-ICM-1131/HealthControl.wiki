# Historias de Usuario

34 historias de usuario, organizadas en 8 módulos funcionales. Se enumeran con el formato `HU-XX` para poder referenciarlas desde el código, los commits y el diagrama de clases.

---

## Perfiles y autenticación

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-01 | Como nuevo usuario, quiero registrarme e iniciar sesión en la app, para acceder a mi información de forma segura. | Alta |
| HU-02 | Como usuario, quiero poder asociar mi cuenta con la de otro usuario, para poder ver y compartir información entre ambos, sin que la app nos asigne roles fijos y no sea confuso. | Alta |
| HU-03 | Como usuario, quiero vincularme con otro usuario (mediante invitación o contacto de la agenda), para poder monitorear su información y que, de la misma forma, él pueda monitorear la mía. | Alta |
| HU-04 | Como usuario, quiero gestionar varias asociaciones con otros usuarios desde una sola cuenta, para acompañar a más de una persona si es necesario. | Alta |
| HU-05 | Como usuario, quiero iniciar sesión con mi cuenta de Google, para entrar sin crear otra contraseña. | Alta |
| HU-06 | Como usuario, quiero entrar a la app con mi huella digital, para no escribir mi contraseña cada vez. | Media |
| HU-07 | Como usuario, quiero cerrar sesión, para que nadie más acceda a mi información desde mi teléfono. | Alta |
| HU-08 | Como nuevo usuario, quiero configurar mi perfil al primer ingreso (foto, datos de salud y teléfono de emergencia), para que la app tenga mi información básica. | Alta |
| HU-09 | Como usuario, quiero editar mi perfil y cambiar mi foto desde la cámara o la galería, para mantener mis datos actualizados. | Media |

## Citas médicas

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-10 | Como usuario, quiero registrar una cita médica (tipo, fecha, hora, ubicación, médico), para no depender de recordarla de memoria. | Alta |
| HU-11 | Como titular, quiero editar o cancelar una cita registrada, para mantener actualizada mi agenda médica. | Media |
| HU-12 | Como titular, quiero ver un calendario o lista de mis próximas citas, para organizar mi semana. | Alta |
| HU-13 | Como titular, quiero consultar el historial de mis citas pasadas, para llevar seguimiento de mis controles médicos. | Media |
| HU-14 | Como titular, quiero adjuntar un soporte a mi cita (foto con la cámara o un documento del teléfono), para tener a mano la autorización o la orden. | Media |

## Medicamentos

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-15 | Como titular, quiero adjuntar una foto de mi orden médica, para no tener que escribir manualmente cada medicamento recetado. | Alta |
| HU-16 | Como titular, quiero registrar la dosis y el horario de cada medicamento, para llevar un control claro de mi tratamiento. | Alta |
| HU-17 | Como titular, quiero marcar un medicamento como "tomado" o "pendiente", para llevar registro de mi adherencia al tratamiento. | Alta |
| HU-18 | Como acompañante, quiero ver el historial de adherencia a los medicamentos de mi familiar, para saber si está cumpliendo su tratamiento. | Alta |

## GPS y mapas

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-19 | Como titular, quiero ver centros médicos cercanos en un mapa, para encontrar opciones cerca de mi ubicación. | Media |
| HU-20 | Como titular, quiero trazar una ruta hacia el lugar de mi cita, para llegar sin problemas. | Alta |
| HU-21 | Como titular, quiero que el mapa se oriente según la dirección en la que me desplazo (giroscopio), para navegar de forma más intuitiva. | Media |
| HU-22 | Como acompañante, quiero ver la última ubicación conocida de mi familiar dependiente, para tener tranquilidad sobre su desplazamiento. | Alta |
| HU-23 | Como usuario, quiero que el mapa cambie automáticamente a modo oscuro o claro según la luz del ambiente, para verlo bien de día y de noche. | Baja |

## Sensor de salud (smartwatch)

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-24 | Como titular, quiero conectar mi smartwatch a la app, para que mi frecuencia cardíaca se registre automáticamente. | Alta |
| HU-25 | Como titular, quiero recibir una alerta si mi ritmo cardíaco está fuera de rango, para tomar acción a tiempo. | Alta |
| HU-26 | Como acompañante, quiero ver un gráfico reciente de la frecuencia cardíaca de mi familiar, para monitorear su estado de salud. | Alta |

## Contactos y notificaciones

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-27 | Como titular, quiero seleccionar un contacto de emergencia desde mi agenda, para que la app pueda notificarlo si es necesario. | Media |
| HU-28 | Como titular, quiero recibir recordatorios de mis dosis de medicamentos y citas próximas, para no olvidarlas. | Alta |
| HU-29 | Como sistema, quiero notificar automáticamente al contacto de emergencia cuando se detecte una alerta de salud, para que reciba ayuda oportuna. | Alta |
| HU-30 | Como titular, quiero que la app detecte si sufro una caída y me muestre una alerta para llamar a mi contacto de emergencia, para recibir ayuda aunque no pueda pedirla. | Alta |

## Historial médico

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-31 | Como titular o acompañante, quiero consultar un historial consolidado de citas, medicamentos y signos vitales, para tener una visión completa de mi salud o la de mi familiar. | Alta |
| HU-32 | Como titular o acompañante, quiero exportar el historial médico en PDF, para compartirlo con un médico o con otro familiar. | Media |

## Monitoreo (vista del acompañante)

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-33 | Como acompañante, quiero ver en una sola pantalla las citas, medicamentos y ubicación de mi familiar dependiente, para monitorear su bienestar sin tener que revisar módulo por módulo. | Alta |
| HU-34 | Como acompañante, quiero cambiar entre mi perfil y el de una persona vinculada, para consultar su información sin cerrar sesión. | Alta |

---

## Estado de implementación

Estado al cierre de la entrega 3 (implementación multi-usuario).

| Módulo | Implementadas | Parciales | Pendientes | Código principal |
|---|---|---|---|---|
| Perfiles y autenticación | HU-01, HU-02, HU-03, HU-04, HU-05, HU-06, HU-07, HU-08, HU-09 | — | — | `LoginScreen`, `RegisterScreen`, `ProfileSetupScreen`, `ProfileScreen`, `VinculacionesSection`, `VinculacionRepository`, `UsuarioRepository` |
| Citas médicas | HU-10, HU-11, HU-12, HU-13, HU-14 | — | — | `AppointmentRegisterScreen`, `DetalleCitaScreen`, `RemindersScreen`, `HistoryScreen`, `CitaRepository` |
| Medicamentos | HU-15, HU-16, HU-17 | HU-18 (el acompañante consulta las tomas confirmadas de su familiar, sin un historial de adherencia por periodos) | — | `MedicationRegisterScreen`, `DetalleMedicamentoScreen`, `MedicamentoRepository`, `TomaRepository`, `TomasViewModel` |
| GPS y mapas | HU-19, HU-20, HU-22, HU-23 | — | HU-21 | `MapScreen`, `MapViewModel`, `RutaRepository`, `CentroSaludRepository`, `UbicacionRepository`, `SeguimientoUbicacionService`, `rememberMapLight` |
| Sensor de salud (smartwatch) | — | — | HU-24, HU-25, HU-26 | — |
| Contactos y notificaciones | HU-27, HU-28, HU-30 | HU-29 (tras una caída se abre el marcador con el contacto de emergencia; no se le envía un aviso automático) | — | `ContactosRepository`, `SeleccionarContactoButton`, `Notificaciones`, `RecordatoriosProgramados`, `AvisosVinculacion`, `CaidaDetector`, `AlertaCaidaDialog` |
| Historial médico | — | HU-31 (citas y medicamentos, sin signos vitales) | HU-32 | `HistoryScreen` |
| Monitoreo | HU-34 | HU-33 (el acompañante consulta citas, medicamentos y tomas de su familiar desde Inicio y Pendientes, y su ubicación desde el mapa) | — | `HomeScreen`, `RemindersScreen`, `MapScreen`, `BannerFamiliar` |

Cambios frente a la entrega 2:

- **HU-02, HU-03 y HU-04:** la vinculación es real entre cuentas, por código o código QR, con varias personas a la vez y permiso opcional de gestión.
- **HU-17:** cada dosis se puede marcar como tomada y queda guardada en Firestore.
- **HU-19:** botón "Centros de salud cercanos" con la Mapbox Search Box API.
- **HU-20:** desde el detalle de la cita se abre el mapa en su dirección para trazar la ruta.
- **HU-22:** la ubicación de la persona vinculada es real y se actualiza en tiempo real.
- **HU-27:** el contacto de emergencia se elige desde la agenda del teléfono.
- **HU-28:** recordatorios con notificaciones del sistema para dosis y citas.

Los términos "titular" y "acompañante" se conservan en el texto de las historias, pero en la app no son roles fijos: cualquier usuario puede vincularse con otro (HU-02).
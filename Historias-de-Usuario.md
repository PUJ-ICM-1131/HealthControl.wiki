# Historias de Usuario

25 historias de usuario, organizadas en 8 módulos funcionales. Se enumeran con el formato `HU-XX` para poder referenciarlas desde el código, los commits y el diagrama de clases.

[📄 Documento original (.docx)](https://github.com/user-attachments/files/32492678/HU.Health.Control.docx)

---

## Perfiles y autenticación

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-01 | Como nuevo usuario, quiero registrarme e iniciar sesión en la app, para acceder a mi información de forma segura. | Alta |
| HU-02 | Como usuario, quiero poder asociar mi cuenta con la de otro usuario, para poder ver y compartir información entre ambos, sin que la app nos asigne roles fijos y no sea confuso. | Alta |
| HU-03 | Como usuario, quiero vincularme con otro usuario (mediante invitación o contacto de la agenda), para poder monitorear su información y que, de la misma forma, él pueda monitorear la mía. | Alta |
| HU-04 | Como usuario, quiero gestionar varias asociaciones con otros usuarios desde una sola cuenta, para acompañar a más de una persona si es necesario. | Alta |

## Citas médicas

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-05 | Como titular, quiero registrar una cita médica (tipo, fecha, hora, ubicación, médico), para no depender de recordarla de memoria. | Alta |
| HU-06 | Como titular, quiero editar o cancelar una cita registrada, para mantener actualizada mi agenda médica. | Media |
| HU-07 | Como titular, quiero ver un calendario o lista de mis próximas citas, para organizar mi semana. | Alta |
| HU-08 | Como titular, quiero consultar el historial de mis citas pasadas, para llevar seguimiento de mis controles médicos. | Media |

## Medicamentos

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-09 | Como titular, quiero adjuntar una foto de mi orden médica, para no tener que escribir manualmente cada medicamento recetado. | Alta |
| HU-10 | Como titular, quiero registrar la dosis y el horario de cada medicamento, para llevar un control claro de mi tratamiento. | Alta |
| HU-11 | Como titular, quiero marcar un medicamento como "tomado" o "pendiente", para llevar registro de mi adherencia al tratamiento. | Alta |
| HU-12 | Como acompañante, quiero ver el historial de adherencia a los medicamentos de mi familiar, para saber si está cumpliendo su tratamiento. | Alta |

## GPS y mapas

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-13 | Como titular, quiero ver centros médicos cercanos en un mapa, para encontrar opciones cerca de mi ubicación. | Media |
| HU-14 | Como titular, quiero trazar una ruta hacia el lugar de mi cita, para llegar sin problemas. | Alta |
| HU-15 | Como titular, quiero que el mapa se oriente según la dirección en la que me desplazo (giroscopio), para navegar de forma más intuitiva. | Media |
| HU-16 | Como acompañante, quiero ver la última ubicación conocida de mi familiar dependiente, para tener tranquilidad sobre su desplazamiento. | Alta |

## Sensor de salud (smartwatch)

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-17 | Como titular, quiero conectar mi smartwatch a la app, para que mi frecuencia cardíaca se registre automáticamente. | Alta |
| HU-18 | Como titular, quiero recibir una alerta si mi ritmo cardíaco está fuera de rango, para tomar acción a tiempo. | Alta |
| HU-19 | Como acompañante, quiero ver un gráfico reciente de la frecuencia cardíaca de mi familiar, para monitorear su estado de salud. | Alta |

## Contactos y notificaciones

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-20 | Como titular, quiero seleccionar un contacto de emergencia desde mi agenda, para que la app pueda notificarlo si es necesario. | Media |
| HU-21 | Como titular, quiero recibir recordatorios de mis dosis de medicamentos y citas próximas, para no olvidarlas. | Alta |
| HU-22 | Como sistema, quiero notificar automáticamente al contacto de emergencia cuando se detecte una alerta de salud, para que reciba ayuda oportuna. | Alta |

## Historial médico

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-23 | Como titular o acompañante, quiero consultar un historial consolidado de citas, medicamentos y signos vitales, para tener una visión completa de mi salud o la de mi familiar. | Alta |
| HU-24 | Como titular o acompañante, quiero exportar el historial médico en PDF, para compartirlo con un médico o con otro familiar. | Media |

## Monitoreo (vista del acompañante)

| ID | Historia de usuario | Prioridad |
|---|---|---|
| HU-25 | Como acompañante, quiero ver en una sola pantalla las citas, medicamentos y ubicación de mi familiar dependiente, para monitorear su bienestar sin tener que revisar módulo por módulo. | Alta |

---

## Cobertura en esta entrega

Esta entrega solo exige diseño de interfaz y navegación básica (con mocks para auth/backend), no la funcionalidad completa. Así quedó cada módulo:

| Módulo | Pantallas / clases relacionadas | Estado |
|---|---|---|
| Perfiles y autenticación (HU-01 a HU-04) | `LoginScreen`, `RegisterScreen`, `ProfileScreen` (generar/ingresar código de vinculación), `VinculacionSimulator` | UI implementada. Falta un selector real de tipo de perfil (ver nota abajo) |
| Citas médicas (HU-05 a HU-08) | `AppointmentRegisterScreen`, `DetalleCitaScreen`, `RemindersScreen`, `CitaRepository` | Implementado con datos mock en memoria |
| Medicamentos (HU-09 a HU-12) | `MedicationRegisterScreen`, `DetalleMedicamentoScreen`, `MedicamentoRepository` | Registro y adjuntos implementados; falta el marcado "tomado/pendiente" (HU-11) |
| GPS y mapas (HU-13 a HU-16) | `MapScreen` | Pantalla y permiso de ubicación mockeados; sin integración real de mapas/rutas/giroscopio (esperable en esta etapa) |
| Sensor de salud (HU-17 a HU-19) | — | Solo existe un acceso rápido "Medir Signos" (placeholder) en `HomeScreen`/`MonitoreoScreen`; sin integración de smartwatch |
| Contactos y notificaciones (HU-20 a HU-22) | `ProfileSetupScreen` (contacto de emergencia), `RemindersScreen` | Captura de datos implementada; no hay notificaciones push reales ni alerta automática (HU-22) |
| Historial médico (HU-23, HU-24) | `HistoryScreen` | Listado implementado; sin exportación a PDF (HU-24) |
| Monitoreo del acompañante (HU-25) | `MonitoreoScreen` | Pantalla implementada, pero no se puede llegar a ella navegando normalmente: no existe un selector de `tipoPerfil` en el onboarding, así que todo perfil nuevo queda como `TITULAR` por defecto |

> ⚠️ Punto a resolver o al menos mencionar en la sustentación: el modelo Titular/Acompañante (eje de HU-02, HU-03, HU-04 y HU-25) está en el dominio y en la navegación, pero hoy no hay forma de elegir "Acompañante" desde la UI (ver `ProfileSetupScreen`/`PerfilSetupViewModel`).
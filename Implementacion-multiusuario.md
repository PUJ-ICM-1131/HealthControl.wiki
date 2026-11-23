Esta página describe la implementación multi-usuario de HealthControl (entrega 3). Sobre la base mono-usuario, la aplicación ahora permite que varias personas se vinculen entre sí, compartan y gestionen información de salud en tiempo real, sigan la ubicación de sus personas vinculadas, reciban notificaciones y consuman servicios externos REST.

**Video de la demostración:** [Ver en YouTube](URL_DEL_VIDEO)

---

## Resumen

| Componente | Implementación | Código principal |
|---|---|---|
| Base de datos multi-usuario | Cloud Firestore con vínculos entre usuarios, permisos de consulta y de gestión, y reglas de seguridad por usuario | `VinculacionRepository`, `UsuarioRepository`, `CitaRepository`, `MedicamentoRepository`, `TomaRepository`, `firestore.rules` |
| Tiempo real | Listeners de Firestore (`addSnapshotListener`) expuestos como `Flow` | `PerfilViewModel` |
| Seguimiento de posición | Servicio en primer plano que publica la ubicación y mapa que la muestra en vivo | `SeguimientoUbicacionService`, `UbicacionRepository`, `MapViewModel` |
| Notificaciones | Recordatorios de dosis y citas, y avisos entre personas vinculadas | `Notificaciones`, `RecordatoriosProgramados`, `RecordatorioReceiver`, `AvisosVinculacion` |
| Servicios REST | Mapbox Directions, Mapbox Search Box y goQR.me | `RutaRepository`, `CentroSaludRepository`, `ProfileScreen` |
| Acceso a hardware | Cámara, galería, almacenamiento interno, contactos, acelerómetro y sensor de luz | `PhotoActions`, `AdjuntosLocales`, `ContactosRepository`, `CaidaDetector`, `rememberMapLight` |

---

## 1. Base de datos dinámica y múltiples usuarios

### Estructura en Cloud Firestore

```
usuarios/{uid}                                   perfil privado del usuario
   ├── citas/{id}                                citas médicas
   ├── medicamentos/{id}                         medicamentos y horarios
   └── tomas/{medicamentoId}_{fecha}_{horario}   confirmación de cada dosis tomada
perfilesCompartidos/{uid}                        datos de salud que el usuario acepta compartir
codigos/{codigo}                                 a qué usuario pertenece cada código de vinculación
invitaciones/{emisorUid}_{destinatarioUid}       solicitud o vínculo entre dos usuarios
ubicaciones/{uid}                                última ubicación compartida (opcional)
```

| Colección | Contenido |
|---|---|
| `usuarios/{uid}` | Perfil completo. Solo lo lee y lo modifica su dueño |
| `perfilesCompartidos/{uid}` | Copia de los datos de salud sin correo, teléfono ni ajustes. La leen las personas vinculadas |
| `invitaciones/{emisor}_{destinatario}` | Nombres, estado (`PENDIENTE`, `ACEPTADA`, `RECHAZADA`, `CANCELADA`, `REVOCADA`), si se pidió permiso de gestión y quién lo concedió |
| `usuarios/{uid}/citas` y `medicamentos` | Registros de salud con auditoría: quién los creó y quién los modificó por última vez |
| `usuarios/{uid}/tomas` | Una confirmación por medicamento, día y horario |
| `ubicaciones/{uid}` | Punto geográfico y hora de la última actualización |

### Vinculación entre usuarios

1. Cada usuario tiene un **código de vinculación** de 6 caracteres, visible en su perfil y también como **código QR**.
2. Otro usuario escribe el código o **escanea el QR** y envía una solicitud. Se crea `invitaciones/{emisor}_{destinatario}` en estado `PENDIENTE`.
3. El destinatario la **acepta** o la **rechaza**. El emisor puede **cancelarla** mientras esté pendiente.
4. Con el vínculo aceptado, ambos pueden consultar los datos compartidos del otro. Cualquiera puede **desvincularse** (estado `REVOCADA`).
5. Un usuario puede tener **varios vínculos** al mismo tiempo y cambiar entre su perfil y el de cada persona vinculada sin cerrar sesión.

### Permiso de gestión

Además de consultar, un vínculo puede incluir **permiso de gestión**. Quien lo concede autoriza a la otra persona a **crear y editar sus citas y medicamentos**, por ejemplo un hijo que agenda las citas de su mamá. El permiso se puede retirar en cualquier momento y el vínculo queda solo de consulta. Las **tomas** siempre las confirma el titular. Cada cita y medicamento muestra quién lo registró y quién lo modificó por última vez.

### Seguridad

Las reglas de `firestore.rules` validan cada operación en el servidor:

- El perfil privado solo es accesible para su dueño.
- Los datos compartidos, citas, medicamentos, tomas y ubicación solo los leen personas con un vínculo `ACEPTADA`.
- Solo el titular o quien tiene permiso de gestión puede escribir citas y medicamentos.
- Las transiciones de estado de una invitación están restringidas: solo el destinatario acepta o rechaza, solo el emisor cancela.
- Se valida el tipo y el tamaño de cada campo, y las fechas de servidor.

### Tiempo real

Toda la información multi-usuario se escucha con `addSnapshotListener` de Firestore, convertida en `Flow` con `callbackFlow` y colectada en `PerfilViewModel`. Cuando una persona vinculada registra una cita, confirma una toma o acepta una solicitud, el cambio aparece en el otro dispositivo en segundos, sin recargar la pantalla.

**Código:** `VinculacionRepository`, `UsuarioRepository`, `CitaRepository`, `MedicamentoRepository`, `TomaRepository`, `PerfilViewModel`, `VinculacionesSection`, `SelectorPersonaSalud`, `AuditoriaRegistroSection`

---

## 2. Seguimiento de posición en tiempo real

- **Compartir mi ubicación:** desde el perfil, el usuario activa el seguimiento. Un **servicio en primer plano** (`SeguimientoUbicacionService`) obtiene la posición con `FusedLocationProviderClient` cada 5 a 10 segundos y la publica en `ubicaciones/{uid}`. Sigue funcionando con la app minimizada o la pantalla bloqueada, y muestra una notificación permanente mientras está activo.
- **Consentimiento:** la ubicación solo se publica si el usuario lo aceptó (`compartirUbicacion`). Puede detenerlo o retirar el permiso cuando quiera; el servicio se detiene solo si se pierde el permiso o se cierra la sesión.
- **Ver a mis personas vinculadas:** el mapa escucha en tiempo real la ubicación de cada persona vinculada y mueve su marcador a medida que se desplaza. Desde el marcador se puede trazar una ruta hasta ella.
- **Lugar de la cita:** desde el detalle de una cita presencial, el botón para ver el lugar abre el mapa en la dirección de la cita y permite trazar la ruta hasta allá.

**Código:** `SeguimientoUbicacionService`, `SeguimientoUbicacionCard`, `UbicacionRepository`, `MapViewModel`, `MapScreen`, `VerLugarCitaButton`, `UbicacionCitas`

---

## 3. Notificaciones

Las notificaciones son del sistema Android: aparecen en la barra de estado, en la bandeja y en la pantalla de bloqueo. La app usa tres canales, que el usuario puede ver y configurar en Ajustes:

| Canal | Importancia | Uso |
|---|---|---|
| Recordatorios de dosis y citas | Alta (ventana emergente y sonido) | Recordatorios propios |
| Personas vinculadas | Normal | Avisos entre usuarios |
| Ubicación compartida | Baja | Aviso permanente del seguimiento |

### Recordatorios

| Notificación | Cuándo se muestra |
|---|---|
| "Hora de tu medicamento" con nombre, dosis y cantidad | A cada horario del medicamento, todos los días hasta la fecha de fin del tratamiento |
| "Tienes una cita a las ..." con tipo y lugar | Una hora antes de la cita |

Se programan con **AlarmManager** (alarmas exactas), por lo que llegan aunque la app esté cerrada. Se reprograman automáticamente cuando se crea, edita o elimina una cita o un medicamento, y se cancelan al cerrar sesión. Si una dosis ya se confirmó como tomada, no se vuelve a recordar y su notificación se retira de la bandeja.

### Avisos entre personas vinculadas

| Notificación | Quién la recibe |
|---|---|
| "Nueva solicitud de vínculo" | El destinatario de la solicitud |
| "Solicitud aceptada" | Quien envió la solicitud |
| "{Nombre} registró una cita" | Las personas vinculadas con quien la registró |
| "{Nombre} registró un medicamento" | Las personas vinculadas con quien lo registró |

Estos avisos se generan a partir de los listeners en tiempo real de Firestore. Cada aviso se muestra una sola vez (se recuerda en `SharedPreferences`), y la primera vez que se observa una cuenta solo se registra lo que ya existía, para no notificar registros antiguos. Llegan mientras la app está abierta o en segundo plano.

### Permiso

En Android 13 o superior, la app solicita el permiso `POST_NOTIFICATIONS`. Si no se concede, la app sigue funcionando sin mostrar notificaciones.

**Código:** `Notificaciones`, `RecordatoriosProgramados`, `RecordatorioReceiver`, `AvisosVinculacion`

---

## 4. Consumo de servicios externos REST

Las llamadas se hacen con `HttpURLConnection` en `Dispatchers.IO`, con tiempo de espera, y la respuesta JSON se interpreta con `org.json`. Los errores (sin conexión, token inválido, límite de solicitudes) se muestran en español.

| Servicio | Endpoint | Uso en la app |
|---|---|---|
| Mapbox Directions API | `GET https://api.mapbox.com/directions/v5/mapbox/{walking\|driving}/{coordenadas}` | Trazar la ruta a pie o en carro, con distancia y tiempo estimado |
| Mapbox Search Box API | `GET https://api.mapbox.com/search/searchbox/v1/category/{hospital\|health_services}?proximity={lng},{lat}` | Botón "Centros de salud cercanos": lista hasta 10 lugares a menos de 30 km, ordenados por distancia, para trazar la ruta |
| goQR.me (QR Server) | `GET https://api.qrserver.com/v1/create-qr-code/?size=480x480&data={codigo}` | Generar la imagen del código QR de vinculación que se muestra en el perfil |

El código QR generado se lee con la cámara desde "Agregar persona" usando la librería **ZXing**, que llena automáticamente el código de vinculación.

**Código:** `RutaRepository`, `CentroSaludRepository`, `MapViewModel`, `MapSearchCard`, `ProfileScreen`

---

## 5. Acceso a hardware

| Recurso | Uso |
|---|---|
| Cámara | Foto de perfil, foto de la orden médica, soporte de la cita y lectura del código QR de vinculación |
| Galería | Elegir una imagen o un PDF como foto de perfil, orden médica o soporte |
| Almacenamiento interno | Las fotos tomadas se guardan como JPEG en el almacenamiento privado de la app y se comparten con `FileProvider` |
| Contactos | Elegir el contacto de emergencia desde la agenda del teléfono. Con el selector del sistema, la app solo lee el teléfono elegido, no toda la agenda |
| Acelerómetro | Detección de caídas: alerta con alarma y cuenta regresiva de 20 segundos; si el usuario no la cancela, se abre el marcador con su teléfono de emergencia |
| Sensor de luz | El mapa cambia a modo oscuro cuando hay poca luz |

El lector de huella se mantiene para iniciar sesión.

**Código:** `PhotoActions`, `AdjuntosLocales`, `ContactosRepository`, `SeleccionarContactoButton`, `CaidaDetector`, `AlertaCaidaDialog`, `rememberMapLight`, `LoginScreen`

---

## Demostración

La demostración usa dos dispositivos (dos emuladores, o un emulador y un celular) con cuentas diferentes:

1. La cuenta A muestra su código QR y la cuenta B lo escanea para enviar la solicitud. A recibe la notificación y la acepta con permiso de gestión.
2. A registra una cita y B recibe la notificación "A registró una cita". Luego B, con el permiso de gestión, registra un medicamento para A, y A lo ve aparecer en tiempo real.
3. A activa "Compartir mi ubicación"; B ve su marcador moverse en el mapa y traza una ruta hasta A.
4. A busca centros de salud cercanos y traza la ruta al más próximo.
5. A recibe el recordatorio de una dosis y la marca como tomada; B ve la toma confirmada.

---

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| Cloud Firestore | Base de datos multi-usuario en tiempo real y reglas de seguridad |
| Firebase Authentication | Identidad de cada usuario |
| Kotlin Coroutines y Flow | Listeners en tiempo real y llamadas de red en segundo plano |
| Foreground Service y Google Play Services Location | Seguimiento de ubicación en segundo plano |
| AlarmManager y NotificationCompat | Recordatorios y notificaciones |
| Mapbox Maps SDK, Directions API y Search Box API | Mapa, rutas y centros de salud cercanos |
| goQR.me API | Generación del código QR |
| ZXing Android Embedded | Lectura del código QR con la cámara |
| Coil | Carga de imágenes, incluida la del QR |
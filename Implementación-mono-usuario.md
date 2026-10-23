# Implementación mono-usuario

Esta página documenta la implementación funcional de HealthControl para **un solo usuario**: autenticación real con Firebase, perfil guardado en Cloud Firestore, acceso a cámara, galería y almacenamiento, sensores del dispositivo, mapas con localización en tiempo real y cálculo de rutas.

🎥 **Video de la demostración:** [Ver en YouTube](URL_DEL_VIDEO)

---

## Resumen

| Criterio | Peso | Cómo se cumple | Sección |
|---|---|---|---|
| Funcionalidad de acceso a hardware | 20% | Cámara, galería/documentos y almacenamiento interno de la app | 3 |
| Al menos dos sensores, diferentes a luminosidad | 15% | **Acelerómetro** (detección de caídas) y **lector de huella** (desbloqueo). Extra: sensor de luz para el tema del mapa | 4 |
| Manejo de mapas y localización | 20% | Mapa **Mapbox** con la ubicación del celular en tiempo real, búsqueda de lugares y ubicación simulada de un familiar | 5 |
| Rutas entre dos puntos | 20% | Rutas a pie o en carro con **Mapbox Directions API**, con distancia y duración | 6 |
| Manejo de autenticación | 15% | **Firebase Authentication** con correo/contraseña y Google; perfil en **Cloud Firestore** | 1 y 2 |
| Bono: API de mapas distinta a Google Maps | +0.5 | **Mapbox** Maps SDK v11 + Directions API | 5 y 6 |

El estado de cada historia de usuario está en [Historias de Usuario](./Historias-de-Usuario).

---

## 1. Autenticación

> Rúbrica: **manejo de autenticación (15%)**. La autenticación es real, con **Firebase Authentication**, y cada cuenta tiene su perfil en **Cloud Firestore** (ver sección 2).

**Archivos:** `data/repository/SesionRepository.kt`, `data/remote/GoogleAuth.kt`, `data/repository/UsuarioRepository.kt`, `ui/screens/LoginScreen.kt`, `ui/screens/RegisterScreen.kt`

| Método | Implementación |
|---|---|
| Registro con correo y contraseña | `FirebaseAuth.createUserWithEmailAndPassword` |
| Inicio con correo y contraseña | `FirebaseAuth.signInWithEmailAndPassword` |
| Inicio con Google | Credential Manager (`GetSignInWithGoogleOption`) → `idToken` → `GoogleAuthProvider.getCredential` → `signInWithCredential` |
| Desbloqueo con huella | `BiometricPrompt` + sesión persistida de Firebase (ver sección 4) |
| Cerrar sesión | `FirebaseAuth.signOut()` y limpieza del estado en memoria |

### Flujo después de autenticarse
```mermaid
flowchart TD
    A[Login / Registro / Google] -->|Firebase Auth OK| B{¿Existe usuarios/uid en Firestore?}
    B -- No --> C[UsuarioRepository.crearPerfil<br/>crea usuarios/uid + reserva codigos/codigo]
    C --> D[Onboarding: Configurar perfil]
    B -- Sí --> E{¿perfil.configurado?}
    E -- No --> D
    E -- Sí --> F[Inicio]
    D -->|UsuarioRepository.guardarPerfil| F
```

- El **uid** de Firebase identifica todos los datos del usuario en Firestore (`SesionRepository.uidActual`).
- Al crear la cuenta se reserva un **código de vinculación único** de 6 caracteres. Se reserva dentro de una transacción para que dos usuarios no reciban el mismo código.
- Los errores de Firebase se traducen a mensajes en español: contraseña débil, correo ya registrado, formato inválido, credenciales incorrectas o sin conexión.
- Firebase recuerda la sesión entre aperturas de la app, que es lo que aprovecha el desbloqueo con huella.

---

## 2. Base de datos (Cloud Firestore)

> Complementa la autenticación: cada cuenta de Firebase Authentication tiene su perfil en Firestore.

HealthControl usa **Firebase** en un único proyecto (`healthcontrol-d0948`) con dos servicios:

- **Firebase Authentication:** guarda las cuentas (correo/contraseña y Google) y le asigna a cada usuario un identificador único, el **uid**.
- **Cloud Firestore:** guarda los datos de la app. Todo lo de un usuario cuelga de su uid, que es lo que une la autenticación con la base de datos.

La configuración del proyecto está en `app/google-services.json`, y el acceso a Firestore se centraliza en `data/remote/FirebaseDb.kt`.

### Estructura actual

```
usuarios/{uid}                        ← perfil del usuario
   └── familiares/{codigo}            ← ubicación simulada de un familiar
codigos/{codigo}                      ← a qué uid pertenece cada código de vinculación
```

#### `usuarios/{uid}`
Lo crea `UsuarioRepository.crearPerfil()` al registrarse o en el primer inicio con Google. El onboarding y la edición del perfil lo completan con `UsuarioRepository.guardarPerfil()`.

| Campo | Tipo | Descripción |
|---|---|---|
| `nombreCompleto` | string | Nombre del usuario |
| `correo` | string | Correo de la cuenta |
| `codigoVinculacion` | string | Código propio de 6 caracteres para vincularse con otros usuarios |
| `configurado` | boolean | `false` hasta terminar el onboarding. Decide si tras el login se va al onboarding o al inicio |
| `fechaNacimientoMillis` | number | Fecha de nacimiento |
| `genero` | string | `MASCULINO`, `FEMENINO`, `OTRO`, `SIN_ESPECIFICAR` |
| `tipoSangre` | string | `A_POSITIVO` … `O_NEGATIVO` |
| `alergias` | string | Texto libre |
| `condiciones` | array\<string\> | Condiciones elegidas de la lista (Diabetes, Hipertensión…) |
| `condicionRelevante` | string | Otra condición (texto libre) |
| `contacto` | string | Correo o teléfono de contacto |
| `contactoEmergencia` | string | Nombre del contacto de emergencia |
| `telefonoEmergencia` | string | Teléfono al que llama la alerta de caídas |
| `permisoUbicacion` | boolean | Si el usuario concedió la ubicación en el onboarding |
| `notificacionesActivas` | boolean | Si concedió notificaciones |
| `creadoEn` / `actualizadoEn` | timestamp | Hora del servidor |

#### `codigos/{codigo}`
| Campo | Tipo | Descripción |
|---|---|---|
| `uid` | string | Dueño del código |

Se escribe en la **misma transacción** que crea `usuarios/{uid}`. Si el código generado ya existe, se genera otro (hasta 5 intentos). Así no hay dos usuarios con el mismo código.

#### `usuarios/{uid}/familiares/{codigo}` (simulado)
| Campo | Tipo | Descripción |
|---|---|---|
| `nombre` | string | Nombre del familiar |
| `relacion` | string | Madre, Hermano… |
| `ubicacion` | geopoint | Última ubicación conocida |
| `actualizadoEn` | timestamp | Hora de la última actualización |
| `simulado` | boolean | Siempre `true` (dato simulado) |

Lo crea `FamiliarSimulator.escucharUbicacion()` la primera vez que se consulta a un familiar en el mapa. El mapa lo escucha en tiempo real (`addSnapshotListener`).

### Qué está en Firestore y qué no

| Dato | Dónde vive |
|---|---|
| Cuentas | Firebase Authentication |
| Perfil y código de vinculación | **Firestore** |
| Ubicación simulada del familiar | **Firestore** |
| Fotos (perfil, órdenes, soportes) | Almacenamiento interno del celular; en el modelo se guarda solo la referencia |
| Citas y medicamentos | En memoria (`CitaRepository`, `MedicamentoRepository`) |
| Lista de familiares y sus datos de salud | En memoria (`FamiliarSimulator`) |

Como la implementación es **mono-usuario**, solo el perfil, que está ligado a la autenticación, y la ubicación del familiar, que necesita el mapa, se guardan en la nube.

---

## 3. Acceso a hardware

> Rúbrica: **funcionalidad de acceso a hardware (20%)**. HealthControl usa la **cámara**, la **galería/documentos** y el **almacenamiento interno** del celular para la foto de perfil y para adjuntar órdenes médicas y soportes de citas.

### Cámara
La cámara se abre con `ActivityResultContracts.TakePicturePreview()`. Antes de abrirla se verifica el permiso `CAMERA` y, si no está concedido, se solicita en tiempo de ejecución (`RequestPermission`). Si el usuario lo niega, se muestra un aviso y la app sigue funcionando.

Se usa en cuatro lugares:

| Dónde | Para qué |
|---|---|
| Configurar perfil (`ProfileSetupScreen`) | Foto de perfil durante el onboarding |
| Mi perfil (`ProfileScreen`) | Cambiar la foto de perfil |
| Registrar medicamento (`MedicationRegisterScreen`) | Foto de la orden médica (HU-09) |
| Registrar cita (`AppointmentRegisterScreen`) | Foto de la orden o autorización de la cita |

### Galería y documentos
- **Foto de perfil:** `GetContent()` con el filtro `image/*` abre la galería.
- **Orden médica y soporte de cita:** `OpenDocument()` con `image/*` y `application/pdf` permite elegir una imagen o un PDF. El nombre real del archivo se obtiene con `obtenerNombreArchivo()` (`ui/util/UriUtils.kt`), que consulta `OpenableColumns.DISPLAY_NAME`.

### Almacenamiento interno
Las fotos tomadas con la cámara se comprimen a JPEG (calidad 90) y se escriben en el **almacenamiento interno privado de la app** (`context.cacheDir`). Ninguna otra app puede leerlo y no requiere permisos de almacenamiento. La referencia (`file://…`) se guarda en el modelo: `PerfilUsuario.fotoUri`, `Medicamento.ordenMedicaUri` o `Cita.soporteUri`.

Las imágenes se muestran con **Coil** (`AsyncImage`) en el perfil y en las pantallas de detalle de cita y de medicamento. Tocar la vista previa abre el archivo con la app predeterminada del celular.

### Permisos declarados
`CAMERA`, `READ_MEDIA_IMAGES` y `READ_EXTERNAL_STORAGE` (solo hasta Android 12). La cámara se declara como `android:required="false"` para que la app se pueda instalar en dispositivos sin cámara.

---

## 4. Sensores

> Rúbrica: **al menos dos sensores, diferentes a luminosidad (15%)**. Los dos sensores son el **acelerómetro** y el **lector de huella**. El sensor de luz se usa como extra.

### Sensor 1: acelerómetro (detección de caídas)
**Archivos:** `ui/util/CaidaDetector.kt`, `ui/components/AlertaCaidaDialog.kt`, `navigation/AppNavigation.kt`

- `CaidaDetector` implementa `SensorEventListener` sobre `Sensor.TYPE_ACCELEROMETER` (`SENSOR_DELAY_UI`).
- En cada lectura calcula la magnitud de la aceleración: √(x² + y² + z²). En reposo vale unos 9.8 m/s².
- Si supera **38 m/s² (≈ 3.9 g)** lo interpreta como un impacto brusco. Hay un margen de 6 segundos entre alertas para no repetirlas.
- Al detectar un impacto se abre `AlertaCaidaDialog`:
  - Suena una alarma (`RingtoneManager`, tipo alarma).
  - Arranca una cuenta regresiva de **20 segundos**.
  - El usuario puede pulsar **"Estoy bien"** para cancelar o **"Llamar a cuidador"**.
  - Si nadie responde, se abre el marcador con el teléfono de emergencia del perfil.
- El detector se registra con `DisposableEffect` en `AppNavigation` y se libera (`unregisterListener`) al salir de la composición.

### Sensor 2: huella dactilar (autenticación biométrica)
**Archivo:** `ui/screens/LoginScreen.kt`. Librería: `androidx.biometric:biometric`

- El botón de huella del login verifica primero, con `BiometricManager.canAuthenticate(BIOMETRIC_STRONG | BIOMETRIC_WEAK)`, que el celular tenga lector y una huella registrada.
- Después muestra el `BiometricPrompt` del sistema. Si la huella es válida, reanuda la sesión de Firebase guardada en el dispositivo (`SesionRepository.reanudarSesion()`).
- Para que la huella funcione, el usuario debe haber iniciado sesión antes con correo o con Google y no haber cerrado sesión. Así la huella funciona como **desbloqueo rápido** de una sesión existente, no como una cuenta aparte.
- `MainActivity` extiende `FragmentActivity`, que es lo que exige `BiometricPrompt`.

### Adicional: sensor de luz (tema del mapa)
**Archivos:** `ui/util/rememberMapLight.kt`, `ui/util/MapLightPolicy.kt`

El mapa lee `Sensor.TYPE_LIGHT` solo mientras está en pantalla, controlado por el ciclo de vida. Con poca luz cambia al estilo oscuro de Mapbox:
- La primera lectura usa un umbral de 50 lx.
- Después entra al modo oscuro por debajo de 30 lx y sale desde 70 lx. Esta histéresis evita que el mapa parpadee entre temas.

Si el celular ya está en modo oscuro, ese tema tiene prioridad. Este sensor es un **extra**: no se cuenta dentro de los dos sensores que pide la rúbrica.

---

## 5. Mapas y localización

> Rúbrica: **manejo de mapas y localización (20%)** y **bono por usar una API distinta a Google Maps (+0.5)**. El mapa es de **Mapbox** y la ubicación se obtiene en tiempo real con el GPS del celular.

**Archivos:** `ui/screens/MapScreen.kt`, `ui/viewmodel/MapViewModel.kt`, `ui/viewmodel/MapUiState.kt`, `ui/util/LocationUpdatesEffect.kt`, `ui/components/map/*`, `ui/theme/MapTheme.kt`

### Mapa
- **Mapbox Maps SDK para Android v11.31** con su extensión para Jetpack Compose (`MapboxMap`).
- Estilos claro y oscuro propios, publicados en Mapbox Studio (`res/values/mapbox_styles.xml`). Si no hay estilo configurado, se usa el estilo estándar de Mapbox como respaldo.
- El token público de Mapbox está en `res/values/mapbox_access_token.xml`.

### Localización en tiempo real
- `LocationUpdatesEffect` usa `FusedLocationProviderClient` (Google Play Services Location) con alta precisión si hay permiso preciso, o precisión balanceada si solo hay permiso aproximado. Pide actualizaciones cada 5 s, con un mínimo de 2 s entre ellas.
- Permisos `ACCESS_FINE_LOCATION` y `ACCESS_COARSE_LOCATION` en tiempo de ejecución. Si se niegan, hay un botón para abrir los ajustes de la app.
- Detecta si el GPS está apagado (`LocationManagerCompat.isLocationEnabled`) y escucha los cambios con un `BroadcastReceiver`.
- Las actualizaciones se pausan cuando la pantalla deja de estar visible y se reanudan al volver, para ahorrar batería.
- Se descartan coordenadas inválidas y ubicaciones con más de 90 s de antigüedad.
- El mapa muestra el punto del celular (puck) con pulso, la precisión en metros y la hora de la última lectura. Un botón centra el mapa en la ubicación.

### Búsqueda de lugares
`GeocodingRepository` convierte una dirección escrita, por ejemplo "Hospital San Ignacio Bogotá", en coordenadas con el `Geocoder` de Android:
- En Android 13 o superior usa la API asíncrona.
- Devuelve hasta 5 resultados para elegir.

También se puede elegir un punto **manteniendo presionado** el mapa.

### Ubicación de un familiar (simulada)
Esto anticipa la HU-16 ("ver la última ubicación conocida de mi familiar"). Al consultar a un familiar desde **Perfil** y abrir el mapa:
- Se lee su ubicación desde Firestore en `usuarios/{uid}/familiares/{codigo}`, con un listener en tiempo real.
- Aparece su marcador en el mapa y una tarjeta con la hora de la última actualización y los botones **centrar** y **Ruta**.
- Si el documento no existe, `FamiliarSimulator.escucharUbicacion()` lo crea con un punto de ejemplo en Bogotá.
- Si se edita el campo `ubicacion` desde la consola de Firebase, el marcador se mueve en el mapa sin reiniciar la app.

La estructura del documento está en la sección 2 y la ruta hasta el familiar en la sección 6.

---

## 6. Rutas entre dos puntos

> Rúbrica: **rutas entre dos puntos (20%)**. Las rutas se calculan con la **Mapbox Directions API** y se dibujan sobre el mapa.

**Archivos:** `data/repository/RutaRepository.kt`, `data/model/RutaMapa.kt`, `ui/components/map/MapRouteControls.kt`, `ui/viewmodel/MapViewModel.kt`

1. **Origen (A):** por defecto, "Mi ubicación". También se puede elegir otro punto en el mapa.
2. **Destino (B):** se elige buscando una dirección, presionando el mapa o con **Ruta** sobre un familiar.
3. **Modo:** a pie (`walking`) o en carro (`driving`).
4. **"Trazar mi ruta"** consulta la **Mapbox Directions API v5** por HTTPS:
```
   GET https://api.mapbox.com/directions/v5/mapbox/{walking|driving}/{lngA},{latA};{lngB},{latB}
       ?geometries=geojson&overview=full&access_token=…
```
5. La respuesta GeoJSON se convierte en una lista de `PuntoMapa` y se dibuja como `PolylineAnnotation`, siguiendo las calles. Se muestran la **distancia** y la **duración** estimada, y la cámara se ajusta para ver el recorrido completo.

Validaciones y errores manejados:
- Origen y destino separados por menos de 5 m.
- Token inválido (401/403) o límite de consultas alcanzado (429).
- Sin ruta posible (`NoRoute`) o un punto lejos de una vía (`NoSegment`).
- Tiempo de espera agotado o sin internet.

La consulta corre en `Dispatchers.IO` y se cancela si el usuario cambia los puntos antes de que llegue la respuesta.

---

## Tecnologías utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| Firebase BoM | 35.0.2 | Authentication y Cloud Firestore |
| Credential Manager + Google ID | 1.5.0 / 1.1.1 | Inicio de sesión con Google |
| AndroidX Biometric | 1.1.0 | Huella dactilar |
| Mapbox Maps SDK (+ Compose) | 11.31.0 | Mapa |
| Mapbox Directions API | v5 (REST) | Rutas |
| Google Play Services Location | 21.4.0 | Ubicación en tiempo real |
| Coil Compose | 2.7.0 | Mostrar imágenes |
| Kotlin Coroutines | 1.10.2 | Red y geocodificación fuera del hilo principal |

---

## Cómo probar

1. **Registro:** crear una cuenta con correo y contraseña. Se abre la configuración del perfil y el perfil queda en Firestore (`usuarios/{uid}`).
2. **Cámara:** al configurar el perfil, tomar la foto con la cámara y aceptar el permiso.
3. **Huella:** cerrar la app sin cerrar sesión, abrirla de nuevo y entrar con la huella.
4. **Google:** cerrar sesión e iniciar con Google.
5. **Galería y documentos:** *Registrar → Medicamento → adjuntar orden* desde la galería o un PDF. Abrir el detalle para ver la vista previa.
6. **Acelerómetro:** sacudir el celular con fuerza. Aparece la alerta de caída; pulsar "Estoy bien".
7. **Mapa:** abrir *Mapa*, permitir la ubicación y ver el punto del celular en tiempo real. Tapar el sensor de luz para que el mapa pase a modo oscuro.
8. **Ruta:** buscar una dirección, elegir *A pie* o *En carro* y pulsar *Trazar mi ruta*. Ver la línea, la distancia y la duración.
9. **Familiar:** en *Perfil*, tocar a un familiar, ir a *Mapa*, ver su ubicación y pulsar *Ruta*. Cambiar sus coordenadas en la consola de Firebase y ver cómo se mueve el marcador.

---

## Alcance actual

- **Mono-usuario:** citas, medicamentos y la lista de familiares funcionan con datos locales (`CitaRepository`, `MedicamentoRepository`, `FamiliarSimulator`). En Firestore se guardan el perfil, el código de vinculación y la ubicación simulada del familiar.
- **Fotos:** las de la cámara se guardan en el almacenamiento interno de la app (`cacheDir`). Las de la galería se referencian por su URI.
- **Login con Google:** cada computador que compile la app debe tener su huella SHA-1 registrada en Firebase.
- **Reglas de Firestore:** en modo de prueba durante el desarrollo.
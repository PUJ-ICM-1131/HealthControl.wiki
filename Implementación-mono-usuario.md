

Esta página describe la implementación funcional de HealthControl para un solo usuario. La aplicación cuenta con autenticación real con Firebase, base de datos en la nube con Cloud Firestore, acceso a la cámara, galería y almacenamiento del celular, uso de sensores, mapas con localización en tiempo real y cálculo de rutas entre dos puntos.

**Video de la demostración:** [Ver en YouTube](URL_DEL_VIDEO)

---

## Resumen

| Componente | Implementación | Código principal |
|---|---|---|
| Autenticación | Firebase Authentication con correo/contraseña y con Google | `SesionRepository`, `GoogleAuth` |
| Base de datos | Cloud Firestore para el perfil del usuario y la ubicación simulada de familiares | `UsuarioRepository`, `FirebaseDb` |
| Acceso a hardware | Cámara, galería/documentos y almacenamiento interno | Pantallas de perfil, medicamentos y citas |
| Sensores | Acelerómetro y lector de huella dactilar | `CaidaDetector`, `LoginScreen` |
| Mapas y localización | Mapbox Maps SDK y ubicación en tiempo real con el GPS | `MapScreen`, `MapViewModel` |
| Rutas | Mapbox Directions API, a pie o en carro | `RutaRepository` |

---

## 1. Autenticación

La autenticación se realiza con **Firebase Authentication** y ofrece dos formas de entrar:

- **Correo y contraseña:** registro con `createUserWithEmailAndPassword` e inicio de sesión con `signInWithEmailAndPassword`.
- **Cuenta de Google:** el selector de cuentas se muestra con Credential Manager. El token que entrega Google se usa para iniciar sesión en Firebase con `GoogleAuthProvider`.

Después de autenticarse, la app sigue este flujo:

1. Busca el perfil del usuario en Firestore (`usuarios/{uid}`).
2. Si no existe, lo crea y le asigna un **código de vinculación único** de 6 caracteres.
3. Si el perfil aún no está completo, lleva al usuario a **Configurar perfil**. Si ya lo está, lo lleva al inicio.

Firebase mantiene la sesión guardada en el dispositivo, de modo que el usuario puede volver a entrar con su **huella** (ver Sensores). Los errores de autenticación se muestran en español: contraseña débil, correo ya registrado, datos incorrectos o falta de conexión.

**Código:** `SesionRepository`, `GoogleAuth`, `UsuarioRepository`, `LoginScreen`, `RegisterScreen`

---

## 2. Base de datos

La base de datos es **Cloud Firestore**, en el mismo proyecto de Firebase que la autenticación. Cada usuario se identifica por el **uid** que le asigna Firebase Authentication, y todos sus datos se guardan bajo ese identificador.

```
usuarios/{uid}                  ← perfil del usuario
   └── familiares/{codigo}      ← ubicación simulada de un familiar
codigos/{codigo}                ← a qué usuario pertenece cada código de vinculación
```

| Colección | Contenido |
|---|---|
| `usuarios/{uid}` | Nombre, correo, código de vinculación, fecha de nacimiento, género, tipo de sangre, alergias, condiciones de salud, contacto y teléfono de emergencia, y si el perfil ya fue configurado |
| `codigos/{codigo}` | El uid dueño de cada código. Se crea junto con el usuario para que no haya dos códigos iguales |
| `usuarios/{uid}/familiares/{codigo}` | Nombre, relación y última ubicación conocida (simulada) de un familiar vinculado |

Como la implementación es mono-usuario, las citas y los medicamentos se manejan localmente dentro de la app.

**Código:** `FirebaseDb`, `UsuarioRepository`, `FamiliarSimulator`

---

## 3. Acceso a hardware

**Cámara.** Se usa para tomar la foto de perfil, la foto de la orden médica al registrar un medicamento y la foto del soporte al registrar una cita. Antes de abrirla, la app verifica el permiso de cámara y, si no lo tiene, lo solicita.

**Galería y documentos.** El usuario puede elegir una imagen de la galería para su foto de perfil, o una imagen o un PDF como orden médica o soporte de una cita. La app muestra el nombre real del archivo seleccionado.

**Almacenamiento interno.** Las fotos tomadas con la cámara se guardan como JPEG en el almacenamiento privado de la app, al que no acceden otras aplicaciones. Las imágenes adjuntas se muestran como vista previa en el detalle de la cita o del medicamento, y al tocarlas se abren con la app del celular.

**Código:** `ProfileSetupScreen`, `ProfileScreen`, `MedicationRegisterScreen`, `AppointmentRegisterScreen`, `DetalleCitaScreen`, `DetalleMedicamentoScreen`

---

## 4. Sensores

**Acelerómetro (detección de caídas).** La app escucha el acelerómetro y calcula la fuerza total del movimiento. Si detecta un impacto brusco, que puede ser una caída, muestra una alerta con sonido de alarma y una cuenta regresiva de 20 segundos:

- Si el usuario pulsa **"Estoy bien"**, la alerta se cancela.
- Si pulsa **"Llamar a cuidador"**, o no responde a tiempo, la app abre el marcador con el teléfono de emergencia de su perfil.

**Lector de huella (desbloqueo biométrico).** Desde la pantalla de inicio de sesión, el usuario puede entrar con su huella mediante `BiometricPrompt`. La app primero verifica que el celular tenga lector y una huella registrada. La huella desbloquea la sesión de Firebase que ya existe en el dispositivo, por lo que antes se debe haber iniciado sesión con correo o con Google.

**Sensor de luz (adicional).** El mapa cambia automáticamente a modo oscuro cuando hay poca luz en el ambiente. Este sensor es un extra: no hace parte de los dos sensores requeridos.

**Código:** `CaidaDetector`, `AlertaCaidaDialog`, `LoginScreen`, `rememberMapLight`

---

## 5. Mapas y localización

El mapa usa el **Mapbox Maps SDK** para Android, con estilos claro y oscuro propios diseñados en Mapbox Studio.

- **Ubicación en tiempo real:** la posición del celular se obtiene con el GPS a través de `FusedLocationProviderClient` y se actualiza cada pocos segundos. En el mapa se ve el punto del usuario con su precisión aproximada.
- **Permisos:** la app solicita el permiso de ubicación cuando se necesita. Si el GPS está apagado, avisa y permite abrir los ajustes. Las actualizaciones se pausan cuando el mapa no está en pantalla, para ahorrar batería.
- **Búsqueda de lugares:** el usuario puede escribir una dirección o un lugar, por ejemplo "Hospital San Ignacio Bogotá", y elegir entre los resultados. También puede marcar un punto manteniendo presionado el mapa.
- **Ubicación de un familiar (simulada):** al consultar a un familiar desde el perfil, el mapa muestra su última ubicación conocida, guardada en Firestore. Se escucha en tiempo real, así que si cambia en la base de datos el marcador se mueve en el mapa.

**Código:** `MapScreen`, `MapViewModel`, `LocationUpdatesEffect`, `GeocodingRepository`, `FamiliarSimulator`

---

## 6. Rutas entre dos puntos

Las rutas se calculan con la **Mapbox Directions API**:

1. **Origen:** por defecto es la ubicación actual del celular, aunque se puede elegir otro punto.
2. **Destino:** se elige buscando una dirección, tocando el mapa o con el botón "Ruta" sobre un familiar.
3. **Modo de viaje:** a pie o en carro.
4. Al pulsar **"Trazar mi ruta"**, la app consulta la API y dibuja el recorrido sobre el mapa siguiendo las calles. También muestra la **distancia** y el **tiempo estimado**.

La app informa de forma clara cuando no hay una ruta posible, cuando un punto está lejos de una vía o cuando no hay conexión a internet.

**Código:** `RutaRepository`, `MapRouteControls`, `MapViewModel`

---

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| Firebase Authentication | Registro e inicio de sesión con correo y Google |
| Cloud Firestore | Base de datos en la nube |
| Credential Manager | Selector de cuentas de Google |
| AndroidX Biometric | Inicio de sesión con huella |
| Mapbox Maps SDK | Mapa interactivo |
| Mapbox Directions API | Cálculo de rutas |
| Google Play Services Location | Ubicación en tiempo real |
| Coil | Visualización de imágenes |
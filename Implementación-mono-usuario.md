# Implementación mono-usuario

Implementación funcional de HealthControl para **un solo usuario**: autenticación con Firebase, base de datos en la nube, acceso a hardware, sensores, mapas y rutas.

🎥 **Video de la demostración:** [Ver en YouTube](URL_DEL_VIDEO)

---

## Resumen

| Componente | Implementación |
|---|---|
| 🔐 Autenticación | Firebase Authentication: correo/contraseña y Google |
| 🗄️ Base de datos | Cloud Firestore: perfil del usuario y ubicación simulada de familiares |
| 📷 Hardware | Cámara, galería/documentos y almacenamiento interno |
| 📳 Sensores | Acelerómetro (detección de caídas) y lector de huella (desbloqueo) |
| 🗺️ Mapas y localización | Mapbox con la ubicación del celular en tiempo real |
| 🧭 Rutas | Mapbox Directions API, a pie o en carro |

---

## 🔐 Autenticación

- Registro e inicio de sesión con **correo y contraseña**, o con **Google**, usando **Firebase Authentication**.
- Al registrarse se crea el perfil del usuario en Firestore, con un **código de vinculación único**.
- Si el perfil no está completo, la app lleva a **configurar perfil**; si ya lo está, va al inicio.
- La sesión queda guardada en el dispositivo y se puede desbloquear con la **huella**.

**Código:** `SesionRepository`, `GoogleAuth`, `UsuarioRepository`, `LoginScreen`, `RegisterScreen`

## 🗄️ Base de datos

Cloud Firestore, en el mismo proyecto de Firebase que la autenticación. Los datos de cada usuario se identifican con su **uid**.

```
usuarios/{uid}                  ← perfil de salud del usuario
   └── familiares/{codigo}      ← ubicación simulada de un familiar
codigos/{codigo}                ← a qué usuario pertenece cada código de vinculación
```

Citas y medicamentos se manejan localmente en la app.

**Código:** `FirebaseDb`, `UsuarioRepository`, `FamiliarSimulator`

## 📷 Acceso a hardware

- **Cámara:** tomar la foto de perfil, de la orden médica y del soporte de una cita. El permiso se pide al usarla.
- **Galería y documentos:** elegir una imagen o un PDF del celular.
- **Almacenamiento interno:** las fotos se guardan en el almacenamiento privado de la app y se muestran como vista previa.

**Código:** `ProfileSetupScreen`, `ProfileScreen`, `MedicationRegisterScreen`, `AppointmentRegisterScreen`

## 📳 Sensores

- **Acelerómetro:** detecta un impacto brusco (posible caída) y muestra una alerta con alarma. Si el usuario no responde en 20 segundos, llama a su contacto de emergencia.
- **Lector de huella:** permite entrar a la app con la huella cuando ya hay una sesión iniciada.
- **Sensor de luz** (extra): el mapa cambia a modo oscuro cuando hay poca luz.

**Código:** `CaidaDetector`, `AlertaCaidaDialog`, `LoginScreen`, `rememberMapLight`

## 🗺️ Mapas y localización

- Mapa de **Mapbox**, con estilos claro y oscuro propios.
- Ubicación del celular **en tiempo real** con el GPS. Los permisos se piden en tiempo de ejecución.
- **Búsqueda de lugares** por dirección o nombre, o tocando el mapa.
- **Ubicación de un familiar** (simulada en Firestore): se ve su marcador y se actualiza en tiempo real.

**Código:** `MapScreen`, `MapViewModel`, `LocationUpdatesEffect`, `GeocodingRepository`

## 🧭 Rutas entre dos puntos

- Ruta desde la ubicación actual, u otro punto, hasta el destino elegido, que puede ser una dirección o un familiar.
- Modo **a pie** o **en carro**, calculado con la **Mapbox Directions API**.
- Se dibuja el recorrido sobre el mapa con la **distancia** y el **tiempo estimado**.

**Código:** `RutaRepository`, `MapRouteControls`, `MapViewModel`

---

## 🛠️ Tecnologías

Firebase Authentication · Cloud Firestore · Mapbox Maps SDK · Mapbox Directions API · Google Play Services Location · AndroidX Biometric · Coil
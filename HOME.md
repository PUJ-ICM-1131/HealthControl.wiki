<div align="center">

# HealthControl
<img width="180" alt="WhatsApp Image 2026-09-21 at 3 07 52 PM" src="https://github.com/user-attachments/assets/c62ee2a5-3415-4106-8340-c4a378891441" />

### Tu salud, bajo control

**Aplicación móvil para el seguimiento y control de la salud personal y familiar.**

</div>

---

## Descripción del proyecto

HealthControl es una aplicación móvil que ayuda a las personas a llevar el control de su propia salud: citas médicas, tratamientos y recordatorios en un solo lugar. Además, permite que un familiar o cuidador de confianza haga seguimiento remoto a su salud, vinculándose mediante un código y sin necesidad de compartir credenciales. La vinculación no asigna roles fijos: cualquiera de los dos usuarios puede seguir la información del otro.

[📄 Ver Lean Canvas](https://onedrive.live.com/:w:/g/personal/4b8f2558a8c087f2/IQC7C4a_jk4SR45KGUtXgOb4AQYeTvc9HxB5rhGcOeIgsDY?rtime=gTQ849763kg&redeem=aHR0cHM6Ly8xZHJ2Lm1zL3cvYy80YjhmMjU1OGE4YzA4N2YyL0lRQzdDNGFfams0U1I0NUtHVXRYZ09iNEFRWWVUdmM5SHhCNXJoR2NPZUlnc0RZP2U9TVFua01m)

---

## 🚀 Estado actual del proyecto

| Funcionalidad | Qué hace la app |
|---|---|
| 🔐 Autenticación | Registro e inicio de sesión con **Firebase** (correo/contraseña y Google) y desbloqueo con huella |
| 🗄️ Base de datos multi-usuario | **Cloud Firestore** con perfiles, citas, medicamentos y tomas; vínculos entre usuarios con permisos de consulta y de gestión |
| 👥 Vinculación | Solicitudes por código o **código QR**, con aceptación, rechazo y desvinculación, todo en tiempo real |
| 📍 Seguimiento en tiempo real | Las personas vinculadas ven en el mapa la ubicación en vivo de quien la comparte, incluso con la app minimizada |
| 🔔 Notificaciones | Recordatorios de dosis y citas, y avisos de solicitudes y nuevos registros de las personas vinculadas |
| 🌐 Servicios REST | Mapbox Directions (rutas), Mapbox Search Box (centros de salud cercanos) y goQR.me (código QR) |
| 📷 Hardware | Cámara, galería, almacenamiento interno y contactos de la agenda |
| 📳 Sensores | Acelerómetro para detectar caídas, sensor de luz para el modo oscuro del mapa y lector de huella |

---

## 🛠️ Tecnologías

| Tecnología | Uso |
|---|---|
| Kotlin + Jetpack Compose (Material 3) | Interfaz de la app Android |
| Navigation 3 | Navegación entre pantallas |
| Firebase Authentication | Registro e inicio de sesión |
| Cloud Firestore | Base de datos multi-usuario en tiempo real |
| Mapbox Maps SDK + Directions API + Search Box API | Mapa, rutas y centros de salud cercanos |
| Google Play Services Location + Foreground Service | Ubicación en tiempo real y seguimiento en segundo plano |
| AlarmManager + NotificationCompat | Recordatorios y notificaciones |
| goQR.me API + ZXing | Generación y lectura del código QR de vinculación |
| AndroidX Biometric | Desbloqueo con huella |
| Coil | Visualización de imágenes |

---

## 👥 Nuestro equipo

**Nombre del grupo: Androides**

<img width="220" height="182" alt="robot-android" src="https://github.com/user-attachments/assets/7975c3b2-82c5-481f-a457-0e8a23a58f9b" />

## Integrantes

### 👤 Integrante 1
**Nombre:** Julian Santiago Leon Perez

**Mini biografía:**
Soy Julian, tengo 20 años y nací en Bogotá, Colombia. Soy estudiante de Ingeniería de Sistemas y me apasiona la tecnología y todo lo relacionado con aprender cosas nuevas. Me gusta estar constantemente adquiriendo nuevos conocimientos y enfrentándome a nuevos retos.

Fuera del ámbito académico, disfruto mucho practicar natación, jugar videojuegos y pasar tiempo con mi familia y amigos.

<img width="96" height="128" alt="WhatsApp Image 2026-09-21 at 8 57 15 PM" src="https://github.com/user-attachments/assets/80a5d360-255e-419d-a244-4db71ef361ba" />

### 👤 Integrante 2
**Nombre:** Marcelo Santiago Zeballos Murillo

**Mini biografía:**
Tengo 22 años, soy de Bolivia, vine a Bogotá a concluir mi carrera de Ingeniería de Sistemas, me gusta mucho el aprender constantemente acerca de nuevas tecnologías o cosas de innoven en el mundo, fuera de la carrera me gusta mucho hacer deporte y conocer nuevos lugares.

<img width="110" height="110" alt="b5710287-ad5c-4bb8-9595-891085c0cedf" src="https://github.com/user-attachments/assets/ae3c0d1d-3254-4bf3-9abf-25e40e47017a" />

### 👤 Integrante 3
**Nombre:** Santiago Javier Silva Caliman

**Mini biografía:**
Hola! Soy Santiago, tengo 20, estudio Ingeniería de Sistemas, tengo gran interés en programación, redes y ciberseguridad, al tiempo que trabajo en diversos proyectos académicos y personales. Me gustan mucho la tecnología y el automovilismo, en mis tiempos libres suelo ir al gimnasio, ver series, parchar con amigos o simplemente aprender nuevas cosas.

<img width="96" height="128" alt="Foto de Santiago" src="https://github.com/user-attachments/assets/a96a5a65-6bf0-4a16-bb3b-e26511442921" />

### 👤 Integrante 4
**Nombre:** Adam Kalel Ordoñez Herrera

**Mini biografía:**
Hola soy Kalel, tengo 19 años y nací en Fusagasugá, un pueblo más o menos cerca a Bogotá. Estudio Ingeniería de Sistemas y me apasionan los nuevos desafíos y el aprendizaje constante. Tengo un gran interés por la tecnología y por adquirir conocimientos que contribuyan a mi crecimiento personal y profesional en el campo de la ingeniería.

Además de lo académico, me gusta mucho jugar fútbol, ir al gimnasio y jugar videojuegos.

<img width="110" height="140" alt="WhatsApp Image 2026-09-22 at 9 30 11 AM" src="https://github.com/user-attachments/assets/cd6a1257-8826-4010-88f1-76c825a88f1f" />

---

## 📚 Documentación del proyecto

| Página | Contenido |
|---|---|
| [Historias de Usuario](./Historias-de-Usuario) | 34 historias de usuario y su estado de implementación |
| [Implementación multi-usuario](./Implementación-multi-usuario) | Entrega 3: base de datos multi-usuario, tiempo real, seguimiento de ubicación, notificaciones, servicios REST y hardware |
| [Implementación mono-usuario](./Implementación-mono-usuario) | Entrega 2: autenticación, base de datos, hardware, sensores, mapas y rutas |
| [Diagrama de clases](./Diagrama-de-clases) | Modelo de clases del dominio |
| [Prototipos de UI](./Diseño-de-UI) | Prototipos en Figma |
| [Código fuente](https://github.com/PUJ-ICM-1131/HealthControl/tree/main/app/src/main/java/com/icm2630/proyecto) | Pantallas, navegación, modelos y repositorios |

---

## Entregables (histórico)

### Lean Canvas

[📄 Ver Lean Canvas](https://onedrive.live.com/:w:/g/personal/4b8f2558a8c087f2/IQC7C4a_jk4SR45KGUtXgOb4AQYeTvc9HxB5rhGcOeIgsDY?rtime=gTQ849763kg&redeem=aHR0cHM6Ly8xZHJ2Lm1zL3cvYy80YjhmMjU1OGE4YzA4N2YyL0lRQzdDNGFfams0U1I0NUtHVXRYZ09iNEFRWWVUdmM5SHhCNXJoR2NPZUlnc0RZP2U9TVFua01m)

### Historias de usuario (Actualizadas Entrega 2)

[HU_HealthControl.docx](https://github.com/user-attachments/files/33896886/HU_HealthControl.docx)

### Diagrama de Paquetes (Actualizado Entrega 2)

<img width="524" height="566" alt="Captura de pantalla 2026-10-23 a la(s) 9 58 23 p m" src="https://github.com/user-attachments/assets/46add602-8e1a-43ea-9f0a-0ce93ed484ec" />

### Diagrama de clases (Actualizado Entrega 2)

<img width="700" height="700" alt="diagrama_clases_actualizado" src="https://github.com/user-attachments/assets/39f8da02-abc4-4c0f-ace6-b722e58cb740" />




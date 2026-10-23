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

**Entrega 2: Implementación mono-usuario** 🟢

| Funcionalidad | Qué hace la app |
|---|---|
| 🔐 Autenticación | Registro e inicio de sesión con **Firebase** (correo/contraseña y Google) y desbloqueo con huella |
| 🗄️ Base de datos | Perfil del usuario guardado en **Cloud Firestore** |
| 📷 Hardware | Cámara, galería y almacenamiento interno para fotos de perfil, órdenes médicas y soportes de citas |
| 📳 Sensores | Acelerómetro para detectar caídas y lector de huella dactilar |
| 🗺️ Mapas y localización | Mapa **Mapbox** con la ubicación del celular en tiempo real y la de un familiar (simulada) |
| 🧭 Rutas | Rutas a pie o en carro entre dos puntos, con distancia y tiempo estimado |

🎥 [Ver video de la demostración](URL_DEL_VIDEO)

---

## 🛠️ Tecnologías

| Tecnología | Uso |
|---|---|
| Kotlin + Jetpack Compose (Material 3) | Interfaz de la app Android |
| Navigation 3 | Navegación entre pantallas |
| Firebase Authentication | Registro e inicio de sesión |
| Cloud Firestore | Base de datos en la nube |
| Mapbox Maps SDK + Directions API | Mapa y cálculo de rutas |
| Google Play Services Location | Ubicación en tiempo real |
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

| Página | Contenido | Estado |
|---|---|---|
| [Entrega 2: Implementación](./Entrega-2-Implementacion) | Resumen de la entrega 2 frente a la rúbrica y guion de la demo | 🆕 Entrega 2 |
| [Autenticación](./Autenticacion) | Firebase Authentication: correo/contraseña, Google y huella | 🆕 Entrega 2 |
| [Base de datos](./Base-de-datos) | Estructura de Cloud Firestore | 🆕 Entrega 2 |
| [Acceso a hardware](./Hardware) | Cámara, galería y almacenamiento interno | 🆕 Entrega 2 |
| [Sensores](./Sensores) | Acelerómetro, huella dactilar y sensor de luz | 🆕 Entrega 2 |
| [Mapas y localización](./Mapas-y-localizacion) | Mapbox y ubicación en tiempo real | 🆕 Entrega 2 |
| [Rutas](./Rutas) | Rutas a pie o en carro con Mapbox Directions | 🆕 Entrega 2 |
| [Diagrama de casos de uso](./Diagrama-de-casos-de-uso) | Casos de uso por módulo y su evolución | 🆕 Entrega 2 |
| [Diagrama de clases](./Diagrama-de-clases) | Modelo de clases y su evolución | 🔄 Actualizado con entrega 2 |
| [Historias de Usuario](./Historias-de-Usuario) | 25 historias de usuario y su cobertura por entrega | 🔄 Actualizado con entrega 2 |
| [Prototipos de UI](./Diseño-de-UI) | Prototipos en Figma | Entrega 1 |
| [Código fuente](https://github.com/PUJ-ICM-1131/HealthControl/tree/main/app/src/main/java/com/icm2630/proyecto) | Pantallas, navegación, modelos y repositorios | 🔄 Actualizado con entrega 2 |

---

## 📦 Entregables (histórico)

### Entrega 2: Implementación mono-usuario

- 🎥 [Video de la demostración](URL_DEL_VIDEO)
- 📄 [Documentación de la entrega 2](./Entrega-2-Implementacion)

### Entrega 1: Diseño

#### Lean Canvas

[📄 Ver Lean Canvas](https://onedrive.live.com/:w:/g/personal/4b8f2558a8c087f2/IQC7C4a_jk4SR45KGUtXgOb4AQYeTvc9HxB5rhGcOeIgsDY?rtime=gTQ849763kg&redeem=aHR0cHM6Ly8xZHJ2Lm1zL3cvYy80YjhmMjU1OGE4YzA4N2YyL0lRQzdDNGFfams0U1I0NUtHVXRYZ09iNEFRWWVUdmM5SHhCNXJoR2NPZUlnc0RZP2U9TVFua01m)

#### Historias de usuario

[HU Health Control.docx](https://github.com/user-attachments/files/32492678/HU.Health.Control.docx)

#### Diagrama de clases

<img width="550" height="500" alt="WhatsApp Image 2026-09-21 at 9 40 50 PM (1)" src="https://github.com/user-attachments/assets/7542c917-4540-40ff-b548-f4740a0b6277" />
# AppContador_UT1_AlejandroRodriguez

## Datos del proyecto
- **Nombre del proyecto:** AppContador_UT1_AlejandroRodriguez
- **Autor/a:** Alejandro Rodriguez Sanchez
- **Fecha de creación/entrega:** 16/10/2025
- **Versión de Android Studio:** 2025.1.3
- **Compile/Target SDK:** 36
- **Min SDK:** 24

---

## Tecnología elegida y justificación
- **Tecnología:** Jetpack Compose (Kotlin)
- **Justificación:** He elegido Jetpack Compose porque es la herramienta moderna oficial de Android para crear interfaces de usuario de forma declarativa. Permite manejar el estado fácilmente con `remember` y `rememberSaveable`, y reduce el uso de XML, integrándose además con Material Design 3 para una apariencia limpia y adaptable.

---

## Configuración del entorno y ejecución
1. Abrir el proyecto en **Android Studio 2025.1.3**.
2. Esperar a que Gradle sincronice las dependencias automáticamente.
3. Ejecutar la aplicación en un **emulador de Android Studio** con Android 14.0 (API 34).
4. La app se iniciará mostrando el contador con los botones **+**, **−**, y **Reset**.

---

## Estructura del proyecto
AppContador_UT1_AlejandroRodriguez/
├─ app/
│ ├─ src/main/java/com/example/appcontador_ut1_alejandrorodriguez/
│ │ ├─ MainActivity.kt → Código principal del contador y UI
│ │ └─ ui/theme/ → Archivos de tema (colores, tipografía, Theme.kt)
│ ├─ src/main/res/ → Recursos (strings, colores, iconos)
│ └─ build.gradle → Configuración del módulo app
├─ gradle/
├─ build.gradle → Configuración del proyecto
└─ README.md → Documentación del proyecto


---

## Perfil de despliegue
- **Emulador usado:** Android Studio Emulator
- **Modelo / versión:** Android 14.0
- **API:** 34
- **Resolución:** 1080 × 2400 px
- **Density:** 420 dpi
- **ABI:** x86_64
- **Tamaño en disco:** 11,8 GB

---

## Funcionamiento de la app
La aplicación es un **contador interactivo** que permite al usuario:
- Incrementar el valor con el botón **+**
- Disminuir el valor con el botón **−**
- Reiniciar a 0 con el botón **Reset**

Además, cuando el contador alcanza el valor **10**, se muestra un mensaje motivador:
> 😎 ¡Meta alcanzada! 👌

El valor del contador se actualiza en tiempo real gracias a `remember`/`rememberSaveable` en Jetpack Compose.

### Captura
![captura](screenshots/FuncionamientoApp.png)
---

## Conclusión y limitaciones
- **Qué aprendí:** He aprendido a usar `@Composable`, manejar estado con `rememberSaveable`, crear interfaces declarativas y organizar un proyecto básico en Android Studio con Jetpack Compose.
- **Limitaciones y retos:** Como estoy empezando el 2º curso de Desarrollo de Aplicaciones Multiplataformas, aún me cuesta manejar persistencia avanzada, animaciones y almacenamiento de datos entre cierres de la app. También me encontré con pequeños retos al configurar el emulador y sincronizar Gradle.

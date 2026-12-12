# CatFlix: distribución

Este repositorio público mantiene la página y el catálogo de descargas aprobadas. No almacenar código fuente, credenciales Xtream, claves de firma ni datos de usuarios. Los APK se descargan desde sus releases oficiales.

## Descargas directas

- [CatFlix Usuario Android 0.13.32](https://github.com/renatosalinas-proyectos/catflix-distribucion/releases/download/v0.13.32-android/CatFlix-Android-0.13.32.apk)
- [CatFlix Google TV 0.15.25](https://github.com/renatosalinas-proyectos/catflix-distribucion/releases/download/v0.15.25-google-tv/CatFlix-Google-TV-0.15.25.apk)
- [CatFlix Usuario Mi 0.15.26 · Xiaomi Mi TV Stick](https://github.com/renatosalinas-proyectos/catflix-distribucion/releases/download/v0.15.26-mi-stick/CatFlix-Usuario-Mi-0.15.26.apk)
- [CatFlix Usuario Philips 0.13.30](https://github.com/renatosalinas-proyectos/catflix-distribucion/releases/download/v0.13.30-philips-android/CatFlix-Usuario-Philips-0.13.30.apk)
- [CatFlix Usuario Tablet 0.13.27](https://github.com/renatosalinas-proyectos/catflix-distribucion/releases/download/v0.13.27-tablet/CatFlix-Usuario-Tablet-0.13.27.apk)
- [CatFlix Windows x64 0.2.6 beta](https://github.com/renatosalinas-proyectos/catflix-distribucion/releases/download/catflix-windows-0.2.6/CatFlix-Windows-x64-0.2.6-BETA.zip)

Las ediciones Android Usuario, Google TV, Philips, Tablet y Windows comparten favoritos, recientes y avance por perfil. El avance se guarda localmente cada cinco segundos y se sincroniza con la nube cada cinco minutos; al pausar, cambiar de contenido o salir se envía de inmediato. La sincronización de listas M3U compartidas sigue pendiente.

## Flujo de distribución

| Plataforma | Distribución | Actualización |
| --- | --- | --- |
| Android Usuario | Enlace directo y QR en CatFlix Administrador | Consulta manual en la aplicación y confirmación de Android |
| Google TV | Instalador residente en el televisor, autorizado desde CatFlix Administrador | Descarga en el televisor con confirmación del sistema |
| Windows | Enlace directo para primera instalación | Búsqueda manual en la aplicación, sin interrumpir reproducción |
| Android Administrador | Distribución controlada | Búsqueda manual en la propia aplicación |

## Requisitos

- Conservar el identificador y la firma digital al actualizar los APK. Las claves de firma permanecen fuera de este repositorio.
- Mantener las credenciales Xtream en el almacenamiento privado de CatFlix del televisor. El instalador de Google TV no debe recibirlas.
- Antes de publicar, registrar versión, plataforma, tamaño y huella SHA-256 del archivo.

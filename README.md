# FreeTV-TDSystems

Versión adaptada y optimizada de [tv-home](https://github.com/mihirgupta0900/tv-home) para **televisores con Android TV y sistema Homwee**, probada en un **TD Systems Android TV** (fabricado por Changhong, Android 14, 1 GB de RAM). Funciona desde Windows mediante ADB inalámbrico e incluye un menú en español para instalar un launcher alternativo estilo Apple TV, ajustar animaciones, gestionar aplicaciones y crear un diagnóstico.

## Origen y qué cambia

Este proyecto parte de **[tv-home](https://github.com/mihirgupta0900/tv-home)**, de Mihir Gupta, que limpia un Android TV lento y le pone una pantalla de inicio rápida y minimalista. FreeTV-TDSystems lo adapta y lo optimiza para teles con poca memoria y la capa Homwee del fabricante:

- **Windows y en español:** un lanzador `.bat` y un script de PowerShell con menú guiado, sin tener que escribir comandos.
- **Limpieza ajustada al fabricante:** lista de paquetes revisada para las apps de Homwee, la publicidad y la telemetría que traen estas teles.
- **Probado en un modelo nuevo:** el proyecto original solo se había probado en una TCL Google TV (Android 11, 2 GB de RAM). FreeTV-TDSystems se ha probado en un **TD Systems Android TV** (Changhong, Android 14, 1 GB de RAM, chip MediaTek): con la mitad de memoria, justo el tipo de tele lenta que más lo nota.
- **Launcher arreglado para Android 14:** el inicio original se cerraba al abrirse en esta tele; se recompiló el APK hasta que funcionó.
- **Reversible:** guarda una copia del estado antes de tocar nada y tiene la opción **Deshacer cambios**.
- **Diagnóstico:** crea un informe local para ayudar a resolver problemas.

Gracias a Mihir Gupta por el proyecto original, publicado con licencia MIT: consulta su aviso en [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Licencia

FreeTV-TDSystems se distribuye con licencia [GPL-3.0](LICENSE): puedes usarlo y modificarlo, pero si publicas una versión modificada debe seguir siendo de código abierto con la misma licencia. Las partes que vienen de tv-home mantienen su licencia MIT original.

> Proyecto independiente y no oficial. TD Systems, Changhong y Android TV son marcas de sus respectivos propietarios. La compatibilidad depende del modelo y de la versión de Android TV; puede funcionar en otras teles con Homwee, pero solo está probado en un TD Systems.

## Capturas

El nombre de la red doméstica se ocultó en ambas imágenes.

**Pantalla principal del launcher**

![Pantalla principal del launcher](screenshots/launcher-home.png)

**Aplicaciones en el launcher**

![Aplicaciones en el launcher](screenshots/launcher-apps.png)

**Vista de inicio, fondo y accesos**

![Vista de inicio con fondo y accesos](screenshots/launcher-featured.png)

## Funciones

- Conectar y vincular el televisor por ADB inalámbrico.
- Instalar el launcher y configurar el salvapantallas.
- Ajustar animaciones para una interfaz más ágil.
- Desactivar o quitar para el usuario actual paquetes seleccionados.
- Restaurar el launcher de Google y los ajustes guardados.
- Crear un informe local para ayudar a diagnosticar problemas.

## Requisitos

- Windows 10 u 11 y Windows PowerShell.
- Televisor TD Systems (u otro con Android TV y Homwee) con la opción **Depuración inalámbrica** disponible.
- PC y televisor conectados a la misma red local.
- Conexión a Internet para descargar Android Platform Tools de Google y los fondos de Wikimedia Commons.

No requiere root ni desbloquear el bootloader.

## Instalación y uso

1. Descarga `freeTV_TCL.zip` desde este repositorio y extrae todos sus archivos.
2. En el televisor, activa **Opciones para desarrolladores > Depuración inalámbrica**.
3. Ejecuta `INICIAR_freeTV_TCL.bat` y sigue las indicaciones para vincular y conectar el televisor.
4. Elige una opción del menú. Para volver atrás, usa **Deshacer cambios** desde el mismo PC donde se guardó la copia.

Mantén el APK junto al script al extraer el ZIP; el lanzador necesita ambos archivos.

## Importante antes de aplicar cambios

Las opciones de configuración y eliminación pueden desactivar o quitar aplicaciones del usuario actual, incluidas funciones del fabricante, recomendaciones, asistente o componentes de actualización. Revisa los cambios antes de continuar. La opción **Deshacer cambios** usa una copia local guardada en `%LOCALAPPDATA%\TVCasaJulia\estado.json`; conserva esa carpeta y usa el mismo PC para restaurar el estado anterior. Una restauración completa no está garantizada para todos los modelos.

El programa guarda localmente la dirección de la tele, el estado previo, los registros y los diagnósticos en `%LOCALAPPDATA%\TVCasaJulia`. No envía esos informes a GitHub ni a un servidor del proyecto. La descarga de herramientas y fondos sí contacta a Google y Wikimedia Commons.

## Palabras clave

TD Systems Android TV, Changhong Android TV, optimizar tele TD Systems lenta, ADB inalámbrico para Android TV, configurar TD Systems desde Windows, launcher alternativo para Android TV, salvapantallas Android TV y diagnóstico ADB.

El desarrollador no se hace cargo de los desperfectos que pueda ocasionar el software.

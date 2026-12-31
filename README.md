# OscuroDiamante 99B+ — cliente público

Versión pública vigente del feed: **v1.0.8**.

El Launcher existente consulta `LauncherUpdate.json` en este repositorio y descarga los archivos desde `FileList/`. Al abrir `Launcher.exe`, los clientes instalados reciben el perfil público y los recursos actualizados.

- ConnectServer público: `186.182.184.21:44415/TCP`.
- `ServerInfo.sse` conserva el perfil WAN y agrega los nombres Crywolf, Raklion y Raklion Hatchery.
- Se incluyen las correcciones verificadas de 37 recursos de monstruos y Crywolf.
- Se conserva la pareja pública vigente `main.exe` / `Main.dll`, además de Launcher y Updater.
- ODIntegrity del servidor está actualizado con la huella pública y conserva la huella del perfil LAN.

El feed tiene firma válida para la clave que confía el Launcher actual. La entrada desde una PC externa no se probó en esta publicación.

Para una instalación nueva, se puede instalar el cliente completo disponible en Releases y abrir `Launcher.exe` para recibir la actualización del feed.
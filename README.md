# OscuroDiamante 99B+ — cliente público

Descarga la versión vigente **1.0.3** desde [Releases](https://github.com/digeoq1/OD-Cliente-publico/releases/latest). Extrae el ZIP completo en una carpeta nueva y ejecuta `Launcher.exe` o `Jugar.cmd`. El launcher verifica el feed firmado por RSA sobre HTTPS antes de actualizar y abrir el cliente.

- Cliente MU Online 99B+, versión 0.99.28.
- La versión 1.0.3 actualiza `Main.dll` con el módulo ODIntegrity y conserva el perfil público de servidor de la versión 1.0.2.
- ConnectServer público: `186.182.184.21:44415/TCP`; GameServer anunciado por ConnectServer.
- El feed firmado y los archivos de actualización se sirven desde este repositorio. La clave privada de firma no se publica.
- El acceso externo depende de que el servidor y el encaminamiento de red estén disponibles; la conexión desde una PC externa debe validarse manualmente con el servidor en línea.

No mezcles esta instalación con otros clientes MU.
# Minecraft Server

**1. Preparación inicial y SSH**
Accede a tu VPS desde tu computadora local usando la terminal (o PuTTY en Windows):

`ssh root@IP_DE_TU_VPS`

Una vez dentro, actualiza los repositorios del sistema:

`sudo apt update && sudo apt upgrade -y`

2. Instalar Java 17
Minecraft 1.20.1 requiere Java 17. Ubuntu 24.04 facilita su instalación:

`sudo apt install openjdk-17-jdk -y`

Verifica la instalación: `java -version`. Debe indicar que es la versión 17.

3. Crear un usuario de seguridad
Nunca ejecutes el servidor como usuario `root`. Crearemos un usuario llamado `minecraft`:

`sudo adduser minecraft`
`# Sigue las instrucciones y establece una contraseña.`

Dale permisos de superusuario (opcional pero útil):

`sudo usermod -aG sudo minecraft`

Cambia al nuevo usuario:

`su - minecraft`

4. Descargar e instalar Forge 1.20.1
Crea la carpeta del servidor:

`mkdir ~/server && cd ~/server`

Descarga el instalador de Forge. Usaremos la versión recomendada para 1.20.1:
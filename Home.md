# Minecraft Server

## Configuración

**1. Preparación inicial y SSH**  
Accede a tu VPS desde tu computadora local usando la terminal (o PuTTY en Windows):

```bash
ssh root@IP_DE_TU_VPS
```

Una vez dentro, actualiza los repositorios del sistema:

```bash
sudo apt update && sudo apt upgrade -y
```

**2. Instalar Java 17**  
Minecraft 1.20.1 requiere Java 17. Ubuntu 24.04 facilita su instalación:

```bash
sudo apt install openjdk-17-jdk -y
```

Verifica la instalación: `java -version`. Debe indicar que es la versión 17.

**3. Crear un usuario de seguridad**  
Nunca ejecutes el servidor como usuario `root`. Crearemos un usuario llamado `minecraft`:

```bash
sudo adduser minecraft
# Sigue las instrucciones y establece una contraseña.
```

Dale permisos de superusuario (opcional pero útil):

```bash
sudo usermod -aG sudo minecraft
```

Cambia al nuevo usuario:

```bash
su - minecraft`
```

**4. Descargar e instalar Forge 1.20.1**  
Crea la carpeta del servidor:

```bash
mkdir ~/server && cd ~/server
```

Descarga el instalador de Forge. Usaremos la versión recomendada para 1.20.1:

```bash
wget https://maven.minecraftforge.net/net/minecraftforge/forge/1.20.1-47.4.10/forge-1.20.1-47.4.10-installer.jar
```

Ejecuta el instalador en modo servidor:

```bash
java -jar forge-1.20.1-47.4.10-installer.jar --installServer
```

Esto descargará todas las librerías necesarias y generará los archivos del servidor.

**5. Configuración inicial y EULA**  
Forge 1.20.1 genera un archivo llamado run.sh para iniciar el servidor. Dale permisos de ejecución:

```bash
chmod +x run.sh
```

Intenta ejecutarlo por primera vez para generar los archivos de configuración:

```bash
./run.sh
```

El proceso se detendrá porque debes aceptar el EULA. Edita el archivo `eula.txt`:

```bash
nano eula.txt
```

Cambia `eula=false` por `eula=true`. Guarda con `Ctrl + O`, `Enter` y sal con `Ctrl + X`.

**6. Configurar la memoria RAM**  
Para asignar más RAM al servidor, edita el archivo `user_jvm_args.txt`:

```bash
nano user_jvm_args.txt
```

Añade o modifica las líneas de memoria (por ejemplo, para 4GB de RAM):

```txt
-Xmx4G
-Xms4G
```

**7. Abrir los puertos en el Firewall**  
Hostinger suele tener un firewall externo en su panel, pero también debes abrirlo en Ubuntu: (Ejecuta esto con sudo o vuelve al usuario root con exit momentáneamente)

```bash
sudo ufw allow 25565/tcp
sudo ufw enable
```

**8. Crear un servicio para que el servidor no se apague**  
Si cierras la terminal, el servidor se detendrá. Lo mejor es crear un servicio de sistema. Como usuario `root`:

```bash
sudo nano /etc/systemd/system/minecraft.service
```

Pega lo siguiente (ajusta las rutas si es necesario):

```toml
[Unit]
Description=Minecraft Forge Server
After=network.target

[Service]
User=minecraft
WorkingDirectory=/home/minecraft/server
ExecStart=/home/minecraft/server/run.sh
Restart=always
StandardInput=null
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Habilita e inicia el servidor:

```bash
sudo systemctl daemon-reload
sudo systemctl enable minecraft
sudo systemctl start minecraft
```

---

## Mantenimiento

### Gestión del servidor

- **Ver el estado**: `sudo systemctl status minecraft`
- **Ver la consola en tiempo real**: `journalctl -f -u minecraft`

### Agregar o actualizar mods

**1. Detener el servidor (Como root o con sudo)**  
Para evitar que el servidor esté escribiendo datos mientras borras el mundo, primero apaga el servicio.

Comando para detener:

```bash
sudo systemctl stop minecraft
```

Verificar que se detuvo:

```bash
sudo systemctl status minecraft
# (Debe decir "inactive" o "dead")
```

**2. Limpieza y preparación (Como usuario minecraft)**  
Ahora vamos a borrar el mundo antiguo y limpiar la carpeta de mods para que no haya conflictos.

Cambiar al usuario `minecraft`:

```bash
su - minecraft
```

Entrar a la carpeta del servidor:

```bash
cd ~/server
```

Borrar el mundo actual:

```bash
rm -rf world
```

Limpiar la carpeta de mods (Borra todo lo que haya dentro para subir lo nuevo limpio):

```bash
rm -rf mods/\*
```

**3. Subir los mods desde tu PC (Desde la Terminal de TU COMPUTADORA)**  
Usaremos el comando `scp` (Secure Copy). Abre una nueva terminal en tu computadora (Windows, Mac o Linux), NO en el VPS.

En tu PC, navega hasta la carpeta donde tienes tus mods de CurseForge.

Ejecuta el siguiente comando para subir todos los archivos .jar a la vez:

```bash
scp \*.jar minecraft@IP_DE_TU_VPS:/home/minecraft/server/mods/
# Nota: Reemplaza IP_DE_TU_VPS por la dirección real. Te pedirá la contraseña del usuario minecraft.
```

**4. Iniciar el servidor y monitorear (Como root o con sudo)**  
Ahora que el mundo se borró y los mods están en su sitio, volvemos a la terminal del VPS.

Regresar al usuario con privilegios (si estabas como minecraft, escribe `exit` o simplemente usa sudo si tu usuario principal tiene permisos):

```bash
exit
```

Iniciar el servicio:

```bash
sudo systemctl start minecraft
```

Ver la consola en tiempo real (MUY IMPORTANTE): Como el servidor tiene que generar estructuras nuevas y registrar los bloques de los mods, tardará un poco más de lo normal. Quédate viendo los logs:

```bash
journalctl -f -u minecraft
```

---

## 📜 Guía de Comandos para Gestión del Servidor

Esta sección detalla los comandos necesarios para administrar el servidor de Minecraft alojado en la VPS con Ubuntu 24.04 LTS.

### 🛠️ Gestión del Servicio (Como usuario root o sudo)

El servidor está configurado como un servicio de sistema (systemd), lo que permite controlarlo de forma global.

**Encender el servidor:**

```bash
sudo systemctl start minecraft
```

**Apagar el servidor:**

```bash
sudo systemctl stop minecraft
```

**Reiniciar el servidor**: (Útil tras cambiar configuraciones básicas)

```bash
sudo systemctl restart minecraft
```

**Monitoreo en tiempo real (Consola)**: Ver qué está pasando dentro del servidor (jugadores que entran, errores de mods, etc.).

```bash
journalctl -f -u minecraft
```

Para salir del monitor, presiona `Ctrl + C`.

### 📂 Manipulación de Archivos y Mods (Como usuario minecraft)

Para estas tareas, primero cambia al usuario dedicado: `su - minecraft`.

**Acceder a la carpeta del servidor**:

```bash
cd ~/server
```

**Agregar o Actualizar Mods** (Desde tu PC local): Ejecuta este comando en la terminal de tu computadora (no en el VPS):

```bash
scp \*.jar minecraft@IP_DE_TU_VPS:/home/minecraft/server/mods/
```

**Eliminar todos los mods actuales**: (Para hacer una instalación limpia)

```bash
rm -rf ~/server/mods/\*
```

**Borrar el mundo para generar uno nuevo**: (Resetea estructuras y terreno)

```bash
rm -rf ~/server/world
```

### ⚙️ Configuraciones Avanzadas

**Modificar RAM asignada**: Edita el archivo de argumentos de Java:

```bash
nano ~/server/user_jvm_args.txt
```

Cambia los valores -Xmx (máximo) y -Xms (inicial).

**Dar permisos de Administrador (OP) a un jugador**: Si no quieres entrar al juego, puedes hacerlo desde la consola del VPS enviando el comando directamente (si usas screen) o editando el archivo:

```bash
nano ~/server/ops.json
```

**Editar propiedades del servidor** (Dificultad, puerto, MOTD):

```bash
nano ~/server/server.properties
```

### 🛡️ Seguridad y Red (Como usuario root)

**Verificar que el Firewall permite conexiones**:

```bash
sudo ufw status
```

Debe mostrar los puertos 25565 (Minecraft) y 22 (SSH) como ALLOW.

### 💡 Tips Pro

**Antes de modificar mods**: Siempre apaga el servidor con sudo systemctl stop minecraft.

**Después de subir mods**: Asegúrate de que los archivos pertenezcan al usuario correcto ejecutando `sudo chown -R minecraft:minecraft /home/minecraft/server` si notas errores de permisos.

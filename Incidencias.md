# Incidencias durante la creación de la máquina virtual

Durante la creación de nuestra máquina virtual con Ubuntu Server en VirtualBox no nos ha salido ningún error. La instalación y la configuración se han realizado sin incidencias.

Aunque no hemos tenido problemas reales, a continuación se presentan las diez incidencias más comunes que pueden aparecer al crear una máquina virtual de Ubuntu Server en VirtualBox, junto con sus causas y posibles soluciones.

## Las 10 incidencias más comunes

### 1. Virtualización por hardware desactivada (VT-x / AMD-V)

**Síntoma:** al arrancar la VM aparece un error como `VERR_VMX_NO_VMX` o "VT-x is disabled in the BIOS". A veces el desplegable de versiones solo ofrece sistemas de 32 bits, aunque el equipo sea de 64.

**Causa:** los procesadores modernos incluyen extensiones de virtualización (Intel VT-x o AMD-V), pero muchos fabricantes las dejan desactivadas de fábrica. Sin ellas, VirtualBox no puede ejecutar sistemas de 64 bits.

**Solución:**

- Reinicia el equipo y entra en la BIOS/UEFI, normalmente con F2, F10, F12 o Supr.
- Busca la opción *Intel Virtualization Technology*, *VT-x*, *SVM Mode* o *AMD-V* y actívala.
- Guarda los cambios y reinicia.

En Windows puedes comprobar si está activa desde el Administrador de tareas → Rendimiento → CPU, donde aparece "Virtualización: Habilitada".

### 2. Conflicto con Hyper-V / WSL2 (Windows)

**Síntoma:** la VM no arranca, se queda congelada, funciona muy lento o VirtualBox muestra un icono de tortuga verde en la barra inferior. También puede aparecer el error `VERR_NEM_VM_CREATE_FAILED`.

**Causa:** Hyper-V, WSL2, Windows Sandbox, Docker Desktop y la "Integridad de memoria" usan el hipervisor de Windows y pueden competir con VirtualBox por el control de la virtualización.

**Solución:**

- Desactiva las funciones en *Activar o desactivar las características de Windows*: Hyper-V, Plataforma de máquina virtual, Plataforma del hipervisor de Windows y Subsistema de Windows para Linux.
- Desactiva *Integridad de memoria* en Seguridad de Windows → Seguridad del dispositivo → Aislamiento del núcleo.
- Si necesitas mantener Hyper-V, VirtualBox puede funcionar en modo compatible, aunque con peor rendimiento.
- Como alternativa, ejecuta como administrador `bcdedit /set hypervisorlaunchtype off` y reinicia.

### 3. La ISO no arranca ("No bootable medium found")

**Síntoma:** al iniciar la VM por primera vez aparece una pantalla negra, el mensaje *No bootable medium found* o *FATAL: No bootable medium found! System halted*.

**Causa:** la ISO no está insertada en la unidad óptica virtual, el orden de arranque no prioriza el disco óptico o el archivo ISO está corrupto.

**Solución:**

- Ve a *Configuración → Almacenamiento*, selecciona el disco óptico vacío bajo el controlador y pulsa el icono del disco para elegir el archivo ISO.
- Revisa *Sistema → Placa base → Orden de arranque* y deja el disco óptico por encima del disco duro durante la instalación.
- Verifica la integridad de la ISO comparando su hash SHA256 con el publicado en la web de Ubuntu.
- En Windows: `certutil -hashfile ubuntu.iso SHA256`.
- En Linux: `sha256sum ubuntu.iso`.
- Si el hash no coincide, vuelve a descargar la ISO.

### 4. No se puede conectar por SSH desde el anfitrión

**Síntoma:** desde el equipo anfitrión, `ssh usuario@IP` muestra "Connection timed out" o "Connection refused".

**Causa:** el modo NAT de VirtualBox aísla la VM: la máquina puede salir a Internet, pero el anfitrión no puede iniciar conexiones hacia ella. Además, el servicio SSH puede no estar instalado o el firewall puede bloquearlo.

**Solución:** elige una de estas opciones.

- **Adaptador puente:** la VM obtiene una IP de la red local y es accesible como cualquier otro equipo.
- **NAT con reenvío de puertos:** en *Red → Avanzadas → Reenvío de puertos* crea una regla, por ejemplo anfitrión `127.0.0.1:2222` → invitado `:22`, y conéctate con `ssh -p 2222 usuario@127.0.0.1`.
- **Adaptador solo-anfitrión:** crea una red privada entre el anfitrión y la VM. Suele usarse como segundo adaptador junto a NAT.

Dentro de la VM comprueba:

```bash
sudo apt install openssh-server
sudo systemctl status ssh
sudo ufw status
```

### 5. Sin red o sin IP durante o después de la instalación

**Síntoma:** `ping` no responde, `ip a` no muestra una dirección IP en la interfaz o el instalador no consigue conexión.

**Causa:** el adaptador de red está desactivado, la opción "Cable conectado" no está marcada, el modo puente utiliza la interfaz física equivocada o el archivo de Netplan contiene errores.

**Solución:**

- En *Configuración → Red*, comprueba que el adaptador esté habilitado y que "Cable conectado" esté marcado en *Avanzadas*.
- En modo puente, selecciona el adaptador físico que realmente estás usando.
- Dentro de la VM, revisa el nombre de la interfaz con `ip a`, por ejemplo `enp0s3` o `enp0s8`.
- Revisa el archivo `/etc/netplan/*.yaml`. YAML es muy sensible a la sangría: usa espacios y nunca tabuladores.
- Aplica los cambios con `sudo netplan apply`.

### 6. Tras instalar, vuelve a arrancar el instalador

**Síntoma:** al reiniciar después de la instalación aparece otra vez el menú del instalador de Ubuntu Server.

**Causa:** la ISO sigue montada en la unidad óptica y el orden de arranque la prioriza sobre el disco duro.

**Solución:**

- Cuando el instalador indique *Please remove the installation medium*, expulsa la ISO desde *Dispositivos → Unidades ópticas → Quitar disco de la unidad virtual* y pulsa Intro.
- Si ya ha ocurrido, apaga la VM, desmonta la ISO en *Configuración → Almacenamiento* y comprueba en *Sistema* que el disco duro esté primero en el orden de arranque.

### 7. Recursos insuficientes (RAM, CPU o disco)

**Síntoma:** la instalación va muy lenta, se congela, aparecen errores de memoria o el instalador informa de falta de espacio al particionar.

**Causa:** se asignaron valores mínimos a la VM o el disco virtual es demasiado pequeño.

**Solución:**

- Asigna al menos **2 GB de RAM** y **1-2 CPU**.
- Crea un disco de al menos **20-25 GB**. Si lo configuras como tamaño dinámico, no ocupará todo el espacio desde el principio.
- No asignes más de la mitad de la RAM o de los núcleos del equipo anfitrión.
- Si el disco ya está creado y es demasiado pequeño, se puede ampliar con:

```powershell
VBoxManage modifymedium disk "ruta.vdi" --resize 30000
```

Después, ajusta la partición dentro de la VM.

### 8. El instalador se queda atascado en "Getting updates"

**Síntoma:** al inicio de la instalación, el proceso se detiene durante varios minutos en la pantalla de actualización del instalador o tarda mucho en descargar paquetes.

**Causa:** el instalador intenta descargar una versión más reciente de sí mismo. Si la red es lenta, inestable o el espejo de paquetes no responde, parece que se bloquea.

**Solución:**

- Espera unos minutos, porque a veces solo es lento.
- Si no avanza, selecciona **"Continue without updating"**.
- Revisa la red de la VM y, si es posible, usa un espejo cercano en la configuración del instalador.
- Una vez instalado, actualiza el sistema con:

```bash
sudo apt update && sudo apt upgrade
```

### 9. Teclado en distribución incorrecta y consola incómoda

**Síntoma:** las teclas no coinciden con lo que se escribe, por ejemplo la `ñ`, la `@` o el guion, y la ventana de texto es pequeña y no permite copiar y pegar fácilmente.

**Causa:** Ubuntu Server puede tomar el teclado en inglés (US) si no se cambia durante la instalación. Además, no incluye entorno gráfico.

**Solución:**

- Reconfigura el teclado con `sudo dpkg-reconfigure keyboard-configuration` y selecciona *Spanish*.
- También puedes usar `sudo localectl set-keymap es`.
- Reinicia con `sudo reboot`.
- Para mayor comodidad, trabaja por SSH desde una terminal del anfitrión, donde podrás usar el teclado, copiar y pegar y desplazarte con más facilidad.

### 10. Las Guest Additions no funcionan

**Síntoma:** las carpetas compartidas no aparecen, no hay portapapeles bidireccional o la instalación de las Guest Additions muestra errores de compilación.

**Causa:** las Guest Additions compilan módulos para el kernel de la VM. Para ello necesitan herramientas de compilación y las cabeceras del kernel exacto, que normalmente no están instaladas en un servidor mínimo.

**Solución:**

```bash
sudo apt update
sudo apt install build-essential dkms linux-headers-$(uname -r)
```

Después monta el CD desde *Dispositivos → Insertar imagen de CD de las Guest Additions* y ejecuta:

```bash
sudo mount /dev/cdrom /mnt
sudo /mnt/VBoxLinuxAdditions.run
sudo reboot
```

Como alternativa, puedes instalar `virtualbox-guest-utils` desde los repositorios de Ubuntu. Para usar carpetas compartidas, añade el usuario al grupo `vboxsf`:

```bash
sudo usermod -aG vboxsf $USER
```
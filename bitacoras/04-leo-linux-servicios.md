# Bitácora Técnica — Módulo 04: Servicios de Red en Linux (`SRV-LINUX01`)

- **Integrante responsable:** Leonardo (Leo)
- **Servidor:** `SRV-LINUX01` (`srv-linux01.redes2.local` — `192.168.50.30`)
- **Sistema operativo:** Ubuntu Server 26.04.1 LTS (Resolute)
- **Dominio Active Directory:** `redes2.local` (`REDES2`)
- **Prerrequisito obligatorio:** Snapshot `04-Linux-Unido-AD` completado y validado por Rodri.
- **Fecha de ejecución en `SRV-LINUX01`:** 2026-11-30

> Esta bitácora sigue exactamente los **8 requisitos obligatorios** de la sección 4.1 de `info.txt` para facilitar la redacción directa del Informe Técnico Académico en PDF (APA 7).

---

## Estado General del Módulo

- [x] **Fase 0 — Preparación previa:** Archivos de configuración base (`index.html`, `smb.conf`, `vsftpd.conf`) preparados en `configs/04-linux-servicios/` y validados sobre `SRV-LINUX01` sin modificaciones necesarias.
- [x] **Aporte teórico (APA 7):** Borrador formal redactado en `bitacoras/04-leo-aporte-teorico-apa7.md` listo para entregar a Antonio.
- [x] **Servicio 1 — Nginx:** Instalado (`nginx 1.28.3`), configurado con portal institucional, probado desde `WIN-CLI01` (`http://srv-linux01.redes2.local`) y capturado (`01` y `02`).
- [x] **Servicio 2 — Samba:** Instalado (`samba 4.23.6` + `winbind`), integrado con Active Directory (`security = ads`, `ROLE_DOMAIN_MEMBER`), probado desde `WIN-CLI01` (`\\srv-linux01.redes2.local\compartido`) y capturado (`03` y `04`).
- [x] **Servicio 3 — vsftpd:** Instalado (`vsftpd 3.0.5`), autenticado con Active Directory vía PAM/SSSD, probado desde `WIN-CLI01` (`ftp srv-linux01.redes2.local` con `leo.dev`) y capturado (`05` y `06`).
- [x] **Verificación de puertos y servicios en `SRV-LINUX01`:** Puertos `21`, `22`, `80`, `139` y `445` en escucha (`LISTEN`), servicios `nginx`, `smbd`, `nmbd`, `winbind`, `vsftpd`, `sssd` y `ssh` en estado `active (running)`, identidades AD (`leo.dev`, `rodri.dev`, `joao.admin`) intactas y captura `07` guardada.
- [x] **Pruebas End-to-End Offline y Snapshot `05-DEMO-FINAL`:** Validadas al 100% junto con Antonio en `evidencias/05-pruebas/` (Adaptador 2 NAT desconectado).
- [x] **Conclusión Individual (20%):** Redactada en `bitacoras/04-leo-conclusion-individual.md` cubriendo los 5 puntos obligatorios de la rúbrica.

---

## Procedimiento 1: Instalación y Configuración del Servidor Web (`Nginx`)

### 1. Nombre y propósito del procedimiento
**Implementación y despliegue del servidor web Nginx en `SRV-LINUX01`.**
Publicar un portal web informativo interno de la infraestructura corporativa en `http://srv-linux01.redes2.local`, comprobando la operación del servicio HTTP (puerto TCP 80) y la correcta resolución de nombres DNS entre el Controlador de Dominio (`DC01`), el servidor Linux (`SRV-LINUX01`) y el cliente Windows (`WIN-CLI01`).

### 2. Requisitos previos
- Máquina virtual `SRV-LINUX01` unida al dominio `redes2.local` con el snapshot `04-Linux-Unido-AD` activo.
- Registro DNS tipo `A` operativo en `DC01` (`192.168.50.10`) resolviendo `srv-linux01.redes2.local` hacia `192.168.50.30`.
- Adaptador 2 (`enp0s8`, NAT) conectado temporalmente para la descarga de paquetes desde los repositorios de Ubuntu.

### 3. Pasos realizados en orden cronológico
1. Verificación del estado de `ufw` (inactivo) y habilitación temporal de resolución DNS externa (`8.8.8.8`) en la interfaz NAT `enp0s8` mediante `resolvectl`, preservando la resolución autoritativa de `redes2.local` exclusivamente en `192.168.50.10` (`enp0s3`).
2. Actualización del índice de paquetes (`apt-get update`) e instalación del servidor web `nginx` (`1.28.3-2ubuntu1.14`).
3. Respaldo de la página predeterminada (`/var/www/html/index.nginx-debian.html.bak`) y despliegue del archivo institucional preparado en `configs/04-linux-servicios/index.html` hacia `/var/www/html/index.html` con propietario `www-data:www-data` y permisos `644`.
4. Habilitación al arranque e inicio/recarga del servicio `nginx.service`.
5. Verificación local de cabeceras HTTP y contenido HTML mediante `curl` apuntando al FQDN `http://srv-linux01.redes2.local`.

### 4. Comandos utilizados y explicación de su propósito
- `sudo resolvectl dns enp0s8 8.8.8.8` y `sudo resolvectl domain enp0s8 "~."` / `sudo resolvectl domain enp0s3 "~redes2.local" "redes2.local"`: Habilitan temporalmente la resolución DNS externa por la interfaz NAT para `apt`, sin modificar Netplan ni alterar el DNS interno del dominio (`192.168.50.10`).
- `sudo apt-get update && sudo apt-get install -y nginx`: Actualiza el catálogo de paquetes e instala el servicio web Nginx.
- `sudo cp /tmp/index.clean.html /var/www/html/index.html && sudo chown www-data:www-data /var/www/html/index.html && sudo chmod 644 /var/www/html/index.html`: Publica el portal web institucional con permisos y propietario estándar del servidor web.
- `sudo systemctl enable --now nginx && sudo systemctl reload nginx`: Habilita Nginx en el arranque del sistema y recarga su configuración.
- `curl -sI http://srv-linux01.redes2.local` y `curl -s http://srv-linux01.redes2.local | grep -o "<title>.*</title>"`: Comprueba el código de estado HTTP y la entrega correcta del documento HTML por FQDN.

### 5. Archivos de configuración modificados
- `/var/www/html/index.html`: Portal web HTML5 institucional del proyecto (idéntico a `configs/04-linux-servicios/index.html`, 4666 bytes, mostrando servidor, IP `192.168.50.30/24`, dominio `redes2.local`, servicios activos e integrantes del equipo).

### 6. Capturas de pantalla
- [x] `Figura 1 — evidencias/04-linux-servicios/01-nginx-status.png`: Salida de `systemctl status nginx` y contenido de `/var/www/html/index.html`.
- [x] `Figura 2 — evidencias/04-linux-servicios/02-nginx-prueba-win.png`: Acceso desde el navegador web de `WIN-CLI01` a `http://srv-linux01.redes2.local`.

### 7. Pruebas realizadas para comprobar el funcionamiento
- **Prueba local en `SRV-LINUX01`:** `curl -sI http://srv-linux01.redes2.local` devolvió `HTTP/1.1 200 OK`, `Server: nginx/1.28.3 (Ubuntu)`, `Content-Type: text/html`, `Content-Length: 4666`; la extracción del título confirmó `<title>Proyecto Final Redes 2 — SRV-LINUX01</title>`.
- **Prueba desde `WIN-CLI01`:** Acceso exitoso desde Microsoft Edge en `WIN-CLI01` (sesión de dominio `leo.dev`) a `http://srv-linux01.redes2.local`, renderizando correctamente el portal web institucional y validando la resolución DNS interna hacia `192.168.50.30`.

### 8. Problemas encontrados y soluciones aplicadas
- **Problema 1 — Bloqueo de `apt-get update` por ausencia de resolución DNS externa en `192.168.50.10`:** Debido a que Netplan configura `enp0s3` apuntando exclusivamente al DNS de `DC01` (`192.168.50.10`) y `use-dns: false` en la interfaz NAT `enp0s8`, las consultas hacia `archive.ubuntu.com` agotaban el tiempo de espera (`timed out`).
  - **Solución:** Se configuró temporalmente en memoria el servidor DNS `8.8.8.8` en `enp0s8` con enrutamiento por dominio (`~redes2.local` fijado a `enp0s3` y `~.` a `enp0s8`), completando todas las instalaciones sin alterar Netplan; al finalizar la instalación de los 3 servicios, se revirtió con `sudo resolvectl revert` y `sudo netplan apply`, restaurando la resolución exclusiva contra `192.168.50.10`.

---

## Procedimiento 2: Instalación y Configuración del Servidor de Archivos (`Samba`) Integrado con Active Directory

### 1. Nombre y propósito del procedimiento
**Implementación del servidor de archivos Samba (`SMB/CIFS`) en `SRV-LINUX01` integrado con Active Directory (`security = ads`).**
Proveer un recurso compartido de red (`\\srv-linux01.redes2.local\compartido`) con autenticación centralizada contra `REDES2.LOCAL` y control de acceso basado en grupos de seguridad de Active Directory (`GRP_Desarrollo` y `GRP_TI`).

### 2. Requisitos previos
- `SRV-LINUX01` unido previamente al dominio `redes2.local` mediante `realm join --membership-software=samba`, con `/etc/krb5.keytab` y secretos de máquina generados.
- Grupos `GRP_Desarrollo` y `GRP_TI` resolviendo correctamente vía `getent group` sin retirar `sss` de `/etc/nsswitch.conf`.

### 3. Pasos realizados en orden cronológico
1. Verificación previa de `/etc/nsswitch.conf` (`passwd` y `group` configurados con `files systemd sss`).
2. Instalación de `samba`, `winbind`, `libpam-winbind`, `libnss-winbind` y `smbclient` (`2:4.23.6+dfsg-1ubuntu2.2`).
3. Verificación posterior de `/etc/nsswitch.conf`, confirmando que `sss` permaneció como primera fuente de dominio (`files systemd sss winbind`).
4. Creación del directorio `/srv/samba/compartido`, asignación de propiedad `root:"GRP_Desarrollo"` y permisos `2775` (con bit `setgid` para heredar el grupo en archivos nuevos).
5. Respaldo del archivo original (`/etc/samba/smb.conf.bak`) y despliegue de la configuración preparada en `configs/04-linux-servicios/smb.conf` en `/etc/samba/smb.conf`.
6. Validación de sintaxis y rol de dominio con `testparm -s`, habilitación y reinicio de `smbd`, `nmbd` y `winbind`.
7. Comprobación de la relación de confianza con AD (`wbinfo -t`) y pruebas funcionales de lectura, escritura y borrado con `smbclient` usando `REDES2\leo.dev` (autorizado) y `REDES2\josh.user` (denegado).

### 4. Comandos utilizados y explicación de su propósito
- `sudo apt-get install -y samba winbind libpam-winbind libnss-winbind smbclient`: Instala el servidor SMB/CIFS, el demonio Winbind para validación contra AD y el cliente de pruebas `smbclient`.
- `sudo mkdir -p /srv/samba/compartido && sudo chown -R root:"GRP_Desarrollo" /srv/samba/compartido && sudo chmod -R 2775 /srv/samba/compartido`: Crea el directorio compartido y asigna permisos colaborativos heredables al grupo de AD `GRP_Desarrollo`.
- `sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak`: Genera un respaldo de seguridad antes de reemplazar la configuración de Samba.
- `testparm -s`: Verifica la integridad sintáctica de `/etc/samba/smb.conf` y confirma el rol `ROLE_DOMAIN_MEMBER`.
- `sudo systemctl enable --now smbd nmbd winbind && sudo systemctl restart smbd nmbd winbind`: Habilita e inicia los servicios de compartición de archivos y resolución SMB/AD.
- `sudo wbinfo -t`: Verifica el canal seguro (trust secret) entre Samba/Winbind y el Controlador de Dominio `REDES2`.
- `smbclient //srv-linux01.redes2.local/compartido -U 'REDES2\leo.dev%Redes2026!' -c 'put /tmp/test-smb.txt test-smb.txt; ls; rm test-smb.txt'`: Comprueba la autenticación AD y los permisos de escritura/eliminación para un miembro de `GRP_Desarrollo`.

### 5. Archivos de configuración modificados
- `/etc/samba/smb.conf` (idéntico a `configs/04-linux-servicios/smb.conf`):
  - Sección `[global]`: `workgroup = REDES2`, `realm = REDES2.LOCAL`, `security = ads`, `kerberos method = secrets and keytab`, `dedicated keytab file = /etc/krb5.keytab`, `winbind use default domain = yes`, `winbind refresh tickets = yes`, mapeo `idmap config * : backend = tdb` (`3000-7999`) e `idmap config REDES2 : backend = rid` (`10000-999999`).
  - Sección `[compartido]`: `path = /srv/samba/compartido`, `browseable = yes`, `read only = no`, `valid users = @"GRP_Desarrollo", @"GRP_TI"`, `force group = "GRP_Desarrollo"`, `create mask = 0664`, `directory mask = 2775`.

### 6. Capturas de pantalla
- [x] `Figura 3 — evidencias/04-linux-servicios/03-samba-config.png`: Salida de `testparm -s` y `systemctl status smbd`.
- [x] `Figura 4 — evidencias/04-linux-servicios/04-samba-prueba-win.png`: Acceso desde el Explorador de Windows en `WIN-CLI01` (`\\srv-linux01.redes2.local\compartido`) con archivo creado + `ls -la /srv/samba/compartido` en Linux.

### 7. Pruebas realizadas para comprobar el funcionamiento
- `testparm -s`: `Loaded services file OK.`, `Server role: ROLE_DOMAIN_MEMBER`.
- `sudo wbinfo -t`: `checking the trust secret for domain REDES2 via RPC calls succeeded`.
- **Prueba positiva (`leo.dev` — `GRP_Desarrollo`):** `smbclient` autenticó, subió `test-smb.txt` (`13` bytes), listó el recurso y eliminó el archivo temporal sin errores.
- **Prueba negativa (`josh.user` — `GRP_Administracion`):** `smbclient` rechazó la conexión al recurso con `tree connect failed: NT_STATUS_ACCESS_DENIED`, demostrando el cumplimiento estricto de `valid users`.
- **Prueba desde `WIN-CLI01`:** Acceso exitoso desde el Explorador de Archivos de `WIN-CLI01` a `\\srv-linux01.redes2.local\compartido` con la sesión de dominio `leo.dev`, creando `prueba-windows.txt`; verificado en `SRV-LINUX01` con `ls -la /srv/samba/compartido` (`-rw-rw-r--+ 1 leo.dev grp_desarrollo 40 Dec 1 00:12 prueba-windows.txt.txt`), confirmando propiedad del usuario y grupo de Active Directory.

### 8. Problemas encontrados y soluciones aplicadas
- No se requirió aplicar el Plan B (`security = user`): al haberse unido `SRV-LINUX01` al dominio utilizando `--membership-software=samba`, la integración `security = ads` con `winbind` operó al primer intento sin afectar SSSD ni el login SSH existente.

---

## Procedimiento 3: Instalación y Configuración del Servidor FTP (`vsftpd`) Autenticado con Active Directory

### 1. Nombre y propósito del procedimiento
**Implementación del servidor FTP `vsftpd` en `SRV-LINUX01` con autenticación delegada a Active Directory mediante PAM/SSSD.**
Permitir a los usuarios autorizados del dominio (`GRP_TI` y `GRP_Desarrollo`, como `leo.dev` y `rodri.dev`) transferir archivos por FTP (puerto TCP 21 y rango pasivo 40000–40100) directamente en su directorio personal enjaulado (`chroot`), manteniendo bloqueado el acceso anónimo y el acceso a usuarios no autorizados (`josh.user`).

### 2. Requisitos previos
- `SRV-LINUX01` unido al dominio `redes2.local` con `sssd` activo, `use_fully_qualified_names = False`, `fallback_homedir = /home/%u@%d` y `simple_allow_groups = GRP_TI, GRP_Desarrollo`.
- `/bin/bash` registrado en `/etc/shells` y `/etc/pam.d/vsftpd` incluyendo `@include common-auth`, `@include common-account` y `@include common-session`.

### 3. Pasos realizados en orden cronológico
1. Instalación del paquete `vsftpd` (`3.0.5-0.4`) y respaldo de la configuración original (`/etc/vsftpd.conf.bak`).
2. Despliegue de la configuración preparada en `configs/04-linux-servicios/vsftpd.conf` hacia `/etc/vsftpd.conf`.
3. Verificación de `/etc/pam.d/vsftpd` y `/etc/shells` (`/bin/bash` presente).
4. Habilitación e inicio del servicio `vsftpd.service`.
5. Inicialización del directorio personal `/home/leo.dev@redes2.local` mediante `mkhomedir_helper leo.dev` tras detectar que el primer login FTP requería el directorio ya creado.
6. Validación de inicio de sesión, directorio raíz enjaulado (`/`), subida (`STOR`), listado (`NLST`) y borrado con `leo.dev`, así como validación de rechazo (`530 Login incorrect`) con `josh.user`.

### 4. Comandos utilizados y explicación de su propósito
- `sudo apt-get install -y vsftpd && sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak`: Instala el demonio FTP y respalda su configuración base.
- `sudo cp /tmp/vsftpd.clean.conf /etc/vsftpd.conf && sudo chmod 644 /etc/vsftpd.conf`: Aplica la configuración endurecida del servidor FTP (sin anónimos, con `chroot` y modo pasivo).
- `sudo systemctl enable --now vsftpd && sudo systemctl restart vsftpd`: Habilita y arranca el servicio `vsftpd`.
- `sudo mkhomedir_helper leo.dev`: Crea el directorio personal `/home/leo.dev@redes2.local` con permisos y propietario correctos (`leo.dev:domain users`) cuando el usuario aún no había iniciado sesión interactiva por SSH/consola.

### 5. Archivos de configuración modificados
- `/etc/vsftpd.conf` (idéntico a `configs/04-linux-servicios/vsftpd.conf`):
  - `listen=YES`, `listen_ipv6=NO`, `anonymous_enable=NO`, `local_enable=YES`, `write_enable=YES`, `local_umask=022`, `dirmessage_enable=YES`, `use_localtime=YES`, `xferlog_enable=YES`, `connect_from_port_20=YES`, `chroot_local_user=YES`, `allow_writeable_chroot=YES`, `pam_service_name=vsftpd`, `pasv_enable=YES`, `pasv_min_port=40000`, `pasv_max_port=40100`.

### 6. Capturas de pantalla
- [x] `Figura 5 — evidencias/04-linux-servicios/05-vsftpd-config.png`: Configuración de `/etc/vsftpd.conf` y estado de `vsftpd`.
- [x] `Figura 6 — evidencias/04-linux-servicios/06-vsftpd-prueba-win.png`: Conexión FTP desde `WIN-CLI01` autenticado con `leo.dev`, subida de archivo (`put`) y listado (`ls`).

### 7. Pruebas realizadas para comprobar el funcionamiento
- **Prueba positiva (`leo.dev` — `GRP_Desarrollo`):** Conexión al banner `220 (vsFTPd 3.0.5)`, autenticación exitosa vía PAM/SSSD, `PWD` enjaulado en `/`, subida exitosa de `test-ftp-check.txt`, listado confirmado (`['test-ftp-check.txt']`) y limpieza del archivo de prueba.
- **Prueba negativa (`josh.user` — `GRP_Administracion`):** Conexión rechazada por PAM/SSSD con `530 Login incorrect.`, confirmando que la política `realm permit` también protege el servicio FTP.
- **Prueba desde `WIN-CLI01`:** Conexión exitosa desde CMD en `WIN-CLI01` (`ftp srv-linux01.redes2.local`) autenticado como `leo.dev` (`230 Login successful.`), `pwd` → `257 "/"`, subida de `prueba-ftp.txt` (`41 bytes sent`, `226 Transfer complete.`) y listado `ls` mostrando `prueba-ftp.txt`; verificado en `SRV-LINUX01` dentro de `/home/leo.dev@redes2.local/` (`-rw-r--r-- 1 leo.dev domain users 41 Dec 1 00:18 prueba-ftp.txt`).

### 8. Problemas encontrados y soluciones aplicadas
- **Problema 2 — Error `500 OOPS: cannot change directory:/home/leo.dev@redes2.local` en el primer login FTP:** Aunque PAM/SSSD autenticó correctamente a `leo.dev`, `vsftpd` no invoca `pam_open_session` por defecto (donde se ejecuta `pam_mkhomedir`), por lo que el directorio personal aún no existía al no haber iniciado sesión previa por SSH.
  - **Solución:** Se ejecutó `sudo mkhomedir_helper leo.dev`, creando `/home/leo.dev@redes2.local` con propietario `leo.dev:domain users`; de inmediato el inicio de sesión y la carga de archivos por FTP funcionaron sin incidencias.
- **Problema 3 — Error `425 Failed to establish connection` al ejecutar `put` desde `ftp.exe` en `WIN-CLI01`:** El cliente nativo `ftp.exe` de Windows opera en modo activo (`PORT`), requiriendo que el servidor conecte de vuelta hacia un puerto de datos en el cliente, bloqueado inicialmente por Windows Defender Firewall.
  - **Solución:** Se autorizó el permiso de red de `ftp.exe` en Windows Defender Firewall con credenciales de administrador del dominio (`Administrator`), completándose la transferencia (`226 Transfer complete.`) y el listado (`226 Directory send OK.`) en el intento inmediato siguiente.

---

## Verificación Final de Puertos y Servicios

- **Reversión de DNS temporal:** Ejecutado `sudo resolvectl revert enp0s8`, `sudo resolvectl revert enp0s3` y `sudo netplan apply`; confirmado que `enp0s3` mantiene exclusivamente `DNS Servers: 192.168.50.10` y `DNS Domain: redes2.local`.
- **Puertos activos (`sudo ss -tulpn | grep -E ':(21|22|80|139|445)\b'`):**
  - `21/TCP` (`vsftpd`), `22/TCP` (`sshd`), `80/TCP` (`nginx`), `139/TCP` y `445/TCP` (`smbd`).
- **Estado de servicios (`systemctl is-active`):** `nginx`, `smbd`, `nmbd`, `winbind`, `vsftpd`, `sssd` y `ssh` → todos `active`.
- **Integridad de AD:** `id leo.dev`, `id rodri.dev` e `id joao.admin` resuelven correctamente sus UIDs/GIDs y grupos del dominio; `/etc/nsswitch.conf` conserva `sss` (`files systemd sss winbind`).
- [x] `Figura 7 — evidencias/04-linux-servicios/07-puertos-servicios.png`: Salida de `sudo ss -tulpn | grep -E ':(21|22|80|139|445)\b'` y `sudo systemctl status nginx smbd vsftpd sssd --no-pager`.

---

## Notas para Conclusión Individual (20% de la rúbrica)

- **Coexistencia de SSSD y Winbind sin conflictos:** Se comprobó en la práctica que en Ubuntu Server moderno unido a AD mediante `realmd --membership-software=samba`, es posible mantener `sssd` como motor principal de identidades y control de acceso (`realm permit` para SSH y PAM/FTP) mientras `winbind` valida las sesiones SMB/CIFS de Samba (`security = ads`, `ROLE_DOMAIN_MEMBER`), siempre que no se elimine `sss` de `/etc/nsswitch.conf`.
- **Diagnóstico de DNS en arquitecturas aisladas con doble adaptador:** Se resolvió el bloqueo de `apt` causado por el diseño sin salida DNS externa en `DC01` aplicando un enrutamiento DNS temporal por dominio con `systemd-resolved` (`resolvectl`) y revirtiéndolo al concluir, manteniendo intacta la capacidad de operación 100% offline en `intnet-redes2`.
- **Interacción entre `vsftpd`, `chroot` y `pam_mkhomedir`:** Se identificó y resolvió el error `500 OOPS: cannot change directory` en cuentas de Active Directory que acceden por primera vez vía FTP sin sesión SSH previa, inicializando su directorio personal mediante `mkhomedir_helper` y confirmando que las restricciones de grupo de SSSD (`GRP_Administracion` bloqueado) se heredan automáticamente en FTP.

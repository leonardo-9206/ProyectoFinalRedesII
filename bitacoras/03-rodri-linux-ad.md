# Bitácora Técnica — Módulo 03: Servidor Linux e Integración a Active Directory (`SRV-LINUX01`)

- **Responsable:** Rodrigo (`rodri.dev`)
- **Rol en el proyecto:** Instalación de Ubuntu Server (`SRV-LINUX01`), configuración de red estática/DNS/NTP e integración al dominio `redes2.local` con `realmd` + `sssd` + Kerberos + `realm permit`.
- **Fuente única de verdad:** `docsprivados/00-ARQUITECTURA-Y-ESTANDARES.md` y `docsprivados/03-LINUX-INTEGRACION-AD.md`.
- **Inicio de bitácora:** 2026-11-26 | **Finalización:** 2026-11-30

---

## Checklist de Avance — Módulo 03 (`SRV-LINUX01`)

- [x] **Paso 1:** Instalación base de Ubuntu Server 26.04.1 LTS, hostname `srv-linux01.redes2.local` y zona horaria `America/Mexico_City`.
- [x] **Paso 2:** Red estática (`192.168.50.30/24`), DNS (`192.168.50.10`) y `use-dns: false` en NAT con Netplan.
- [x] **Paso 3:** Sincronización NTP con `chrony` apuntando a `192.168.50.10`.
- [x] **Paso 4:** Instalación de `realmd`, `sssd`, `adcli`, `krb5-user` y dependencias.
- [x] **Paso 5:** `realm discover`, `realm join` en `OU=Equipos` y control de acceso `realm deny --all` + `realm permit -g GRP_TI GRP_Desarrollo`.
- [x] **Paso 6:** Configuración de `/etc/sssd/sssd.conf`, `pam-auth-update --enable mkhomedir` y `sudo` para `GRP_LinuxAdmins`.
- [x] **Paso 7:** Pruebas de `id`, `kinit`/`klist`, `su -` y SSH positivo (`rodri.dev`) / negativo (`josh.user`).
- [x] **Paso 8:** Snapshot `04-Linux-Unido-AD` en VirtualBox.

### Checklist de Capturas Obligatorias (`evidencias/03-linux-ad/`)
- [x] `01-hostname-netplan-ip.png`
- [x] `02-dns-ntp.png`
- [x] `03-realm-discover-join.png`
- [x] `04-sssd-conf.png`
- [x] `05-id-kerberos.png`
- [x] `06-login-ssh-ad.png`
- [x] `07-ad-computer-object.png`

---

## Procedimiento 1: Instalación de Ubuntu Server 26.04.1 LTS, Hostname, Zona Horaria y Red Estática (`Netplan`)

### 1. Nombre y propósito del procedimiento
**Despliegue de Ubuntu Server 26.04.1 LTS (`SRV-LINUX01`) y configuración de red estática/DNS hacia `DC01`.**
Contar con el servidor Linux base operando en la red interna `intnet-redes2` (`192.168.50.30/24`) con resolución DNS exclusiva hacia `192.168.50.10` (`redes2.local`) y zona horaria sincronizada (`America/Mexico_City`).

### 2. Requisitos previos
- VM `SRV-LINUX01` en VirtualBox (`2 GB` RAM, `2 vCPU`, `25 GB` VDI, Adaptador 1 `intnet-redes2`, Adaptador 2 `NAT` con regla `TCP 2222 → 22`).
- `DC01` encendido y operando como Controlador de Dominio (`192.168.50.10`).

### 3. Pasos realizados en orden cronológico
1. Instalación desatendida de Ubuntu Server 26.04.1 LTS (`ubuntu-26.04.1-live-server-amd64.iso`) con usuario local `ubuntuadmin`, seguida de la instalación de `openssh-server`.
2. Configuración de hostname FQDN `srv-linux01.redes2.local` y zona horaria `America/Mexico_City` (`CST -0600`).
3. Configuración de `/etc/netplan/00-installer-config.yaml` con IP estática `192.168.50.30/24` en `enp0s3`, DNS `192.168.50.10`, búsqueda `redes2.local`, y `use-dns: false` en `enp0s8` (`NAT`).
4. Aplicación de Netplan y verificación de conectividad ICMP y resolución DNS (`dig`).

### 4. Comandos utilizados y explicación de su propósito
- `sudo hostnamectl set-hostname srv-linux01.redes2.local`: Establece el nombre completo FQDN requerido para el registro en Active Directory.
- `sudo timedatectl set-timezone America/Mexico_City`: Sincroniza la zona horaria con `DC01` (UTC-06:00) para evitar rechazos de Kerberos.
- `sudo netplan apply`: Aplica la configuración de red estática en `enp0s3` y desactiva el DNS de NAT en `enp0s8`.
- `dig +short redes2.local` y `dig +short _ldap._tcp.redes2.local SRV`: Verifica que el dominio y los registros SRV de LDAP apunten a `192.168.50.10` / `dc01.redes2.local`.

### 5. Archivos de configuración modificados
- `/etc/hostname`: `srv-linux01.redes2.local`.
- `/etc/netplan/00-installer-config.yaml`: Configuración estática de `enp0s3` (`192.168.50.30/24`, DNS `192.168.50.10`) y `enp0s8` (`dhcp4: true`, `use-dns: false`).

### 6. Capturas de pantalla
- `Figura 1 — evidencias/03-linux-ad/01-hostname-netplan-ip.png`: Salida de `hostnamectl`, `ip -brief a` y `/etc/netplan/00-installer-config.yaml`.

### 7. Pruebas realizadas para comprobar el funcionamiento
- `ping -c 3 192.168.50.10`: 0% de pérdida de paquetes (`1.34 ms` promedio).
- `dig +short redes2.local` → `192.168.50.10`; `dig +short _ldap._tcp.redes2.local SRV` → `0 100 389 dc01.redes2.local.`.

### 8. Problemas encontrados y soluciones aplicadas
- **Problema — `openssh-server` no incluido en la plantilla desatendida de VirtualBox:** Al finalizar la instalación desatendida, `ssh.service` no existía.
  - **Solución:** Se instaló `openssh-server` desde la consola (`sudo apt-get update && sudo apt-get install -y openssh-server`) y se habilitó el acceso por llave pública en `~/.ssh/authorized_keys`.

---

## Procedimiento 2: Sincronización NTP (`chrony`) e Integración al Dominio (`realmd` + `sssd` + Kerberos)

### 1. Nombre y propósito del procedimiento
**Sincronización horaria con `DC01`, unión de `SRV-LINUX01` al dominio `redes2.local` y control de acceso por grupos de AD.**
Integrar el servidor Linux a Active Directory mediante `realmd`, `sssd` y Kerberos, ubicando la cuenta de equipo en `OU=Equipos,OU=Empresa,DC=redes2,DC=local` y restringiendo el acceso SSH/consola únicamente a `GRP_TI` y `GRP_Desarrollo`.

### 2. Requisitos previos
- Resolución DNS operativa hacia `192.168.50.10` y conectividad con `DC01`.

### 3. Pasos realizados en orden cronológico
1. Instalación de `chrony`, `realmd`, `sssd`, `sssd-tools`, `libnss-sss`, `libpam-sss`, `adcli`, `samba-common-bin`, `oddjob`, `oddjob-mkhomedir`, `packagekit` y `krb5-user` (`REDES2.LOCAL`).
2. Configuración de `server 192.168.50.10 iburst` en `/etc/chrony/chrony.conf` y ejecución de `chronyc makestep`.
3. Descubrimiento del dominio (`realm discover redes2.local`) y unión al dominio en `OU=Equipos,OU=Empresa,DC=redes2,DC=local` (`--membership-software=samba` / `net ads join`).
4. Restricción de acceso por grupos: `realm deny --all` y `realm permit -g GRP_TI GRP_Desarrollo`.
5. Habilitación de creación automática de directorios personales (`pam-auth-update --enable mkhomedir`), configuración de `/etc/sssd/sssd.conf` (`use_fully_qualified_names = False`, `fallback_homedir = /home/%u@%d`) y privilegios `sudo` para `GRP_LinuxAdmins` en `/etc/sudoers.d/ad-linux-admins`.
6. Limpieza de registros DNS NAT (`10.0.3.15`) e IPv6 en `DC01` y registro DNS directo/inverso de `srv-linux01.redes2.local` → `192.168.50.30`.
7. Toma del snapshot obligatorio `04-Linux-Unido-AD` en VirtualBox.

### 4. Comandos utilizados y explicación de su propósito
- `sudo DEBIAN_FRONTEND=noninteractive apt-get install -y chrony realmd sssd ... krb5-user`: Instala los servicios de sincronización NTP, Kerberos, NSS/PAM y unión a AD.
- `sudo realm join -v --membership-software=samba -U Administrator redes2.local --computer-ou="OU=Equipos,OU=Empresa,DC=redes2,DC=local"`: Une el equipo al dominio creando su cuenta en `OU=Equipos` y generando `/etc/krb5.keytab`.
- `sudo realm deny --all` y `sudo realm permit -g GRP_TI GRP_Desarrollo`: Bloquea todos los usuarios de AD por defecto y autoriza únicamente a los miembros de `GRP_TI` y `GRP_Desarrollo`.
- `sudo pam-auth-update --enable mkhomedir`: Crea automáticamente `/home/<usuario>@redes2.local` en el primer inicio de sesión.
- `echo "%GRP_LinuxAdmins ALL=(ALL) ALL" | sudo tee /etc/sudoers.d/ad-linux-admins`: Otorga permisos `sudo` a los administradores Linux del dominio (`joao.admin`).

### 5. Archivos de configuración modificados
- `/etc/chrony/chrony.conf` (agregado `server 192.168.50.10 iburst`).
- `/etc/krb5.conf` (agregado `rdns = false`, `dns_lookup_realm = false`, `dns_lookup_kdc = true`).
- `/etc/sssd/sssd.conf` (permisos `600`, `use_fully_qualified_names = False`, `access_provider = simple`, `simple_allow_groups = GRP_TI, GRP_Desarrollo`).
- `/etc/sudoers.d/ad-linux-admins` (permisos `440`).
- `/etc/ssh/sshd_config.d/99-ad-password.conf` (`PasswordAuthentication yes`).

### 6. Capturas de pantalla
- `Figura 2 — evidencias/03-linux-ad/02-dns-ntp.png`: Salida de `dig`, `timedatectl` y `chronyc sources`.
- `Figura 3 — evidencias/03-linux-ad/03-realm-discover-join.png`: Salida de `realm discover` y `realm list`.
- `Figura 4 — evidencias/03-linux-ad/04-sssd-conf.png`: Contenido de `/etc/sssd/sssd.conf` y estado `active (running)` de `sssd`.
- `Figura 5 — evidencias/03-linux-ad/05-id-kerberos.png`: Resolución de `id` (`rodri.dev`, `leo.dev`, `joao.admin`) y ticket Kerberos (`klist`).
- `Figura 6 — evidencias/03-linux-ad/06-login-ssh-ad.png`: Prueba SSH positiva (`rodri.dev` autorizado) y negativa (`josh.user` denegado).
- `Figura 7 — evidencias/03-linux-ad/07-ad-computer-object.png`: Objeto `SRV-LINUX01` en `OU=Equipos,OU=Empresa,DC=redes2,DC=local` y registro DNS en `DC01`.

### 7. Pruebas realizadas para comprobar el funcionamiento
- `id rodri.dev`, `id leo.dev`, `id joao.admin` y `getent passwd rodri.dev`: Resolvieron correctamente UIDs/GIDs mapeados por SSSD y grupos (`grp_desarrollo`, `grp_ti`, `grp_linuxadmins`).
- `kinit rodri.dev@REDES2.LOCAL` + `klist`: Ticket TGT emitido por `REDES2.LOCAL`.
- `su - rodri.dev` y `ssh rodri.dev@srv-linux01.redes2.local`: Acceso exitoso (`exit=0`) con creación automática de `/home/rodri.dev@redes2.local`.
- `ssh josh.user@srv-linux01.redes2.local`: Acceso rechazado (`exit=255`, `Connection closed`), comprobando la restricción por grupo `realm permit`.

### 8. Problemas encontrados y soluciones aplicadas
- **Problema 1 — Error `Message stream modified` en `adcli join` contra Windows Server 2025:** `adcli` creó el objeto `SRV-LINUX01` en AD pero falló al establecer la contraseña de equipo vía Kerberos (`KRB5KRB_AP_ERR_MODIFIED`).
  - **Solución:** Se realizó la unión con `realm join --membership-software=samba` (`net ads join`), completando la autenticación y generación de `/etc/krb5.keytab` (`KVNO 4`).
- **Problema 2 — `SSSD is offline` al consultar `id rodri.dev`:** Al intentar conectar por LDAP (`dc01.redes2.local:389`), SSSD recibía la IP NAT `10.0.3.15` registrada en el DNS de `DC01` antes que `192.168.50.10`.
  - **Solución:** Se eliminaron los registros DNS `10.0.3.15` y `AAAA` de la zona `redes2.local` en `DC01`, se reinició `sssd` limpiando `/var/lib/sss/db/*` y la resolución de usuarios AD funcionó de inmediato.

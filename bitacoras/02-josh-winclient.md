# Bitácora Técnica — Módulo 02: Cliente Windows y Servicios (`WIN-CLI01`)

- **Integrante responsable:** Joshua (Josh)
- **Equipo:** `WIN-CLI01` (`win-cli01.redes2.local` — `192.168.50.20/24`)
- **Sistema operativo:** Microsoft Windows 10 Pro (x64, build 19045)
- **Dominio Active Directory:** `redes2.local` (`REDES2`)
- **DNS primario:** `192.168.50.10` (`DC01`)
- **Fecha de implementación:** 30/11/2026

> **Nota de entorno:** La VM `WIN-CLI01` vive en la **Laptop Maestra de Rodri (`RODONPC`)**, creada previamente por Rodri con doble adaptador (Adaptador 1: Red interna `intnet-redes2`, Adaptador 2: NAT) y la ISO `Windows.iso` montada. Josh trabajó en ella de forma remota mediante **AnyDesk**. `DC01` (Joao) se encontraba listo con el Snapshot `02-AD-Listo` desde el 27/11/2026.

> Esta bitácora sigue los **8 requisitos obligatorios** de la sección 4.1 de `info.txt` para redactar directamente el Informe Técnico Académico en PDF (APA 7). Las figuras están en `evidencias/02-win-client/`.

---

## Estado General del Módulo

- [x] Verificación de la VM `WIN-CLI01` en VirtualBox (Adaptador 1: `intnet-redes2`, Adaptador 2: NAT).
- [x] Instalación de Windows 10 Pro con cuenta local `localadmin`.
- [x] Zona horaria, IP estática `192.168.50.20` y DNS `192.168.50.10`.
- [x] Verificación de conectividad y resolución DNS hacia `DC01`.
- [x] Snapshot `01-OS-Base`.
- [x] Cambio de nombre a `WIN-CLI01` y unión al dominio `redes2.local`.
- [x] Inicio de sesión con `josh.user@redes2.local`.
- [x] `WIN-CLI01` movido a `OU=Equipos`.
- [x] Servicio 1 — GPO `GPO_Restriccion_Admin` configurada y probada.
- [x] Servicio 2 — Escritorio Remoto controlado por `GRP_TI` configurado y probado.
- [x] Snapshot `03-WinClient-Unido`.

---

## Procedimiento 1: Instalación de Windows 10 Pro y configuración de red

### 1. Nombre y propósito del procedimiento
**Instalación del sistema operativo cliente y configuración de red estática en `WIN-CLI01`.**
Preparar un equipo cliente con una edición de Windows compatible con dominios de Active Directory (Pro), con direccionamiento IP estático en la red interna del dominio y `DC01` como servidor DNS, requisito indispensable para localizar el controlador de dominio.

### 2. Requisitos previos
- Oracle VM VirtualBox en la Laptop Maestra (`RODONPC`), con acceso remoto vía AnyDesk.
- VM `WIN-CLI01`: 4096 MB de RAM, 2 vCPU, disco `WIN-CLI01.vdi` de 40 GB, ISO `Windows.iso` (4.56 GB).
- Adaptador 1 en Red interna `intnet-redes2` (Intel PRO/1000 MT, modo promiscuo *Deny*) y Adaptador 2 en NAT.
- `DC01` encendido en `192.168.50.10` (Snapshot `02-AD-Listo`).

### 3. Pasos realizados en orden cronológico
1. Conexión remota a la Laptop Maestra mediante AnyDesk y arranque de `DC01`, que se encontraba en estado `Aborted` por un apagado no controlado del anfitrión.
2. Verificación de la configuración de la VM `WIN-CLI01` (red, almacenamiento y recursos) sin realizar cambios.
3. Primer arranque con firmware EFI: la VM quedó en pantalla negra. Se cambió el firmware a BIOS (*Enable EFI* desactivado, TPM: *None*) y el instalador arrancó correctamente.
4. Desde la consola del instalador (`Shift + F10`) se crearon las claves `LabConfig` para omitir los requisitos de hardware de Windows 11, previendo que la ISO fuera de Windows 11.
5. En el selector de ediciones se identificó que la ISO es de **Windows 10** multiedición; se eligió **Windows 10 Pro** (se descartaron las ediciones Home por no permitir unión a dominio).
6. Instalación personalizada sobre el disco de 40 GB sin asignar.
7. Configuración inicial (OOBE): región México, teclado latinoamericano, cuenta local `localadmin` sin cuenta de Microsoft y opciones de privacidad deshabilitadas.
8. Identificación de adaptadores por MAC: `Ethernet` (`08-00-27-20-D7-DB`) = `intnet-redes2`; `Ethernet 2` (`08-00-27-F2-34-BD`) = NAT. Verificación de la zona horaria `(UTC-06:00) Guadalajara, Mexico City, Monterrey`.
9. Asignación de IP estática `192.168.50.20/24` (sin puerta de enlace) y DNS `192.168.50.10` en `Ethernet`.
10. Priorización de la interfaz del dominio (métrica 10) y configuración del DNS de `Ethernet 2` hacia `192.168.50.10`, eliminando el DNS externo `192.168.1.254` heredado por DHCP del anfitrión.
11. Pruebas de conectividad y DNS hacia `DC01`.
12. Apagado de la VM y creación del Snapshot `01-OS-Base` (con la VM apagada, por antecedente de congelamiento con snapshots en caliente en este anfitrión).

### 4. Comandos utilizados y explicación de su propósito
- `reg add HKLM\SYSTEM\Setup\LabConfig /v BypassTPMCheck /t REG_DWORD /d 1 /f`: Omite la comprobación de TPM 2.0 del instalador de Windows 11.
- `reg add HKLM\SYSTEM\Setup\LabConfig /v BypassSecureBootCheck /t REG_DWORD /d 1 /f`: Omite la comprobación de Arranque Seguro.
- `reg add HKLM\SYSTEM\Setup\LabConfig /v BypassRAMCheck /t REG_DWORD /d 1 /f`: Omite la comprobación de memoria mínima. *(Las tres claves resultaron innecesarias al tratarse de Windows 10, sin afectar la instalación.)*
- `Get-NetAdapter`: Lista los adaptadores con su nombre, estado y MAC para identificar cuál pertenece a la red interna.
- `Get-TimeZone`: Verifica la zona horaria (Kerberos exige un desfase máximo de 5 minutos con `DC01`).
- `New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 192.168.50.20 -PrefixLength 24`: Asigna la IPv4 estática de `WIN-CLI01` (máscara `255.255.255.0`, sin puerta de enlace).
- `Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 192.168.50.10`: Configura a `DC01` como servidor DNS.
- `Set-NetIPInterface -InterfaceAlias Ethernet -InterfaceMetric 10`: Prioriza la interfaz del dominio frente a la NAT para que las consultas de `redes2.local` no se envíen al DNS externo.
- `Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ServerAddresses 192.168.50.10`: Sustituye el DNS asignado por DHCP en la NAT por el DNS del dominio.
- `ping 192.168.50.10`: Comprueba la conectividad ICMP con `DC01`.
- `nslookup redes2.local 192.168.50.10` / `nslookup redes2.local`: Comprueba la resolución del dominio contra `DC01`, explícitamente y con el DNS configurado.
- `ipconfig /all`: Muestra la configuración IP completa de ambos adaptadores.

### 5. Archivos de configuración modificados
- Configuración de la VM en VirtualBox: firmware cambiado de EFI a BIOS y TPM a *None*.
- Registro de Windows durante la instalación: `HKLM\SYSTEM\Setup\LabConfig`.
- Configuración TCP/IP de los adaptadores `Ethernet` y `Ethernet 2`.

### 6. Capturas de pantalla
- `Figura X — evidencias/02-win-client/01-red-dns-wincli.png`: `ipconfig /all` (adaptador `Ethernet` con `192.168.50.20`, máscara `255.255.255.0`, DHCP deshabilitado, DNS `192.168.50.10`; adaptador NAT `10.0.3.15`) y `nslookup redes2.local` resolviendo a `192.168.50.10` mediante `DC01.redes2.local`.

### 7. Pruebas realizadas para comprobar el funcionamiento
- `ping 192.168.50.10` → 4 respuestas, 0% de pérdida, tiempo < 1 ms, TTL 128.
- `nslookup redes2.local` → servidor `DC01.redes2.local` (`192.168.50.10`), `redes2.local` → `192.168.50.10`. Los mensajes *"DNS request timed out"* corresponden a consultas IPv6 (AAAA) sin respuesta y no afectan la resolución IPv4.

### 8. Problemas encontrados y soluciones aplicadas
- **Pantalla negra en el arranque con firmware EFI:** la VM no cargaba el instalador (comportamiento ya observado en `DC01` sobre el mismo anfitrión).
  - **Solución:** deshabilitar EFI y establecer TPM en *None*, arrancando con firmware BIOS.
- **Posibles requisitos de Windows 11 (TPM / Secure Boot) sin EFI:**
  - **Solución:** claves `LabConfig` desde `Shift + F10`; finalmente la ISO resultó ser Windows 10, que no tiene esos requisitos.
- **Errores de sintaxis en PowerShell (`ParameterBindingException`, `CommandNotFoundException`):** al escribir a mano, sin portapapeles compartido entre el anfitrión remoto y la VM, se escribió `-PrefixLenght`, un guion separado del parámetro y `Set-DnsClientServerAdrdress`.
  - **Solución:** corregir la ortografía con ayuda del autocompletado de PowerShell (tecla `Tab`).

---

## Procedimiento 2: Unión de `WIN-CLI01` al dominio `redes2.local` e inicio de sesión con usuario de AD

### 1. Nombre y propósito del procedimiento
**Integración del equipo cliente al dominio de Active Directory y validación de la autenticación centralizada.**
Registrar `WIN-CLI01` como equipo miembro de `redes2.local` para que los usuarios del dominio inicien sesión con sus credenciales de Active Directory y el equipo reciba directivas de grupo.

### 2. Requisitos previos
- Procedimiento 1 completado (IP `192.168.50.20`, DNS `192.168.50.10`, resolución de `redes2.local` comprobada).
- Credenciales de un administrador del dominio (`REDES2\Administrator`).
- Usuario de dominio `josh.user` creado por Joao en `OU=Administracion`.

### 3. Pasos realizados en orden cronológico
1. Desde `sysdm.cpl` → *Change...* se renombró el equipo a `WIN-CLI01` (permaneciendo en `WORKGROUP`) y se reinició.
2. Desde `sysdm.cpl` → *Change...* se seleccionó *Member of: Domain* `redes2.local` y se ingresaron las credenciales `REDES2\Administrator`. Windows mostró *"Welcome to the redes2.local domain."* y se reinició el equipo.
3. Inicio de sesión en `WIN-CLI01` con la cuenta de dominio `REDES2\josh.user` y verificación de identidad desde PowerShell.
4. En `DC01`, con `dsa.msc`, se movió el objeto `WIN-CLI01` del contenedor `Computers` a `OU=Equipos,OU=Empresa,DC=redes2,DC=local`.

### 4. Comandos utilizados y explicación de su propósito
- `sysdm.cpl`: Abre Propiedades del sistema para cambiar el nombre del equipo y su pertenencia al dominio.
- `whoami`: Muestra el usuario de la sesión actual.
- `whoami /fqdn`: Muestra el nombre distinguido del usuario en Active Directory.
- `systeminfo`: Muestra la información del sistema, incluyendo el dominio y el servidor de inicio de sesión.
- `dsa.msc` (en `DC01`): Abre *Active Directory Users and Computers* para administrar los objetos del directorio.

### 5. Archivos de configuración modificados
- Pertenencia del equipo: de `WORKGROUP` a dominio `redes2.local`; se creó la cuenta de equipo `WIN-CLI01` en Active Directory.
- Ubicación del objeto de equipo en AD: `OU=Equipos,OU=Empresa,DC=redes2,DC=local`.

### 6. Capturas de pantalla
- `Figura X — evidencias/02-win-client/02-union-dominio.png`: Mensaje *"Welcome to the redes2.local domain."*
- `Figura X — evidencias/02-win-client/03-login-ad-whoami.png`: Sesión de `josh.user` con `whoami`, `whoami /fqdn` y `systeminfo`.
- `Figura X (anexo) — evidencias/02-win-client/03b-wincli-ou-equipos.png`: `WIN-CLI01` dentro de `OU=Equipos` en `dsa.msc`.

### 7. Pruebas realizadas para comprobar el funcionamiento
- `whoami` → `redes2\josh.user`.
- `whoami /fqdn` → `CN=Joshua Cliente,OU=Administracion,OU=Empresa,DC=redes2,DC=local`.
- `systeminfo` → Host Name `WIN-CLI01`, Microsoft Windows 10 Pro, OS Configuration `Member Workstation`, Domain `redes2.local`, Logon Server `\\DC01`.

### 8. Problemas encontrados y soluciones aplicadas
- **Error "The format of the specified domain name is invalid":** se produjo al cambiar el nombre del equipo y unirlo al dominio en la misma operación.
  - **Solución:** separar en dos pasos: primero renombrar y reiniciar, después unir al dominio.
- **Error "The user name or password is incorrect":** se escribió `Administrador\redes2.local` (cuenta en español y orden dominio/usuario invertido). El mensaje confirmó que el equipo sí localizó al controlador de dominio.
  - **Solución:** usar el formato correcto `REDES2\Administrator` o `Administrator@redes2.local` (la cuenta integrada de Windows Server en inglés es `Administrator`).
- **Caracteres especiales (`@`, `|`) difíciles de escribir** a través de AnyDesk y la VM con distinta distribución de teclado.
  - **Solución:** usar formatos alternativos de usuario (`REDES2\usuario` o solo el nombre de usuario con *Sign in to: REDES2*).

---

## Procedimiento 3: Servicio 1 — Directiva de Grupo (GPO) `GPO_Restriccion_Admin`

### 1. Nombre y propósito del procedimiento
**Creación, vinculación y prueba de una Directiva de Grupo que restringe el acceso al Panel de Control y a Configuración.**
**Justificación:** las GPO permiten administrar y restringir de forma centralizada la configuración y la seguridad de los equipos y usuarios del dominio, sin configurar máquina por máquina. En este caso se impide que los usuarios estándar del departamento de Administración modifiquen la configuración del sistema.

### 2. Requisitos previos
- `WIN-CLI01` unido al dominio (Procedimiento 2).
- Usuario `josh.user` ubicado en `OU=Administracion` y miembro de `GRP_Administracion`.
- Acceso a `DC01` como `REDES2\Administrator`.

### 3. Pasos realizados en orden cronológico
1. En `DC01` se abrió *Group Policy Management* (`gpmc.msc`) y se navegó a `redes2.local → Empresa → Administracion`.
2. Clic derecho en `Administracion` → *Create a GPO in this domain, and Link it here...* → nombre `GPO_Restriccion_Admin`.
3. Edición de la GPO: *User Configuration → Policies → Administrative Templates → Control Panel → Prohibit access to Control Panel and PC settings* → `Enabled`.
4. Verificación en la pestaña *Scope* de que la GPO quedó vinculada a `Administracion`.
5. En `WIN-CLI01`, con la sesión de `josh.user`, se forzó la actualización de directivas, se consultó el conjunto resultante y se intentó abrir el Panel de Control.

### 4. Comandos utilizados y explicación de su propósito
- `gpmc.msc` (en `DC01`): Abre la consola para crear, editar y vincular GPOs.
- `gpupdate /force`: Fuerza la descarga y aplicación inmediata de las directivas de equipo y usuario desde `DC01`.
- `gpresult /r`: Muestra el Conjunto Resultante de Directivas (RSoP) del usuario y del equipo.
- `control` (Win + R): Intenta abrir el Panel de Control para comprobar la restricción.

### 5. Archivos de configuración modificados
- Nuevo objeto de directiva `GPO_Restriccion_Admin` en `DC01` (almacenado en Active Directory y en `SYSVOL`), vinculado a `OU=Administracion,OU=Empresa,DC=redes2,DC=local`.
- Directiva habilitada: *Prohibit access to Control Panel and PC settings* (Configuración de usuario).

### 6. Capturas de pantalla
- `Figura X — evidencias/02-win-client/04a-gpo-configuracion.png`: Directiva *Prohibit access to Control Panel and PC settings* en estado `Enabled`.
- `Figura X — evidencias/02-win-client/04b-gpo-vinculo-administracion.png`: `GPO_Restriccion_Admin` vinculada a `Administracion` (Link Enabled: Yes, Enforced: No; Security Filtering: *Authenticated Users*).
- `Figura X — evidencias/02-win-client/05a-gpo-gpresult.png`: `gpresult /r` mostrando `GPO_Restriccion_Admin` aplicada.
- `Figura X — evidencias/02-win-client/05b-gpo-bloqueo-panel.png`: Mensaje de restricción al abrir el Panel de Control.

### 7. Pruebas realizadas para comprobar el funcionamiento
- `gpresult /r` (usuario `REDES2\josh.user` en `WIN-CLI01`) → *Group Policy was applied from: DC01.redes2.local*; *Applied Group Policy Objects:* `GPO_Restriccion_Admin`; el usuario pertenece a `GRP_Administracion`.
- `control` → mensaje *"This operation has been cancelled due to restrictions in effect on this computer. Please contact your system administrator."*

### 8. Problemas encontrados y soluciones aplicadas
- No se presentaron errores en este procedimiento; la directiva se aplicó tras `gpupdate /force` sin necesidad de cerrar sesión.

---

## Procedimiento 4: Servicio 2 — Escritorio Remoto (RDP) controlado por el grupo `GRP_TI`

### 1. Nombre y propósito del procedimiento
**Habilitación de Escritorio Remoto en `WIN-CLI01` con acceso restringido a un grupo de seguridad de Active Directory.**
**Justificación:** permite al personal de soporte técnico (`GRP_TI`) administrar de forma remota las estaciones de trabajo del dominio, usando autenticación centralizada de Active Directory y controlando el acceso por pertenencia a grupo.

### 2. Requisitos previos
- `WIN-CLI01` unido al dominio.
- Grupo `GRP_TI` con el usuario `antonio.ti` como miembro.
- Sesión en `WIN-CLI01` con una cuenta administradora (`REDES2\Administrator`).

### 3. Pasos realizados en orden cronológico
1. Cierre de la sesión de `josh.user` e inicio de sesión en `WIN-CLI01` como `REDES2\Administrator`.
2. `sysdm.cpl` → pestaña *Remote* → *Allow remote connections to this computer* con autenticación a nivel de red (NLA).
3. *Select Users...* → *Add...* → `GRP_TI` → *Check Names* → se autorizó `REDES2\GRP_TI`.
4. Habilitación de las reglas de firewall de Escritorio Remoto desde PowerShell como administrador.
5. Cierre de la sesión local en `WIN-CLI01` (Windows 10 Pro admite una sola sesión interactiva).
6. Desde `DC01`, conexión con `mstsc` a `win-cli01.redes2.local` especificando el usuario `REDES2\antonio.ti`, y verificación de identidad dentro de la sesión remota.

### 4. Comandos utilizados y explicación de su propósito
- `sysdm.cpl`: Propiedades del sistema, pestaña *Remote*, para habilitar RDP y definir los usuarios autorizados.
- `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`: Habilita en el Firewall de Windows las reglas del grupo *Remote Desktop* (puerto 3389) para conexiones entrantes.
- `mstsc` (en `DC01`): Cliente de Conexión a Escritorio remoto.
- `whoami` / `hostname` (dentro de la sesión RDP): Confirman el usuario autenticado y el equipo remoto.

### 5. Archivos de configuración modificados
- Configuración de Escritorio Remoto de `WIN-CLI01`: conexiones permitidas con NLA.
- Grupo local *Remote Desktop Users* de `WIN-CLI01`: se agregó `REDES2\GRP_TI`.
- Reglas de Firewall de Windows del grupo *Remote Desktop*: habilitadas.

### 6. Capturas de pantalla
- `Figura X — evidencias/02-win-client/06a-rdp-habilitado.png`: Pestaña *Remote* con RDP y NLA habilitados.
- `Figura X — evidencias/02-win-client/06b-rdp-grp-ti.png`: *Remote Desktop Users* con `REDES2\GRP_TI`.
- `Figura X (anexo) — evidencias/02-win-client/06c-rdp-firewall.png`: `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"` ejecutado sin errores.
- `Figura X — evidencias/02-win-client/07-rdp-prueba.png`: Sesión RDP desde `DC01` hacia `win-cli01.redes2.local` con `whoami` y `hostname`.

### 7. Pruebas realizadas para comprobar el funcionamiento
- Conexión RDP desde `DC01` a `win-cli01.redes2.local` con `REDES2\antonio.ti` → sesión establecida.
- Dentro de la sesión: `whoami` → `redes2\antonio.ti`; `hostname` → `WIN-CLI01`.

### 8. Problemas encontrados y soluciones aplicadas
- **La primera conexión RDP se inició como `REDES2\Administrator`:** `mstsc` reutilizó las credenciales de la sesión activa en `DC01`, por lo que la prueba no demostraba el acceso por pertenencia a `GRP_TI` (el administrador del dominio siempre tiene acceso).
  - **Solución:** cerrar la sesión remota y, en *Show Options* de `mstsc`, especificar el usuario `REDES2\antonio.ti`; la prueba se repitió con éxito.

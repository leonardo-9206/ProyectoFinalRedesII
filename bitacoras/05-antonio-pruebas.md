# Bitácora Técnica — Módulo 05: Arquitectura de Red, Pruebas End-to-End y Documentación (PDF APA 7)

- **Integrante responsable:** Carlos Antonio (Antonio)
- **Usuario de laboratorio:** `antonio.ti` (`antonio.ti@redes2.local` — `OU=TI`, grupo `GRP_TI`)
- **Rol:** Coordinador de Arquitectura de Red, Pruebas End-to-End, Informe Técnico Académico (APA 7) y Demostración en Vivo
- **Fecha de ejecución de pruebas offline:** 2026-12-04 / 2026-12-05

> Esta bitácora sigue los lineamientos de `docsprivados/05-RED-PRUEBAS-Y-DOCUMENTO.md` y los **8 requisitos obligatorios** de la sección 4.1 de `info.txt`.

---

## Estado General del Módulo

### Fase A — Preparación Documental y Diseño
- [x] **Bitácora inicializada:** `bitacoras/05-antonio-pruebas.md` creada con matriz de pruebas y checklist de rúbrica.
- [x] **Borrador Fase A (Apartados 1–7 + Referencias APA 7):** Redactado en `bitacoras/05-antonio-informe-fase-a-apa7.md` y `Informe_Tecnico_Redes2_FaseA.docx`.
- [x] **Diagrama de arquitectura de red:** Generado en `evidencias/05-pruebas/diagrama-red-redes2.drawio` y `evidencias/05-pruebas/diagrama-red-redes2.png`.

### Fase B — Pruebas End-to-End 100% Offline (Completada)
- [x] Desconectar **Adaptador 2 (NAT)** (`Virtual Cable Connected` desmarcado) en `DC01`, `WIN-CLI01` y `SRV-LINUX01`.
- [x] Ejecutar y capturar las 10 pruebas de la matriz en `evidencias/05-pruebas/`.
- [x] Tomar el Snapshot final **`05-DEMO-FINAL`** en las 3 VMs apagadas (`evidencias/05-pruebas/11-snapshots-demo-final.png`).

### Fase C — Cierre del Informe PDF y Demo en Vivo
- [ ] Actualizar versiones reales de SO en el Word final (`Windows Server 2025 Standard`, `Windows 10 Pro`, `Ubuntu Server 26.04.1 LTS`) e integrar bitácoras `01` a `05` con todas sus capturas.
- [ ] Recopilar las **5 Conclusiones Individuales (20%)** y redactar las **Conclusiones Grupales (10%)**.
- [ ] Completar Portada, Índice automático, Anexos y exportar PDF final APA 7.

---

## 1. Matriz de Pruebas End-to-End (100% Offline sobre `intnet-redes2`)

| # | Prueba | Desde → Hacia | Comando / Acción | Resultado Obtenido | Captura (`evidencias/05-pruebas/`) | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| 1 | Conectividad ICMP | `WIN-CLI01` → `DC01` / `SRV-LINUX01` | `ping 192.168.50.10` y `ping 192.168.50.30` | 4/4 paquetes recibidos, `0% loss`, `<1 ms` | `01-icmp-conectividad.png` | [x] |
| 2 | DNS Directo | `WIN-CLI01` → `DC01` | `nslookup dc01.redes2.local`, `nslookup srv-linux01.redes2.local` | Resuelve `.10` y `.30` vía `DC01.redes2.local` | `02-dns-directo-inverso.png` | [x] |
| 3 | DNS Inverso | `WIN-CLI01` → `DC01` | `nslookup 192.168.50.10` y `nslookup 192.168.50.30` | Resuelve `DC01.redes2.local` y `srv-linux01.redes2.local` | `02-dns-directo-inverso.png` | [x] |
| 4 | Login AD en Windows | `WIN-CLI01` | Inicio de sesión con `josh.user` + `whoami` | `redes2\josh.user` | `01-icmp-conectividad.png` | [x] |
| 5 | Servicio Win 1 (GPO) | `WIN-CLI01` (`josh.user`) | `gpresult /r` + abrir *Settings* | Aplicada `GPO_Restriccion_Admin`; acceso bloqueado (*Restrictions*) | `05-win-gpo-restriccion.png` | [x] |
| 6 | Servicio Win 2 (RDP) | `DC01` → `WIN-CLI01` | `mstsc` a `win-cli01.redes2.local` con `REDES2\antonio.ti` | Sesión remota activa; `whoami` → `redes2\antonio.ti` | `06-win-rdp-antonio.png` | [x] |
| 7 | Login AD en Linux | `WIN-CLI01` → `SRV-LINUX01` | `ssh -l rodri.dev srv-linux01.redes2.local` + `id` | Acceso exitoso; `uid` AD y grupo `grp_desarrollo` | `07-linux-ssh-ad.png` | [x] |
| 8 | Servicio Linux 1 (Web) | `WIN-CLI01` → `SRV-LINUX01` | Edge en `http://srv-linux01.redes2.local` | Portal institucional Nginx operativo | `08-linux-nginx-web.png` | [x] |
| 9 | Servicio Linux 2 (Samba) | `WIN-CLI01` → `SRV-LINUX01` | `net use Z: \\srv-linux01.redes2.local\compartido Redes2026! /user:REDES2\leo.dev` | Recurso compartido montado en `Z:` con archivo `prueba-windows.txt` | `09-linux-samba-compartido.png` | [x] |
| 10 | Servicio Linux 3 (FTP) | `WIN-CLI01` → `SRV-LINUX01` | `ftp srv-linux01.redes2.local` (`leo.dev`) + `put prueba.txt` + `ls` | `230 Login successful.`, `226 Transfer complete.` | `10-linux-vsftpd-ftp.png` | [x] |

---

## 2. Procedimiento de Validación End-to-End Offline (8 Puntos Rúbrica)

1. **Nombre y propósito del procedimiento:**
   Validación integral de conectividad, resolución DNS, autenticación centralizada y operación de los cinco servicios de red en la infraestructura `redes2.local` operando 100% offline sobre la red interna `intnet-redes2`.
2. **Requisitos previos:**
   - Módulos 01 (`DC01`), 02 (`WIN-CLI01`), 03 y 04 (`SRV-LINUX01`) completados en la Laptop Maestra (`RODONPC`).
   - Adaptador 2 (`NAT`) desconectado (`Virtual Cable Connected` desmarcado) en las tres máquinas virtuales.
3. **Pasos realizados en orden cronológico:**
   1. Desconexión del cable virtual del Adaptador 2 (`NAT`) en `DC01`, `WIN-CLI01` y `SRV-LINUX01` en VirtualBox.
   2. Encendido secuencial de `DC01`, `WIN-CLI01` y `SRV-LINUX01`.
   3. Inicio de sesión en `WIN-CLI01` con `REDES2\josh.user` y ejecución de pruebas ICMP (`ping`), DNS directo/inverso (`nslookup`), GPO (`gpresult /r` + bloqueo de Configuración), Nginx (`srv-linux01.redes2.local`), SSH (`rodri.dev`) y FTP (`vsftpd` con `leo.dev`).
   4. Reinicio de `winbind`, `smbd` y `nmbd` en `SRV-LINUX01` y montaje de Samba (`\\srv-linux01.redes2.local\compartido`) con `REDES2\leo.dev`.
   5. Cierre de sesión en `WIN-CLI01` (`logoff`) y conexión RDP desde `DC01` hacia `win-cli01.redes2.local` con `REDES2\antonio.ti`.
   6. Apagado de las tres VMs y creación del snapshot final **`05-DEMO-FINAL`** en `DC01`, `WIN-CLI01` y `SRV-LINUX01`.
4. **Comandos utilizados y explicación de su propósito:**
   - `whoami`: Verifica la identidad de Active Directory activa en la sesión (`redes2\josh.user` y `redes2\antonio.ti`).
   - `ping 192.168.50.10` / `ping 192.168.50.30`: Comprueba conectividad ICMP sin pérdida de paquetes en `intnet-redes2`.
   - `nslookup`: Valida resolución DNS directa e inversa contra `DC01` (`192.168.50.10`).
   - `gpresult /r`: Confirma la aplicación de `GPO_Restriccion_Admin` sobre `OU=Administracion`.
   - `ssh -l rodri.dev srv-linux01.redes2.local` + `id`: Comprueba autenticación centralizada en Linux y pertenencia a `grp_desarrollo`.
   - `ftp srv-linux01.redes2.local`: Valida transferencia de archivos (`put`, `ls`) autenticada con `leo.dev` vía PAM/SSSD.
   - `net use Z: \\srv-linux01.redes2.local\compartido Redes2026! /user:REDES2\leo.dev`: Monta el recurso compartido Samba autenticando con dominio `REDES2`.
   - `mstsc`: Inicia sesión de Escritorio Remoto desde `DC01` hacia `WIN-CLI01` con `REDES2\antonio.ti`.
5. **Archivos de configuración modificados:**
   - Configuración de VirtualBox de `DC01` y `WIN-CLI01`: `Base Memory` ajustada a `2560 MB` y `Virtual Cable Connected` desmarcado en Adaptador 2 (`NAT`) en las 3 VMs.
6. **Capturas de pantalla:**
   - `evidencias/05-pruebas/01-icmp-conectividad.png`
   - `evidencias/05-pruebas/02-dns-directo-inverso.png`
   - `evidencias/05-pruebas/05-win-gpo-restriccion.png`
   - `evidencias/05-pruebas/06-win-rdp-antonio.png`
   - `evidencias/05-pruebas/07-linux-ssh-ad.png`
   - `evidencias/05-pruebas/08-linux-nginx-web.png`
   - `evidencias/05-pruebas/09-linux-samba-compartido.png`
   - `evidencias/05-pruebas/10-linux-vsftpd-ftp.png`
   - `evidencias/05-pruebas/11-snapshots-demo-final.png`
7. **Pruebas realizadas para comprobar el funcionamiento:**
   Las 10 pruebas de la matriz end-to-end aprobaron al 100% con el Adaptador 2 (`NAT`) desconectado.
8. **Problemas encontrados y soluciones aplicadas:**
   - **Problema 1 — Error `VERR_UNRESOLVED_ERROR` / Win32 `1455` (`ERROR_COMMITMENT_LIMIT`) al iniciar `DC01` y `WIN-CLI01`:** La memoria virtual del anfitrión resultó insuficiente para levantar simultáneamente ambas VMs Windows con `4096 MB` más `SRV-LINUX01`.
     - **Solución:** Se ajustó la memoria base de `DC01` y `WIN-CLI01` a `2560 MB` en VirtualBox, logrando la ejecución simultánea estable de las tres VMs.
   - **Problema 2 — `System error 53` al conectar Samba (`\\srv-linux01.redes2.local\compartido`):** `SRV-LINUX01` arrancó antes que `DC01`, por lo que `winbind` registró `Lookup domain not found` al inicio.
     - **Solución:** Una vez operativo `DC01`, se reiniciaron los servicios (`sudo systemctl restart winbind smbd nmbd`), restableciendo el acceso SMB.
   - **Problema 3 — `System error 86` en `net use`:** Al omitir el prefijo de dominio en `/user:leo.dev`, Windows no resolvió correctamente la cuenta de dominio.
     - **Solución:** Se especificó `/user:REDES2\leo.dev` (con la contraseña antes del modificador `/user:`), montando `Z:` sin errores.

---

## 3. Checklist de las 10 Evidencias Obligatorias (`info.txt` Sección 5)

1. [x] Active Directory instalado y funcionando (`DC01`).
2. [x] Dominio creado (`redes2.local`) y usuarios registrados.
3. [x] Unidades organizativas y grupos configurados (`OU=Empresa`, `TI`, `Desarrollo`, `Administracion`, `Equipos`).
4. [x] Cliente Windows (`WIN-CLI01`) integrado al dominio.
5. [x] Inicio de sesión del cliente Windows con un usuario de dominio (`josh.user`).
6. [x] Dos servicios del cliente Windows funcionando (`GPO_Restriccion_Admin` + `RDP`).
7. [x] Servidor Linux (`SRV-LINUX01`) integrado al dominio (`realmd` + `sssd` + Kerberos).
8. [x] Autenticación de usuarios de Active Directory desde Linux (`realm permit`).
9. [x] Tres servicios Linux instalados y funcionando (`Nginx` + `Samba` + `vsftpd`).
10. [x] Conectividad y comunicación entre los tres sistemas (100% offline sobre `intnet-redes2`).

---

## 4. Notas para Conclusión Individual de Antonio (20% de la rúbrica)

Recordar cubrir estos 5 puntos de forma original al cierre del proyecto:
1. Actividades realizadas y responsabilidades asumidas (diseño de arquitectura, coordinación documental APA 7, matriz de pruebas offline, diagnóstico de arranque y validación RDP con `antonio.ti`).
2. Conocimientos técnicos adquiridos.
3. Problemas técnicos específicos enfrentados y cómo se solucionaron.
4. Importancia de la administración integrada de sistemas (Windows + Linux + AD).
5. Aprendizajes y competencias aplicables a un entorno profesional.

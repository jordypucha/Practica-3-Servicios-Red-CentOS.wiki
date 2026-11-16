# 01 — Servicio SSH (`sshd`): Administración Remota y Control de Cuentas

[← Volver a Inicio (Home)](Home) | [Siguiente: 02-NTP →](02-NTP)

---

## 01 Arquitectura y Requisitos

El protocolo **Secure Shell (SSHv2)** proporciona un canal cifrado de extremo a extremo para la administración remota de servidores Linux, sustituyendo protocolos inseguros en texto plano como Telnet [1]. En esta arquitectura:

* **Servidor SSH:** Demonio `sshd` (OpenSSH) ejecutándose en CentOS Stream (`192.168.18.157`, interfaz `enp0s3`) sobre el puerto estándar **`22/TCP`**.
* **Cliente SSH:** MobaXterm Personal Edition v26.5 ejecutándose en el equipo anfitrión Windows (`192.168.18.31`).
* **Segregación de perfiles:**
  * **Cuenta administrativa (`jgalarza`):** Dispone de intérprete de comandos válido (`/bin/bash`) y pertenencia al grupo `wheel` para ejecutar tareas privilegiadas con `sudo`.
  * **Cuenta de servicio (`ftp_estudiante`):** Configurada con intérprete nulo (`/sbin/nologin`) para permitir autenticación en servicios de transferencia de archivos pero impedir el acceso a una terminal interactiva.

---

## 02 Despliegue y Configuración

En CentOS Stream, el servidor OpenSSH se encuentra instalado y habilitado de forma predeterminada. Se verifica el estado operativo del servicio y se crea la cuenta restringida que servirá para validar el bloqueo de acceso interactivo:

```bash
# Verificar estado del demonio SSH y la interfaz de red
sudo systemctl enable --now sshd
sudo systemctl status sshd --no-pager
ip -br a

# Crear usuario de servicio sin consola interactiva
sudo useradd -m -s /sbin/nologin ftp_estudiante
sudo passwd ftp_estudiante
grep ftp_estudiante /etc/passwd
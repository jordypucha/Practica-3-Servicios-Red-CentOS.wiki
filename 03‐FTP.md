# 03 — Servicio FTP (`vsftpd`): Transferencia Segura con Usuario Enjaulado

[← Anterior: 02-NTP](02-NTP) | [Inicio (Home)](Home) | [Siguiente: 04-HTTP →](04-HTTP)

---

## 01 Arquitectura y Requisitos

El demonio **vsftpd** (*Very Secure FTP Daemon*) implementa el protocolo de transferencia de archivos sobre arquitectura cliente-servidor con énfasis en aislamiento de procesos y mitigación de escalada de privilegios [1]:

* **Canal de Control:** Puerto **`21/TCP`** para autenticación y negociación de comandos FTP.
* **Canal de Datos (Modo Pasivo):** Rango delimitado **`40000-40100/TCP`**, permitiendo que el cliente detrás de cortafuegos inicie tanto la conexión de control como las transferencias de datos (evidenciado en la respuesta `227 Entering Passive Mode (0,0,0,0,156,67)`, correspondiente al puerto `40003`).
* **Confinamiento (`chroot`):** El usuario dedicado `ftp_estudiante` queda enjaulado dentro de su directorio `/home/ftp_estudiante`, percibiéndolo como la raíz `/` del servidor y sin acceso a consola interactiva (`/sbin/nologin`).

---

## 02 Despliegue y Configuración

Se instala `vsftpd`, se registra `/sbin/nologin` en `/etc/shells` para habilitar la validación PAM, se respalda la configuración original y se definen las directivas de enjaulamiento y modo pasivo:

```bash
# 1. Instalación y registro de intérprete nulo para PAM
sudo dnf install -y vsftpd
echo "/sbin/nologin" | sudo tee -a /etc/shells

# 2. Respaldo y edición de configuración
sudo cp /etc/vsftpd/vsftpd.conf /etc/vsftpd/vsftpd.conf.bak
sudo nano /etc/vsftpd/vsftpd.conf
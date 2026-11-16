# 02 — Servicio NTP (`chronyd`): Sincronización Horaria Corporativa

[← Anterior: 01-SSH](01-SSH) | [Inicio (Home)](Home) | [Siguiente: 03-FTP →](03-FTP)

---

## 01 Arquitectura y Requisitos

La sincronización precisa de relojes mediante el protocolo **Network Time Protocol (NTP)** es crítica en infraestructuras corporativas para garantizar la validez de certificados TLS/SSL, la autenticación Kerberos y la correlación cronológica de registros de auditoría [1, 2].

* **Servidor NTP:** Demonio `chronyd` (versión `4.9`) operando en CentOS Stream (`192.168.18.157`) sobre el puerto **`123/UDP`**.
* **Jerarquía de Estratos (*Stratum*):** CentOS Stream sincroniza su reloj de sistema con un servidor NTP público de referencia (`186.69.15.72` / `tc72.reverseptr.net`, situándose en **Stratum 3**) y expone su tiempo hacia la red local con respaldo **`local stratum 10`**.
* **Cliente NTP:** Servicio **Hora de Windows (`w32time`)** en el equipo anfitrión (`192.168.18.31`), configurado para consultar directamente al servidor CentOS.

---

## 02 Despliegue y Configuración

### Paso 1: Desconfiguración intencional del reloj en el cliente Windows
Para validar la capacidad de corrección del servidor NTP, se desactivó el ajuste automático de hora en Windows (**Configuración $\rightarrow$ Hora e idioma $\rightarrow$ Fecha y hora**) y se adelantó manualmente el reloj del sistema a las **`20:55` del `15/11/2026`**:

![Figura 4: Reloj de Windows alterado manualmente a las 20:55](https://raw.githubusercontent.com/jordypucha/Practica-3-Servicios-Red-CentOS/main/images/E06.png)
*Figura 4 (`E06.png`): Desfase horario inducido manualmente en Windows (20:55 del 15/11/2026 en la esquina inferior derecha) previo a la sincronización NTP.*

### Paso 2: Instalación y configuración de `chronyd` en CentOS Stream
Se instala el paquete `chrony` y se edita `/etc/chrony.conf` para habilitar la atención a clientes dentro de la subred local:

```bash
sudo dnf install -y chrony
sudo nano /etc/chrony.conf
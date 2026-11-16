# 04 — Servicio HTTP (`httpd`): Despliegue Web y Contextos SELinux

[← Anterior: 03-FTP](03-FTP) | [Inicio (Home)](Home)

---

## 01 Arquitectura y Requisitos

El servidor web **Apache HTTP Server (`httpd` versión `2.4.63`)** atiende peticiones hipertexto sin estado bajo el modelo solicitud-respuesta sobre el puerto **`80/TCP`**:

* **Raíz de documentos (*DocumentRoot*):** `/var/www/html/`, donde se aloja la página principal `index.html` y el recurso gráfico `evidencia.png` transferido previamente mediante FTP.
* **Control de acceso obligatorio (SELinux):** Todos los archivos servidos por el proceso `httpd` (dominio `httpd_t`) deben poseer el tipo de contexto **`httpd_sys_content_t`** y permisos de lectura pública (`644`) para evitar bloqueos de seguridad.

---

## 02 Despliegue y Configuración

Se instala Apache, se habilita el servicio, se traslada la imagen `evidencia.png` desde el directorio del usuario FTP hacia `/var/www/html/` y se personaliza `/var/www/html/index.html` con los datos de los autores:

```bash
# 1. Instalación y arranque del servidor web Apache
sudo dnf install -y httpd
sudo systemctl enable --now httpd

# 2. Traslado del recurso gráfico hacia la raíz web
sudo mv /home/ftp_estudiante/evidencia.png /var/www/html/

# 3. Creación de la página HTML personalizada
cat << 'EOF' | sudo tee /var/www/html/index.html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Práctica 3 - Servicios en Red</title>
</head>
<body style="font-family: Arial, sans-serif; text-align: center; margin-top: 40px;">
    <h1>Servidor Web Apache en CentOS Stream</h1>
    <h2>Sistemas Operativos I - Práctica 3</h2>
    <p><strong>Integrantes:</strong> Justin Omali Márquez Pesántez y Jordy Steven Pucha Galarza</p>
    <img src="evidencia.png" alt="Evidencia de despliegue web" width="400">
</body>
</html>
EOF
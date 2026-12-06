# Práctica: Implantación y Administración de Servidores Web (Apache2 y Nginx)

**Asignatura:** Servicios en Red e Internet / Implantación de Aplicaciones Web  
**Entorno de despliegue:** Máquina Virtual Ubuntu en Proxmox VE  
**Fecha límite de entrega:** 11 de diciembre  

---

## 📋 Índice de Contenidos
1. [Preparación del entorno y resolución de nombres local](#1-preparación-del-entorno-y-resolución-de-nombres-local)
2. [Instalación de Apache2, PHP y MySQL (Pila LAMP)](#2-instalación-de-apache2-php-y-mysql-pila-lamp)
3. [Despliegue de WordPress en `centro.intranet`](#3-despliegue-de-wordpress-en-centrointranet)
4. [Despliegue de aplicación Python (WSGI) y autenticación en `departamentos.centro.intranet`](#4-despliegue-de-aplicación-python-wsgi-y-autenticación-en-departamentoscentrointranet)
5. [Monitorización de logs con AWStats](#5-monitorización-de-logs-con-awstats)
6. [Instalación de Nginx (puerto 8080), PHP-FPM y phpMyAdmin en `servidor2.centro.intranet`](#6-instalación-de-nginx-puerto-8080-php-fpm-y-phpmyadmin-en-servidor2centrointranet)
7. [Puntos clave para la exposición](#7-puntos-clave-para-la-exposición)

---

## 1. Preparación del entorno y resolución de nombres local

Antes de instalar los servicios, actualizamos los repositorios del sistema y configuramos el archivo `/etc/hosts` para que los dominios locales resuelvan hacia la dirección IP de nuestra máquina virtual (o `127.0.0.1` si accedemos desde la propia máquina).

### 1.1. Actualización del sistema
```bash
sudo apt update && sudo apt upgrade -y
```

### 1.2. Configuración del archivo `/etc/hosts`
Editamos el fichero de resolución estática para dar de alta los tres dominios solicitados en la práctica:

```bash
sudo nano /etc/hosts
```

Añadimos las siguientes líneas al final del archivo (sustituyendo `127.0.0.1` por la IP de la red interna de Proxmox si se accede desde un cliente externo en la misma red):

```text
127.0.0.1   centro.intranet
127.0.0.1   departamentos.centro.intranet
127.0.0.1   servidor2.centro.intranet
```

Comprobamos que los dominios responden correctamente mediante `ping`:
```bash
ping -c 2 centro.intranet
ping -c 2 departamentos.centro.intranet
ping -c 2 servidor2.centro.intranet
```

> 📸 **[INSERTAR CAPTURA 1: Contenido del archivo `/etc/hosts` y respuesta del comando `ping` a los tres dominios]**

---

## 2. Instalación de Apache2, PHP y MySQL (Pila LAMP)

Instalamos el servidor web Apache2 junto con el gestor de bases de datos MySQL y PHP con los módulos necesarios para conectar ambos servicios y ejecutar WordPress.

### 2.1. Instalación de paquetes
```bash
sudo apt install apache2 mysql-server php libapache2-mod-php php-mysql php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip -y
```

### 2.2. Activación de módulos en Apache2
Habilitamos el módulo `rewrite` (necesario para las URLs amigables de WordPress) y verificamos que el módulo de PHP está cargado:

```bash
sudo a2enmod rewrite
sudo systemctl restart apache2
sudo systemctl status apache2
apache2ctl -M | grep php
```

> 📸 **[INSERTAR CAPTURA 2: Salida de `systemctl status apache2` mostrando el servicio activo (`active (running)`) y los módulos cargados con `apache2ctl -M | grep php`]**

### 2.3. Configuración de la Base de Datos para WordPress
Accedemos a la consola de MySQL para crear la base de datos y un usuario dedicado con todos los privilegios sobre ella:

```bash
sudo mysql -u root
```

Dentro del intérprete de MySQL ejecutamos:
```sql
CREATE DATABASE wordpress_db DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;
CREATE USER 'wp_admin'@'localhost' IDENTIFIED BY 'Admin1234!';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wp_admin'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> 📸 **[INSERTAR CAPTURA 3: Creación de la base de datos `wordpress_db` y el usuario `wp_admin` en MySQL]**

---

## 3. Despliegue de WordPress en `centro.intranet`

### 3.1. Descarga y preparación de archivos
Descargamos la última versión oficial de WordPress, la descomprimimos en `/var/www/centro` y asignamos la propiedad al usuario del servidor web (`www-data`):

```bash
cd /tmp
wget [https://wordpress.org/latest.tar.gz](https://wordpress.org/latest.tar.gz)
tar -xzvf latest.tar.gz
sudo mv wordpress /var/www/centro
sudo chown -R www-data:www-data /var/www/centro
sudo chmod -R 755 /var/www/centro
```

### 3.2. Creación del VirtualHost para `centro.intranet`
Creamos el archivo de configuración del sitio en Apache:

```bash
sudo nano /etc/apache2/sites-available/centro.intranet.conf
```

Añadimos la siguiente directiva:
```apache
<VirtualHost *:80>
    ServerName centro.intranet
    ServerAdmin webmaster@centro.intranet
    DocumentRoot /var/www/centro

    <Directory /var/www/centro>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/centro_error.log
    CustomLog ${APACHE_LOG_DIR}/centro_access.log combined
</VirtualHost>
```

Activamos el sitio, deshabilitamos el sitio por defecto y recargamos Apache:
```bash
sudo a2ensite centro.intranet.conf
sudo a2dissite 000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

### 3.3. Instalación vía web
Abrimos el navegador en `http://centro.intranet`, introducimos los datos de la base de datos (`wordpress_db`, `wp_admin`, `Admin1234!`) y finalizamos el asistente de instalación de WordPress.

> 📸 **[INSERTAR CAPTURA 4: Asistente de instalación de WordPress y portada de `http://centro.intranet` funcionando]**

---

## 4. Despliegue de aplicación Python (WSGI) y autenticación en `departamentos.centro.intranet`

### 4.1. Instalación y activación de `mod_wsgi`
Instalamos el módulo WSGI para Python 3 y lo habilitamos en Apache:

```bash
sudo apt install libapache2-mod-wsgi-py3 python3 -y
sudo a2enmod wsgi
sudo systemctl restart apache2
```

### 4.2. Creación de la aplicación Python
Creamos el directorio para el segundo dominio y escribimos un script WSGI sencillo que devuelva una página HTML informativa:

```bash
sudo mkdir -p /var/www/departamentos
sudo nano /var/www/departamentos/app.wsgi
```

Contenido de `/var/www/departamentos/app.wsgi`:
```python
def application(environ, start_response):
    status = '200 OK'
    html = """
    <!DOCTYPE html>
    <html lang="es">
    <head>
        <meta charset="UTF-8">
        <title>Departamentos - Instituto</title>
    </head>
    <body style="font-family: Arial, sans-serif; margin: 40px;">
        <h1>Portal de Departamentos Didácticos</h1>
        <p>Aplicación Python ejecutándose correctamente mediante <strong>mod_wsgi</strong> en Apache2.</p>
    </body>
    </html>
    """
    output = html.encode('utf-8')
    response_headers = [
        ('Content-type', 'text/html; charset=utf-8'),
        ('Content-Length', str(len(output)))
    ]
    start_response(status, response_headers)
    return [output]
```

Asignamos permisos adecuados:
```bash
sudo chown -R www-data:www-data /var/www/departamentos
sudo chmod -R 755 /var/www/departamentos
```

### 4.3. Configuración de autenticación básica (`.htpasswd`)
Generamos un archivo de contraseñas fuera del directorio público web (`/etc/apache2/.htpasswd`) utilizando la utilidad `htpasswd` (incluida en `apache2-utils`):

```bash
sudo apt install apache2-utils -y
sudo htpasswd -c /etc/apache2/.htpasswd profesor
```
*(Introducimos la contraseña deseada cuando el sistema la solicite).*

### 4.4. Creación del VirtualHost para `departamentos.centro.intranet`
Creamos el archivo de configuración vinculando el script WSGI y exigiendo autenticación:

```bash
sudo nano /etc/apache2/sites-available/departamentos.centro.intranet.conf
```

Contenido del VirtualHost:
```apache
<VirtualHost *:80>
    ServerName departamentos.centro.intranet
    ServerAdmin webmaster@centro.intranet

    WSGIScriptAlias / /var/www/departamentos/app.wsgi

    <Directory /var/www/departamentos>
        AuthType Basic
        AuthName "Acceso Restringido - Departamentos del Instituto"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/departamentos_error.log
    CustomLog ${APACHE_LOG_DIR}/departamentos_access.log combined
</VirtualHost>
```

Activamos el sitio y recargamos Apache:
```bash
sudo a2ensite departamentos.centro.intranet.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

> 📸 **[INSERTAR CAPTURA 5: Ventana emergente de autenticación al entrar en `http://departamentos.centro.intranet` y vista de la aplicación Python tras iniciar sesión]**

---

## 5. Monitorización de logs con AWStats

AWStats permite analizar de forma gráfica las estadísticas de tráfico de nuestros servidores web a partir de los archivos `access.log`.

### 5.1. Instalación de AWStats y activación de CGI
```bash
sudo apt install awstats -y
sudo a2enmod cgi
sudo systemctl restart apache2
```

### 5.2. Configuración de AWStats para `centro.intranet`
Copiamos el archivo de configuración base y lo adaptamos a nuestro dominio principal:

```bash
sudo cp /etc/awstats/awstats.conf /etc/awstats/awstats.centro.intranet.conf
sudo nano /etc/awstats/awstats.centro.intranet.conf
```

Modificamos los siguientes parámetros dentro del archivo:
```text
LogFile="/var/log/apache2/centro_access.log"
LogFormat=1
SiteDomain="centro.intranet"
HostAliases="localhost 127.0.0.1 centro.intranet"
```

### 5.3. Publicación de AWStats en Apache
Añadimos la configuración de alias dentro del VirtualHost de `centro.intranet` para poder consultar las estadísticas desde `http://centro.intranet/awstats/awstats.pl?config=centro.intranet`:

```bash
sudo nano /etc/apache2/sites-available/centro.intranet.conf
```

Añadimos antes de `</VirtualHost>`:
```apache
    Alias /awstatsclasses "/usr/share/awstats/lib/"
    Alias /awstats-icon "/usr/share/awstats/icon/"
    Alias /awstatscss "/usr/share/doc/awstats/examples/css"
    ScriptAlias /awstats/ /usr/lib/cgi-bin/

    <Directory "/usr/lib/cgi-bin">
        Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
        Require all granted
    </Directory>
```

Recargamos Apache y forzamos la primera actualización de estadísticas:
```bash
sudo systemctl reload apache2
sudo /usr/lib/cgi-bin/awstats.pl -config=centro.intranet -update
```

> 📸 **[INSERTAR CAPTURA 6: Ejecución del comando de actualización de AWStats y panel web de estadísticas en `http://centro.intranet/awstats/awstats.pl?config=centro.intranet`]**

---

## 6. Instalación de Nginx (puerto 8080), PHP-FPM y phpMyAdmin en `servidor2.centro.intranet`

Como segundo servidor web elegimos **Nginx**. Dado que Apache ya ocupa el puerto `80`, configuraremos Nginx para escuchar en el puerto `8080` y procesar PHP mediante **PHP-FPM**.

### 6.1. Instalación de Nginx y PHP-FPM
```bash
sudo apt install nginx php-fpm -y
```

Verificamos el socket de PHP-FPM instalado (por ejemplo `/run/php/php8.3-fpm.sock`):
```bash
ls /run/php/
```

### 6.2. Instalación de phpMyAdmin
Instalamos `phpmyadmin` desde los repositorios. Durante la instalación:
* Cuando pregunte por el servidor web a configurar automáticamente, **no seleccionamos ninguno** (pulsamos `Tab` y `Enter`), ya que lo enlazaremos manualmente en Nginx.
* Seleccionamos **Sí** para configurar la base de datos con `dbconfig-common` y establecemos una contraseña para el usuario de control de phpMyAdmin.

```bash
sudo apt install phpmyadmin -y
```

### 6.3. Configuración del Server Block en Nginx (Puerto 8080)
Creamos el directorio raíz para `servidor2.centro.intranet`, un archivo `info.php` de prueba y un enlace simbólico hacia `phpmyadmin`:

```bash
sudo mkdir -p /var/www/servidor2
echo "<?php phpinfo(); ?>" | sudo tee /var/www/servidor2/info.php
sudo ln -s /usr/share/phpmyadmin /var/www/servidor2/phpmyadmin
sudo chown -R www-data:www-data /var/www/servidor2
```

Creamos el bloque de servidor en Nginx:
```bash
sudo nano /etc/nginx/sites-available/servidor2.centro.intranet
```

Añadimos la siguiente configuración (ajustando `php8.3-fpm.sock` a la versión verificada en el paso 6.1):
```nginx
server {
    listen 8080;
    server_name servidor2.centro.intranet;

    root /var/www/servidor2;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

Activamos la configuración en Nginx, comprobamos la sintaxis y reiniciamos el servicio:
```bash
sudo ln -s /etc/nginx/sites-available/servidor2.centro.intranet /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

### 6.4. Verificación final de puertos y servicios
Comprobamos que Apache escucha en el puerto `80` y Nginx en el puerto `8080` simultáneamente sin conflictos:
```bash
sudo ss -tulpn | grep -E ':80|:8080'
```

Accedemos desde el navegador a:
* `http://servidor2.centro.intranet:8080/info.php` (Comprobación de PHP en Nginx)
* `http://servidor2.centro.intranet:8080/phpmyadmin` (Acceso a phpMyAdmin)

> 📸 **[INSERTAR CAPTURA 7: Salida de `ss -tulpn` mostrando los puertos 80 y 8080 activos, junto con `phpinfo()` y el login de `phpMyAdmin` en `http://servidor2.centro.intranet:8080/phpmyadmin`]**

---

## 7. Puntos clave para la exposición

* **Organización de imágenes en el repositorio:** Las capturas se almacenan en una carpeta `/img` dentro del repositorio y se enlazan mediante sintaxis Markdown (`![Descripción](./img/captura1.png)`).
* **Coexistencia de servidores:** Apache2 y Nginx pueden operar en la misma máquina virtual siempre que escuchen en puertos distintos (`80` y `8080`).
* **Diferencia en la ejecución de PHP:** Apache utiliza un módulo integrado (`libapache2-mod-php`) dentro de sus propios procesos, mientras que Nginx delega la ejecución de scripts `.php` a un demonio externo (`PHP-FPM`) a través del protocolo FastCGI.

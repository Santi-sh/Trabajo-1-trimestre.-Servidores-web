# Práctica: Implantación y Administración de Servidores Web (Apache2 y Nginx)

---

## 📋 Índice de Contenidos
1. [Preparación del entorno y resolución de nombres local](#1-preparación-del-entorno-y-resolución-de-nombres-local)
2. [Instalación de Apache2, PHP y MySQL (Pila LAMP)](#2-instalación-de-apache2-php-y-mysql-pila-lamp)
3. [Despliegue de WordPress en `centro.intranet`](#3-despliegue-de-wordpress-en-centrointranet)
4. [Despliegue de aplicación Python (WSGI) y autenticación en `departamentos.centro.intranet`](#4-despliegue-de-aplicación-python-wsgi-y-autenticación-en-departamentoscentrointranet)
5. [Monitorización de logs con AWStats](#5-monitorización-de-logs-con-awstats)
6. [Instalación de Nginx (puerto 8080), PHP-FPM y phpMyAdmin en `servidor2.centro.intranet`](#6-instalación-de-nginx-puerto-8080-php-fpm-y-phpmyadmin-en-servidor2centrointranet)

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

<img width="611" height="279" alt="imagen" src="https://github.com/user-attachments/assets/4291012c-2780-4f11-9025-24f503ab05c0" />

<img width="634" height="353" alt="imagen" src="https://github.com/user-attachments/assets/b6599e75-b651-42c7-b082-391e9d79f36e" />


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

<img width="1044" height="408" alt="imagen" src="https://github.com/user-attachments/assets/28cc1a8b-5c44-4bb1-b2ec-f3b18bad7ab4" />

<img width="1041" height="68" alt="imagen" src="https://github.com/user-attachments/assets/3a62e3ca-9e76-42ac-89a7-f42e2f9c8ca6" />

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

<img width="631" height="438" alt="imagen" src="https://github.com/user-attachments/assets/8dc758a4-d7c0-4319-af43-a779599db505" />

---

## 3. Despliegue de WordPress en `centro.intranet`

### 3.1. Descarga y preparación de archivos
Descargamos la última versión oficial de WordPress, la descomprimimos en `/var/www/centro` y asignamos la propiedad al usuario del servidor web (`www-data`):

```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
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

<img width="990" height="594" alt="imagen" src="https://github.com/user-attachments/assets/da2dbed2-6e62-4378-8cd9-09af509dffcf" />

<img width="420" height="381" alt="imagen" src="https://github.com/user-attachments/assets/75f380e6-9176-4afe-93bc-dfbd1fd5f4f5" />

<img width="465" height="161" alt="imagen" src="https://github.com/user-attachments/assets/12af8172-5e62-499e-bbb6-fe507fd4241e" />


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
<img width="782" height="392" alt="imagen" src="https://github.com/user-attachments/assets/24b1e505-94a9-4115-b10d-2d2f803fe6f0" />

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
*(Introducimos la contraseña deseada cuando el sistema la solicite, en nuestro caso "usuario").*

<img width="826" height="719" alt="imagen" src="https://github.com/user-attachments/assets/0cedfbea-1ea8-47fc-9cf8-239224d5db38" />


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

<img width="693" height="452" alt="imagen" src="https://github.com/user-attachments/assets/9d7668d6-7d74-4695-b346-b3cc718e0a01" />

<img width="833" height="263" alt="imagen" src="https://github.com/user-attachments/assets/2d24730e-53dd-418e-8994-6e733ab6e085" />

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
*(Se recomienda buscar cada linea con Ctrl + F y escribir cada nombre para cambiar el valor).*

<img width="382" height="136" alt="imagen" src="https://github.com/user-attachments/assets/46550bdd-8207-45e4-80bc-2ae872504773" />

<img width="236" height="122" alt="imagen" src="https://github.com/user-attachments/assets/1f9c502e-4f25-4531-a460-79ecff10cd81" />

<img width="236" height="123" alt="imagen" src="https://github.com/user-attachments/assets/6bc4b259-e208-482c-943a-9fb52d22c480" />

<img width="385" height="119" alt="imagen" src="https://github.com/user-attachments/assets/9071ac9c-5db8-4211-8e7f-28aae6fe6d5c" />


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

<img width="855" height="232" alt="imagen" src="https://github.com/user-attachments/assets/846556d2-f72e-46b1-b441-523d84e6c610" />


<img width="1251" height="789" alt="imagen" src="https://github.com/user-attachments/assets/29f1af0f-73d8-4599-aa89-2f3ff2c350a0" />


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
<img width="447" height="37" alt="imagen" src="https://github.com/user-attachments/assets/37963e49-219e-42c3-a07a-686304b5bc56" />

### 6.2. Instalación de phpMyAdmin
Instalamos `phpmyadmin` desde los repositorios. Durante la instalación:
* Cuando pregunte por el servidor web a configurar automáticamente, **no seleccionamos ninguno** (pulsamos `Tab` y `Enter`), ya que lo enlazaremos manualmente en Nginx.

<img width="532" height="277" alt="imagen" src="https://github.com/user-attachments/assets/e0ffe8d1-2466-4792-9917-5fcfaecb3d9a" />

* Seleccionamos **Sí** para configurar la base de datos con `dbconfig-common` y establecemos una contraseña (Admin1234!) para el usuario de control de phpMyAdmin.

<img width="599" height="380" alt="imagen" src="https://github.com/user-attachments/assets/1cb36b6a-dd00-46a7-8a3f-eb0e002fb4e4" />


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
<img width="841" height="360" alt="imagen" src="https://github.com/user-attachments/assets/ad8b4d7a-1766-4a32-bedf-3c5ff0469151" />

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
<img width="1240" height="90" alt="imagen" src="https://github.com/user-attachments/assets/09c0059b-19ae-4a02-82cf-f73ed0e43131" />

Accedemos desde el navegador a:
* `http://servidor2.centro.intranet:8080/info.php` (Comprobación de PHP en Nginx)
* `http://servidor2.centro.intranet:8080/phpmyadmin` (Acceso a phpMyAdmin)

<img width="1312" height="779" alt="imagen" src="https://github.com/user-attachments/assets/99478d4f-22c0-4198-8ce6-ce85e85b0205" />

<img width="1248" height="786" alt="imagen" src="https://github.com/user-attachments/assets/bdbe2041-6727-4e78-98c0-7c97272b9831" />


---

# Crear un Servidor con PHP y MongoDB

En este caso vamos a crear un servidor VPS con Ubuntu 16.04 el mismo lo tenemos vacio.
Ingresamos por consola a través de SSH: 
`ssh root@la_ip_de_tu_servidor`

Lo primero que vamos hacer es instalar los servicios de Apache

1. Actualizamos los repositorios e instalamos Apache:
````
sudo apt-get update
sudo apt-get install apache2
````
2. Entramos en la configuracion de Apache
````
sudo nano /etc/apache2/apache2.conf
````
3. Agregamos la siguiente linea:
````
ServerName dominio_del_servidor_o_IP
````
4. Reiniciamos Apache
````
sudo systemctl restart apache2
````
5. Ajustamps el Firewall para Permitir el Tráfico Web
````
sudo ufw app info "Apache Full"
````
6. Instalar UnZIP para los paquetes comprimidos
````
sudo apt-get install unzip
````
7. Verificamos que apache quedo instalado ingresando a la direccion 
````
http://la_ip_de_su_servidor
````
8. Instalamos PHP
````
sudo apt-get install php libapache2-mod-php php-mcrypt php-mysql
````
9. Si queremos modificar que cargue primero los php o los html ingresamos aqui:
````
sudo nano /etc/apache2/mods-enabled/dir.conf
````
10. Despues de DirectoryIndex colocarmos index.php

11. Reiniciamos nuevamente el servidor apache
````
sudo systemctl restart apache2
````
12. Le damos permiso
````
sudo chmod -R 755 /var/www
````

## Instalación de MongoDB en Ubuntu 16.04

hacemos las instalaciones de mongo:
````
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5
````

````
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list
````
Actualizamos el repositorio
````
apt update
````
Instalamos MongoDB
````
apt install mongodb-org
`````
Habilitamos el servicio
````
systemctl enable mongod
````
Iniciamos MongoDB
````
systemctl start mongod
````
Verificamos el status
````
systemctl status mongod
````
Al finalizar deberia aparecer un codigo similar a este:
````
mongod.service - High-performance, schema-free document-oriented database
   Loaded: loaded (/lib/systemd/system/mongod.service; disabled; vendor preset: enabled)
   Active: active (running) since Wed 2018-02-14 14:05:37 CET; 5s ago
     Docs: https://docs.mongodb.org/manual
 Main PID: 2298 (mongod)
    Tasks: 23
   Memory: 41.4M
      CPU: 59ms
   CGroup: /system.slice/mongod.service
           └─2298 /usr/bin/mongod --config /etc/mongod.conf

Feb 14 14:05:37 mongodb systemd[1]: Started High-performance, schema-free document-oriented database.
````

Instalamos Composer
````
apt install composer
````
Instalamos la extensión de mongo y php
````
sudo apt-get install php-mongodb
````
Luego escribimos esto
````
phpenmod -v php7.1 mongodb
````
Nos vamos al directorio html
````
cd /var/www/html
````
Instalamos el composer.json de mongo
````
composer require "mongodb/mongodb=^1.0.0"
````
Para finalizar habilitamos la extension mongodb en php.ini de nuestro servidor
````
cd /etc/php/7.0/apache2
```` 
Editamos el archivo php.ini
````
sudo nano php.ini
````
En la seccion de las extensiones agregar la siguiente linea
````
extension=mongodb.so
````





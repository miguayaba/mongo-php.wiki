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

hacemos las instalaciones de mongo

Instalamos Composer
````
apt install composer
````

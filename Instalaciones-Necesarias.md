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
6. Verificamos que apache quedo instalado ingresando a la direccion 
````
http://la_ip_de_su_servidor
````
Para realizar una conexión es bastante sencillo, para ello agregamos a nuestro código PHP lo siguiente:
````
<?php
//Librería PHP que nos ayuda con la conexión
require 'vendor/autoload.php';
//Montamos el cliente MongoDB
$cliente = new MongoDB\Client("mongodb://localhost:27017");
// Seleccionamos la base de datos y la tabla a trabajar, ya sea para consultas, editar, eliminar
$collections = $cliente->demo->usuarios;

?>

````
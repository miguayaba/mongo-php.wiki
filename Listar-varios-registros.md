Luego de establecer la conexión basta con agregar un find() para realizar una busqueda de todos los registro de una una colección

````
$usuariosGeneral = $collections -> find();

````

Ahora para poderlos listar solo basta con 

````
<?php 
foreach ($usuariosGeneral as $usu) { 

echo $usu['nombre']." <br>";
echo $usu['apellido']." <br>";
echo $usu['sexo']." <br>";
echo $usu['telefono']." <br>";

}
?>

````
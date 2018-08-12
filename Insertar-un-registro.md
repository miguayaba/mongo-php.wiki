Luego de establecer la conexión agregamos insertOne() para crear un registro nuevo, junto con el Array que contiene los datos a guardar

´´´´

$resultado = $coleccion->insertOne([ 

'nombre' => $_GET['nombre'],
'apellido' => $_GET['apellido'],
'telefono' => $_GET['telefono'],
'sexo' => $_GET['sexo']

]);

´´´´
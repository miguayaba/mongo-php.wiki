Luego de establecer la conexión agregamos deleteOne() para eliminar un registro,  pasando como parametro el id a eliminar.


````

$coleccion->deleteOne(array('_id' => new MongoDB\BSON\ObjectID($_GET['id'])));

````
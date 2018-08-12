Luego de establecer la conexión agregamos updateOne() para modificar un registro, junto con el Array que contiene los datos a modificar, pero hay que recaltar que para que el id del registro sea del formato correcto hay que colocarlo de la siguiente forma: new MongoDB\BSON\ObjectID($_GET['id']) 

En el caso de modificar se crea un array a partir del '$set' => [] que este nos permitirá modificar uno o varios campos de la tabla o mejor dicho documento.

````
$updateResult = $coleccion->updateOne(
    [ '_id' => new MongoDB\BSON\ObjectID($_GET['id']) ],
    [ '$set' => [ 
        'nombre' => $_GET['nombre'],
        'apellido' => $_GET['apellido'],
        'sexo' => $_GET['sexo'] ,
        'telefono' => $_GET['telefono'] 
    ],
    ]
);

````
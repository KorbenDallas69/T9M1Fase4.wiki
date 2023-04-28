El Problema

Durante el cierre de cada proyecto, es necesario hacer un inventario de los materiales, esto se hace utilizando la hoja de Excel que conforma la lista de materiales del proyecto, esta hoja se utiliza para anotar el material remanente del proyecto actualizando la cantidades en la lista de materiales y posteriormente se capturan en el inventario de materiales. Todo este proceso se hace de forma manual, durante el inventario del cierre del proyecto se toma el material y la lista de materiales y se cuentan las partidas que quedan, se actualiza la lista de materiales y se renombra como "remanente_Proyecto_XXXX".

Posteriormente, con esa hoja de excel, se actualiza la lista de material copiando y pegando los nuevos elementos a la lista de inventario; esto genera un problema por que se duplican artículos en la lista, lo cual lleva a tener errores de existencia si la lista no se manipula correctamente al buscar artículos, en consecuencia se compran materiales adicionales habiendo esos artículos en existencia. 

La Solución 

La solución propuesta en esta primera etapa, se enfoca en la captura del material remanente a una base de datos a través de una interfase que facilite la actualización de las cantidades en el inventario y capturar materiales nuevos. de esta forma se agiliza la captura de los datos y se evitan artículos duplicados.
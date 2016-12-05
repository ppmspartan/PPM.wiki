A tener en cuenta en el fichero de entrada (fichero que se envía al cliente):

Que los valores en las columnas que tienen correspondencia con atributos que son búsquedas coincidan con los valores de éstas para poder obtener la correspondencia con una consulta SQL.
Que las celdas numéricas no tengan formato (sin € ni separador “punto”).
Que los valores en las columnas tipo recurso sea un campo del objeto recurso para poder obtener la correspondencia con una consulta SQL.
	Preferiblemente, el valor coincidirá con el usuario con el que hacen login en Clarity.
Que los nombres de los departamentos coincidan con los dados de alta en Clarity. Si no, luego habrá que reemplazarlos manualmente.
Que rellenen obligatoriamente los atributos que son obligatorios en el alta de un proyecto, tanto los ocultos como los visibles.


A tener en cuenta en el fichero de salida (fichero que nos envía el cliente):

Que el formato sea UTF-8. Si se usa notepad++ usar la opción Encoding -> Convert to UTF-8 without BOM.
Que TODAS las celdas estén rellenas. Si no es así, una filas tendrán más columnas que otras y el algoritmo fallará (dentro del for siempre contemplamos el mismo número de columnas y cada columna corresponde a un atributo de proyecto).
Los campos tipo fecha habrá que formatearlos con ‘aaaa-mm-ddThh:mm:ss’

En el script GEL, se puede utilizar la función sql adjunta en el fichero "funcion sql ruta Completa al departamento hoja.sql" para obtener la ruta completa al departamento a partir de su nombre.
Antes de ejecutar el GEL, considerar qué procesos deseamos que se lancen, teniendo en cuenta que se lanzaran todos los que tengan por condición de inicio automático “Crear”.


Contenido del fichero "funcion sql ruta Completa al departamento hoja.sql":

`/*`
	`El padre es PRESIDENCIA`
	`Empezamos por la variable departamento_ejecutor y consultamos el padre anidadamente hasta llegar a PRESIDENCIA `
	`(parent department id=null) `
	`Necesitamos parent_department y short_description=nombreDepartamento`
	`Concatenamos el hijo por la izquierda de la manera valorNuevo = padreActual + '/' + hijo`
	`La ruta completa es: /PRESIDENCIA/hijoN`
	
	`WHILE (expresion) LOOP`
	`— Instrucciones`
	`END LOOP;`
	
	`SELECT adif_ruta_completa_dep(nombreHijo) ruta from dual;`
	`devuelve en ruta la ruta completa de la obs ejecutora`
	

`*/`
`create or replace`
`FUNCTION adif_ruta_completa_dep (nombreHoja IN VARCHAR2) RETURN VARCHAR2 IS`
 `id_padre NUMBER:=0;`
 `rutaCompleta VARCHAR2(32767):=;`
 `padre VARCHAR2(32767);`
 `hijo VARCHAR2(32767):= nombrehoja;`
 
`BEGIN`

	`WHILE (id_padre) IS NOT NULL`
	`LOOP`
	`SELECT`
	`short_description,parent_department_id INTO padre,id_padre `
	`FROM`
	`odf_department_v2`
	`WHERE odf_pk=`
	`(`
	`SELECT`
	`parent_department_id`
	`FROM`
	`odf_department_v2`
	`WHERE`
	`short_description=hijo`
	`);`
	`rutaCompleta:= padre || '/' || rutaCompleta;`
 `hijo:=padre;`
 
	`END LOOP;`
	`rutaCompleta:='/' || rutaCompleta || nombrehoja;`
 `return rutaCompleta;`
`END;`

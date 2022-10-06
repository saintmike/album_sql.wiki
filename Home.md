Este es un ejercicio para generar una BD con atomicidad

Puntos a resaltar

Modelo Relacional 

<img width="464" alt="image" src="https://user-images.githubusercontent.com/33880210/194431607-5978005c-2b2c-42ce-b5e8-001ef9a78348.png">

Atomicidad - Sobre los SP's se maneja la profundidad de datos al querer insertar, actualizar o eliminar algun registro

Diccionario de datos:

# Tabla fotografia 
<html>
<head>

</head>
<body lang="es-MX">

  | Columnas | Tipo 			de dato | descripción | Restricción
-- | -- | -- | -- | --
PK | Id_fotografia | Int | Identificador 			único de la fotografía | NOT 			NULL, IDENTITY,AUTO INCREMENT
FK | Id_documento | Int | Asigna 			a las fotografías la categoría a la cual pertenece | NOT 			NULL
  | Archivo_comprimido | longblob | Almacenamiento 			de las imágenes | NOT 			NULL
  | Nombre_fotografia | NVARCHAR2(250) | Descripcion 			del objeto | NOT 			NULL
  | Ruta_archivo | NVARCHAR2(250) | Ruta 			del objeto | NOT 			NULL
  | Nombre_descripcion | NVARCHAR2(250) | descripción 			de los elementos del objeto. | NULL


</body>
</html>

fotografía contiene la lista de las fotografías almacenadas y detalle de características propias. 			
Relación: Fotografía detalle, fotografía log y documento


# Tabla fotografía detalle
<html>
<head>
</head>
<body lang="es-MX" >


  | Columnas | Tipo 			de dato | descripción | Restricción
-- | -- | -- | -- | --
PK | Id_fotografia_detalle | Int | Identificador 			único del detalle | NOT 			NULL, IDENTITY AUTO INCREMENT
FK | Id_fotografia | Int | Identificador 			de fotografía | NOT 			NULL
  | Versión_fotografia | NVARCHAR2(50) | Versión 			de la fotografía almacenada | NULL
  | Fecha_creacion | DATE 			TIME | Fecha 			de creación de la fotografía | NOT 			NULL
  | Fecha_modificacion | DATE 			TIME | Fecha 			de modificación | NULL
  | Extensión_fotografía | NVARCHAR2(50) | Extension 			de la imagen | NOT 			NULL

</body>
</html>

La tabla contiene detalles de las fotografías almacenadas como tipo de imagen, fecha de creación y fecha de modificación.
<br>Relación: fotografía log y fotografía


# tabla fotografia_logs
<html>
<head>
</head>
<body lang="es-MX">


  | Columnas | Tipo 			de dato | descripción | Restricción
-- | -- | -- | -- | --
PK | Id_fotografia_log | Int | Identificador 			único del log | NOT 			NULL, IDENTITY AUTO INCREMENT
FK | Id_fotografia | Int | Identificador 			único de la fotografia | NOT 			NULL
FK | Id_fotografia_detalle | Int | Identificador 			único del detalle fotografía | NOT 			NULL
  | Fecha_creacion | DATE 			TIME | Fecha 			de creación de la imagen | NOT 			NULL
  | Fecha_modificacion | DATE 			TIME | Fecha 			de modificación de la imagen | NULL
  | Extension_fotografia | NVARCHAR2(50) | Formato 			de la imagen | NOT 			NULL
  | Tipo_modificacion | NVARCHAR2(50) | Altas 			bajas cambios | NULL
</body>
</html>

La tabla contiene un histórico de cambios realizados en las imágenes, como altas bajas y cambios. 
<br>Relación: Fotografía detalle



# Tabla documento
<html>
<head>
</head>
<body lang="es-MX">
  | Columnas | Tipo 			de dato | descripción | Restricción
-- | -- | -- | -- | --
PK | Id_documento | Int | Id 			del documento | NOT 			NULL, IDENTITY AUTO INCREMENT
FK | Id_album | Int | Id 			del documento | NOT 			NULL
FK | Id_categoria | Int | Id 			categoría | NOT 			NULL
  | Descripción_categoria | NVARCHAR2(50) | Descripción 			de la categoría | NULL
</body>
</html>
Tabla documento contiene detalles de la fotografía intermediaria entre catálogos Album y categorías

# Tabla Album
<html>
<head>
</head>
<body lang="es-MX">


  | Columnas | Tipo 			de dato | descripción | Restricción
-- | -- | -- | -- | --
PK | Id_album | Int | Id 			del álbum | NOT 			NULL, IDENTITY AUTO INCREMENT
  | Nombre_album | NVARCHAR2(50) | descripción 			breve | NOT 			NULL
  | Descripcion | NVARCHAR2(50) | Descripción 			del álbum detallada | NULL
</body>
</html>
La tabla contiene los álbumes existentes 
<br>Relación: 1:N Tabla documento


Tabla Categoria
<html>
<head>
</head>
<body lang="es-MX">


  | Columnas | Tipo 			de dato | descripción | Restricción
-- | -- | -- | -- | --
PK | Id_categoria | Int | Identificador 			único de la categoría | NOT 			NULL, IDENTITY AUTO INCREMENT
  | Nombre_categoria | NVARCHAR2(50) | Nombre 			de la lista de categorias | NOT 			NULL
  | Descripcion | NVARCHAR2(50) | Descripción 			de la categoría | NULL


</body>
</html>
La tabla de categoría es un catálogo con las categorías disponibles (ejemplo, familia, amigos, selfies, lugares, etc.)
<br>Relación : N:M Tabla documento



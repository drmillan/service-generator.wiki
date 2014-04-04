## Proyectos generados

Bastará con un simple `rake generate:ws` para generar la versión más actualizada. 

El Rakefile buscará el archivo en los siguientes lugares (por orden):

1. El directorio raíz donde está el Rakefile.
2. Dentro del repositorio [service-definitions](https://github.com/mobivery/service-definitions).

Lo normal será tenerlo en el repositorio, pero para proyectos personales o iteraciones rápidas es recomendable el primer caso.

## Ejecución directa

### Listado de parámetros

| Parámetro                | Plataforma    | Requerido?   | 
| ------------------------ |:-------------:| ------------:| 
| -f *definición.xml*      | Todas         | Sí           | 
| -pn *NombreProyecto*     | Todas         | Sí           | 
| -package *com.project*   | Todas         | Sí           | 
| -iVersion *iOSVersion*   | iOS           | Sí (iOS)     | 
| -iOutput */ruta/ios/*    | iOS           | Sí (iOS)     | 
| -aVersion *AndroidVers*  | Android       | Sí (Android) | 
| -aOutput */mi/android*   | Android       | Sí (Android) | 
| -staticPackage *mi.cosa* | Android       | No (Android) | 

### Parámetros

### `-f /mi/ruta/mi_proyecto.xml`

Indica la ruta en disco donde se encuentra el archivo de definición de servicios.

### `-pn NombreDeProyecto`

Nombre del proyecto, que usaremos para inyectar los comentarios de autoría en el código (javadoc y demás), además de usarse para otras nomenclaturas internas.

### `-package com.my.package`

Package / Bundle name del proyecto. Se usa sobretodo en los proyectos Android pero es requerido para ambas versiones.

### `-iVersion x.y`, `aVersion x.y`

Indicamos el número de versión de la plantilla que se va a usar para generar.

### `-iOutput /my/dir`, `aOutput /my/dir`

Indicamos el directorio donde se va a generar el código tras procesar las plantillas.

### `-staticPackage com.my.package`

Este parámetro sólo tiene utilidad en Android. Indicamos el package que se va a utilizar para las clases estáticas. Por defecto es "com.mobivery", pero para proyectos personales u otros requerimientos, podemos especificar otro package y se crearán directorios físicos adecuados. 
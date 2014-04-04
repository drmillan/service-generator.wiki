## Introducción

Queremos hacer automático todo aquello referido al acceso a servicios REST que sea mecánico y aburrido. Por eso hemos desarrollado este generador de código.

### Versiones actuales de las plantillas

* iOS: 7.0
* Android: 5.0

### Objetivo

Reducir nuestro tiempo de desarrollo en todas las operaciones repetitivas y monótonas que tengan que ver con el acceso a servicios REST en iOS y Android, y obtener beneficios con poco o ningún coste sobre los datos. 

### Estado de la documentación

La documentación está en desarrollo en este momento. 

### Requisitos e instalación

* Ruby 1.9.3 en adelante. Puedes consultar la versión instalada con `ruby -v`.
* Instalar la gema "bundler", y ejecutar `bundle install` en el directorio raíz del generador.

## Características

* Tratamiento de mensajes GET, POST (con versión JSON), PUT (con versión JSON) y DELETE. 
* Separación estricta en capas Model (DAO y DTO) / Logic.
* Soporte al cacheado de mensajes.
* Soporte HTTP / HTTPS (aceptar todo) / HTTPS (certificados específicos). 
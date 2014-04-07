Los DAO y los BaseDTO son clases que se generan en cada ejecución del generador de servicios, así que se sobreescriben siempre. Hay que evitar meter código ahí. 

## BaseDTO

Es el DTO que contiene la representación exacta de lo indicado en el fichero de definición de servicios. 

Posee una serie de interfaces/protocolos implementados para dar mejor funcionalidad, que no hace falta que el programador implemente:

* **Android**: **equals/hashCode** para que dos objetos con los mismos valores se interpreten como iguales en estructuras de datos complejas, **Parcelable** para poder pasar dentro de intents. Se implementan todos en un mismo archivo fuente, de nombre `NombreDeProyectoBundleDTO.java`. 
* **iOS**: implementación de **NSCopying** y **NSMutableCopying** para poder hacer copias de los valores de un objeto, implementación de **NSCoding** para poder serializar/deserializar a disco o a NSUserDefaults, **isEqual/hash** para que dos objetos con mismos valores sean iguales en estructuras de datos.

## DTO (heredados)

Se pueden usar para extender funcionalidad de los DTO base. Internamente, todas las llamadas a los servicios o accesos que se hacen del código generado se hacen en base a estas clases, no a sus clases padre BaseDTO. 

Son clases que heredan de los BaseDTO, en las cuales podemos añadir funcionalidad en nuevos métodos o incluso guardar más información si así lo quisiéramos.

Poseen todas las propiedades explicadas en los BaseDTO referentes a igualdad o mutabilidad. Además, en Android también son clases **Parcelable** en sí mismas.

## DAO

Son las clases encargadas de serializar y deserializar cada DTO a JSON. Se usan internamente a la hora de llamar a los servicios, por lo que normalmente no se utilizan en el código de las aplicaciones por los desarrolladores.
## BaseLogic

El código de acceso a red, las llamadas a serializar / deserializar y todo lo demás se hace en estas clases singleton. Se generan en cada invocación del generador de servicios, por lo que no se debe incluir código aquí sino en las clases Logic. 

También contiene los getters / setters para el cacheado, por si quisiéramos especificar un sistema de caché.

## Logic

Estos singleton heredan de BaseLogic, y pueden sobreescribir las funcionalidades para añadir nuevos comportamientos. 

Las clases Task llaman a las clases Logic. 

En **Android** estas clases hacen las llamadas de forma síncrona, por lo que siempre se tienen que se ejecutar en un hilo diferente al de pintado. Idealmente las clases Task se encargan de esto, pero en el caso de querer encadenar varias llamadas seguidas deberá hacerse manualmente. 

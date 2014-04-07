* [Protocol](#protocol)
* [Message](#message) ([Request](#request), [Response](#response) y [Url](#url))
* [Type](#type)
* [Field](#field)

## Protocol

Todo el contenido de dentro de una definición de servicios se integra dentro del tag `<protocol>`. Por convenio, se pone siempre el array de mensajes `<messages>` y después el array de tipos complejos `<types>`.

El esqueleto de una definición de servicios es el siguiente.

```xml
<protocol [OPCIONES_PROTOCOL]>
        <messages>
            <!-- LISTADO DE MENSAJES DE LA APP -->
            <message [ATRIBUTOS_MESSAGE]>
                <urlPattern>
                    <url [ATRIBUTOS_URL]/>
                </urlPattern>
                <request [ATRIBUTOS_REQUEST]>
                    <field [ATRIBUTOS_FIELD]/>
                    [...]
                </request>
                <response [ATRIBUTOS_RESPONSE]>
                    <field [ATRIBUTOS_FIELD]/>
                    [...]
                </response>
            </message>
            [...]
        </messages>
        <types>
            <!-- LISTADO DE TIPOS DE LA APP -->
            <type [ATRIBUTOS_TYPE]>
                <field [ATRIBUTOS_FIELD]/>
                [...]
            </type>
        </types>
    </protocol>
```

## Message 

Se encapsulan dentro del array `<messages>`.
El esqueleto básico de un objeto Message es el siguiente:

```xml
<message [ATRIBUTOS_MESSAGE]>
  <urlPattern>
    <url [ATRIBUTOS_URL]/>
  </urlPattern>
  <request [ATRIBUTOS_REQUEST]>
    <field [ATRIBUTOS_FIELD]/>
    [...]
  </request>
  <response [ATRIBUTOS_RESPONSE]>
    <field [ATRIBUTOS_FIELD]/>
    [...]
  </response>
</message>
```

Ejemplo:

```xml
<message name="getNearGasStations" service="GasStations" method="getNearGasStations" description="Devuelve las gasolineras que hay en la posicion que se pasa como parametro" type="PostJSON">
  <urlPattern>
    <url address="${kGasAllServerUrl}/stations/getNearGasStations" />
  </urlPattern>
  <request type="NearGasStationsRequestDTO">
    <field name="latitude" serviceName="latitude" type="double" description="Latitud de la posicion sobre la que mostrar gasolineras" />
    <field name="longitude" serviceName="longitude" type="double" description="Longitud de la posicion sobre la que mostrar gasolineras" />
    <field name="gasStationToShow" serviceName="gasStationToShow" type="string" description="Opcion que indica cuantas gasolineras debe devolver el servicio" />        
    <field name="networksID" serviceName="networksID" type="string*" description="Array de IDs de redes de gasolineras filtradas que no se deben devolver" />
    <field name="favoritesID" serviceName="favoritesID" type="string*" description="Array de IDs de las gasolineras favoritas a devolver actualziadas junto con el resto. Independientemente de cualquier otro criterio (filtros, numero de gasolineras, etc)" />
  </request>
  <response type="NearGasStationsResponseDTO">
    <field name="gasStations" serviceName="gasStations" type="GasStationDTO*" description="Gasolineras cercanas a la posicion enviada"/>
  </response>
</message>
```
#### name

Nombre único del servicio 

#### service

Grupo de servicios al que pertenece (varios mensajes con mismo service generarán la lógica en el mismo fichero)

#### method

Nombre del método para acceder al servicio

#### description [Opcional] 

Descripción del mensaje, comentario en documentación

#### type

Tipo del mensaje. Valores posibles: Put, Get, Post, Delete, PostJSON, PutJSON

### Url

La url del entrypoint rest. Se encapsula en un mensaje `<urlAddress>`.

Ejemplo:

```xml
<urlPattern>
  <url address="${kGasAllServerUrl}/stations/getNearGasStations" />
</urlPattern>
```

#### address

La dirección con la que se accede al servicio.

La url de acceso al servicio puede contener parámetros, que estarán definidos con el formato `${nombreParametro}`, estos parámetros se sustituirán por el valor del mismo en las propiedades de sistema (`System.getProperty`) en Android, y como un `#define kNombreParametro` en iOS.

Si no se encuentran los parámetros en ese nivel, se consultan entre las propiedades del objeto utilizado en la petición (fields pertenecientes al request).

### Request

Un tipo especial, que se pasará al servicio. Dentro del tag, se inyectan objetos [Field](#field) que definen los distintos parámetros que se le pasan al servicio.

Ejemplo:
```xml
<request type="NearGasStationsRequestDTO">
  <field name="latitude" serviceName="latitude" type="double" description="Latitud de la posicion sobre la que mostrar gasolineras" />
  <field name="longitude" serviceName="longitude" type="double" description="Longitud de la posicion sobre la que mostrar gasolineras" />
</request>
```

#### type

Nombre del DTO en el código generado

#### typeRef

True si este DTO no debe ser generado por ser definido en el bloque de [types](#type).

### Response

El tipo raíz que devuelve el servicio. 

```xml
<response type="NearGasStationsResponseDTO">
  <field name="status" type="boolean" description="Valor de estado" />
  <field name="gasStations" serviceName="gas_stations" type="GasStationDTO*" description="Gasolineras cercanas a la posicion enviada"/>
</response>
```

#### type

Nombre del DTO en el código generado.

#### typeRef

True si este DTO no debe ser generado por ser definido en el bloque de [types](#type).

## Type

Se encapsulan dentro del array `<types>`. 

Ejemplo:

```xml
<type name="GasolinePriceDTO">
  <field name="gasID" serviceName="gasID" type="string" description="ID de la gasolina"/>
  <field name="price" serviceName="price" type="double" description="Precio de la gasolina"/>
  <field name="updateDate" serviceName="updateDate" type="string" description="Fecha (dd/mm/aaaa) de la ultima vez que se actualizo el precio de esta gasolina desde la web del ministerio"/>
</type>
```

#### name

Nombre del tipo (Es el nombre que tendrá el DTO generado).

## Field

Campo que define cada elemento de los tipos, las peticiones o las respuestas al servidor. 

Ejemplo:

```xml
  <field name="gasStations" serviceName="gas_stations" type="GasStationDTO*" description="Gasolineras cercanas a la posicion enviada"/>
  <field name="statusCode" serviceName="status_code" type="int" description="Codigo de estado"/>
```

#### name
 
Nombre del campo (Nombre de la propiedad en el DTO generado)

#### serviceName

Nombre del campo en el servicio (Nombre de la propiedad en el DTO generado)

#### type

Tipo del campo, los tipos pueden ser :<br>
- básicos: int, String, long, float, double, boolean, file (sólo válido en requests, usado para envíos de archivos multipart)
- compuestos: nombres de tipos definidos en Types.
- Arrays: se utiliza el nombre del tipo (base o compuesto) seguido de `*`.

#### description [Opcional] 

Comentario que tendrá el campo en código fuente o en la documentación.
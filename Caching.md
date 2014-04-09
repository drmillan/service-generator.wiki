El generador de servicios cuenta con un sistema de cacheado basado en los objetos `request` que para valores iguales en todos sus campos, nos permite recuperar un objeto `response` almacenado con anterioridad en otra petición. El cacheado se hace por método de servicios.

Por defecto no hay ningún cacheado activo para ninguna llamada. Esto se tiene que configurar explícitamente para cuando se quiera utilizar. 

Lo ideal suele ser crear los sistemas de cacheados propios tal y como se prefiera para el proyecto en cuestión, si bien hay incluidos una serie de cacheados predefinidos en memoria y en disco ilimitados o con tiempo de expiración que se pueden usar o extender fácilmente.

### Android

#### Asignar un cacheado a una llamada a servicios

Cada método de cada servicio tiene su propio objeto de caché. Si el método en cuestión se llamase, por ejemplo, "GetStopsFromStop" en el servicio "EmtGEO", tenemos un `getGetStopsFromStopCache` y `setGetStopsFromStopCache` disponibles para consultar el sistema de caché e interactuar con él. 

Lo recomendable para añadir un sistema de caché a una llamada es llamar al setter de caché de ese método desde el constructor privado de las clases Logic heredadas.

Por ejemplo, para el caso anteriormente dado:

```java
private EmtGEOLogic() {
  // Disk cache for stops from stop, expires in 24h
  setGetStopsFromStopCache(
    new LimitedAgeUnlimitedDiskCache<GetStopsFromStopRequestDTO, GetStopsFromStopResponseDTO>(
      new ServiceGeneratorDTOMarshal<GetStopsFromStopResponseDTO>(GetStopsFromStopResponseDTO.class, GetStopsFromStopResponseDAO.class),
        new File(App.getInstance().getCacheDir(), "stops_from_stop"),
        Const.ONE_DAY_IN_MILLIS
      )
  );
  
  // Disk cache for stops for a line, expires in 24h
  setGetStopsLineCache(
    new LimitedAgeUnlimitedDiskCache<GetStopsLineRequestDTO, GetStopsLineResponseDTO>(
      new ServiceGeneratorDTOMarshal<GetStopsLineResponseDTO>(GetStopsLineResponseDTO.class, GetStopsLineResponseDAO.class),
      new File(App.getInstance().getCacheDir(), "stops_line"),
      Const.ONE_DAY_IN_MILLIS
      )
  );  
}
```

Estas llamadas proporcionarían un cacheado en disco con validez de 1 día, que se guardaría en los directorios "stops_line" / "stops_from_stop" correspodientes, y que se trata de 

#### Invalidar un resultado

#### Sistemas de caché disponibles

#### Cómo implementar un sistema de caché custom

### iOS

#### Asignar un cacheado a una llamada a servicios

#### Invalidar un resultado

#### Sistemas de caché disponibles

#### Cómo implementar un sistema de caché custom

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

Estas llamadas proporcionarían un cacheado en disco con validez de 1 día, que se guardaría en los directorios "stops_line" / "stops_from_stop" correspondientes, y que se trata de objetos DTO del generador de servicios (de ahí el marshaller que se le pasa). 

Otro ejemplo, en este caso de cacheado en memoria:

```java
private NfcLogic() {
  // Memory cache for the app logon authCode, 1 hour tops
  setLogonAppWithWorkstationCache(
    new LimitedAgeMemoryCache<LogonAppWithWorkstationRequestDTO, LogonAppWithWorkstationResponseDTO>(
      new LruMemoryCache<LogonAppWithWorkstationRequestDTO, LogonAppWithWorkstationResponseDTO>(10),
      Const.ONE_HOUR_IN_MILLIS
    )
  );

  // Memory cache for the app list without time expiration
  setGetListAppsCache(    
    new LruMemoryCache<GetListAppsRequestDTO, GetListAppsResponseDTO>(10)
  );
}
```

En este ejemplo, se guarda en un LruCache en memoria por tiempo máximo de 1 hora el resultado en el servicio LogonAppWithWorkstation. Además se guarda en una LruCache de 10 entradas máximo por tiempo ilimitado (hasta que el garbage collector diga lo contrario) el valor del servicio GetListApps.

#### Invalidar un resultado

Hay que tener en cuenta que el generador de servicios desconoce si un resultado de un DTO es válido para nosotros o no (por ejemplo, si devolviese un DTO con el campo `"status": "fail"` y un mensaje de error), y puede ocurrir que estemos cacheando valores que realmente no nos valen.

En estas situaciones tenemos dos posibles cursos de acción. 

* Podemos invalidar directamente nosotros en el código desde donde hayamos hecho la llamada al servicio el resultado. Nos bastará con tener a mano el request con el que hemos hecho la petición, y invocar a `remove` en el objeto caché pasándoselo como parámetro.

Ejemplo real:

```java
GetStopsFromStopRequestDTO request = new GetStopsFromStopRequestDTO();
request.setIdStop(stopId);
request.setStatistics("");
request.setRadius(STOP_DETAIL_RADIUS);
new GetStopsFromStopTask(this).execute(request, new TaskListener<GetStopsFromStopRequestDTO, GetStopsFromStopResponseDTO>() {
  @Override
  public void onServiceResponse(GetStopsFromStopRequestDTO request, GetStopsFromStopResponseDTO response, ResponseInfo responseInfo) {
    if (response != null && response.getStops() != null && response.getStops().size() > 0) {
      // Do stuff [ ... ]      
    } else {
      // Remove ourselves from cache because this is uninteresting
      EmtGEOLogic.getInstance().getGetStopsFromStopCache().remove(request);
    }
  }
  
  @Override
  public void onServiceError(GetStopsFromStopRequestDTO request, Exception ex) {
    // Silently fail
  }
});
}
```

* Podemos usar el hook `Object cacheHit(String logic, String method, Object request, Object response);` detectando las condiciones de error de un determinado servicio y devolviendo `null`. Por ejemplo, si en todos los servicios tenemos un campo `status` podemos obtener el método `getStatus()` usando introspección, llamándolo, y comprobando que el resultado es OK o no. En caso de que no lo fuera, devolvemos null y se acabó. 

```java
public Object cacheHit(String logic, String method, Object request, Object response) {
  try {
    Method getStatusMethod = response.getClass().getMethod("getStatus");
    String successValue = (String)getStatusMethod.invoke(response, String.class);
    if (!"ok".equals(successValue)) {
      return null;
    }
  } catch (Exception ignored) { }
  return response;
}
```
#### Sistemas de caché disponibles

##### Memoria

###### UnlimitedMemoryCache

Se almacenan en memoria las respuestas hasta que el sistema operativo limpie los datos y esto desaparezca.

###### UnlimitedWeakMemoryCache

Se almacenan en memoria referencias débiles a los objetos response.

###### LruMemoryCache

Se almacenan en memoria tantos objetos como indiquemos de máximo, y se mantendrán vivos los que sobrevivan a la purga de objetos usando un algoritmo LRU.

###### LimitedAgeMemoryCache

Le pasamos como parámetro cualquiera de los otros sistemas de caché en memoria, y además añadimos el valor en milisegundos de validez que queramos darle a esos datos. Pasado ese tiempo, los valores almacenados serán marcados como inválidos.

##### Disco

###### UnlimitedDiskCache

Se almacenan los datos serializados en el subdirectorio indicado en los parámetros, dentro de los directorios de la caché. 

###### LimitedAgeUnlimitedDiskCache

Usa internamente UnlimitedDiskCache, y le añade un tiempo de expiración a los datos indicado en milisegundos.

#### Cómo implementar un sistema de caché custom

Para implementar un cacheado custom, debemos crear una clase que implemente el interfaz `CacheInterface`.

```java
public interface CacheInterface<T, Q> {
    public void put(T request, Q response);
    public Q get(T request);
    public void remove(T request);
    public Collection<T> keys();
    public void clear();
}
```

Siendo T el tipo de datos del objeto request y Q el tipo de datos del objeto response.

### iOS

#### Nuevo sistema de cacheado

Las llamadas a los servicios incluyen el parámetro opcional **"defaultCacheOptions"** que nos permitirá especificar el tipo de caché que queremos utilizar. Los tipos disponibles son:

 * ServiceGeneratorCacheOptionNoCache: sin cacheado.
 * ServiceGeneratorCacheOptionMemoryOnly: deshabilita caché en disco.
 * ServiceGeneratorCacheOptionRefresh: si hay datos cacheados, el bloque de respuesta será llamados con la respuesta cacheada y luego con la respuesta final actualizada.

Además, la respuesta del servicio nos devolverá el parámetro **"ServiceGeneratorCacheType cacheType"**, que indica si la respuesta estaba cacheada o no:

 * ServiceGeneratorCacheTypeNone: la respuesta no estaba cacheada.
 * ServiceGeneratorCacheTypeDisk: la respuesta estaba cacheada en disco.
 * ServiceGeneratorCacheTypeMemory: la respuesta estaba cacheada en memoria;
 * ServiceGeneratorCacheTypeUnknown: la respuesta estaba cacheada en un sistema desconocido.

#### Antiguo sistema de cacheado

##### Asignar un cacheado a una llamada a servicios

Cada método de cada servicio tiene su propio objeto de caché. Si el método en cuestión se llamase, por ejemplo, "GetStopsFromStop" en el servicio "EmtGEO", tenemos una property `cacheGetStopsFromStop` con la que podemos interactuar.

Lo recomendable para añadir un sistema de caché a una llamada es llamar al setter de esa propiedad desde el constructor privado de las clases Logic heredadas.

Por ejemplo, para el caso anteriormente dado:

```objective-c
// Get the shared instance and create it if necessary.
+ (EmtGEOLogic *)sharedInstance {    
  static dispatch_once_t onceQueue;
  static EmtGEOLogic *instance = nil;    
  dispatch_once(&onceQueue, ^{ instance = [[self alloc] init]; });
  return instance;
}

- (id)init {
  self = [super init];
  if (self) {
    // Init caching strategies
    self.cacheGetStopsFromStop = [LimitedAgeUnlimitedDiskCache cacheWithDirectory:@"stops_from_stop" maximumAgeInSeconds:ONE_DAY_IN_SECONDS];
    self.cacheGetStopsLine = [LimitedAgeUnlimitedDiskCache cacheWithDirectory:@"stops_line" maximumAgeInSeconds:ONE_DAY_IN_SECONDS];
  }
  return self;
}
```

##### Invalidar un resultado

Hay que tener en cuenta que el generador de servicios desconoce si un resultado de un DTO es válido para nosotros o no (por ejemplo, si devolviese un DTO con el campo `"status": "fail"` y un mensaje de error), y puede ocurrir que estemos cacheando valores que realmente no nos valen.

En estas situaciones tenemos dos posibles cursos de acción. 

* Podemos invalidar directamente nosotros en el código desde donde hayamos hecho la llamada al servicio el resultado. Nos bastará con tener a mano el request con el que hemos hecho la petición, y invocar a `removeObjectForKey` en el objeto caché pasándoselo como parámetro.

* Podemos usar el hook `- (id)preprocessCacheHitForRequest:(id)request withCachedResponse:(id)cachedResponse onService:(NSString *)serviceName onMethod:(NSString *)methodName;` detectando las condiciones de error de un determinado servicio y devolviendo `nil`. Por ejemplo, si en todos los servicios tenemos un campo `status` podemos obtener la propiedad `myDTO.status` usando introspección y comprobando que el resultado es OK o no. En caso de que no lo fuera, devolvemos nil y se acabó. 

##### Sistemas de caché disponibles

###### Memoria

####### UnlimitedMemoryCache

Se almacenan en memoria las respuestas hasta que el sistema operativo limpie los datos y esto desaparezca.

####### LimitedAgeMemoryCache

Le pasamos como parámetro cualquiera de los otros sistemas de caché en memoria, y además añadimos el valor en segundos de validez que queramos darle a esos datos. Pasado ese tiempo, los valores almacenados serán marcados como inválidos.

###### Disco

####### UnlimitedDiskCache

Se almacenan los datos serializados en el subdirectorio indicado en los parámetros, dentro de los directorios de la caché. Se guardan bajo el directorio Library.

####### LimitedAgeDiskCache

Usa internamente UnlimitedDiskCache, y le añade un tiempo de expiración a los datos indicado en segundos.

##### Cómo implementar un sistema de caché custom

Para implementar un cacheado custom, debemos crear una clase que implemente el protocolo `Cache.h`.

```objective-c
#import <Foundation/Foundation.h>

@protocol Cache <NSObject>
// Put object into cache
- (void)setObject:(id)value forKey:(id)key;

// Retrieve object from cache
- (id)objectForKey:(id)key;

// Remove object from cache
- (void)removeObjectForKey:(id)key;

// Retrieve all keys
- (NSArray *)allKeys;

// Remove all elements
- (void)removeAllObjects;
@end
```
Los filtros o "hooks" son llamadas que se hacen desde la propia lógica autogenerada de consumir servicios para poder manipular estos datos desde zonas del código que pase por manos del desarrollador.

Hay definidos filtros de preprocesado y postprocesado de datos, así como gestión de contenidos cacheados o control de la serialización y deserialización JSON. 

Hay un archivo de hooks maestro, el NombreDeProyectoHelper, que se llamará siempre desde todos los servicios en todos sus pasos, pero también se pueden añadir filtros específicos por servicio. 

Añadir filtros específicos es idóneo en ciertos casos (aparte de tener la estructura del proyecto más aseada), por ejemplo, si tenemos todas las llamadas autenticadas vía OAuth2 bajo el mismo nombre de servicio (por ejemplo, un servicio llamado "Authenticated"), para así poder inyectar las cabeceras necesarias sólo en las llamadas que lo requieran. 

### Android

Los hooks están definidos en el archivo `FilterInterface.java`. 

En todos los servicios hay unos parámetros comunes, que son `logic` y `method`.
* `logic` es el nombre del servicio, tal cual está definido en el campo `service` del [XML de definición de servicios](https://github.com/mobivery/service-generator/wiki/Protocolo#message).
* `method` es el nombre del método del servicio dado que se va a llamar, definido en el campo `method` del [XML de definición de servicios](https://github.com/mobivery/service-generator/wiki/Protocolo#message).

```java
public interface FilterInterface {
  String preInjectURLParameters(String logic,String method,String url,Object request);
  String postInjectURLParameters(String logic,String method,String url,Object request);
  Object cacheHit(String logic, String method, Object request, Object response);
  void preExecute(String logic,String method,DefaultHttpClient client, HttpRequestBase request, CookieStore cookieStore, HttpContext context);
  void postExecute(String logic,String method,DefaultHttpClient client, HttpRequestBase request, HttpResponse response, CookieStore cookieStore);
  String preprocessResponse(String logic,String method,String responseString);
  DefaultHttpClient preprocessHttpClient(String logic,String method,DefaultHttpClient httpClient);
  JSONObject preProcessJSON(String logic,String method,JSONObject jsonObject);
}
```

Para más información sobre cómo usar un Hook custom para un tipo de servicio, lee la sección [Añadir filtros específicos por servicio](https://github.com/mobivery/service-generator/wiki/Hooks-custom#android).

#### Funciones

```java
String preInjectURLParameters(String logic,String method,String url,Object request);
```

Esta función recibe el objeto de request y la url a la que se va a efectuar la petición "en principio", sin haber sustituido los parámetros que hubiera en la url del estilo `${miParametro}`. Podemos inyectar nuevos parámetros en la url si queremos o cambiar los parámetros que haya.

En este punto, también se pueden inyectar parámetros en el propio objeto request sin tener que recurrir a la url. Por ejemplo, en EMT se inyectaron los identificadores y contraseñas de acceso a los servicios en todas las llamadas aquí.

De vuelta debemos pasar la misma url (tratada ya o dejándola tal cual) para que el sistema haga las sustituciones.

```java
String postInjectURLParameters(String logic,String method,String url,Object request);
```

Esta función se ejecuta cuando ya se han sustituido las variables en la URL por sus valores correspondientes. 

Es ideal para inyectar parámetros en la url, tales como firmado de API "apiSig" (como en el proyecto de Simyo o de Edenred).

De vuelta pasamos la url final a la que se hará la petición. Se devuelve "tal cual" si no queremos modificar nada.

```java
Object cacheHit(String logic, String method, Object request, Object response);
```

Esta función se ejecuta cuando hay un sistema de cacheado activo, y se ha encontrado un "hit" para nuestra request. Si queremos modificar algo en el DTO que devolverá (el que sale de la caché) debemos modificar el objeto `response` y devolverlo en la función.

Por defecto, hay que devolver `response`, ya esté tratado o no.

Si se devuelve `null` en vez del objeto `response` se cancela el cacheado, y se procede con la petición como si no hubiese encontrado nada en caché.

```java
DefaultHttpClient preprocessHttpClient(String logic,String method,DefaultHttpClient httpClient);
```

Este punto recibe un objeto DefaultHttpClient para que hagamos con él lo que queramos. Por defecto, el generador nos permite hacer llamadas seguras a servicios HTTPS bajo la política de aceptar todos los certificados.

Podemos cambiar cómo se gestionan los certificados pasando aquí un nuevo DefaultHttpClient que sea más acorde a nuestras necesidades. Para más información, puedes visitar la sección sobre [HTTPS y certificados](https://github.com/mobivery/service-generator/wiki/HTTPS-y-certificados). 

```java
void preExecute(String logic,String method,DefaultHttpClient client, HttpRequestBase request, CookieStore cookieStore, HttpContext context);
```

Esta función nos expone todos los objetos que van a usarse en la petición http que se va a efectuar. Podemos cambiar lo que queramos aquí. 

Es ideal para cambiar tiempos de timeout en la respuesta del servicio o inyectar cabeceras. En proyectos que usan OAuth2 o autenticaciones similares se han inyectado los parámetros en la cabecera en este punto.

También se puede manipular la petición a placer.

```java
void postExecute(String logic,String method,DefaultHttpClient client, HttpRequestBase request, HttpResponse response, CookieStore cookieStore);
```

En este punto ya se ha efectuado la llamada al servicio, y tenemos de vuelta el resultado en `response`. Podemos manipularlo antes de que se parsee y se extraigan los datos del HttpResponse.

```java
String preprocessResponse(String logic,String method,String responseString);
```

Una vez se ha pasado el contenido del HttpResponse a String, se llama a esta función. Aquí podemos manipular la string y devolverla con cambios si así lo deseamos.

Este punto es ideal para, por ejemplo, poner un resultado "fallido" en vez de dejar pasar un `null` si se diera el caso. 

```java
JSONObject preProcessJSON(String logic,String method,JSONObject jsonObject);
```

Una vez la String se ha convertido en JSONObject, podemos modificar el objeto aquí antes de pasárselo a los DAO que transformen el objeto en un DTO.

### iOS

Los hooks están definidos en `LogicFilter.h`.

En todos los servicios hay unos parámetros comunes, que son onService y onMethod.

* En `onService` recibimos el nombre del servicio, tal cual está definido en el campo `service` del [XML de definición de servicios](https://github.com/mobivery/service-generator/wiki/Protocolo#message).
* En `onMethod` recibimos el nombre del método del servicio dado que se va a llamar, definido en el campo `method` del [XML de definición de servicios](https://github.com/mobivery/service-generator/wiki/Protocolo#message)..

```objective-c
- (NSString *) preInjectURLParameters:(NSString *)url withObject:(NSObject *)obj onService:(NSString *)serviceName onMethod:(NSString *)methodName;
- (NSString *) postInjectURLParameters:(NSString *)url withObject:(NSObject *)obj onService:(NSString *)serviceName onMethod:(NSString *)methodName;
- (NSString *) escapeUrl:(NSString *)url onService:(NSString *)serviceName onMethod:(NSString *)methodName;
- (NSMutableURLRequest *)manageRequest:(NSMutableURLRequest *)request onService:(NSString *)serviceName onMethod:(NSString *)methodName;
- (NSString *) preprocessResponse:(NSString *)responseString onService:(NSString *)serviceName onMethod:(NSString *)methodName;
- (NSDictionary *) preprocessResponseAsDictionary:(NSDictionary *)responseDict onService:(NSString *)serviceName onMethod:(NSString *)methodName;
- (id)preprocessCacheHitForRequest:(id)request withCachedResponse:(id)cachedResponse onService:(NSString *)serviceName onMethod:(NSString *)methodName;
- (AFSecurityPolicy *) preprocessSecurityPolicy:(AFSecurityPolicy *)securityPolicy onService:(NSString *)serviceName onMethod:(NSString *)methodName;
- (UIView *) loadingViewForTasks;
```

Para más información sobre cómo usar un Hook custom para un tipo de servicio, lee la sección [Añadir filtros específicos por servicio](https://github.com/mobivery/service-generator/wiki/Hooks-custom#ios).

#### Funciones 

```objective-c
- (NSString *) preInjectURLParameters:(NSString *)url withObject:(NSObject *)obj onService:(NSString *)serviceName onMethod:(NSString *)methodName;
```

Esta función recibe el objeto de request `obj` y la url a la que se va a efectuar la petición "en principio", sin haber sustituido los parámetros que hubiera en la url del estilo `${miParametro}`. Podemos inyectar nuevos parámetros en la url si queremos o cambiar los parámetros que haya.

En este punto, también se pueden inyectar parámetros en el propio objeto request sin tener que recurrir a la url. Por ejemplo, en EMT se inyectaron los identificadores y contraseñas de acceso a los servicios en todas las llamadas aquí.

De vuelta debemos pasar la misma url (tratada ya o dejándola tal cual) para que el sistema haga las sustituciones.

```objective-c
- (NSString *) postInjectURLParameters:(NSString *)url withObject:(NSObject *)obj onService:(NSString *)serviceName onMethod:(NSString *)methodName;
```

Esta función se ejecuta cuando ya se han sustituido las variables en la URL por sus valores correspondientes. 

Es ideal para inyectar parámetros en la url, tales como firmado de API "apiSig" (como en el proyecto de Simyo o de Edenred).

De vuelta pasamos la url final a la que se hará la petición. Se devuelve "tal cual" si no queremos modificar nada.

```objective-c
- (NSString *) escapeUrl:(NSString *)url onService:(NSString *)serviceName onMethod:(NSString *)methodName;
```

En esta función se recibe la URL de acceso al servicio antes de ser escapada y urlencodeada, por si quisiéramos hacer un hash de la url antes de modificarla con el urlencodeo. 

```objective-c
- (NSMutableURLRequest *)manageRequest:(NSMutableURLRequest *)request onService:(NSString *)serviceName onMethod:(NSString *)methodName;
```

Esta función nos expone todos los objetos que van a usarse en la petición http que se va a efectuar. Podemos cambiar lo que queramos aquí. 

Es ideal para cambiar tiempos de timeout en la respuesta del servicio o inyectar cabeceras. En proyectos que usan OAuth2 o autenticaciones similares se han inyectado los parámetros en la cabecera en este punto.

```objective-c
- (id)preprocessCacheHitForRequest:(id)request withCachedResponse:(id)cachedResponse onService:(NSString *)serviceName onMethod:(NSString *)methodName;
```

Esta función se ejecuta cuando hay un sistema de cacheado activo, y se ha encontrado un "hit" para nuestra request. Si queremos modificar algo en el DTO que devolverá (el que sale de la caché) debemos modificar el objeto `cachedResponse` y devolverlo en la función.

Por defecto, hay que devolver `cachedResponse`, ya esté tratado o no.

Si se devuelve `nil` en vez del objeto `cachedResponse` se cancela el cacheado, y se procede con la petición como si no hubiese encontrado nada en caché.

```objective-c
- (AFSecurityPolicy *) preprocessSecurityPolicy:(AFSecurityPolicy *)securityPolicy onService:(NSString *)serviceName onMethod:(NSString *)methodName;
```

Por defecto, en AFSecurityPolicy se van a admitir todos los certificados SSL. Si queremos un tratamiento más granular sobre los mismos para sólo admitir los de confianza o uno en particular, debemos modificar el objeto `securityPolicy` y devolverlo en esta función.

```objective-c
- (NSString *) preprocessResponse:(NSString *)responseString onService:(NSString *)serviceName onMethod:(NSString *)methodName;
```

Una vez se ha pasado el contenido de la respuesta del servidor a NSString, se llama a esta función. Aquí podemos manipular la string y devolverla con cambios si así lo deseamos.

Este punto es ideal para, por ejemplo, poner un resultado "fallido" en vez de dejar pasar un `null` si se diera el caso. 

```objective-c
- (NSDictionary *) preprocessResponseAsDictionary:(NSDictionary *)responseDict onService:(NSString *)serviceName onMethod:(NSString *)methodName;
```

Una vez la NSString se ha convertido en un NSDictionary via el deserializador JSON de iOS, podemos modificar el objeto aquí antes de pasárselo a los DAO que transformen el objeto en un DTO.

```objective-c
- (UIView *) loadingViewForTasks;
```

Vista bloqueante de carga para las operaciones de red. Si queremos desactivarla, aquí debemos devolver `nil`. Si no, existe una implementación por defecto de un spinner.
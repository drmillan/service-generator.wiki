Los filtros o "hooks" son llamadas que se hacen desde la propia lógica autogenerada de consumir servicios para poder manipular estos datos desde zonas del código que pase por manos del desarrollador.

Hay definidos filtros de preprocesado y postprocesado de datos, así como gestión de contenidos cacheados o control de la serialización y deserialización JSON. 

Hay un archivo de hooks maestro, el NombreDeProyectoHelper, que se llamará siempre desde todos los servicios en todos sus pasos, pero también se pueden añadir filtros específicos por servicio. 

Añadir filtros específicos es idóneo en ciertos casos (aparte de tener la estructura del proyecto más aseada), por ejemplo, si tenemos todas las llamadas autenticadas vía OAuth2 bajo el mismo nombre de servicio (por ejemplo, un servicio llamado "Authenticated"), para así poder inyectar las cabeceras necesarias sólo en las llamadas que lo requieran. 

### Android

Los hooks están definidos en el archivo `FilterInterface.java`.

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

### iOS
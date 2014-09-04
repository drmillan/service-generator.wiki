Los Task son los encargados de la ejecución asíncrona de las llamadas de networking. Son las clases que deben invocarse desde el código de los Controllers / Activities, ya que tienen unos callbacks muy útiles que se ejecutan ya directamente en el hilo de pintado ideales para mostrar los resultados recuperados de la llamada a servicios.

### Android

#### A partir de la versión 6 de la plantilla

Los tasks ahora se pueden ejecutar desde un Fragment, Service, Activity... desde donde sea. Se han desacoplado de Activity.

```java
GetNodesLinesRequestDTO request = new GetNodesLinesRequestDTO();
request.setNodes(stopId);
GetNodesLinesTask.build().execute(request, new TaskListener<GetNodesLinesRequestDTO, GetNodesLinesResponseDTO>() {
  @Override
  public void onServiceResponse(GetNodesLinesRequestDTO request, GetNodesLinesResponseDTO response, ResponseInfo responseInfo) {
    if (response != null) {
      showData(response);
    } else {
      Toast.makeText(StopDetailActivity.this, R.string.stop_detail_service_error, Toast.LENGTH_LONG).show();
    }
  }
  
  @Override
  public void onServiceError(GetNodesLinesRequestDTO request, Exception ex) {
    Toast.makeText(StopDetailActivity.this, R.string.common_service_error, Toast.LENGTH_LONG).show();
  }
});
```

En Android tenemos la posibilidad también de pasar parámetros extra a las clases Task. Por ejemplo, tenemos un callback para controlar qué hacer antes de ejecutar el código en segundo plano y después, ideal para mostrar / ocultar una vista de carga. El interfaz en cuestión es `OnLoadingListener`.

Existen clases por defecto con los casos típicos. Por ejemplo, si queremos mostrar/ocultar un control guardado en la variable `progressBar` podemos usar la llamada de esta manera (el TaskListener lo podríamos añadir también, claro):

```java
GetNodesLinesTask.build().loadingListener(new ShowHideLoading(progressBar)).execute(request);
```

Por supuesto, también te puedes implementar tu propia clase que implemente `OnLoadingListener` y usarla a placer.

#### Templates legacy
```java
GetNodesLinesRequestDTO request = new GetNodesLinesRequestDTO();
request.setNodes(stopId);
new GetNodesLinesTask(this).execute(request, new TaskListener<GetNodesLinesRequestDTO, GetNodesLinesResponseDTO>() {
  @Override
  public void onServiceResponse(GetNodesLinesRequestDTO request, GetNodesLinesResponseDTO response, ResponseInfo responseInfo) {
    if (response != null) {
      showData(response);
    } else {
      hideLoading();
      Toast.makeText(StopDetailActivity.this, R.string.stop_detail_service_error, Toast.LENGTH_LONG).show();
    }
  }
  
  @Override
  public void onServiceError(GetNodesLinesRequestDTO request, Exception ex) {
    hideLoading();
    Toast.makeText(StopDetailActivity.this, R.string.common_service_error, Toast.LENGTH_LONG).show();
  }
});
```

En Android tenemos la posibilidad también de pasar parámetros extra al Task, para indicarle un layout de una vista de carga (bloqueante) y que se ponga automáticamente en pantalla mientras sea necesario. 

Con el constructor:
```java
public MyServiceMethodTask(Activity activity,int loadingView,int progressText, int loadingText)
```
de cada servicio podemos definir qué layout de vista de carga mostrar, y si éste tuviera un porcentaje de progreso, poner la id de la string definida en progressText como texto. 

### iOS

```objective-c
GetStopsFromStopRequestDTO *stopRequest = [GetStopsFromStopRequestDTO new];
stopRequest.idStop=self.stopId;
stopRequest.radius=[NSNumber numberWithInt:0];
[GetStopsFromStopTask getStopsFromStopTaskForRequest:stopRequest completed:^(NSInteger statusCode, GetStopsFromStopResponseDTO *response) {
  // Find the stop info for this stop
  
  if (response.stops.count > 0) {
    
    self.stop = response.stops[0];    
    // Other things [...]    
  }
  
} error:^(NSError *error) {
  [CSNotificationView showInViewController:self
  style:CSNotificationViewStyleError
  message:kLocaleCommonServiceError];
}];
```

Por defecto, en iOS se usará el hook `(UIView*) loadingView` localizado en el Helper principal como vista de carga bloqueante. Si queremos otro tipo de vista de carga podemos cambiar la función que viene dentro del método, o si queremos que no exista, podemos hacer que ese método devuelva `nil`.
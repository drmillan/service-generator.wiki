## Android

1. Se instancia el objeto del request, y se rellena con la información pertinente.
2. Se llama al método `execute(request, tasklistener)` de la clase *Task generada para el servicio que queramos invocar. Por ejemplo, para GetNodesLines habrá un GetNodesLinesTask generado automáticamente.
3. El `TaskListener` es un callback que nos permite implementar dos escenarios: el de que se ha recuperado la información o el que ha habido un error, típicamente de conexión.

Ejemplo con código real:

Versión del template 6.0+

```java
GetNodesLinesRequestDTO request = new GetNodesLinesRequestDTO();
request.setNodes(stopId);
GetNodesLinesTask.build().execute(request, new TaskListener<GetNodesLinesRequestDTO, GetNodesLinesResponseDTO>() {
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

Versiones del template 1.0 - 5.0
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

### Extender funcionalidad en Android

Los Task no llaman directamente al código generado (BaseLogic), sino que llaman a la clase Logic. En ésta no se implementa nada en principio por defecto, pero podemos sobreescribir algún método de acceso a servicios para añadir funcionalidad. 

## iOS

1. Se instancia el objeto del request, y se rellena con la información pertinente.
2. Se llama al método definido en el archivo de definiciones de los servicios, terminado en `TaskForRequest`. Por ejemplo, para el método `getStopsFromStop` sería `getStopsFromStopTaskForRequest`.
3. Hay dos bloques de respuesta, `completed` y `error`. Se pueden implementar o no (pasando nil). 

Ejemplo con código real:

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

### Extender funcionalidad en iOS

Los Task no llaman directamente al código generado (BaseLogic), sino que llaman a la clase Logic. En ésta no se implementa nada en principio por defecto, pero podemos sobreescribir algún método de acceso a servicios para añadir funcionalidad. 
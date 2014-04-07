## Android

1. Se instancia el objeto del request, y se rellena con la información pertinente.
2. Se llama al método `execute(request, tasklistener)` de la clase *Task generada para el servicio que queramos invocar. Por ejemplo, para GetNodesLines habrá un GetNodesLinesTask generado automáticamente.
3. El `TaskListener` es un callback que nos permite implementar dos escenarios: el de que se ha recuperado la información o el que ha habido un error, típicamente de conexión.

Ejemplo con código real:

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

## iOS
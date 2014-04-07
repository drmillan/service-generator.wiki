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

```objective-c
GetStopsFromStopRequestDTO *stopRequest = [GetStopsFromStopRequestDTO new];
stopRequest.idStop=self.stopId;
stopRequest.radius=[NSNumber numberWithInt:0];
[GetStopsFromStopTask getStopsFromStopTaskForRequest:stopRequest completed:^(NSInteger statusCode, GetStopsFromStopResponseDTO *response) {
  // Find the stop info for this stop
  
  if (response.stops.count > 0) {
    
    self.stop = response.stops[0];
    
    self.address=self.stop.name;
    [self.tableView reloadData];
    
    CLLocationCoordinate2D coord=CLLocationCoordinate2DMake([self.stop.latitude floatValue], [self.stop.longitude floatValue]);
    [self.mapView setRegion:MKCoordinateRegionMake(coord,MKCoordinateSpanMake(0.002,0.002))];
    SPMapAnnotation *annotation = [SPMapAnnotation new];
    annotation.coordinate=coord;
    [self.mapView addAnnotation:annotation];
    
  }
  
} error:^(NSError *error) {
  [CSNotificationView showInViewController:self
  style:CSNotificationViewStyleError
  message:kLocaleCommonServiceError];
}];
```
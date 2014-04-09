El generador de servicios nos puede servir como generador de modelos si saltamos toda la parte de acceso a redes. 

En proyectos con los datos fijos (como por ejemplo la aplicación de Presto) se puede usar el generador para crear todos los modelos, beneficiándonos de todo lo implementado ya en los DTO (serialización, código de equals, etc) y el acceso a los datos de forma asíncrona. 

Lo único que hay que hacer es cambiar la clase Logic, la que hereda de BaseLogic, y sobreescribir los métodos de acceso haciendo que no llamen a la clase padre. 

### Android

Ejemplos de implementación.

MyServiceLogic.java
```java
    private GetStoresResponseDTO storesResponse = null;

    @Override
    public GetStoresResponseDTO getStores(GetStoresRequestDTO getStoresRequestDTO, ResponseInfo responseInfo) throws ServiceException {

        // Open JSON file from assets and convert its contents to string
        String rawData = AssetsHelper.getStringFromAsset(App.getApplication(), "db/stores.json");
        
        if (storesResponse == null) {
            try {

                JSONObject jsonObject = new JSONObject(rawData);
                storesResponse = GetStoresResponseDAO.getInstance().create(jsonObject);

            } catch (JSONException e) {
                e.printStackTrace();
            }
        }
        return storesResponse;
    }
```

AssetsHelper.java
```java
public class AssetsHelper {

    public static String getStringFromAsset(Context context, String assetFile) {
        InputStream is;
        BufferedReader reader = null;
        StringBuilder stringBuilder = new StringBuilder();
        try {
            is = context.getAssets().open(assetFile);
            reader = new BufferedReader(new InputStreamReader(is));
            String line;
            while ((line = reader.readLine()) != null) {
                stringBuilder.append(line);
            }
        } catch (IOException ex) {
        } finally {
            if (reader != null) {
                try {
                    reader.close();
                } catch (IOException ex) {
                }
            }
        }
        return stringBuilder.toString();
    }
}
```

### iOS

```objective-c
```
Se puede activar el modo de debug del generador de servicios para poder ver en el log un volcado de las peticiones y las respuestas a las llamadas a servicios, con tiempos de ejecución para benchmark. 

### Android

Lo ideal es meterlo en la clase que tengamos como `Application`, o si no, en la activity de entrada a la aplicación. Deben estar las llamadas encapsuladas en un `if (BuildConfig.DEBUG)` para evitar a toda costa que ese código se ejecute en producción, ya que puede dar lugar a brechas de seguridad (cualquier persona puede leer el log de un teléfono Android simplemente enchufando el cable al ordenador con el Android SDK instalado).

Ejemplo de clase `Application`:

```java
public class App extends Application {

    @Override
    public void onCreate() {
        super.onCreate();
        initServiceDefaults();
    }

    private void initServiceDefaults() {
        System.setProperty("ServerURL", Const.SERVER_URL);
        if (BuildConfig.DEBUG) {
            System.setProperty("DEBUG", "true");
        }
    }
}
```

### iOS

En el archivo de Defines, típicamente `MVYDefines.h`, o en el mismo archivo .pch, hay que usar la siguiente línea para activar el logging.

```objective-c
#define SERVICE_DEBUG 1
```
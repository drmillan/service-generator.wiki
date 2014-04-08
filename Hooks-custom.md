Si unos servicios requieren de algún tipo de tratamiento especial y común a sus métodos, lo ideal es crear un filtro o hook específico para ese servicio. 

### Android

Se añade el filtro **en el constructor privado de las clases Logic heredadas**. Lo ideal es hacer el filtro en una clase aparte, por mayor limpieza en el código.

```java
  private MyServiceLogic() {
    addFilter(new FilterInterface() {
        @Override
        public String preInjectURLParameters(String logic, String method, String url, Object request) {
            // Do custom stuff
            return url;
        }

        @Override
        public String postInjectURLParameters(String logic, String method, String url, Object request) {
            // Do custom stuff
            return url;
        }

        @Override
        public Object cacheHit(String logic, String method, Object request, Object response) {
            // Do custom stuff
            return response;
        }

        @Override
        public void preExecute(String logic, String method, DefaultHttpClient client, HttpRequestBase request, CookieStore cookieStore, HttpContext context) {
            // Do custom stuff
        }

        @Override
        public void postExecute(String logic, String method, DefaultHttpClient client, HttpRequestBase request, HttpResponse response, CookieStore cookieStore) {
            // Do custom stuff
        }

        @Override
        public String preprocessResponse(String logic, String method, String responseString) {
            // Do custom stuff
            return responseString;
        }

        @Override
        public DefaultHttpClient preprocessHttpClient(String logic, String method, DefaultHttpClient httpClient) {
            // Do custom stuff
            return httpClient;
        }

        @Override
        public JSONObject preProcessJSON(String logic, String method, JSONObject jsonObject) { 
            // Do custom stuff
            return jsonObject;
        }
    });
  }
```

### iOS

Se añade el filtro **en el constructor privado de las clases Logic heredadas**, para lo cual hay dos opciones: o bien se añade dentro del bloque del `dispatch_once`, o se sobreescribe el constructor por defecto, a gusto del consumidor. Lo ideal es hacer el filtro en una clase aparte, por mayor limpieza en el código.


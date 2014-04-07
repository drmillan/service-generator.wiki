Todo el contenido de dentro de una definición de servicios se integra dentro del tag `<protocol>`. Por convenio, se pone siempre el array de mensajes `<messages>` y después el array de tipos complejos `<types>`.

El esqueleto de una definición de servicios es el siguiente.

```xml
<protocol [OPCIONES_PROTOCOL]>
        <messages>
            <!-- LISTADO DE MENSAJES DE LA APP -->
            <message [ATRIBUTOS_MESSAGE]>
                <urlPattern>
                    <url [ATRIBUTOS_URL]/>
                </urlPattern>
                <request [ATRIBUTOS_REQUEST]>
                    <field [ATRIBUTOS_FIELD]/>
                    [...]
                </request>
                <response [ATRIBUTOS_RESPONSE]>
                    <field [ATRIBUTOS_FIELD]/>
                    [...]
                </response>
            </message>
            [...]
        </messages>
        <types>
            <!-- LISTADO DE TIPOS DE LA APP -->
            <type [ATRIBUTOS_TYPE]>
                <field [ATRIBUTOS_FIELD]/>
                [...]
            </type>
        </types>
    </protocol>
```

## Protocol

### Atributos

#### ~~javaServiceException~~ [Opcional]

*Deprecado* Clase java (generación Android, Server) que encapsula la excepción de servicio

#### ~~javaServiceExceptionListener~~ [Opcional]

*Deprecado* Interfaz java (generación Android, Server) que es llamada con la excepción

#### ~~onSend~~ [Opcional]

*Deprecado* Callback java notificado en caso de envío de mensaje

#### ~~onReceive~~ [Opcional]

*Deprecado* Callback java notificado en caso de recepción de mensaje

#### ~~onError~~ [Opcional]

*Deprecado* Callback java notificado en caso de error
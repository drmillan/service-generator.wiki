```xml
<protocol>
	<!-- MENSAJES DE LA APP -->
	<messages>
		
		<!-- Servicios de Gasolineras -->		
		<message name="getNearGasStations" service="GasStations" method="getNearGasStations" description="Devuelve las gasolineras que hay en la posicion que se pasa como parametro" type="PostJSON">
			<urlPattern>
				<url address="${kGasAllServerUrl}/stations/getNearGasStations" />
			</urlPattern>
			<request type="NearGasStationsRequestDTO">
				<field name="latitude" serviceName="latitude" type="double" description="Latitud de la posicion sobre la que mostrar gasolineras" />
				<field name="longitude" serviceName="longitude" type="double" description="Longitud de la posicion sobre la que mostrar gasolineras" />
				<field name="gasStationToShow" serviceName="gasStationToShow" type="string" description="Opcion que indica cuantas gasolineras debe devolver el servicio" />        
				<field name="networksID" serviceName="networksID" type="string*" description="Array de IDs de redes de gasolineras filtradas que no se deben devolver" />
				<field name="favoritesID" serviceName="favoritesID" type="string*" description="Array de IDs de las gasolineras favoritas a devolver actualziadas junto con el resto. Independientemente de cualquier otro criterio (filtros, numero de gasolineras, etc)" />
			</request>
			<response type="NearGasStationsResponseDTO">
				<field name="gasStations" serviceName="gasStations" type="GasStationDTO*" description="Gasolineras cercanas a la posicion enviada"/>
			</response>
		</message>
		
    <!-- Servicios de comentarios -->
		<message name="reportComment" service="ReportComments" method="reportComment" description="Enviar un comentario a nuestro servidor" type="Post">
			<urlPattern>
				<url address="${kCommentsServerURL}/rest/issue/add" />
			</urlPattern>
			<request name="ReportIssueRequestDTO">
				<field name="description" serviceName="description" type="string" description="Comentario del usuario"/>
				<field name="responseEmail" serviceName="responseEmail" type="string" description="Correo de contacto del usuario (puede ir vacio)"/>				
			</request>
			<response name="ReportIssueResponseDTO">
				<field name="message" serviceName="message" type="string" description="Status peticion"/>
				<field name="errorCode" serviceName="errorCode" type="int" description="Codigo de error"/>
			</response>
		</message>
    
	</messages>
	<!-- TIPOS DE LA APP -->	
	<types>
		
		<type name="GasStationDTO">
			<field name="gasStationID" serviceName="gasStationID" type="string" description="ID unico de la gasolinera"/>
			<field name="name" serviceName="name" type="string" description="Nombre de la gasolinera"/>
			<field name="networkID" serviceName="networkID" type="string" description="ID de la red de gasolineras a la que pertenece"/>
			<field name="timetable" serviceName="timetable" type="string" description="Horario de la gasolinera"/>
			<field name="gasolinesPrice" serviceName="gasolinesPrice" type="GasolinePriceDTO*" description="Array de precios de gasolina"/>      
			<field name="latitude" serviceName="latitude" type="double" description="Latitud de la gasolinera"/>
			<field name="longitude" serviceName="longitude" type="double" description="Longitude de la gasolinera"/>
			<field name="distanceToPoint" serviceName="distanceToPoint" type="double" description="Distancia de la gasolinera al punto (latitud, longitud) que se paso en el servicio"/>
		</type>

		<type name="GasolinePriceDTO">
			<field name="gasID" serviceName="gasID" type="string" description="ID de la gasolina"/>
			<field name="price" serviceName="price" type="double" description="Precio de la gasolina"/>
			<field name="updateDate" serviceName="updateDate" type="string" description="Fecha (dd/mm/aaaa) de la ultima vez que se actualizo el precio de esta gasolina desde la web del ministerio"/>
		</type>
		    
	</types>
</protocol>
```
**FWL.5** El TOE debe asegurar que el contenido en memoria de cualquier paquete de red transmitido por el TOE quede indisponible tras haberlo transmitido.
	
**FWL.6** El TOE debe:

- Aceptar un paquete de red sin procesar las reglas de filtrado de tráfico con estado si coincide con una sesión establecida permitida para los siguientes protocolos: TCP, UDP, [**selección**: *ICMP; ningún otro protocolo*] basándose en los siguientes atributos del paquete de red:

    - TCP: direcciones de origen y destino, puertos de origen y destino, número de secuencia, Flags;

    - UDP: direcciones de origen y destino, puertos de origen y destino;

    - [**selección**: *‘ICMP: direcciones de origen y destino, tipo, [**selección**: código, [**asignación**: lista de atributos coincidentes]]’; ningún otro protocolo*].

- Eliminar los flujos de tráfico existentes del conjunto de flujos de tráfico establecidos basándose en lo siguiente: [**selección**: *tiempo de inactividad de la sesión; finalización del flujo de información esperado*].

**FWL.7** El TOE debe aplicar las siguientes reglas predeterminadas de filtrado de tráfico con estado a todo el tráfico de red:

- El TOE debe descartar y ser capaz de [**selección**: *contar; registrar*] los paquetes que sean fragmentos no válidos;

- El TOE debe descartar y ser capaz de [**selección**: *contar; registrar*] los paquetes fragmentados que no puedan reensamblarse completamente.

- El TOE debe descartar y ser capaz de registrar los paquetes cuya dirección de origen esté definida como perteneciente a una red de *broadcast*.

- El TOE debe descartar y ser capaz de registrar los paquetes cuya dirección de origen se defina como perteneciente a una red de *multicast*.

- El TOE debe descartar y ser capaz de registrar los paquetes de red cuya dirección de origen se defina como una dirección de *loopback*.

- El TOE debe descartar y ser capaz de registrar paquetes de red cuya dirección de origen o destino se defina como no especificada (es decir, 0.0.0.0) o como una dirección “reservada para uso futuro” (es decir, 240.0.0.0/4), tal y como se especifica en la RFC 5735 para IPv4.

- El TOE debe descartar y ser capaz de registrar los paquetes de red cuya dirección de origen o destino se defina como una “dirección no especificada” o una dirección “reservada para su definición y uso futuros” (es decir, direcciones *unicast* que no se encuentran en este rango de direcciones: 2000::/3), tal y como se especifica en el RFC 3513 para IPv6.

- El TOE debe descartar y ser capaz de registrar los paquetes de red con las opciones IP: *Loose Source Routing, Strict Source Routing o Record Route specified*

- [**selección múltiple**: *[**asignación**: otras reglas predeterminadas aplicadas por el TOE]; sin otras reglas*].


**FWL.8** El TOE debe ser capaz de descartar y registrar paquetes de red de acuerdo a las siguientes reglas:

- El TOE debe descartar y ser capaz de registrar los paquetes de red cuya dirección origen es igual a la dirección de la interfaz de red por la que el paquete fue recibido.

- El TOE debe descartar y ser capaz de registrar los paquetes de red cuya dirección origen o destino es una dirección link-local.

- El TOE debe descartar y ser capaz de registrar los paquetes de red cuya dirección origen no pertenezca a la red asociada con la interfaz de red por la que el paquete fue recibido.

**FWL.9** El TOE debe procesar las reglas de filtrado de tráfico con estado aplicables en un orden definido por usuarios con permisos de administrador.

**FWL.10** El TOE debe denegar el flujo de paquetes si no se identifica una regla coincidente.

**FWL.11** El TOE debe permitir a los usuarios con permisos de administrador definir un número máximo de conexiones TCP *half-open*. En caso de que se alcance el límite configurado, se deben rechazar los nuevos intentos de conexión y el evento de rechazo será [**selección múltiple**: *contado; registrado*].

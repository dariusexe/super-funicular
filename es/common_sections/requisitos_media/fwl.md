**FWL.1** El TOE debe realizar filtrado con estado (*Stateful Traffic Filtering*) de los paquetes de red que procese.

**FWL.2** El TOE debe tener la capacidad de procesar e inspeccionar paquetes de los siguientes protocolos de red: ICMPv4, ICMPv6, IPv4, IPv6, TCP, UDP  de forma que se permita:

- Definir reglas de filtrado de paquetes en función de las direcciones origen y destino, puertos origen y destino, tipo y código o interfaz. 

- Utilizar las siguientes operaciones básicas de filtrado: permitir, denegar y guardar en el registro de actividad (logs). 

- Asignar reglas a interfaces de red del producto en el orden establecido por el administrador

**FWL.3** El TOE debe denegar por defecto todos los paquetes que no coincidan con ninguna regla.

**FWL.4** El TOE debe considerar una sesión como finalizada basándose en lo siguiente: [**selección múltiple**: *tiempo de inactividad de la sesión, finalización del flujo de información esperado*].

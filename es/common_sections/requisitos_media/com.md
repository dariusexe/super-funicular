**COM.1** El TOE debe establecer canales seguros cuando intercambie información sensible con entidades autorizadas: [**selección múltiple**: *servidor de auditoría; [**asignación**: otras entidades]*] o entre distintas partes del producto, usando [**selección múltiple**: *IPSec; SSHv2 o superior; TLS 1.2 o superior; DTLS 1.2 o superior; HTTPS/TLS 1.2 o superior*] con los siguientes mecanismos criptográficos [**asignación**: *listado de mecanismos, cipher suites o curvas elípticas autorizadas por el CCN para cada protocolo*].

**COM.2** El TOE debe permitir que los canales de comunicación definidos en **COM.1** sean iniciados por él mismo o por las entidades autorizadas.


**COM.3** El TOE debe hacer uso de certificados digitales para la autenticación cuando utilice cualquiera de los protocolos definidos en **COM.1**.


**COM.4** Protección de la información del canal de administración. El TOE debe establecer canales seguros cuando intercambie información con los usuarios remotos, usando [**selección múltiple**: *IPsec; SSHv2 o superior; TLS 1.2 o superior; DTLS 1.2 o superior; HTTPS/TLS 1.2 o superior*] con los siguientes mecanismos criptográficos: [**asignación**: listado de mecanismos, cipher suites o curvas elípticas autorizadas por el CCN para cada protocolo].

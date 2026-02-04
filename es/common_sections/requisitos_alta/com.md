**COM.DTLSC.1** El TOE debe verificar que el identificador presentado por el servidor cumple con [**selección múltiple**: *Common Name (CN);  Subject Alternative Name (SAN)*].

**COM.DTLSC.2** El TOE no debe establecer el canal de comunicación si el certificado del servidor no es válido [**selección única**: *sin ningún mecanismo de anulación por parte del administrador.; excepto con la siguiente anulación del administrador: si el TOE no logra determinar el estado de revocación, el TOE permitirá que el administrador proporcione una autorización de anulación para establecer la conexión por cada certificado.*].

**COM.DTLSC.3** El TOE debe prohibir el uso de las siguientes extensiones:

-  Early data extension.

- Post-handshake client authentication.

**COM.DTLSC.4** El TOE debe [**selección única**: *no usar PSKs; usar únicamente PSK en la reanudación de sesiones (sesión resumption) DTLS 1.3 con forward secrecy*].

**COM.DTLSC.5** El TOE debe [**selección única**: *soportar renegociación segura en DTLS 1.2 a través del uso de la extensión “renegotiation_info”; rechazar intentos de renegociación en [selección múltiple: DTLS 1.2; DTLS 1.3]*].

**COM.DTLSC.6** El TOE debe [**selección única**: *terminar la sesión DTLS; descartar silenciosamente el registro*] si el MAC recibido del servidor en el *handshake* es inválido.

**COM.DTLSC.7** El TOE debe detectar y descartar silenciosamente los mensajes repetidos para:

- Registros DTLS previamente recibidos.

- Registros DTLS demasiado antiguos para encajar en la *sliding window*.

> <u>Nota de aplicación</u>: los requisitos **COM.DTLSC.1, COM.DTLSC.2, COM.DTLSC.3, COM.DTLSC.4, COM.DTLSC.5, COM.DTLSC.6 y COM.DTLSC.7** se considerarán aplicable en caso de que se declare un canal DTLS (independientemente de si el canal requiere autenticación mutua o no) en **COM.1** o **COM.4** en el que el TOE actúe como cliente, aplicándolos por separado a cada canal DTLS declarado en ambos requisitos.

**COM.DTLSC.8** El TOE debe soportar comunicaciones DTLS con autenticación mutua de cliente usando certificados X.509v3.

**COM.DTLSS.1** El TOE debe denegar las conexiones de los clientes que usen versiones de DTLS inferiores a 1.2.

**COM.DTLSS.2** El TOE no debe continuar intentos de *handshake* en los que no puede validar correctamente la *cookie* devuelta por el cliente en el mensaje *ClientHello*.

> <u>Nota de aplicación</u>: el requisito **COM.DTLSC.8** se considerará aplicable en caso de que se declare un canal DTLS con autenticación mutua en **COM.1** o **COM.4** en el que el TOE actúe como cliente, aplicándolos por separado a cada canal DTLS declarado en ambos requisitos.

**COM.DTLSS.3** El TOE debe autenticarse a sí mismo usando certificados X.509v3.

**COM.DTLSS.4** El TOE debe [**selección única**: *terminar la sesión DTLS; descartar silenciosamente el registro*] si el MAC recibido del cliente en el *handshake* es inválido.

**COM.DTLSS.5** El TOE debe detectar y descartar silenciosamente los mensajes repetidos para:

- Registros DTLS previamente recibidos.

- Registros DTLS demasiado antiguos para encajar en la *sliding window*.

**COM.DTLSS.6** El TOE debe [**selección única**: *no soportar session resumption o session tickets; soportar session resumption basados en session IDs de acuerdo al RFC 5246 (TLS1.2); soportar session resumption basados en session tickets de acuerdo al RFC 5077*].

**COM.DTLSS.7** El TOE debe prohibir el uso de la extensión *early data*.

**COM.DTLSS.8** El TOE debe [**selección única**: *no usar PSKs; usar únicamente PSK en la reanudación de sesiones (sesión resumption) DTLS 1.3 con forward secrecy*].

**COM.DTLSS.9** El TOE debe [**selección única**: *soportar renegociación segura en DTLS 1.2 a través del uso de la extensión “renegotiation_info”; rechazar intentos de renegociación en [**selección múltiple**: *DTLS 1.2; DTLS 1.3*]*].

> <u>Nota de aplicación</u>: los requisitos **COM.DTLSS.1, COM.DTLSS.2, COM.DTLSS.3, COM.DTLSS.4, COM.DTLSS.5, COM.DTLSS.6, COM.DTLSS.7, COM.DTLSS.8 y COM.DTLSS.9** se considerarán aplicables en caso de que se declare un canal DTLS (independientemente de si el canal requiere autenticación mutua o no) en **COM.1** o **COM.4** en el que el TOE actúe como servidor, aplicándolos por separado a cada canal DTLS declarado en ambos requisitos.

**COM.DTLSS.10** El TOE debe soportar comunicaciones DTLS con autenticación mutua de cliente usando certificados X.509v3 y rechazar la conexión si el cliente no proporciona ningún certificado de cliente o si el certificado de cliente no puede ser validado correctamente por el TOE (excepto en el caso de los mecanismos de anulación que puedan estar definidos en **COM.DTLSS.10**).

**COM.DTLSS.11** El TOE no debe establecer por defecto el canal de comunicación si el certificado del cliente no es válido. Además, el TOE [**selección única**: *no debe implementar algún mecanismo de anulación por parte del administrador; debe requerir autorización del administrador para establecer la conexión si el TOE falla a la hora de determinar el estado de revocación del certificado presentado por el cliente*].

**COM.DTLSS.12** El TOE no debe establecer un canal DTLS si el *distinguished name (DN)* o *el Subject Alternative Name (SAN)* contenido en el certificado del cliente no concuerda con el identificador esperado.

> <u>Nota de aplicación</u>: los requisitos **COM.DTLSS.10**, **COM.DTLSS.11** y **COM.DTLSS.12** se considerarán aplicables en caso de que se declare un canal DTLS con autenticación mutua en **COM.1** o **COM.4** en el que el TOE actúe como servidor, aplicándolos por separado a cada canal DTLS declarado en ambos requisitos.

**COM.TLSC.1** El TOE debe verificar que el identificador presentado por el servidor cumple con [**selección múltiple**: *Common Name (CN);  Subject Alternative Name (SAN)*].

**COM.TLSC.2** El TOE no debe establecer el canal de comunicación si el certificado del servidor no es válido [**selección única**: *no debe implementar algún mecanismo de anulación por parte del administrador; debe requerir autorización del administrador para establecer la conexión si el TOE falla a la hora de determinar el estado de revocación del certificado presentado por el cliente*].

**COM.TLSC.3** El TOE debe prohibir el uso de las siguientes extensiones:

- Early data extension.

- Post-handshake client authentication.

**COM.TLSC.4** El TOE debe [**selección única**: *no usar PSKs; usar únicamente PSK en la reanudación de sesiones (sesión resumption) TLS 1.3 con forward secrecy*].

**COM.TLSC.5** El TOE debe [**selección única**: *soportar renegociación segura en TLS 1.2 a través del uso de la extensión “renegotiation_info”; rechazar intentos de renegociación en [**selección múltiple**: *TLS 1.2; TLS 1.3*]*].

> <u>Nota de aplicación</u>: los requisitos **COM.TLSC.1**, **COM.TLSC.2**, **COM.TLSC.3**, **COM.TLSC.4** y **COM.TLSC.5** se considerarán aplicables en caso de que se declare un canal TLS (independientemente de si el canal requiere autenticación mutua o no) en **COM.1** o **COM.4** en el que el TOE actúe como cliente, aplicándolos por separado a cada canal TLS declarado en ambos requisitos.

**COM.TLSC.6** El TOE debe soportar comunicaciones TLS con autenticación mutua de cliente usando certificados X.509v3.

> <u>Nota de aplicación</u>:  el requisito COM.TLSC.6 se considerará aplicable en caso de que se declare un canal TLS con autenticación mutua en COM.1 o COM.4 en el que el TOE actúe como cliente, aplicándolos por separado a cada canal TLS declarado en ambos requisitos.

**COM.TLSS.1** El TOE debe denegar las conexiones de los clientes que usen versiones de DTLS inferiores a 1.2.

**COM.TLSS.2** El TOE debe autenticarse a sí mismo usando certificados X.509v3.

**COM.TLSS.3** El TOE debe [**selección única**: *no reanudar sesiones; soportar session resumption basados en session IDs de acuerdo al RFC 5246 (TLS1.2); soportar session resumption basados en session tickets de acuerdo al RFC 5077 (TLS 1.2), soportar session resumption de acuerdo al RFC 8446 (TLS 1.3)*].

**COM.TLSS.4** El TOE debe prohibir el uso de la extensión early data.

**COM.TLSS.5** El TOE debe [**selección única**: *no usar PSKs; usar únicamente PSK en la reanudación de sesiones (sesión resumption) TLS 1.3 con forward secrecy*].

**COM.TLSS.6** El TOE debe [**selección única**: *soportar renegociación segura en TLS 1.2 a través del uso de la extensión “renegotiation_info”; rechazar intentos de renegociación en [**selección múltiple**: *TLS 1.2; TLS 1.3*]*].

> <u>Nota de aplicación</u>: los requisitos **COM.TLSS.1**, **COM.TLSS.2**, **COM.TLSS.3**, **COM.TLSS.4**, **COM.TLSS.5** y **COM.TLSS.6** se considerarán aplicables en caso de que se declare un canal TLS (independientemente de si el canal requiere autenticación mutua o no) en **COM.1** o **COM.4** en el que el TOE actúe como servidor, aplicándolos por separado a cada canal TLS declarado en ambos. 

**COM.TLSS.7** El TOE debe soportar comunicaciones TLS con autenticación mutua de cliente usando certificados X.509v3 y rechazar la conexión si el cliente no proporciona ningún certificado de cliente o si el certificado de cliente no puede ser validado correctamente por el TOE (excepto en el caso de los mecanismos de anulación que puedan estar definidos en **COM.TLSS.8**).

**COM.TLSS.8** El TOE no debe establecer por defecto el canal de comunicación si el certificado del cliente no es válido. Además, el TOE [**selección única**: *no debe implementar algún mecanismo de anulación por parte del administrador; debe requerir autorización del administrador para establecer la conexión si el TOE falla a la hora de determinar el estado de revocación del certificado presentado por el cliente*].

**COM.TLSS.9** El TOE no debe establecer un canal TLS si el identificador contenido en el certificado del cliente no concuerda con el identificador esperado para dicho cliente. Si el identificador es un *Fully Qualified Domain Name (FQDN)*, el TOE debe comparará los identificadores según la RFC 6125. De lo contrario, el TOE analizará el identificador del certificado y lo comparará con el identificador esperado del cliente.

> <u>Nota de aplicación</u>: los requisitos **COM.TLSS.7**, **COM.TLSS.8** y **COM.TLSS.9** se considerarán aplicables en caso de que se declare un canal TLS con autenticación mutua en **COM.1** o **COM.4** en el que el TOE actúe como servidor, aplicándolos por separado a cada canal TLS declarado en ambos requisitos.

**COM.IPSEC.1** El TOE deberá implementar la arquitectura IPSEC de acuerdo a lo especificado en la RFC 4301, en modo túnel.

**COM.IPSEC.2** El TOE deberá asegurar que el protocolo IKE implementa autenticación extremo a extremo utilizando firma electrónica, con certificados X.509v3.

**COM.IPSEC.3** El TOE deberá asegurar que los tiempos de vida de las asociaciones de seguridad (SA) de los protocolos IKE podrán ser configurados por un administrador en base al número de paquetes, volumen de tráfico y/o tiempo transcurrido.

**COM.IPSEC.4** El TOE deberá generar el valor secreto X utilizado en el intercambio de claves Diffie-Hellman (“x” en gx mod p) con una longitud de bits de al menos el doble de los “bits de seguridad” asociados con el grupo DH negociado.

**COM.IPSEC.5** El TOE deberá implementar protocolo IPSEC ESP como se define en RFC 4303 utilizando mecanismos de protección de integridad, autenticidad, y confidencialidad autorizados por el CCN.

**COM.IPSEC.6** El TOE deberá generar nonces para el intercambio en IKE. La probabilidad de repetir un nonce durante la vida de una determinada SA IPSec será menor o igual que 1/2<sup>128</sup>.

**COM.IPSEC.7** El TOE deberá validar que el certificado del servidor contiene, en los campos Sujeto (Subject Distinguished Name) o Nombre Alternativo del Titular (Subject Alternative Name), el identificador del servidor configurado para la conexión. En caso contrario, finalizará la conexión.

> <u>Nota de aplicación</u>: los requisitos **COM.IPSEC.X** serán considerados aplicables en caso de que se declare un canal IPSec en **COM.1** o **COM.4**, aplicándolos por separado a cada canal IPSec declarado en ambos requisitos.

**COM.NTP.1** El TOE debe soportar solamente las siguientes versiones de NTP: [**selección múltiple**: *NTP v3; NTP v4*].

**COM.NTP.2** El TOE debe actualizar la hora del sistema usando [**selección múltiple**:

- Un canal de comunicación [**selección múltiple**: *IPSec; DTLS*] con el servidor NTP;

- Autenticación usando [**selección múltiple**: *HMAC-SHA-256; HMAC-SHA-384; HMAC-SHA-512; AES-CMAC-128; AES-CMAC-256*]].

**COM.NTP.3** El TOE no debe actualizar la hora del sistema si se recibe desde direcciones *broadcast y/o multicast*.

**COM.NTP.4** El TOE debe soportar la configuración de, al menos, 3 fuentes de tiempo NTP en el entorno operacional.

> <u>Nota de aplicación</u>: los requisitos **COM.NTP.X** serán considerados aplicables en caso de que se seleccione la opción “*sincronizarse con un servidor NTP*” en el requisito **STM.2**.

**COM.SSH.1** El TOE debe implementar SSH v2 actuando como [**selección múltiple**: *cliente; servidor*] de acuerdo a los RFCs 4251, 4252, 4253 y 4254.

**COM.SSH.2** En caso de que el TOE actúe como servidor SSH, el TOE debe soportar los siguientes métodos de autenticación en las sesiones de usuario: [**selección múltiple**: *contraseña; interactiva por teclado; clave pública con [**selección múltiple**: *ecdsa-sha2-nistp256; ecdsa-sha2-nistp384; ecdsa-sha2-nistp521; x509v3-ecdsa-sha2-nistp256; x509v3-ecdsa-sha2-nistp384; x509v3-ecdsa-sha2-nistp521*]*]. 

**COM.SSH.3** El TOE debe descartar los paquetes con un tamaño mayor a [**asignación**: número de bytes entre 35000 y 1 GB] en una conexión de transporte SSH.

**COM.SSH.4** El TOE debe usar SSH KDF como se define en [**selección múltiple**: *RFC 4253 (Sección 7.2); RFC 5656 (Sección 4)*].

> <u>Nota de aplicación</u>: el RFC elegido en la selección dependerá del esquema de intercambio de clave definido en **COM.1** o **COM.4** para cada canal de comunicaciones SSH definido en dichos requisitos.

**COM.SSH.5** El TOE debe asegurar que [**selección única**: *se regenera una clave de sesión; se termina la conexión*] en caso de que se alcance alguno de los siguientes umbrales:

- Una hora de conexión.

- No más de 1 GB de datos transmitidos.

- No más de 1GB de datos recibidos.

> <u>Nota de aplicación</u>: los requisitos **COM.SSH.X** serán considerados aplicables en caso de que se declare un canal SSH en **COM.1** o **COM.4**, aplicándolos por separado a cada canal SSH declarado en ambos requisitos.
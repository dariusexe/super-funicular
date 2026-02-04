**CERT.1** El TOE debe validar certificados de acuerdo a las siguientes reglas:

- Validación de certificados conforme al RFC 5280 y validación de la ruta de certificación soportando un mínimo de 3 certificados por ruta.

- La ruta de certificación debe terminar con el certificado de una CA de confianza designado como ancla de confianza.

- El TOE debe validar la ruta de certificación asegurando que los certificados de todas las CAs que conforman la ruta de certificación contienen la extensión *basicConstraints* con el flag CA establecido a TRUE.

- El TOE debe validar el estado de revocación del certificado usando [**selección múltiple**: *el protocolo Online Certificate Status Protocol (OCSP) como se especifica en el RFC 6960; una Lista de Revocación de Certificados (CRL) como se especifica en la sección 6.3 del RFC 5280; una Lista de Revocación de Certificados (CRL) como se especifica en la sección 5 del RFC 5759*].

- El TOE debe validar el campo *extendedKeyUsage* de acuerdo a las siguientes reglas:

    - Los certificados usados para las actualizaciones confiables y verificaciones de integridad de código ejecutable cuentan con el valor *Code Signing purpose (id-kp 3 with OID 1.3.6.1.5.5.7.3.3)* en el campo *extendedKeyUsage*.

    - Los certificados presentados por un servidor en comunicaciones TLS deben contar con el valor *Server Authentication purpose (id-kp 1 with OID 1.3.6.1.5.5.7.3.1)* en el campo *extendedKeyUsage*.

    - Los certificados presentados por un cliente en comunicaciones TLS deben contar con el valor *Client Authentication purpose (id-kp 2 with OID 1.3.6.1.5.5.7.3.2)* en el campo *extendedKeyUsage*.

    - Los certificados OCSP presentados para respuestas OCSP deben contar con el valor OCSP *Signing purpose (id-kp 9 with OID 1.3.6.1.5.5.7.3.9)* en el campo *extendedKeyUsage*.

**CERT.2** El TOE debe considerar un certificado como certificado de CA solo si la extensión *basicConstraints* está presente en el certificado y el flag *CA* está establecido con el valor *TRUE*.

**CERT.3** El TOE debe usar certificados X.509v3 como define el RFC 5280 para soportar autenticación en los protocolos [**selección múltiple**: *DTLS; HTTPS; IPSec; SSH; TLS; ningún protocolo*] y [**selección múltiple**: *firmas de código para actualizaciones software; [**asignación**: otros usos]; ningún uso adicional*].

**CERT.4** En el caso en el que el TOE no pueda establecer una conexión para determinar la validez de un certificado, el TOE debe [**selección múltiple**: *permitir que el administrador decida si aceptar o no el certificado; aceptar el certificado; no aceptar el certificado*].

> <u>Nota de aplicación</u>: los requisitos **CERT.1**, **CERT.2**, **CERT.3** y **CERT.4** se considerarán aplicables en el caso de que el TOE valide certificados en comunicaciones (TLS, DTLS o IPSec) o en actualizaciones.

**CERT.5** El TOE debe generar una *Certificate Request* como especifica el RFC 2986 y ser capaz de proporcionar la siguiente información en la petición: clave púbica y [**selección múltiple**: *información específica del dispositivo; Common Name; Organization; Organization Unit; Country*].

**CERT.6** El TOE debe validar la cadena de certificados desde la *Root* CA hasta recibir la CA *Certificate Response*.

> <u>Nota de aplicación</u>: los requisitos **CERT.5** y **CERT.6** se considerarán aplicables en el caso de que el TOE permita la generación de certificados X509.
**PRO.1A** El TOE debe ser capaz de realizar un test durante el arranque o encendido del producto, [**selección múltiple**: *periódicamente durante la operación normal del producto; a petición de un usuario autorizado; ninguna*] para verificar la integridad del software/firmware, los mecanismos criptográficos y las funciones críticas, si procede.

**PRO.2** El TOE debe apagarse (shutdown) en caso de que se detectase un error en los chequeos anteriormente citados.

**PRO.3** En el caso en que el TOE tenga componentes hardware, éste debe:
    - Implementar mecanismos de evidencia de intento de acceso (tamper-evidence) ante un intento de acceso no autorizado.
    - Implementar encapsulado opaco que impida la observación directa o manipulación del módulo criptográfico.

**AUD.2** Los registros de auditoría generados por el TOE deben contener, al menos, la siguiente información: fecha y hora del evento, tipo de evento identificado, resultado del evento, usuario que produce el evento.

> <u>Nota de aplicación</u>: en caso de que el resultado de un evento presente más de un valor posible (típicamente, exitoso o fallido), **AUD.1** debe contemplar la generación de auditoría para todos los resultados posibles del evento.

**AUD.3** El TOE debe aplicar la siguiente política de control de acceso a los registros de auditoría:

- Lectura: usuarios autorizados.

- Modificación: ningún usuario. 

- Borrado: [**selección única**: *solo administradores; ningún usuario*]

> <u>Nota de aplicación</u>: en este requisito se deben declarar aquellos usuarios del TOE que puedan gestionar los registros de auditoría a través de las interfaces de gestión. En caso de que los registros de auditoría se puedan gestionar únicamente a través de ficheros del sistema operativo sobre el que se instale el TOE, se deberá indicar que ningún usuario puede leer, modificar o borrar dichos registros.

**AUD.4** El TOE debe ser capaz de almacenar en sí mismo la información de auditoría generada y [**selección única**: *transmitir la información de auditoría generada a una entidad externa utilizando un canal seguro **COM.1**; no transmitir la información de auditoría generada*].

**AUD.5** El TOE deberá [**selección única**: *sobrescribir los registros siguiendo el criterio de mayor antigüedad; enviar a una entidad externa y eliminar; otra opción validada por el CPSTIC*] en el caso de que el espacio para almacenamiento de los registros alcance su límite.


**IAU.1M** El TOE debe identificar y autenticar a cada usuario administrador y [**asignación**: *otros usuarios con roles no administrativos del producto*] antes de otorgar acceso a las interfaces de gestión, salvo para las siguientes funcionalidades [**asignación**: *listado funcionalidades*].

**IAU.2M** El TOE debe implementar [**selección múltiple**: *bloqueo de usuarios durante [**asignación**: tiempo de bloqueo] tras [**asignación**: número de intentos] intentos fallidos; bloqueo de usuarios permanente tras [**asignación**: número de intentos] intentos fallidos; 2FA; [**asignación**: cualquier otro mecanismo de prevención de ataques por fuerza bruta validado por CCN]*] para protegerse ante ataques de autenticación por fuerza bruta a las interfaces de gestión.

**IAU.3M** El TOE debe disponer de la capacidad de gestión de las contraseñas para los usuarios de las interfaces de gestión:

- La longitud de la contraseña debe ser mayor o igual a 8 caracteres.

- La contraseña debe ser capaz de componerse por letras minúsculas, letras mayúsculas, números y caracteres especiales [“!”, “@”, “#”, “$”,“%”, “^”, “&”, “*”, “(“, “].

> <u>Nota de aplicación</u>: este requisito podría ser modificado en el caso de que el TOE implemente otros mecanismos de autenticación.

**IAU.4** El TOE debe [**selección única**: *bloquear; cerrar*] la sesión de un usuario en la correspondiente interfaz de gestión después de [**asignación**: *tiempo de inactividad inferior o igual a 30 minutos*] de inactividad.

> <u>Nota de aplicación</u>: el tiempo máximo de inactividad debe ser de 30 minutos. En caso de que este tiempo no sea configurable, se permitirá un tiempo superior a 30 minutos únicamente si se trata de una interfaz de monitorización continua que requiera que el usuario tenga la sesión abierta para detectar posibles amenazas.

**IAU.5** Cuando el acceso se realice utilizando credenciales por defecto o el usuario no tenga asignadas credencialesa través de las interfaces de gestión, el TOE debe obligar al [**selección única**: *cambio; establecimiento*] de credenciales en el siguiente acceso.

> <u>Nota de aplicación</u>: este requisito será considerado aplicable únicamente a aquellos usuarios que sean creados desde el TOE una vez que se haya llevado a cabo el proceso de instalación y configuración segura del TOE.


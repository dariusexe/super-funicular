**ACT.1** El TOE debe ofrecer la posibilidad de consultar la versión actual del firmware/software y poder \[**selección única**: *actualizarse automáticamente; actualizarse manualmente; iniciar actualizaciones manualmente*] y \[**selección única**: *comprobar si existen nuevas actualizaciones disponibles; ningún otro*].

**ACT.2M** El TOE debe utilizar \[**selección única**: *hashes publicados; mecanismos de firma digital*] que estén autorizados por el CCN para autenticar las actualizaciones firmware/software antes de instalarlas.

**ACT.3** El TOE debe permitir la actualización del *firmware/software* únicamente a usuarios con rol de administrador en la interfaz de gestión correspondiente.

**ACT.4** El TOE debe estar empaquetado de forma que, si se elimina, no deje rastro de su instalación (excepto por configuraciones y ficheros de salida o auditoría).

> <u>Nota de aplicación</u>: Este requisito se considerará aplicable únicamente en los casos en los que el producto sea proporcionado como un software a instalar sobre un dispositivo de usuario final. En caso de que el TOE se distribuya como una máquina virtual compuesta de un software *core* instalado sobre un sistema operativo convencional, estos requisitos también se considerarán aplicables y aplicarán únicamente a dicho software *core*.

**ACT.5** El TOE no debe descargar, modificar, reemplazar o actualizar su propio código binario.

> <u>Nota de aplicación</u>: Este requisito se considerará aplicable únicamente en los casos en los que el producto sea proporcionado como un software a instalar sobre un dispositivo de usuario final. En caso de que el TOE se distribuya como una máquina virtual compuesta de un software *core* instalado sobre un sistema operativo convencional, estos requisitos también se considerarán aplicables y aplicarán únicamente a dicho software *core*.  Además, este requisito no considerado aplicable en el caso de que el TOE se actualice automáticamente, tal y como permite en **ACT.1**.
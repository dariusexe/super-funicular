# 2. DESCRIPCIÓN DE LA FAMILIA DE PRODUCTOS {id=2}

## 2.1 FUNCIONALIDAD {id=2.1}

Los dispositivos de control de acceso a red tienen por objetivo asegurar que todos los dispositivos que se conectan a las redes corporativas de una organización cumplen con las políticas de seguridad establecidas, incluyendo las de pre-admisión, el cumplimiento de las políticas de seguridad implementadas por el usuario final y los controles post-admisión sobre los recursos de red a los que los usuarios y dispositivos desean acceder.

En este contexto, las funciones básicas de seguridad que proporcionan los dispositivos de esta familia son las siguientes:

`a)` Impedir accesos de entidades (dispositivos y usuarios) no autorizadas o que no implementen las políticas de seguridad exigidas.

`b)` Gestionar el acceso a los recursos de la red en base a permisos o roles.

Por tanto, este tipo de productos gestionan los siguientes datos:

`a)` Archivos de configuración que definen las políticas de seguridad.

`b)` Objetos de archivos con los que opera (gestiona su acceso), que podrían ser de granularidad diferente a los utilizados por la plataforma donde se instala el software *core*. Así, mientras el sistema operativo se enfoca a trabajar con objetos fundamentales como ficheros o interfaces de comunicación entre procesos, este tipo de productos tienen la capacidad de trabajar con abstracciones de más alto nivel que pueden ser implementadas como una combinación de objetos fundamentales.

## 2.2 CASOS DE USO {id=2.2}

Se contempla un solo caso de uso que admitirá múltiples configuraciones, dando lugar a la definición de políticas de seguridad que se deberán seguir en la organización.

### 2.2.1. CASO DE USO 1 - GESTIÓN DEL CONTROL DE ACCESO A LA RED {id=2.2.1}

Este tipo de dispositivos se suelen encontrar ubicados dentro de la arquitectura de red, en una capa previa a los servicios o recursos de la organización a los cuales se pretende aplicar un control de acceso.

El proceso de control de acceso a red se divide en varias fases:

`a)` Autenticación de la entidad (dispositivo o usuario) en función de los mecanismos establecidos por la organización (usuario y contraseña, clave privada, MFA, etc.). Esta funcionalidad podría ser realizada por el propio producto o delegarse en un servicio externo. El presente anexo no recoge esta funcionalidad, por lo que deberá llevarse a cabo una evaluación STIC Complementaría para incluir dicha funcionalidad bajo el alcance.

`b)` En caso de llevar a cabo un proceso de autenticación exitoso, el producto realizará una verificación de que la entidad cumple la política de seguridad establecida.

`c)` Por último, en caso de que se hayan verificado con éxito los requisitos indicados anteriormente, se permitirá el acceso a los recursos de la red en función de los privilegios o roles asignados a cada entidad. La gestión de los privilegios o roles asignados a cada entidad es delegada en un servicio externo (normalmente, un servicio de directorio).

La Figura **1** muetra un esquema de la arquitectura del sistema, que podrá ser implementada por un solo producto con múltiples capacidades o por un conjunto de productos.

![Esquema](repository/es/families/control_acceso/a1/img/esquema.jpg)

## 2.3 DElIMITACIÓN DEL ALCANCE DEL DISPOSITIVO {id=2.3}

Este tipo de productos pueden presentarse en distintos formatos: **equipo dedicado o *appliance*** (hardware provisto de firmware y software dedicado), **máquina virtual** (el hipervisor sobre el que corra no formará parte del alcance), **aplicación software** o **SaaS**, con las funcionalidades necesarias para cumplir su finalidad. En caso de ofrecer funcionalidades adicionales a las definidas en la sección [2.1](#2.1), éstas quedan fuera del alcance analizado, debiendo ser evaluadas conforme a los RFS específicos aplicables a tales funcionalidades complementarias.

Adicionalmente, suele ser habitual que en las máquinas y dispositivos a proteger deban contar una **aplicación software** específica que se usará para comunicarse con el servidor NAC *core* con el objetivo de evaluar el cumplimiento del dispositivo final de usuario antes de autorizar o mantener su conexión a la red. En caso de que se requiera una aplicación software específica para garantizar el funcionamiento principal del producto, esta deberá incluirse bajo el alcance de la evaluación.


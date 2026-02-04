# 2. DESCRIPCIÓN DE LA FAMILIA DE PRODUCTOS {id=2}

## 2.1 FUNCIONALIDAD {id=2.1}

Los productos asociados a esta familia se utilizan para interconectar los segmentos físicos de una red y habilitar la circulación de datos entre dichos segmentos. Los conmutadores trabajan a nivel de enlace (capa 2) del modelo de interconexión de sistemas abiertos (ISO/IEC 7498-1) y dirigen el tráfico según direccionamiento físico o Media Access Control (MAC) de Ethernet. Algunos conmutadores también ofrecen funciones adicionales tales como segmentación de redes virtuales (VLAN) y conmutación a nivel de red (capa 3).

Salvo que existan características avanzadas que deban configurarse de manera específica siendo un dispositivo “administrado” (p.ej.: VLANs), el conmutador no requiere configuración ya que ésta es automática siendo considerados como dispositivos “no administrados”. Para ello, su funcionalidad les permite escuchar el tráfico en cada puerto y descubrir en cuál está conectado cada dispositivo, para a continuación enviar el tráfico directamente al puerto de destino correspondiente. El proceso de conmutación se realiza en hardware a la velocidad que permite el cable sin prácticamente período de latencia.

En este contexto proporcionan las siguientes funciones básicas de seguridad:

* Administración de puertos, asignándoles prioridades, habilitándolos o deshabilitándolos para su uso.

* Filtrado MAC y otros tipos de funciones de "seguridad de puertos".

* Definición de redes VLAN para la segregación en segmentos lógicos de una red.

Los productos incluidos en esta familia pueden ofrecer otras funcionalidades complementarias (p.ej. enrutamiento a nivel de enlace, capa 3) no específicamente contempladas en este documento.

## 2.2 CASOS DE USO {id=2.2}

Dependiendo de las funcionalidades del producto explotadas y de la finalidad o el contexto en que se utilicen, se contemplan dos casos de uso para esta familia de productos tal y como se definen a continuación.

### 2.2.1. CASO DE USO 1 - UNIÓN DE SEGMENTOS DE UNA RED {id=2.2.1}

En este caso se utiliza uno o varios conmutadores (switches) dentro de una red para realizar la conexión de múltiples equipos dentro del mismo segmento de red. Los equipos enviarán información por la red que pasará por los switches que la encauzarán hacia su destino dentro de la misma red o hacia otras redes interconectadas mediante dispositivos capaces de realizar el debido enrutamiento.

![Esquema](repository/es/families/switches/d3/img/casouso1.jpg)
<p class='description-center'>Figura 1 - Caso de uso 1 - Unión de segmentos de una red</p>

### 2.2.2. CASO DE USO 2 - CREACIÓN DE REDES VIRTUALES DENTRO DE UNA RED FÍSICA {id=2.2.2}

Este caso de uso es compatible con el anterior, siendo una funcionalidad añadida que se explota en determinados entornos con la intención de crear redes aisladas/segregadas de forma virtual.

Las Redes de Área Local Virtuales (VLAN) son redes lógicas independientes configuradas dentro de una misma red física. Varias VLAN pueden coexistir en un único conmutador físico o en una única red física. En este caso de uso, el conmutador o switch se utiliza para la creación de varias redes VLAN permitiendo el aislamiento de las redes virtuales (A, B y C en el ejemplo) o bien la interconexión sólo de aquellas que se desee. 

![Esquema](repository/es/families/switches/d3/img/casouso2.jpg)
<p class='description-center'>Figura 2 - Caso de uso 2 - Creación de VLANs</p>

## 2.3 DELIMITACIÓN DEL ALCANCE DEL PRODUCTO {id=2.3}

Para este tipo de productos se pueden encontrar diferentes despliegues, los cuales no dependen del caso de uso asociado. Este producto se suele presentar como un único componente en distintos formatos: **equipo dedicado** o **appliance** (hardware provisto de firmware y software dedicado), **máquina virtual** (el hipervisor sobre el que corra no formará parte del alcance), **aplicación software** o **SaaS**, con las funcionalidades necesarias para cumplir su finalidad.

Por otro lado, para cualquier tipo de despliegue anteriormente mencionado, puede darse el caso de que el producto ofrezca una interfaz de gestión local (línea de comandos) y/o una interfaz web donde poder realizar las mismas configuraciones a través de una interfaz gráfica. En ese caso, ambas interfaces estarán incluidas en el alcance, aunque este estará limitado a las funciones de administración relativas a la funcionalidad específica para este tipo de producto. En caso de ofrecer funcionalidades adicionales, éstas quedan fuera del alcance analizado, debiendo ser evaluadas conforme a los RFS específicos aplicables a tales funcionalidades complementarias para poder incluirse dentro del alcance.
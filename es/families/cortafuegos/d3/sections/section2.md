# 2. DESCRIPCIÓN DE LA FAMILIA DE PRODUCTOS {id=2}

## 2.1 FUNCIONALIDAD {id=2.1}

Los productos asociados a la familia Cortafuegos están orientados a la protección de interconexiones, fundamentalmente para permitir, limitar, cifrar y/o descifrar el tráfico hacia o desde una red a la que protegen en base a un conjunto de normas y otros criterios establecidos por un usuario administrador.

Estos dispositivos interconectan dos o más redes, de forma que todas las comunicaciones que se establezcan entre dichas redes pasen a través del cortafuegos, con objeto de examinar cada mensaje y bloquear aquellos que no cumplan los criterios de seguridad especificados.

En este contexto proporcionan las siguientes funciones básicas de seguridad:

   * Protección frente al tráfico de red externo a la red que protegen limitando los paquetes entrantes en función de la política aplicada.

   * Protección frente a ataque internos.

   * Restricción de acceso al exterior para elementos de la red interna. Sólo se permite la salida a aquellos dispositivos o usuarios especificados en la política aplicada.

La protección puede tener lugar a diferentes niveles dentro de las capas definidas por el modelo de interconexión de sistemas abiertos (ISO/IEC 7498-1)[^1] y en particular se contemplan en este documento a nivel de red (capa 3) y nivel de transporte (capa 4).

Los productos incluidos en esta familia pueden ofrecer otras funcionalidades complementarias (p.ej. redes virtuales privadas o *proxy*), que deberán cumplir con los RFS de la familia correspondiente.

## 2.2 CASOS DE USO {id=2.2}

Dependiendo de las funcionalidades del producto explotadas y de la finalidad o el contexto en que se utilicen, se contemplan dos casos de uso para esta familia de productos tal y como se definen a continuación.

### 2.2.1. CASO DE USO 1 - DISPOSITIVO FRONTERA {id=2.2.1}

El dispositivo se encuentra en una zona donde protege una red frente a una red exterior, como por ejemplo Internet.

![Esquema](repository/es/families/cortafuegos/d3/img/casouso1.jpg)
<p class='description-center'>Figura 1 - Ejemplo de Caso de uso 1-Dispositivo frontera</p>

### 2.2.2. CASO DE USO 2 - SEGMENTACIÓN DE REDES {id=2.2.2}

El dispositivo se encuentra en una zona donde protege dos redes internas entre sí, es decir, segmenta ambas redes y permite que únicamente el tráfico autorizado fluya de una a otra. El principal problema de este tipo de configuración será el de controlar los accesos entre las redes para limitarlos únicamente a los dispositivos deseados.

![Esquema](repository/es/families/cortafuegos/d3/img/casouso2.jpg)
<p class='description-center'>Figura 2 – Ejemplo de Caso de Uso 2: Segmentación de Redes</p>

## 2.3 DELIMITACIÓN DEL ALCANCE DEL PRODUCTO {id=2.3}

Este tipo de productos pueden presentarse en distintos formatos: **equipo dedicado** o ***Appliance*** (hardware provisto de firmware y software dedicado), **máquina virtual** (el hipervisor sobre el que corra no formará parte del alcance), **aplicación software** o **SaaS**, con las funcionalidades necesarias para cumplir su finalidad. En caso de ofrecer funcionalidades adicionales a las definidas en la sección [2.1](#2.1), éstas quedan fuera del alcance analizado, debiendo ser evaluadas conforme a los RFS específicos aplicables a tales funcionalidades complementarias.


[^1]: Modelo de interconexión de sistemas abiertos (ISO/IEC 7498-1) es un modelo de referencia para los protocolos de la red de arquitectura en capas creado por la Organización Internacional de Normalización (ISO) y la Comisión electrotécnica Internacional (IEC).

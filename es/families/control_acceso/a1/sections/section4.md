# 4. PROBLEMA DE SEGURIDAD {id=4}

## 4.1 HIPÓTESIS SOBRE EL ENTORNO DE EJECUCIÓN {id=4.1}

Para la utilización en condiciones óptimas de seguridad de esta familia de productos, es necesario que se integre en un entorno de trabajo que cumpla una serie de condiciones mínimas de protección:

* {{ common_sections.hipotesis_entorno_ejecucion.usuarios_confiables_control_usuario_final }}

   > <u>Nota de aplicación</u>: Un ***dominio de uso*** es el entorno delimitado dentro de un sistema o infraestructura que establece los límites de operación permitidos para los usuarios, definiendo qué recursos pueden gestionar, que acciones pueden ejecutar y en qué condiciones. Por lo tanto, cualquier acción fuera del dominio de uso establecido debe entenderse como potencialmente maliciosa.
   

   > <u>Nota de aplicación</u>: Con intención de que el concepto dominio de uso aplicado en este documento no conduzca a error, se presentan los siguientes ejemplos:

   >1. **Usuario con permisos y acceso a una API explotable ante buffer overflow y posibilidad de escalar privilegios.** Dentro del dominio de uso este usuario podría modificar parámetros permitidos y realizar sus tareas administrativas. Sin embargo, si explota una vulnerabilidad de tipo buffer overflow para ejecutar código arbitrario y escalar privilegios fuera de lo que sus permisos o dominio de uso le permite, estaría actuando de forma maliciosa. No obstante, la API tendría una no-conformidad sobre la vulnerabilidad detectada. En ningún caso, esta vulnerabilidad se vería cubierta por que el usuario tiene permisos de administración.

   >2. **Usuario con permisos privilegiados a un dashboard con un RCE explotable.** En este caso el usuario autorizado con acceso al panel de control para monitorear datos de la empresa, dentro de su dominio de uso podría visualizar registros, generar informes y configurar parámetros dentro de los límites establecidos. Sin embargo, si este usuario explota una vulnerabilidad de ejecución de código remoto para ejecutar comandos arbitrarios en el servidor con privilegios elevados, estaría fuera de su dominio de uso de forma maliciosa.

* {{ common_sections.hipotesis_entorno_ejecucion.proteccion_fisica }}

* {{ common_sections.hipotesis_entorno_ejecucion.actualizaciones_periodicas }}

* {{ common_sections.hipotesis_entorno_ejecucion.proteccion_credenciales }}

* {{ common_sections.hipotesis_entorno_ejecucion.plataforma_confiable }}

* {{ common_sections.hipotesis_entorno_ejecucion.usuarios_confiables_control_plataforma }}

### 4.2 ACTIVOS SENSIBLES A PROTEGER {id=4.2}

Los recursos que deben protegerse mediante el uso de esta familia de productos, incluyen:

   * {{ common_sections.activos_a_proteger.acpss }}

   * {{ common_sections.activos_a_proteger.acpsc }}

   > <u>Nota de aplicación</u>: el activo “claves privadas” aplicará a las claves privadas usadas por el TOE para autenticarse en las comunicaciones.

   * {{ common_sections.activos_a_proteger.accomunicaciones }}

   > <u>Nota de aplicación</u>: las entidades autorizadas hacen referencia a componentes del TOE, componentes del entorno operacional y usuarios (tanto administradores como no administradores) con acceso al TOE como el cliente final del producto.

   * {{ common_sections.activos_a_proteger.acred }}

   ## 4.3 AMENAZAS {id=4.3}

Las principales amenazas a las que el uso de esta familia de productos pretende hacer frente son:

   * {{ common_sections.amenazas.a_noaut }}

   * {{ common_sections.amenazas.a_mitm }}

   * {{ common_sections.amenazas.a_act }}

   * {{ common_sections.amenazas.a_man }}

   * {{ common_sections.amenazas.a_mem }}

   * {{ common_sections.amenazas.a_red }}

   ## 4.4 TRAZABILIDAD AMENAZAS Y REQUISITOS DE SEGURIDAD {id=4.4}
   
   En la siguiente tabla se trazan qué Funciones de Seguridad definidas en los apartados [5](#5) y [6](#6) cubren las amenazas definidas en el apartado [4.3](#4.3):
   
   <div align="center">
   
   |     | A.NOAUT | A.MITM | A.ACT | A.MAN | A.MEM | A.RED        |
   |:---:|:-------:|:------:|:-----:|:-----:|:-----:|:-----------:|
   | ADM | X       |        |       |       |       | X           |
   | IAU | X       |        |       |       |       |             |
   | COM | X       | X      |       |       |       |             |
   | CIF | X       | X      |       |       |       |             |
   | ACT |         |        | X     |       |       |             |
   | AUD | X       |        |       |       |       |             |
   | PSC | X       |        |       |       |       |             |
   | PRO |         |        |       | X     |       |             |
   | EXP | X       |        |       |       | X     |             |
   | STM | X       |        |       |       |       |             |
   | CERT| X       | X      |       |       |       |             |
   | NAC |         |        |       |       |       | X           |
   
   </div>

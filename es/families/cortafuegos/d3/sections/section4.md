# 4. PROBLEMA DE SEGURIDAD {id=4}

## 4.1 HIPÓTESIS SOBRE EL ENTORNO DE EJECUCIÓN {id=4.1}

Para la utilización en condiciones óptimas de seguridad de esta familia de productos, es necesario que se integre en un entorno de trabajo que cumpla una serie de condiciones mínimas de protección:

   * {{ common_sections.hipotesis_entorno_ejecucion.usuarios_confiables_control_usuario_final }}

   * {{ common_sections.hipotesis_entorno_ejecucion.proteccion_fisica }}

   * {{ common_sections.hipotesis_entorno_ejecucion.actualizaciones_periodicas }}

   * {{ common_sections.hipotesis_entorno_ejecucion.proteccion_credenciales }}

   * {{ common_sections.hipotesis_entorno_ejecucion.plataforma_confiable }}

   * {{ common_sections.hipotesis_entorno_ejecucion.usuarios_confiables_control_plataforma }}
   
   * {{ common_sections.hipotesis_entorno_ejecucion.publicacion_actualizaciones }}
   

## 4.2 ACTIVOS SENSIBLES A PROTEGER {id=4.2}

Los recursos que deben protegerse mediante el uso de esta familia de productos, incluyen:

   * {{ common_sections.activos_a_proteger.acpss }}

   * {{ common_sections.activos_a_proteger.acpsc }}

   * {{ common_sections.activos_a_proteger.accomunicaciones }}

   * {{ common_sections.activos_a_proteger.actrafico }}

## 4.3 AMENAZAS {id=4.3}

Las principales amenazas a las que el uso de esta familia de productos pretende hacer frente son:

   * {{ common_sections.amenazas.a_noaut }}

   * {{ common_sections.amenazas.a_mitm }}

   * {{ common_sections.amenazas.a_act }}

   * {{ common_sections.amenazas.a_man }}

   * {{ common_sections.amenazas.a_mem }}

   * {{ common_sections.amenazas.a_fw }}


## 4.4 TRAZABILIDAD AMENAZAS Y REQUISITOS DE SEGURIDAD {id=4.4}

En la siguiente tabla se trazan qué Funciones de Seguridad definidas en los apartados [5](#5) y [6](#6) cubren las amenazas definidas en el apartado [4.3](#4.3):

|      | **A.NOAUT** | **A.MITM** | **A.ACT** | **A.MAN** | **A.MEM** | **A.FW** |
| :--: | :-----: | :----: | :---: | :---: | :---: | :--: |
| **ADM**  |    **X**    |        |       |       |       |  **X**   |
| **IAU** |    **X**    |        |       |       |       |      |
| **COM**  |    **X**    |   **X**    |       |       |       |      |
| **CIF**  |    **X**    |   **X**    |       |       |       |      |
| **ACT**  |         |        |   **X**   |       |       |      |
| **AUD**  |    **X**    |        |       |       |       |      |
| **PSC**  |    **X**    |        |       |       |       |      |
| **PRO**  |         |        |       |   **X**   |       |      |
| **EXP**  |    **X**    |        |       |       |   **X**   |      |
| **STM**  |    **X**    |        |       |       |       |      |
| **CERT** |    **X**    |   **X**    |       |       |       |      |
| **FWL**  |         |        |       |       |       |  **X**   |
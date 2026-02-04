# 3. INCLUSIÓN EN EL CPSTIC {id=3}

## 3.1 PRODUCTOS {id=3.1}

## 3.1.1 ENS CATEGORÍA MEDIA {id=3.1.1}

Para que un **producto** de esta familia pueda ser incluido en el CPSTIC bajo la categoría Media del ENS, deberá disponer de una Certificación Nacional Esencial de Seguridad (LINCE)[^2] que incluya los RFS reflejados en el apartado [5](#5), que deberán ser evaluados considerando el problema de seguridad definido en el presente documento.

En el caso de que el producto incluya funcionalidades de **Enrutador**, se permite que la certificación Nacional Esencial de Seguridad (LINCE) incluya los RFS reflejados en el presente documento y se añadan los RFS incluidos en anexo D.1: Enrutadores de la guía CCN-STIC 140 *Taxonomías de referencia para productos de seguridad TIC*.

El alcance de la evaluación deberá incluir el módulo de evaluación básico de 25 días de esfuerzo. Los módulos de Evaluación Criptográfica (MEC) y de Revisión de Código Fuente (MCF) serán opcionales.

Adicionalmente, la realización de una Evaluación de Mecanismos Criptográficos nacional (MEMeC) de nivel CL1 se considerará equivalente a incluir el módulo de Evaluación Criptográfica (MEC) bajo el alcance de la evaluación.


## 3.1.2 ENS CATEGORÍA ALTA {id=3.1.2}

Para que un **producto** de esta familia pueda ser incluido en el CPSTIC bajo la categoría Alta del ENS, deberá estar certificados de acuerdo a la norma *Common Criteria*. Dicha certificación deberá evidenciar el problema de seguridad definido en el presente documento e incluir los Requisitos Fundamentales de Seguridad recogidos en el apartado [6](#6). Consulte el apartado [8](#8) para verificar la trazabilidad entre los Requisitos Fundamentales de Seguridad recogidos en el apartado [6](#6) y los SFRs de los principales perfiles de protección de Common Criteria aplicables a este tipo de productos.

El nivel de confianza EAL (*Evaluation Assurance Level*) con el que deben ser evaluados los requisitos exigidos para esta familia será:

   * **El determinado por el perfil de protección** para aquellos SFR incluidos en los perfiles exigidos cuando los productos se encuentren certificados contra alguno de los perfiles anteriormente descritos.

   * **EAL2 o superior** en el caso en el que el producto no se encuentre certificado contra ningún perfil.

En caso de que alguno de los requisitos indicados en el apartado [6](#6) no se encuentre recogido en la declaración de seguridad del producto, pero este sí implemente esa función de seguridad, se podrá llevar a cabo una **evaluación STIC complementaria**, cuyo objetivo será verificar el cumplimiento de esos requisitos.

[^2]: Toda la información relativa a esta metodología se encuentra disponible en la web del Organismo de Certificación (<https://oc.ccn.cni.es>)

## 3.2 PRODUCTOS DESPLEGADOS EN LA NUBE {id=3.2}

Para que un **producto desplegado en la nube** de esta familia pueda ser incluido en el CPSTIC, deberá superar una Evaluación de Productos en la nube (CICLON) que incluya los RFS reflejados en el apartado [6](#6), que deberán ser evaluados considerando el problema de seguridad definido en el presente documento. Deberá de tenerse en cuenta la aplicabilidad de los RFS reflejados en el apartado [6](#6) en el caso de que el TOE sea un producto desplegado en la nube, definida en el apartado [7](#7).

La categoría de ENS en la que se incluirá el **producto desplegado en la nube** dependerá de la Certificación de Conformidad del ENS que posea el sistema sobre el que se despliega éste junto al Porcentaje de Garantía Compuesto (PGC) de CICLON.
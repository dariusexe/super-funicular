**PSC.2** El TOE debe borrar todos los PSC que utilice una vez finalice su uso implementando uno de los siguientes métodos de borrado.

`a)` Para memoria volátil, la destrucción podrá ser realizada utilizando los siguientes métodos:

* Una pasada de sobreescritura utilizando alguno de los siguientes métodos:

    * Un patrón pseudoaleatorio generado por el RBG.

    * Todo cero o uno.
    
    * Algún valor que no contenga ningún parámetro de seguridad crítico (PSC).

* Destrucción de la referencia a la clave directamente seguida por una llamada al “recolector de basura” de la memoria.

* Apagado de la memoria.

`b)` Para memoria no volátil:

* Que emplee un algoritmo de wear-leveling, la destrucción deberá consistir en alguno de los siguientes métodos:

    * Una sola pasada de sobrescritura consistente en ceros, unos u otro valor que no contenga ningún PSC.

    * Borrado de bloque.

* Que no emplee un algoritmo wear-leveling, la destrucción deberá ejecutarse por:
                  
    * Una o más pasadas de sobrescritura consistente en ceros, unos o algún valor que no contenga ningún CSP seguidos de una lectura de verificación.

    * Borrado de bloque.

Y si la lectura de verificación de los datos sobrescritos falla, el proceso deberá ser repetido de nuevo hasta alcanzar un número N (N>1) de intentos en el cual se devuelva un error.

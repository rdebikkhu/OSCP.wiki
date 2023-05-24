Burp suite es una herramienta de pruebas de seguridad web.

Se basa en en ver cosas que no podemos ver a simple vista, para posteriormente modificar las respuestas y probar con otros valores.

en la pestaña PROXY podemos ver GET Y POST y pasarlas a otras pestañas como intruder para hacer algun intento de ataque, o repeater para volver a enviar la peticion modificada si queremos.

configurar firefox:

En Firefox, podemos hacer esto navegando a about:preferences#general , desplazándonos hacia abajo hasta Configuración de red y luego haciendo clic en Configuración .

Elijamos la opción Manual , configurando la dirección IP y el puerto de escucha apropiados. En nuestro caso, el proxy (Burp) y el navegador residen en el mismo host, por lo que usaremos la dirección IP de loopback 127.0.0.1 y especificaremos el puerto 8080.

# NMAP 

herramienta potente de enumeración

Para la enumeración básica de puertos TCP podemos usar -sS (escaneo Syn o "silencioso") o un escaneo -sT (escaneo completo de tres vías tcp).

## Escaneo Syn o tcp incompleto

Aunque muchas veces se le llame escaneo silencioso, los fw actuales son capaces de detectar trafico tcp incompleto que es en lo que se basa este escaneo.

cuando mandamos un paquete Syn la máquina objetivo tendría que responder syn-ack y nuestra maquina responde ACK completando la comunicación. este escaneo lo que hace es no mandar el último paquete ACK. Se necesita tener privilegios root o sobre los socket incompletos ya que no puede realizarse sin estos.
Genera menos trafico que el completo. por lo que lo hace un poco menos detectable.

ejemplo de escaneo incompleto: nmap -sS {ip}.

## Tcp completo 

Este completa la comunicación de tres caminos o vias, es interesante usarlo sobre ciertos proxis (investigar más sobre esto).
-sT

cuando realicemos un escaneo podemos incluir -sU para que busque también puertos UDP.

este  envía paquetes ICMP y otros paquetes a puertos conocidos por ejemplo al 161 le enviara también paquetes SNMP.

La mayoría de los fw tienen el trafico icmp capado por lo que puede que no sea muy confiable este.

## -sn

Al realizar un barrido de red con Nmap usando la opción -sn , el proceso de descubrimiento de host consiste en algo más que enviar una solicitud de ICMP. Nmap también envía un paquete TCP SYN al puerto 443, un paquete TCP ACK al puerto 80 y una solicitud de marca de tiempo ICMP para verificar si un host está disponible.

grep Up si creamos un archivo grepeable para ver los host activos.

## -O 

nmap mostrara el sistema operativo del host si lo conoce. sí no lo tiene claro no lo muestra, podemos forzar esto con --osscan-guess.
muchos fw o elementos de red cambian las cabeceras pudiendo alterar esto.

## -A para un análisis de servicios con opciones adicionales

## NSE Nmap Scripting Engine

Podemos ussar scripts para funciones de nmap como descubrir cabeceras http o titulos de las páginas...   /usr/share/nmap/scripts estos se encuentras en esa ruta.

` nmap --script http-headers 192.168.50.`

podemos usar el siguiente comando para ver una descripción del script:

` nmap --script-help http-headers`






# Comandos básicos Nmap:
## comando fav de Alex murga

`### > nmap -p- --open -sS -min-rate 5000 -vvv -n -Pn <DIR_IP> -oG <fichero de salida>`

## opciones

`-p-` todos los puertos. 

`--open` puertos abiertos.

`-sS` sondeo tipo sync sigiloso: El sondeo SYN es relativamente sigiloso y poco molesto, ya que no llega a completar las conexiones TCP.

`-min-rate`  numero paquetes por segundos: 5000 es para ir rapido.

**-vvv **  triple verbose imprime más información sobre el scaneo y a su vez lo muestra segun hace el descubrimiento.

** -n **  no aplique resolucion dns.

** -pn**  no ping para el descubrimiento de equipos.

** -oG**  Salida grep "investigar salida -oX xml".
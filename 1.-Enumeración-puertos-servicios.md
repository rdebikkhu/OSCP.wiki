# Comandos básicos Nmap para realizar una enumeración:
## Comando NMAP para comprobar todos los puertos de una máquina

`### > nmap -p- --open -sS --min-rate 5000 -vvv -n -Pn <DIR_IP> -oG <fichero de salida>`

#### Opciones

`-p-` todos los puertos. 

`--open` puertos abiertos.

`-sS` sondeo tipo sync sigiloso: El sondeo SYN es relativamente sigiloso y poco molesto, ya que no llega a completar las conexiones TCP.

`-min-rate`  numero paquetes por segundos: 5000 es para ir rapido.

`-n` no aplique resolucion dns.

`-pn` no ping para el descubrimiento de equipos.

`-oG` Salida en formato grepeable "investigar salida -oX xml".

## Comando NMAP para comprobar a fondo los puertos abiertos de una máquina

`### > nmap -p<OPEN_PORTS> -sCV <DIR_IP> -oN <fichero de salida>`

#### Opciones

`-p<OPEN_PORTS>` todos los puertos abiertos separados por comas. 

`-sCV` sondeo tipo sC y sV. sC ejecuta una serie de scripts de reconocimientos y sV intentará saber la versión de los servicios que se ejecutan en cada puerto.

`-oN` Salida en formato de lectura humana (Sencillo de leer).
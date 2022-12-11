
Empezamos la máquina catalogada por OS como fácil.
Primero hacemos un ping para asegurarnos la conectividad, y con el [Time to live ](https://github.com/rdebikkhu/OSCP/wiki/TTL--Time-to-Live-diferentes-OS)que nos da podemos hacernos una idea de que sistema operativo tiene.

Lo siguiente que hacemos es tirar el siguiente comando


> nmap -p- --open -sS—min-rate 5000 -vvv -n -Pn &lt;DIR_IP&gt; -oG
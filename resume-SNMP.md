Es un protocolo que se basa en UDP.

Es utilizado para administrar redes: simple network manager protocol.

SNMP 1, 2 y 2c el tráfico no esta cifrado por lo que las credenciales de SNMP van en claro por la red.

os protocolos SNMP tradicionales también tienen esquemas de autenticación débiles y, por lo general, se dejan configurados con cadenas de comunidad públicas y privadas predeterminadas, es decir, public, private o default.

SNMP v3 usa cifrado DES-56 debil o AES-256 que es más robusto.

En SNMP es destacable el uso de MIB MANAGEMENT INFORMATION BASE, es una base de datos que contiene informacion sobre la red
<html>
<body>
<!--StartFragment-->

  |  
-- | --
1.3.6.1.2.1.25.1.6.0 | Procesos del sistema
1.3.6.1.2.1.25.4.2.1.2 | Programas en ejecución
1.3.6.1.2.1.25.4.2.1.4 | Ruta de procesos
1.3.6.1.2.1.25.2.3.1.4 | Unidades de almacenamiento
1.3.6.1.2.1.25.6.3.1.2 | Nombre del software
1.3.6.1.4.1.77.1.2.25 | Cuentas de usuario
1.3.6.1.2.1.6.13.1.3 | Puertos locales TCP

<blockquote style="box-sizing: border-box; margin: 0px 0px 1rem; color: rgb(255, 255, 255); font-family: Inter, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(26, 18, 37); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 8px; color: var(--main-font-color); font-size: 12px; line-height: 21px; font-family: Inter; text-align: center; font-style: italic;"><font style="box-sizing: border-box; vertical-align: inherit;"><font style="box-sizing: border-box; vertical-align: inherit;">Tabla 1: valores MIB de SNMP de Windows</font></font></p></blockquote><!--EndFragment-->
</body>
</html>
podemos usar onesixtyone para intentar encontrar alguna maquina que tenga las cadenas por defecto mencionadas
echo public > community
echo private >> community
echo manager >> community
for ip in $(seq 1 254); do echo 192.168.50.$ip; done > ips
onesixtyone -c community -i ips

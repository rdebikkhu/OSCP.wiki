Los DNS suelen contener una serie de registros de los que podemos sacar info:

 * *NS* contienen el nombre de los server que alojan los registros dns es decir los servidores autorizados para resolverç

*  *R* Host contienen los nombres de los host asociados a una dirección ipv4

*  *AAAA* igual pero de ipvs

*  *MX* Mail exchange

*  *PTR* Puntero para realizar busquedas en registros inversa es decir ver registros de una ip

*  *TXT* archivos de texto plano de los cuales podemos obtener info.
 
Kali linux
 

` host [nombre host]`
 
 `host -t $tipo [nombre host]`

ejemplo:
 host as.es
 
 host -t mx as.es
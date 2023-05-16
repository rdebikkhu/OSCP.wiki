
Cuando nos enfrentamos a un servidor de ficheros samba, el protocolo que usa es el smb.

Podemos usar el siguiente comando:

       smbclient -N -L \\\\[Target_IP]\\  

-N no password.

-L List.

Ejemplo:

        Sharename       Type      Comment

        ---------       ----      -------

        ADMIN$          Disk      Remote Admin

        backups         Disk      

        C$              Disk      Default share

        IPC$            IPC       Remote IPC

vemos que backups no tiene contraseña podemos acceder a el con el siguiente comando:

        smbclient -N \\\\IP\\backups


también podemos enumerar rapidamente con:
           enum4linux  -a IP 

para hacer una enumeración rápida y que nos ofrezca algo más de info como usuarios o cualquier otra cosa.

desde PS podemos ver los recursos del servidor con: 
            
               net view \\ip o nombre /all

también podemos usar el script de nmap para saber por ejemplo si la maquina es vulnerable a eternalblue vulnerabilidad del protocolo  SMB 2017 por la cual wanacry conseguía el control de las maquinas.

   

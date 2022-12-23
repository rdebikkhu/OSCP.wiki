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


   

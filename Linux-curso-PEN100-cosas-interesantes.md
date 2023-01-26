File Descriptors

File descriptors are integer values assigned to a file.

**stdin IN 0**

**stdout OUT 1**

**stderr ERROR  2**

`cat pruebas 2>/dev/null`
no se mostraran los errores en el shell.

***

`ls -la` muestra enlaces simbolicos

***

Podemos recuperar los registros del kernel con el comando `dmesg `.

***

Busqueda de archivos con  permisos Suid de grupo o de usuario para posibles escaladas:

`find / -perm -4000 -ls` para  SUID

`find / -perm -2000 -ls` para  SGID

O agrupamos los dos permisos entre paréntesis con el caracter de escape '\' y con la opción '-o' que indica 'este o aquel' un or booleno.

`#> find / \( -perm -4000 -o -perm 2000 \) -ls `

Como los listados suelen ser bastante largos, puedes redireccionar la salida del comando a un archivo con '>', para ser analizado con calma.

`#> find / \( -perm -4000 -o -perm 2000 \) -ls > archivos_con_suid_sgid.txt`


***
for user in $(cut -f1 -d: /etc/passwd); do crontab -u $user -l; done ver todos los crontab por usuario

***
# Elevaciones de privilegios en Linux.
Se puede ver los privilegios que tiene la cuenta actual con respecto al uso de /bin/sudo con el siguiente comando.

    sudo -l

Hay que mirar la versión de sudo, porque puede ser vulnerable:

    sudo -V

Mirar si tiene instalado doas, que es una herramienta similar a SUDO.

    find / -name *doas* 2>/dev/null

Busqueda de archivos con  permisos Suid de grupo o de usuario para posibles escaladas:
> Para  SUID

    find / -perm -4000 -ls 2>/dev/null

> para  SGID

    find / -perm -2000 -ls 2>/dev/null
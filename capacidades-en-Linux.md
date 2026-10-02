

## CAP_SETUID: cómo una capability puede convertirse en escalada de privilegios
Contexto: las capabilities de Linux

Históricamente, en Linux el modelo era binario: o eras root (UID 0) y podías todo, o eras un usuario normal. Las capabilities se introdujeron para trocear ese poder de root en permisos más granulares, de modo que un proceso pudiera tener solo la porción de privilegio que necesita en lugar de todo.

La idea es sólida, pero tiene un matiz importante: algunas capabilities son, en la práctica, equivalentes a root. CAP_SETUID es una de ellas.
Por qué es una escalada de privilegios

El problema aparece cuando esta capability se asigna a un binario o proceso al que puede acceder un usuario sin privilegios. Las capabilities se pueden fijar sobre ejecutables como atributos del fichero:



### Ficheros y permisos (DAC)
CAP_CHOWN (0), CAP_DAC_OVERRIDE (1), CAP_DAC_READ_SEARCH (2), CAP_FOWNER (3), CAP_FSETID (4), CAP_LINUX_IMMUTABLE (9), CAP_MKNOD (27), CAP_LEASE (28)

### Identidad / credenciales ← aquí vive tu tema
CAP_KILL (5), CAP_SETGID (6), CAP_SETUID (7), CAP_SETPCAP (8), CAP_SETFCAP (31)

### Red
CAP_NET_BIND_SERVICE (10), CAP_NET_BROADCAST (11), CAP_NET_ADMIN (12), CAP_NET_RAW (13)

### IPC
CAP_IPC_LOCK (14), CAP_IPC_OWNER (15)

### Administración del sistema / kernel
CAP_SYS_MODULE (16), CAP_SYS_RAWIO (17), CAP_SYS_CHROOT (18), CAP_SYS_PTRACE (19), CAP_SYS_PACCT (20), CAP_SYS_ADMIN (21), CAP_SYS_BOOT (22), CAP_SYS_NICE (23), CAP_SYS_RESOURCE (24), CAP_SYS_TIME (25), CAP_SYS_TTY_CONFIG (26)

### Auditoría, MAC y seguridad
CAP_AUDIT_WRITE (29), CAP_AUDIT_CONTROL (30), CAP_MAC_OVERRIDE (32), CAP_MAC_ADMIN (33), CAP_SYSLOG (34), CAP_AUDIT_READ (37)

### Energía / observabilidad (añadidas recientemente)
CAP_WAKE_ALARM (35), CAP_BLOCK_SUSPEND (36), CAP_PERFMON (38), CAP_BPF (39), CAP_CHECKPOINT_RESTORE (40)




Nivel 1 — root casi directo
CAP_SETUID — la estrella. setuid(0) + shell = root inmediato. Es el ejemplo de tu post.

CAP_SETGID — menos directo, pero cambiar de grupo permite acceder a recursos protegidos por grupo (p. ej. shadow, docker) y suele ser el segundo paso de una cadena.

CAP_SETFCAP — permite asignar capabilities a ficheros. Te concedes tú mismo cap_setuid+ep sobre un binario y caes en el caso anterior. Muy infravalorada.

CAP_SYS_ADMIN — apodada "el nuevo root" por la cantidad de operaciones que agrupa (montajes, namespaces, etc.). Superficie enorme; casi siempre convertible en escalada o en escape de contenedor.

Nivel 2 — lectura/escritura arbitraria de ficheros

Aquí no obtienes UID 0 directamente, pero lees o escribes cualquier fichero → root por la puerta de atrás.

CAP_DAC_OVERRIDE — ignora los chequeos de permisos de lectura/escritura/ejecución. Escribes en /etc/passwd, /etc/shadow, un cron, un servicio de systemd… y ya está.

CAP_DAC_READ_SEARCH — ignora los chequeos de lectura y de búsqueda en directorios. Lees /etc/shadow para crackear hashes; además es la base del clásico Shocker (escape de contenedor vía open_by_handle_at).

CAP_FOWNER / CAP_CHOWN — manipulan propiedad/permisos de ficheros; se combinan con las anteriores para construir la cadena.
Nivel 3 — ejecución en contexto privilegiado o en el kernel

CAP_SYS_MODULE — cargar módulos del kernel = ejecución de código arbitrario en anillo 0. Compromiso total; muy relevante en escapes de contenedor.

CAP_SYS_PTRACE — adjuntarse a procesos de root e inyectar código → ejecución como root sin tocar ficheros.

CAP_SYS_RAWIO — acceso de E/S en crudo (/dev/mem, puertos): leer/escribir memoria del kernel o disco directamente.

CAP_BPF / CAP_PERFMON — permiten lecturas de memoria del kernel y trucos con eBPF; superficie creciente y cada vez más mirada.

Nivel 4 — red y post-explotación (no escalada directa, pero oro para lateral movement)

CAP_NET_RAW — sniffing y packet crafting → ARP spoofing, MITM, captura de credenciales en la red.

CAP_NET_ADMIN — reconfigurar interfaces, rutas, firewall → pivoting y evasión.

Especial contenedores (si documentas Docker/K8s)

Las que convierten un contenedor en un escape son principalmente CAP_SYS_ADMIN, CAP_SYS_MODULE, CAP_DAC_READ_SEARCH, CAP_SYS_PTRACE, CAP_SYS_RAWIO y CAP_MKNOD (crear un nodo de dispositivo para leer el disco del host). Es el set que conviene auditar en cualquier --cap-add.


El cómo se explota cada una está documentado públicamente en GTFOBins (filtrando por "Capabilities") y en HackTricks/PEASS; para el artículo te recomiendo enlazar ahí las técnicas concretas y probar las PoC en tu propio laboratorio, en vez de dar exploits paso a paso.
La peligrosidad real depende mucho del binario que porte la capability y de la versión del kernel/distro; lo que en un sistema es trivial, en otro puede estar mitigado (seccomp, LSM, no_new_privs). Conviene que lo matices para no simplificar en exceso.
Para el lado defensivo, el contrapunto natural de esta lista es: getcap -r / en el hardening, CapabilityBoundingSet en systemd y revisión de --cap-add en contenedores.

# Detección
bash
##  Buscar capabilities sobre ficheros en todo el sistema
getcap -r / 2>/dev/null

##  Ver las capabilities del proceso actual
grep Cap /proc/self/status
capsh --decode=<valor_hex>

## Mitigación
No concederla salvo necesidad real. Si un servicio necesita cambiar de usuario, normalmente arranca como root y descarta privilegios, en lugar de que un binario sin confianza los adquiera.

Principio de mínimo privilegio. Si de verdad hace falta, acótala al binario estrictamente necesario y documenta el motivo.
En systemd, revisar AmbientCapabilities y CapabilityBoundingSet para no filtrar más de lo imprescindible.
En contenedores, no añadir la capability (--cap-add) sin justificación; por defecto Docker ya la retira en parte del set.
Incluir la auditoría de capabilities (getcap -r /) en los checklists de hardening.


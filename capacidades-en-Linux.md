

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

























<html>
<body>
<!--StartFragment--><html><head></head><body><h1><code>CAP_SETUID</code> y las capabilities de Linux como vector de escalada de privilegios</h1>
<blockquote>
<p><strong>Nota.</strong> Contenido educativo y defensivo. Los ejemplos están pensados para ser
reproducidos <strong>únicamente en laboratorios propios y autorizados</strong>. El objetivo es
entender <em>por qué</em> ciertas capabilities equivalen a root y <em>cómo</em> detectarlas y
mitigarlas, no facilitar su abuso.</p>
</blockquote>
<hr>
<h2>1. Contexto: el modelo de capabilities</h2>
<p>Históricamente Linux tenía un modelo de privilegios binario: o eras <code>root</code> (UID 0),
que salta todos los chequeos de permisos del kernel, o eras un usuario normal. Desde
el kernel 2.2 ese poder se <strong>trocea</strong> en unidades más pequeñas llamadas <em>capabilities</em>,
de modo que un proceso pueda tener solo la porción de privilegio que necesita.</p>
<p>La idea es sólida y encaja con el principio de mínimo privilegio. El matiz, y el motivo
de este artículo, es que <strong>algunas capabilities son en la práctica equivalentes a root</strong>.
<code>CAP_SETUID</code> es el ejemplo canónico.</p>
<hr>
<h2>2. <code>CAP_SETUID</code> en detalle</h2>
<h3>Qué permite</h3>
<p>Según <code>capabilities(7)</code>, <code>CAP_SETUID</code> autoriza <strong>manipulaciones arbitrarias</strong> de los
UIDs mediante <code>setuid(2)</code>, <code>setreuid(2)</code>, <code>setresuid(2)</code> y <code>setfsuid(2)</code>, además de
falsificar el UID al pasar credenciales por sockets UNIX.</p>
<p>La palabra clave es <em>arbitrarias</em>. Un proceso normal no puede cambiar su UID a voluntad;
uno con <code>CAP_SETUID</code> sí — <strong>incluyendo cambiarlo a 0</strong>, que por definición es root.</p>
<h3>Por qué es una escalada</h3>
<p>El riesgo aparece cuando la capability recae sobre un binario accesible por un usuario
sin privilegios. Las capabilities se fijan sobre ejecutables como atributos del fichero:</p>
<pre><code class="language-bash"># Un administrador asigna la capability a un binario
setcap cap_setuid+ep /ruta/al/binario
</code></pre>
<p>Si el binario es un intérprete (Python, Perl, etc.), un usuario sin privilegios puede
pedirle que ponga su propio UID a 0 y lance una shell:</p>
<pre><code class="language-python">import os
os.setuid(0)
os.system("/bin/bash")
</code></pre>
<p>El resultado es una shell como root. <strong>No se ha explotado ninguna vulnerabilidad</strong>: el
binario hizo exactamente lo que la capability le autoriza. El fallo está en la
<em>asignación</em>, no en el código. Conceder <code>CAP_SETUID</code> a algo no confiable es casi idéntico
a conceder root.</p>
<blockquote>
<p><strong>A verificar.</strong> Para que funcione sobre un intérprete, este debe conservar la capability
en sus conjuntos <em>permitted</em> y <em>effective</em>. Muchos intérpretes y mecanismos de seguridad
descartan privilegios al arrancar, por lo que no siempre es tan directo. Conviene
probarlo en tu propia distro/versión de kernel antes de afirmar nada.</p>
</blockquote>
<h3>Detección</h3>
<pre><code class="language-bash"># Buscar capabilities sobre ficheros en todo el sistema
getcap -r / 2&gt;/dev/null

# Ver las capabilities del proceso actual
grep Cap /proc/self/status
capsh --decode=&lt;valor_hex&gt;
</code></pre>
<h3>Mitigación</h3>
<ul>
<li><strong>No concederla salvo necesidad real.</strong> Un servicio que necesita cambiar de usuario
suele arrancar como root y <em>descartar</em> privilegios, en lugar de que un binario sin
confianza los adquiera.</li>
<li><strong>Mínimo privilegio.</strong> Si de verdad hace falta, acótala al binario estrictamente
necesario y documenta el motivo.</li>
<li>En <strong>systemd</strong>: revisar <code>AmbientCapabilities</code> y <code>CapabilityBoundingSet</code>.</li>
<li>En <strong>contenedores</strong>: no añadir la capability vía <code>--cap-add</code> sin justificación.</li>
<li>Incluir <code>getcap -r /</code> en los checklists de <em>hardening</em>.</li>
</ul>
<hr>
<h2>3. Las capabilities: cuántas hay y de qué tipo</h2>
<p>En kernels actuales (≥ 5.9) hay <strong>41 capabilities</strong>, numeradas del bit 0 al 40. El valor
de referencia en el kernel es <code>CAP_LAST_CAP</code> y el total es <code>CAP_LAST_CAP + 1</code>. La última
es <code>CAP_CHECKPOINT_RESTORE</code> (desde Linux 5.9).</p>
<blockquote>
<p><strong>A verificar.</strong> El número 41 vale para kernels ≥ 5.9. En sistemas más antiguos puede
haber menos. Compruébalo en tu máquina con <code>capsh --print</code> o
<code>grep CAP_LAST_CAP /usr/include/linux/capability.h</code>.</p>
</blockquote>
<h3>Agrupadas por área funcional</h3>
<p>No existe una taxonomía oficial del kernel; este agrupamiento es orientativo.</p>

Área | Capabilities
-- | --
Ficheros y permisos (DAC) | CAP_CHOWN (0), CAP_DAC_OVERRIDE (1), CAP_DAC_READ_SEARCH (2), CAP_FOWNER (3), CAP_FSETID (4), CAP_LINUX_IMMUTABLE (9), CAP_MKNOD (27), CAP_LEASE (28)
Identidad / credenciales | CAP_KILL (5), CAP_SETGID (6), CAP_SETUID (7), CAP_SETPCAP (8), CAP_SETFCAP (31)
Red | CAP_NET_BIND_SERVICE (10), CAP_NET_BROADCAST (11), CAP_NET_ADMIN (12), CAP_NET_RAW (13)
IPC | CAP_IPC_LOCK (14), CAP_IPC_OWNER (15)
Administración de sistema / kernel | CAP_SYS_MODULE (16), CAP_SYS_RAWIO (17), CAP_SYS_CHROOT (18), CAP_SYS_PTRACE (19), CAP_SYS_PACCT (20), CAP_SYS_ADMIN (21), CAP_SYS_BOOT (22), CAP_SYS_NICE (23), CAP_SYS_RESOURCE (24), CAP_SYS_TIME (25), CAP_SYS_TTY_CONFIG (26)
Auditoría, MAC y seguridad | CAP_AUDIT_WRITE (29), CAP_AUDIT_CONTROL (30), CAP_MAC_OVERRIDE (32), CAP_MAC_ADMIN (33), CAP_SYSLOG (34), CAP_AUDIT_READ (37)
Energía / observabilidad (recientes) | CAP_WAKE_ALARM (35), CAP_BLOCK_SUSPEND (36), CAP_PERFMON (38), CAP_BPF (39), CAP_CHECKPOINT_RESTORE (40)


<hr>
<h2>7. Hardening: checklist defensivo</h2>
<ul>
<li>[ ] <code>getcap -r / 2&gt;/dev/null</code> — inventario de capabilities sobre ficheros.</li>
<li>[ ] Revisar <code>AmbientCapabilities</code> y <code>CapabilityBoundingSet</code> en unidades de systemd.</li>
<li>[ ] Auditar todos los <code>--cap-add</code> en Docker/Kubernetes (<code>securityContext.capabilities</code>).</li>
<li>[ ] Aplicar seccomp y un LSM (AppArmor/SELinux) sobre servicios expuestos.</li>
<li>[ ] <code>no_new_privs</code> donde sea posible.</li>
<li>[ ] Sysctls: <code>kernel.yama.ptrace_scope</code>, <code>kernel.unprivileged_bpf_disabled</code>, <code>kernel.modules_disabled</code>.</li>
<li>[ ] Monitorización de <code>setcap</code>/<code>setuid</code> con auditd.</li>
</ul>
<hr>
<h2>8. Referencias</h2>
<ul>
<li><code>man 7 capabilities</code> — fuente primaria; contrástala con tu versión de kernel.</li>
<li>Cabecera del kernel: <code>include/uapi/linux/capability.h</code>.</li>
<li><strong>GTFOBins</strong> — técnicas por binario; filtrar por <em>Capabilities</em>.</li>
<li><strong>HackTricks / PEASS-ng</strong> — metodología de enumeración y escalada en laboratorio.</li>
</ul>
<hr>
<blockquote>
<p><strong>Supervisión y alcance.</strong> Este documento es un borrador de apoyo. La peligrosidad real
de cada capability depende del binario que la porte y de la versión de kernel/distro;
lo que en un sistema es trivial, en otro puede estar mitigado (seccomp, LSM,
<code>no_new_privs</code>). Verifica cada afirmación y cada PoC en tu propio entorno antes de
publicar o actuar sobre ella.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>


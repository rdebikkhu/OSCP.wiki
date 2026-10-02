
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


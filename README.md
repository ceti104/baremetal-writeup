# Informe de resolución de laboratorio — Baremetal

**Práctica 02 · Primera entrega · Versión 1.0**

## 1. Identificación y objetivo

### 1.1 Ficha del informe

| Campo | Valor |
|---|---|
| Título e identificador | Resolución del laboratorio Baremetal — práctica 02 |
| Autoría | Xián García Parga |
| Máquina, plataforma y autor original | Baremetal, DockerLabs; R3leant (Daniel Damota Maldonado) |
| URL de procedencia | https://dockerlabs.es/maquinas/295/descargar |
| Fecha y hora | 28/11/2026. Kali registraba UTC−05:00; inicio documentado 13:19:55 (18:19:55 UTC). Cierre en capturas con metadatos de ZIP de 21:19, sin zona confirmada. |
| Versión y estado | 1.0 — primera entrega, 28/11/2026 |
| Distribución | Writeup público; copias de evidencias sensibles con ocultaciones; originales reservados |

### 1.2 Objetivo y criterio de finalización

Desplegar Baremetal dentro de Kali Linux en una VM propia de VirtualBox, identificar los servicios disponibles, estudiar los riesgos de IPMI, realizar las comprobaciones autorizadas de gestión remota y analizar la protección del arranque. El criterio funcional consiste en alcanzar el resultado del reto en su consola simulada y conservar evidencias de las comprobaciones.

### 1.3 Resumen ejecutivo

**Resultado principal:** se ha acreditado la presencia de HTTP (80/tcp) e IPMI 2.0 (623/udp). Las capturas muestran que la prueba específica de IPMI notificó la obtención de material de autenticación y una coincidencia de contraseña para la cuenta de gestión. Posteriormente, IPMItool devolvió información del controlador y una sesión SOL operativa. La consola del reto mostró un arranque modificado, identidad `uid=0(root)` y el mensaje `Congratulations!`.

**Impacto demostrado y límites:** control de la interfaz de gestión y acceso a la consola de emergencia simulada del laboratorio. No se acredita ejecución arbitraria como root real del contenedor, del kernel de Kali, de VirtualBox o de un servidor físico. El PCAP acredita 14 paquetes de identificación IPMI; no constituye por sí solo una prueba del intercambio de autenticación asociado a CVE-2013-4786.

**Medida prioritaria:** restringir el acceso a la red de gestión, robustecer credenciales y proteger la configuración de arranque. Se proponen medidas; no se han aplicado ni verificado correcciones.

## 2. Entorno y alcance

### 2.1 Autorización y límites

| Campo | Valor |
|---|---|
| Autorización | El alcance autorizado de este laboratorio comprende las etapas más allá de la enumeración, el acceso a la interfaz de gestión, las modificaciones de arranque, el procedimiento automático y la comprobación específica de IPMI. |
| Activos autorizados | Exclusivamente `baremetal_container`, IP observada `172.17.0.2`, dentro de la VM propia. Servicios observados 80/tcp y 623/udp. |
| Exclusiones | Otros contenedores, anfitrión, equipos de terceros, redes y sistemas externos. |
| Ventana y parada | Trabajo documentado el 28/11/2026; detener la comprobación y cerrar el laboratorio. Horario autorizado exacto no aportado. |
| Conocimiento inicial | Material de DockerLabs y vídeo de referencia. No se acredita la entrega de una credencial inicial. |

### 2.2 Entorno reproducible

| Rol | Sistema y versión | Identificador o red | Configuración relevante |
|---|---|---|---|
| Equipo de trabajo | Kali GNU/Linux Rolling 2026.2, x86_64 | Usuario y hostname `kali`; shell zsh | `eth0` inicialmente 10.0.2.15/24, puerta de enlace 10.0.2.2. Compatible con NAT; la configuración de VirtualBox no aparece en las capturas. |
| Motor | Docker Engine Community 29.10.1 | Contexto `default`, servidor local Kali | Servicio `active`; instalación Docker CE desde repositorio Debian trixie. |
| Red Docker | Bridge predeterminada | `docker0`, 172.17.0.0/16, gateway 172.17.0.1 | `Internal: false`; no se observa publicación de puertos en `docker port`. |
| Objetivo | Imagen `baremetal:latest` | `baremetal_container`, 172.17.0.2/16 | Estado running/healthy en las evidencias; MAC 6e:98:44:e9:1d:7c coincide entre Docker y Nmap. |

**Material de origen:** `Baremetal.zip` (58 229 736 bytes), `baremetal.tar` (183 139 328 bytes) y `auto_deploy.sh` (7 993 bytes). Las tres huellas de `archivos/SHA256SUMS.txt` coinciden con los archivos del ZIP de trabajo aportado. No se incluyen los materiales originales en esta entrega.

**Herramientas:** Nmap 7.99 (reconocimiento y NSE), IPMItool 1.8.19 (gestión), curl (HTTP; la captura C11 muestra 8.20.0), Metasploit Framework (comprobación específica), tcpdump (captura de tráfico), unzip y sha256sum (integridad), Docker CE (despliegue). La versión exacta de tcpdump no se acredita.

**Limitaciones:** no existe captura de la configuración de VirtualBox, instantánea ni desconexión externa. La red Docker no es `--internal`. No se afirma aislamiento absoluto. El controlador y el arranque son una simulación educativa; las cadenas de versión de la consola no acreditan firmware o kernel físicos. Kali mantuvo UTC−05:00. Las marcas de archivos ZIP no incluyen zona horaria, por lo que se distinguen de los tiempos internos de Nmap y HTTP.

## 3. Procedimiento realizado

### 3.1 Método y fases realmente ejecutadas

Preparación del entorno → despliegue → identificación del objetivo → reconocimiento TCP/UDP → investigación de IPMI → comprobación específica → gestión remota → evaluación del arranque simulado → cierre. Se contrastaron registros originales de herramientas y capturas.

### 3.2 Cronología

Todas las acciones corresponden al 28/11/2026. Las horas con `−05:00` proceden de Kali; `UTC` procede de los registros. Las demás marcas se consignan como orden de evidencia sin inferir su zona.

| Fecha/hora o referencia | Paso | Acción y motivo | Resultado | Evidencias |
|---|---|---|---|---|
| 13:19:55 −05:00 | P-01 | Identificar Kali, arquitectura, disco y red | Kali 2026.2; configuración inicial acreditada | C01–C02 |
| Antes del despliegue | P-02 | Revisar e instalar herramientas | IPMItool y Docker CE instalados; motor activo | C03–C12 |
| Antes del despliegue | P-03 | Crear carpetas, verificar ZIP y calcular huellas | Extracción correcta; Bash sin error sintáctico | C13–C15 |
| Antes de los escaneos | P-04 | Desplegar imagen original | Script indica 172.17.0.2 | C16 |
| Antes de los escaneos | P-05 | Contrastar IP, estado, red y ruta | healthy, bridge y docker0 | C17–C19, E-01–E-03 |
| 14:51:39–14:51:52 −05:00 | P-06 | Identificar TCP y versión | 80/tcp abierto, HTTP Python 3.11.2 | C20, E-04–E-05 |
| 19:52:33 UTC (cabecera) | P-07 | Examinar página HTTP y guardar contenido | HTTP 200; página educativa | C21–C22, C25–C26, E-08–E-09 |
| 14:53:27 y 14:53:55 −05:00 | P-08 | Identificar UDP/IPMI | 623/udp abierto, IPMI 2.0 | C27, E-06–E-07 |
| Durante la revisión web | P-09 | Investigar CVE-2013-4786 | Hipótesis basada en material educativo | C23–C24, E-09 |
| Posterior al reconocimiento | P-10 | Captura de tráfico y prueba específica | PCAP con 14 paquetes; la prueba específica notifica coincidencia de contraseña | C28–C32, E-10 |
| Posterior a P-10 | P-11 | Consultar gestión y abrir SOL | Información del BMC y sesión SOL operativa | C33–C34 |
| Posterior a P-11 | P-12 | Evaluar arranque y resultado del reto | Reinicio, GRUB, consola simulada root y éxito del reto | C35–C38 |
| Cierre (marca ZIP 21:16–21:19 sin zona) | CIERRE | Cerrar script y revisar Docker | Sin contenedores ni imágenes en el listado | C39–C40 |

### 3.3 Registro de pasos y resultados relevantes

**P-01 y P-02.** En Kali, `cat /etc/os-release`, `uname -m`, `hostname`, `whoami`, `ip -br addr`, `ip route` y `date -Is` identifican el equipo de trabajo. Se instalaron IPMItool y Docker CE; `sudo systemctl is-active docker` devolvió `active`. La consulta `docker info` identifica el servidor como Kali. Antes del despliegue no había contenedores ni imágenes. Evidencias C01–C12.

**P-03.** Se creó `~/HackEtiLabs/docker/practica-02-baremetal` con los subdirectorios de trabajo. `unzip -t` no informó errores; se extrajeron los dos archivos. Se calcularon huellas y se verificó sintaxis Bash. Una comprobación sintáctica no demuestra la seguridad funcional del script. Evidencias C13–C15 y E-11.

**P-04 y P-05.** Se ejecutó el script de despliegue original en la carpeta `origen`. Se contrastó la IP con `docker inspect`, el estado con Docker y la ruta con `ip route get`. El registro original dice `Nombre=/baremetal_container Imagen=baremetal Estado=running`. La consulta de puertos publicados no produjo salida. Evidencias C16–C19 y E-01–E-03.

**P-06.** Nmap examinó los 65 535 puertos TCP del objetivo. Observó 65 534 cerrados y 80/tcp abierto; el reconocimiento de versión mostró:

```text
80/tcp open  http  syn-ack ttl 64 SimpleHTTPServer 0.6 (Python 3.11.2)
```

La respuesta ARP y el MAC coinciden con Docker. No se deduce una vulnerabilidad por el mero puerto abierto. Evidencias C20 y E-04–E-05.

**P-07.** La página `http://172.17.0.2/` explicó IPMI, BMC, SOL y los riesgos de exposición. curl obtuvo `HTTP/1.0 200 OK`, `Server: SimpleHTTP/0.6 Python/3.11.2` y guardó 10 398 bytes de HTML. Evidencias C21–C26 y E-08–E-09.

**P-08.** Nmap registró:

```text
623/udp open  asf-rmcp udp-response ttl 64
IPMI-2.0
UserAuth: password, md5, md2, null
PassAuth: auth_msg, auth_user, non_null_user
Level: 1.5, 2.0
```

La información anunciada justifica estudiar autenticación, pero no confirma por sí sola acceso sin credenciales ni la vulnerabilidad. Se examinó únicamente el puerto UDP 623, no todos los puertos UDP. Evidencias C27, E-06–E-07.

**P-09.** La propia página web del laboratorio relaciona CVE-2013-4786 con RAKP en IPMI 2.0 y el riesgo de comprobación de contraseñas fuera de línea. La hipótesis fue que el servicio simulado podía presentar ese comportamiento. No se aportó captura de consulta externa; se distingue la web del laboratorio de las referencias externas recomendadas. Evidencias C23–C24, E-09.

**P-10.** Se capturó tráfico UDP del objetivo mediante tcpdump. La evidencia actualizada C29 muestra `14 packets captured`, `14 packets received by filter` y `0 packets dropped by kernel`, así como la lectura del archivo. El PCAP entregado mide 1.181 bytes y contiene 14 registros UDP completos: siete de Kali (172.17.0.1) hacia Baremetal (172.17.0.2:623) y siete en sentido contrario. C28 acredita la identificación UDP/IPMI a las 18:18 −05:00. Separadamente, Metasploit informó que encontró material de autenticación y que este coincidía con una contraseña de la cuenta de gestión; indicó un objetivo procesado y ejecución finalizada. El resultado se conserva como evidencia visual C32 con el material sensible oculto. No se presenta el PCAP como evidencia de dicha validación. No se incluye una secuencia operativa de recuperación de credenciales en este registro.

**P-11.** IPMItool devolvió datos de `mc info` y `chassis status`, incluidos IPMI Version 2.0 y System Power on. Aunque apareció `Unable to Get Channel Cipher Suites`, hubo respuestas útiles. SOL mostró `[SOL Session operational. Use ~? for help]` y después una petición de autenticación del sistema simulado. No se acredita autenticación convencional en el sistema operativo. Evidencias C33–C34.

**P-12.** El controlador respondió `Chassis Power Control: Reset` y la consola mostró `CHASSIS RESET / POWER EVENT`, un menú identificado como `GNU GRUB 2.06`, arranque con argumentos modificados y una consola de emergencia de laboratorio. La comprobación de identidad y el reto mostraron:

```text
uid=0(root) gid=0(root) groups=0(root)
root
Congratulations!
```

La evidencia acredita el resultado de la simulación, no privilegios efectivos de root del sistema anfitrión ni ejecución de comandos arbitrarios reales. Se reservan los detalles operativos de elusión de autenticación en las capturas de entrega; originales bajo custodia del estudiante. Evidencias C35–C38.

**Cierre.** Se interrumpió el script de despliegue. Su mensaje informó de la eliminación del laboratorio. Los listados posteriores `sudo docker ps -a` y `sudo docker images` no mostraron recursos. Evidencias C39–C40.

## 4. Comprobaciones y resultados

### 4.1 Resumen de hallazgos

| ID | Hallazgo y activo | Estado | Severidad contextual propuesta | Evidencias |
|---|---|---|---|---|
| F-01 | Interfaz IPMI alcanzable desde Kali, 623/udp | Exposición confirmada; no demuestra exposición pública ni vulnerabilidad por sí sola | Informativa como observación aislada; relevante por privilegios de gestión | E-03, E-06, E-07, C27 |
| F-02 | Debilidad de autenticación IPMI 2.0, compatible con CVE-2013-4786 | Comportamiento acreditado en el simulador mediante herramienta; sin traza de paquetes | Alta potencial, por riesgo de acceso administrativo | C23, C32, C33 |
| F-03 | Contraseña de gestión débil | Coincidencia notificada por herramienta y acceso de gestión posterior; evidencia visual | Alta contextual, dado el nivel de gestión observado | C32–C34 |
| F-04 | Edición de arranque sin barrera adicional observada | Confirmada en la simulación del reto | Alta potencial por capacidad de eludir la autenticación normal; sin extrapolar a hardware | C35–C38 |

No se calcula CVSS: no se dispone de una caracterización íntegra de un producto real ni de un vector evaluado. La valoración es contextual, no una puntuación oficial.

### 4.2 Fichas de hallazgo

#### F-01 — Exposición de la interfaz IPMI

- **Activo y condiciones:** 172.17.0.2, 623/udp, bridge local no interna, acceso desde Kali.
- **Estado y causa:** servicio alcanzable el 28/11/2026, confirmado por respuesta UDP e identificación NSE. No consta acceso desde otras redes.
- **Referencia y reproducción:** P-05 y P-08; E-03, E-06 y E-07. La prueba de descubrimiento no requiere validar credenciales.
- **Impacto demostrado:** visibilidad del servicio y de opciones anunciadas. Potencial: ampliar superficie de ataque de gestión si hubiera redes no autorizadas con acceso.
- **Prioridad, corrección y contención:** restringir acceso por red de gestión dedicada y reglas de filtrado; inventariar clientes autorizados. No confundir la red bridge con aislamiento absoluto.
- **Responsable/plazo propuestos:** administración de redes, antes de exponer un BMC real. Verificar que un cliente autorizado conserva la gestión y que los clientes no autorizados no alcanzan el servicio. Corrección no aplicada; nueva prueba no realizada.

#### F-02 — Debilidad de autenticación compatible con CVE-2013-4786

- **Activo:** servicio IPMI 2.0 simulado, 623/udp. Fecha 28/11/2026.
- **Causa e hipótesis:** el diseño de autenticación RAKP puede exponer material criptográfico relacionado con la comprobación de contraseñas fuera de línea. La versión por sí sola no acredita el problema.
- **Referencia:** CVE-2013-4786. Aplicabilidad al escenario educativo indicada por su página; no se ha identificado un producto físico afectado.
- **Evidencia:** P-09/P-10, C23, C32; la herramienta informa recuperación y coincidencia de material de autenticación. C33 acredita acceso a gestión posterior. E-10 acredita tráfico de identificación UDP/IPMI, pero no confirma el mecanismo de autenticación vulnerable a nivel de paquetes.
- **Impacto:** se ha mostrado el comportamiento del reto y el acceso de gestión; no se ha probado compromiso de otros sistemas ni se ha analizado una implementación física.
- **Severidad y prioridad:** alta contextual, al afectar a una interfaz privilegiada. No se asigna CVSS.
- **Corrección de causa:** evaluar firmware y alternativas de gestión mantenidas, desactivar IPMI sobre red si no es necesario y restringir acceso. Una contraseña robusta mitiga el riesgo de recuperación, pero no elimina por sí sola la debilidad de diseño del protocolo.
- **Responsable/plazo:** administración de sistemas y redes; antes de habilitar acceso a redes de usuarios. Verificar con una comprobación controlada del mecanismo y gestión legítima funcional. No aplicada; no hay resultado de nueva prueba.

#### F-03 — Debilidad de la contraseña de gestión

- **Activo y estado:** cuenta de gestión del laboratorio, 28/11/2026; coincidencia de contraseña notificada por la herramienta, acceso de gestión posterior observado.
- **Causa:** credencial susceptible de coincidencia con el conjunto de contraseñas de la prueba; no se concluye reutilización en otros servicios.
- **Referencia:** P-10/P-11, C32–C34; no se asigna un CVE independiente a la contraseña. La credencial y material criptográfico no se transcriben.
- **Impacto:** consultas administrativas y acceso SOL. No se demuestra por esta evidencia aislada acceso root del sistema operativo.
- **Severidad/prioridad:** alta contextual; cambiar credenciales conocidas, usar contraseñas únicas y robustas y revisar privilegios de cuentas. Contención: acceso restringido desde red de administración.
- **Responsable/plazo:** administración de BMC; rotación inmediata tras identificar una credencial débil. Verificar autenticación con credencial nueva y rechazo de la anterior, con bloqueo de intentos y control de accesos. Corrección no aplicada.

#### F-04 — Protección insuficiente del arranque simulado

- **Activo y estado:** consola SOL, menú GRUB 2.06 simulado; edición y arranque modificado observados el 28/11/2026.
- **Causa:** falta de una barrera adicional de autenticación observable en las operaciones de edición del reto. No se ha inspeccionado un GRUB real ni un archivo de configuración.
- **Referencia:** P-12, C35–C38. No se atribuye un CVE concreto. La consola de emergencia devolvió identidad root y éxito del reto.
- **Impacto demostrado:** acceso lógico privilegiado en la simulación. Potencial en un entorno real con condiciones equivalentes: elusión de autenticación, modificación de configuración o acceso a datos; no comprobado aquí.
- **Severidad/prioridad:** alta potencial. Proteger edición y consola de GRUB, controlar acceso de gestión remota y evaluar arranque seguro y cifrado de disco de forma complementaria; no son sustitutos unos de otros.
- **Responsable/plazo:** administración de sistemas; antes de puesta en producción. Verificar que la edición requiere autorización y que el arranque legítimo y recuperación documentada siguen funcionando. No se ha modificado la configuración defensiva ni realizado una nueva prueba.

### 4.3 Registro de evidencias

Los identificadores C01–C40 están desarrollados individualmente en `archivos/revision_capturas.md`, con rutas y SHA-256 en `archivos/indice_capturas.tsv`. Las capturas de la gestión y el arranque se conservan también dentro de `evidencias/capturas/`; no es necesario duplicarlas en otras carpetas. Todas corresponden al 28/11/2026; las horas originales de Nmap y HTTP se reproducen sin cambiar.

| ID | Archivo en evidencias/ | Momento | Qué demuestra y qué no | Hallazgo |
|---|---|---|---|---|
| E-01 | sistema/01-contenedor.txt | Antes de Nmap | Estado running | F-01 |
| E-02 | sistema/02-ip-objetivo.txt | Antes de Nmap | IP 172.17.0.2 | F-01 |
| E-03 | sistema/03-red-docker.json | Antes de Nmap | Red bridge, MAC e IP, Internal false; no aislamiento absoluto | F-01 |
| E-04 | nmap/01-tcp.{nmap,gnmap,xml} | 14:51:39 −05:00 | Un puerto TCP abierto, 65 534 cerrados | F-01 (contexto) |
| E-05 | nmap/02-servicios-tcp.{nmap,gnmap,xml} | 14:51:46 −05:00 | Identificación HTTP/Python; no vulnerabilidad confirmada | Contexto |
| E-06 | nmap/03-udp.{nmap,gnmap,xml} | 14:53:27 −05:00 | 623/udp abierto por respuesta UDP | F-01 |
| E-07 | nmap/04-ipmi-version.{nmap,gnmap,xml} | 14:53:55 −05:00 | IPMI 2.0 y capacidades anunciadas; no confirma CVE | F-01, F-02 |
| E-08 | web/01-cabeceras-http.txt | 19:52:33 UTC | HTTP 200 y servidor | Contexto |
| E-09 | web/02-pagina-principal.html | 28/11 | Contenido educativo de IPMI, SOL y CVE | F-02 |
| E-10 | ipmi/01-identificacion-ipmi.pcap | 28/11, 23:18:14–23:18:38 UTC (18:18:14–18:18:38 −05:00) | 14 paquetes UDP, siete en cada sentido, puerto 623; no valida CVE por sí solo | F-01, F-02 (contexto) |
| E-11 | ../archivos/SHA256SUMS.txt | Preparación | Huellas del material original, verificadas contra ZIP aportado | Integridad |

**Integridad y datos sensibles:** se mantienen los 18 archivos de evidencias originales sin modificación (12 Nmap, 3 sistema, 2 web, 1 PCAP). Se mantienen 40 capturas y sus identificadores. Se aplicaron ocultaciones opacas a seis copias para proteger credenciales/material criptográfico y reservar detalles operativos sensibles. El índice relaciona hashes originales y de entrega. `archivos/INTEGRIDAD_ENTREGA.sha256` permite comprobar los archivos incluidos (excepto el propio manifiesto).

### 4.4 Preguntas de reflexión y comprobaciones pendientes

Estas preguntas de reflexión se centran en los resultados y las comprobaciones del laboratorio Baremetal.

| Pregunta | Respuesta | Evidencias |
|---|---|---|
| ¿Por qué no bastó TCP? | IPMI se encontró mediante UDP; TCP solo mostró HTTP. | E-04, E-06 |
| ¿Qué son IPMI, BMC y SOL? | IPMI es la interfaz/protocolo de gestión; BMC es el controlador; SOL transporta la consola serie por la red. | E-09, C21–C22 |
| ¿Qué significa 623/udp? | Es el puerto habitual de IPMI sobre red; se obtuvo respuesta UDP. | E-06–E-07 |
| ¿Qué describe CVE-2013-4786? | Riesgo de exposición de material de autenticación RAKP que permite comprobaciones de contraseñas fuera de línea. | E-09 |
| ¿IPMI 2.0 demuestra la vulnerabilidad? | No; la versión justifica la hipótesis. La prueba específica informó una coincidencia y el acceso posterior apoya el resultado del escenario. | E-07, C32–C33 |
| ¿Qué acredita acceso a gestión? | Respuestas de controlador y estado del chasis, y sesión SOL operativa. | C33–C34 |
| ¿Gestión equivale a root del SO? | No. La consola de gestión puede mostrar otra autenticación. El resultado root observado corresponde al simulador. | C34, C38 |
| ¿Por qué proteger GRUB? | La edición ocurre antes de la autenticación convencional y podría cambiar el flujo de arranque. | C36–C38 |
| ¿Qué impacto se demuestra? | Acceso al plano de gestión y éxito de la consola de emergencia simulada. No compromiso de Kali, VirtualBox ni hardware. | C32–C38 |
| ¿Cómo reducir la exposición? | Segmentar red de gestión y limitar orígenes permitidos; retirar servicios innecesarios. | E-03, E-09 |
| ¿Cómo verificar las correcciones? | Comprobar rechazo de acceso no autorizado y funcionamiento legítimo; probar controles de arranque bajo autorización. Un fallo de conexión aislado no prueba la corrección. | Propuesta; no ejecutada |
| ¿Qué límites tiene Docker? | El escenario reproduce mensajes y funciones de un servidor; no demuestra firmware físico ni privilegios reales del kernel. | C36–C38 |
| ¿Qué falta? | Acreditar VirtualBox/desconexión si se exige, confirmar la documentación del alcance autorizado, validar referencias externas. El PCAP de identificación contiene paquetes; no demuestra por sí solo CVE-2013-4786. | C01–C02, C28–C29, E-10 |

## 5. Problemas encontrados y soluciones

| ID | Síntoma | Hipótesis / comprobación | Causa y resultado | Evidencia |
|---|---|---|---|---|
| I-01 | Docker e IPMItool no aparecían al inicio | Comprobar herramientas e instalar paquetes | Instalación acreditada, motor activo | C03–C12 |
| I-02 | `Unable to Get Channel Cipher Suites` | Consultas IPMItool y sesión SOL devolvieron datos | Advertencia no bloqueante en este escenario; origen exacto no comprobado | C33–C35 |
| I-03 | Solicitud de autenticación de la consola | Gestión y autenticación del sistema son distintas | No se demuestra inicio de sesión convencional. La comprobación de arranque autorizada condujo a consola de emergencia simulada. | C34–C38 |
| I-04 | Zona horaria distinta de España | Comparar `date -Is`, JSON Docker, XML de Nmap y HTTP GMT | Diferencia documentada UTC−05:00; no se cambian marcas originales ni se asigna zona a metadatos ZIP. | C02, E-03–E-08 |

**Intentos fallidos y parada:** las evidencias entregadas incluyen el PCAP válido y las peticiones de autenticación. Cierre acreditado con eliminación del laboratorio y listados Docker vacíos.

**Pendientes:** la captura de identificación ha sido verificada. No existe evidencia de verificación de medidas correctoras; esto limita las conclusiones de remediación, no el éxito funcional observado del reto.

## 6. Contenido de la entrega e instrucciones de reproducción

### 6.1 Inventario de archivos

| Ruta | Función | Comprobación |
|---|---|---|
| README.md | Informe con siete apartados | Markdown |
| archivos/comandos.txt | Transcripción de órdenes acreditadas; operaciones sensibles referenciadas sin reproducir secuencia | Texto UTF-8 |
| archivos/SHA256SUMS.txt | Huellas originales del material | Coinciden con el ZIP de trabajo; material no incluido |
| archivos/indice_capturas.tsv | Correspondencia y huellas de capturas | 41 entradas, 40 incluidas |
| archivos/revision_capturas.md | Revisión individual de capturas | 40 incluidas y un duplicado de la selección inicial documentado |
| archivos/INTEGRIDAD_ENTREGA.sha256 | Huellas de los archivos de entrega | Verificar desde la raíz con sha256sum -c |
| evidencias/nmap/ | 4 pruebas, 3 formatos por prueba | 12 archivos originales |
| evidencias/web/ | Cabeceras y HTML | 2 archivos originales |
| evidencias/sistema/ | Identificación y red Docker | 3 archivos originales |
| evidencias/ipmi/ | PCAP de identificación IPMI | 1 archivo original actualizado; 1.181 bytes, 14 paquetes |
| evidencias/capturas/ | Evidencias visuales | 40 PNG; 6 copias con ocultaciones |

No se requiere un TAR para este documento. Se excluyen `origen/` e `imagen/` del ZIP. Los materiales de origen se conservan por separado.

### 6.2 Reproducción desde el estado inicial

**Requisitos y procedencia:** Kali Linux en VM propia, Docker Engine local operativo, herramientas de reconocimiento y gestión, ZIP original de DockerLabs. Comprobar huellas usando `archivos/SHA256SUMS.txt` cuando se haya restaurado la carpeta `origen`.

**Preparación:** revisar recursos Docker existentes, preparar carpeta de trabajo, comprobar el ZIP con `unzip -t`, extraer su contenido y revisar el script original. Se recomienda desconectar la red externa una vez obtenidos los paquetes; esta medida no está acreditada en la ejecución registrada.

**Arranque:** emplear el procedimiento automático original autorizado desde `origen`, `sudo bash auto_deploy.sh baremetal.tar`. Mantener su terminal abierta; en otra terminal comprobar estado y consultar la IP asignada a `baremetal_container`. Verificar que la ruta corresponde a Docker y no reutilizar la IP de una sesión anterior.

**Comprobación:** realizar reconocimiento TCP/UDP únicamente contra la IP comprobada y contrastar el servicio web e IPMI. Las órdenes de descubrimiento constan en `archivos/comandos.txt`. Para las comprobaciones específicas de autenticación y arranque utilizar la documentación de referencia dentro del alcance autorizado del laboratorio. El criterio de resultado es obtener evidencia de gestión y del resultado final de la simulación, no acceder a otros sistemas.

**Cierre:** interrumpir el script una vez conservadas las evidencias, comprobar el estado de contenedores e imágenes y preservar el material original. No realizar limpieza global. No se genera un TAR de entrega.

**Reproducción real:** el despliegue original y cierre están acreditados. No se ha realizado una prueba independiente de reproducción desde un TAR exportado, que no es un requisito de esta entrega. Las instrucciones no se han ejecutado nuevamente por el asistente.

## 7. Conclusiones y fuentes

### 7.1 Cumplimiento del objetivo y límites

Las evidencias permiten concluir que se ha alcanzado el resultado funcional del reto Baremetal: identificación de HTTP e IPMI 2.0, comprobación específica con coincidencia de contraseña informada, acceso a gestión y consola SOL, arranque modificado y mensaje de éxito. La evidencia de root pertenece a la consola simulada. No se ha probado control real del anfitrión, un servidor físico ni ejecución arbitraria en el contenedor. No se ha validado una corrección. El PCAP original acredita tráfico de identificación pero no la explotación por sí sola.

### 7.2 Plan de mejora

| Hallazgo | Acción | Prioridad y motivo | Responsable/plazo propuesto | Estado |
|---|---|---|---|---|
| F-01 | Segmentar y filtrar red de gestión | Alta si existe exposición innecesaria | Administración de red; antes de producción | Propuesta |
| F-02 | Evaluar firmware/protocolo y retirar servicios innecesarios | Alta por autenticación de interfaz privilegiada | Administración de sistemas; antes de producción | Propuesta |
| F-03 | Rotar credenciales y aplicar mínimo privilegio | Alta por acceso de gestión | Administración de BMC; inmediata en caso real | Propuesta |
| F-04 | Proteger edición de arranque y acceso a consola | Alta por elusión potencial de autenticación | Administración de sistemas; antes de producción | Propuesta |

### 7.3 Aprendizaje y siguiente comprobación

La práctica permite distinguir la gestión fuera de banda de los privilegios del sistema operativo, valorar conjuntamente la exposición de red, la autenticación y el arranque, y comprobar que las herramientas aportan evidencias distintas. Si se considera necesario ampliar evidencias, la siguiente comprobación sería documentar una captura de tráfico de identificación con paquetes y completar la acreditación de aislamiento de la VM.

### 7.4 Fuentes consultadas y referencias para contrastar

| ID | Fuente | Ubicación | Fecha/estado | Afirmación respaldada |
|---|---|---|---|---|
| R-03 | DockerLabs Baremetal | Página del laboratorio E-09; https://dockerlabs.es/maquinas/295/descargar | Web local acreditada | Procedencia, conceptos IPMI y escenario |
| R-04 | Nmap, ayuda NSE ipmi-version | https://nmap.org/nsedoc/scripts/ipmi-version.html | Ayuda local acreditada C27 | Descubrimiento del protocolo |
| R-05 | NVD CVE-2013-4786 | https://nvd.nist.gov/vuln/detail/CVE-2013-4786 | Referencia externa para contrastar; no consta consulta del estudiante | Autenticación RAKP |
| R-06 | Docker, bridge | https://docs.docker.com/engine/network/drivers/bridge/ | Referencia externa recomendada | Redes bridge y conectividad |
| R-07 | Manual IPMItool | https://manpages.debian.org/unstable/ipmitool/ipmitool.1.en.html | Referencia externa recomendada | Gestión y SOL |
| R-08 | Vídeo «Resolviendo mi propio CTF — Máquina Baremetal» | https://www.youtube.com/watch?v=nQ2X8NGnM7k | Material de referencia; no utilizado como evidencia de ejecución del estudiante | Contexto del reto |

### 7.5 Ayuda recibida, herramientas de IA y revisión personal

Se ha utilizado ChatGPT como apoyo para revisar los ZIP aportados, contrastar las salidas de Nmap, identificar duplicados y limitaciones, organizar y proteger las capturas y preparar el borrador del informe y el registro de comandos. No ha ejecutado Docker, Nmap ni las comprobaciones sobre la VM del estudiante. Las conclusiones se basan en evidencias aportadas; las recomendaciones no son medidas aplicadas.

### 7.6 Control de cambios

| Versión | Fecha | Cambio | Autoría/revisión |
|---|---|---|---|
| 1.0 | 28/11/2026 | Borrador a partir de evidencias reales; 40 capturas únicas, informe y registro; sin TAR | Estudiante con apoyo de ChatGPT |

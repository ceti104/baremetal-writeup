# Registro individual de capturas

41 entradas PNG; 40 únicas. C19 tiene un duplicado exacto que no se incorpora. Las capturas con ocultaciones se identifican individualmente y conservan el hash del original en `archivos/indice_capturas.tsv`.

| ID | Evidencia y límites | Tratamiento |
|---|---|---|
| C01 | Sistema Kali 2026.2, x86_64, usuario y rutas iniciales. | Original idéntico byte a byte |
| C02 | Espacio disponible y fecha de Kali con desfase -05:00. | Original idéntico byte a byte |
| C03 | Nmap, curl, unzip y sha256sum disponibles; Docker e IPMItool no aparecen. | Original idéntico byte a byte |
| C04 | Instalación de IPMItool y dependencias. | Original idéntico byte a byte |
| C05 | Fin de instalación de IPMItool. | Original idéntico byte a byte |
| C06 | Configuración de repositorio y clave, actualización de APT. | Original idéntico byte a byte |
| C07 | Selección de paquetes Docker CE. | Original idéntico byte a byte |
| C08 | Descarga e instalación de paquetes. | Original idéntico byte a byte |
| C09 | Fin de instalación de Docker CE. | Original idéntico byte a byte |
| C10 | Servicio activo, contexto default, cliente y servidor locales. | Original idéntico byte a byte |
| C11 | Docker 29.10.1, Nmap 7.99, IPMItool 1.8.19 y curl. | Original idéntico byte a byte |
| C12 | Sin contenedores ni imágenes; redes predeterminadas. | Original idéntico byte a byte |
| C13 | Creación de directorios y archivos iniciales. | Original idéntico byte a byte |
| C14 | Prueba ZIP sin errores y extracción de dos archivos. | Original idéntico byte a byte |
| C15 | Huellas SHA-256 y comprobación sintáctica Bash. | Original idéntico byte a byte |
| C16 | Despliegue automático e IP 172.17.0.2. | Original idéntico byte a byte |
| C17 | Contenedor healthy, imagen y puertos declarados. | Original idéntico byte a byte |
| C18 | IP, estado, red y consulta de publicación de puertos sin salida. | Original idéntico byte a byte |
| C19 | Ruta al contenedor por docker0. | Original idéntico byte a byte |
| C20 | 80/tcp abierto, identificación HTTP y versión. | Original idéntico byte a byte |
| C21 | Página principal y conceptos de gestión. | Original idéntico byte a byte |
| C22 | Fabricantes, SOL y gestión fuera de banda. | Original idéntico byte a byte |
| C23 | La página explica CVE-2013-4786 y segmentación. | Original idéntico byte a byte |
| C24 | Visibilidad, credenciales, segmentación y actualizaciones. | Original idéntico byte a byte |
| C25 | Alcance educativo y resumen conceptual. | Original idéntico byte a byte |
| C26 | HTTP 200 y descarga de HTML. | Original idéntico byte a byte |
| C27 | 623/udp abierto, ayuda NSE e IPMI 2.0. | Original idéntico byte a byte |
| C19 (duplicado) | Duplicado exacto de C19. | No incluido: duplicado exacto |
| C28 | Identificación UDP e IPMI 2.0 completada a las 18:18 −05:00; 623/udp abierto. | Original idéntico byte a byte; ZIP de imágenes actualizado |
| C29 | tcpdump registra 14 paquetes recibidos y capturados, 0 descartados por el kernel; lectura de 14 paquetes UDP entre Kali y Baremetal, puerto 623. | Original idéntico byte a byte |
| C30 | Inicialización de base y consola de Metasploit. | Original idéntico byte a byte |
| C31 | Preparación del módulo de comprobación; por sí sola no acredita éxito. | Copia con ocultaciones; original |
| C32 | La herramienta informa material de autenticación recuperado y coincidencia de contraseña para la cuenta de gestión. | Copia con ocultaciones |
| C33 | Consulta del controlador y estado del chasis; advertencia sobre cipher suites. | Original idéntico byte a byte |
| C34 | Sesión SOL operativa y barrera de autenticación del sistema. | Copia con ocultaciones; original |
| C35 | Respuesta de gestión que indica reinicio del chasis. | Original idéntico byte a byte |
| C36 | Evento de reinicio y menú GRUB 2.06 simulado. | Copia con ocultaciones; original |
| C37 | Arranque modificado y consola de emergencia simulada. | Copia con ocultaciones; original |
| C38 | Identidad uid=0(root), whoami root y mensaje de éxito del reto. | Copia con ocultaciones; original |
| C39 | El script informa eliminación del laboratorio. | Original idéntico byte a byte |
| C40 | Listado de evidencias y Docker sin contenedores ni imágenes. | Original idéntico byte a byte |

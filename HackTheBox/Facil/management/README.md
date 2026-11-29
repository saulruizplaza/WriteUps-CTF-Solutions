<center><h1>Management</h1></center>

![Management](img/banner.png)

## ❓ ¿Qué es Management?

Management es una máquina Linux de Hack The Box que simula la infraestructura de un proveedor de servicios de TI. Durante la práctica analizamos el portal de clientes, obtenemos acceso con la cuenta que ejecuta su servicio de autenticación y examinamos los permisos de las aplicaciones instaladas. El recorrido termina cuando conseguimos leer la flag de root desde una copia de seguridad.

## 🔝 Despliegue Management

Iniciamos la máquina en Hack The Box y conectamos Kali a la VPN con el perfil descargado de la plataforma.

**sudo openvpn archivo.ovpn**

![Conexión VPN](img/conexion_vpn.png)

## 🔎 Fase de descubrimiento

Comenzamos escaneando la IP que HTB asignó a Management. Utilizamos Nmap para identificar los servicios expuestos y sus versiones, y guardamos el resultado en **ports.txt**.

**nmap -sC -sV 10.129.221.130 -T4 -oN ports.txt**

![Escaneo de puertos y servicios de Management con Nmap](img/nmap.png)

De los 1.000 puertos TCP analizados, encontramos cinco abiertos.

| Puerto TCP | Servicio | Resultado |
|---|---|---|
| 22 | SSH | OpenSSH 9.6p1 de Ubuntu. |
| 80 | HTTP | nginx 1.24.0 redirige la petición a HTTPS. |
| 443 | HTTPS | nginx 1.24.0 redirige a **https://management.htb/**. El certificado cubre el dominio y sus subdominios mediante un comodín. |
| 4444 | TLS | Nmap propone **krb524?** de forma tentativa. El certificado del conector de administración identifica **sso.management.htb**. |
| 50389 | LDAP | El servicio acepta un bind anónimo. Los permisos de lectura del directorio quedan por determinar. |

La redirección del puerto 443 nos da el nombre que espera el portal. Para abrirlo desde Kali, asociamos **management.htb** con la IP de la máquina en **/etc/hosts**.

**10.129.221.130 management.htb**

![Resolución local del dominio de Management](img/etc-hosts.png)

Abrimos **management.htb** en el navegador. La página presenta los servicios de la empresa, entre ellos la gestión de identidades, el soporte técnico y las copias de seguridad. Seguimos el enlace **Client login** para identificar cómo se autentican los clientes.

![Portal público de Management](img/web.png)

El acceso de clientes nos lleva a **sso.management.htb**. En ese subdominio encontramos el formulario de **OpenAM Community Edition**, la aplicación que gestiona el inicio de sesión.

![Inicio de sesión de OpenAM](img/openam.png)

Revisamos el código fuente de la página para identificar la versión de la interfaz. En la configuración de RequireJS encontramos el parámetro **v=16.0.5** que se añade a los recursos web.

![Versión indicada en la configuración de RequireJS](img/version.png)

Al investigar esa versión encontramos **CVE-2026-33439**, una vulnerabilidad de deserialización de Java que afecta a OpenAM y permite ejecutar código antes de autenticarse. El proyecto corrigió el fallo en la versión **16.0.6**. [Ficha de la vulnerabilidad en NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-33439)


## 🖥️ Acceso al servidor

Durante la enumeración identificamos **OpenAM Community Edition** y encontramos la referencia **16.0.5** en el código fuente del portal. Al investigar esa versión, encontramos **CVE-2026-33439**, una vulnerabilidad de deserialización de Java que afecta a la función de recuperación de contraseña y permite ejecutar comandos antes de autenticarse. [Ficha de CVE-2026-33439 en NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-33439)

Para comprobar si Management es vulnerable, utilizamos la prueba de concepto en Python publicada por **infernosalex** en GitHub. Elegimos **id** porque su salida permite identificar al usuario que ejecuta el comando en el servidor.

OpenAM responde con **HTTP 200** y devuelve **uid=996(openam) gid=987(openam) groups=987(openam)**. Al recibir el identificador de la cuenta de servicio, confirmamos que el comando se ha ejecutado en Management con los permisos de **openam**.

El siguiente objetivo es pasar de la ejecución de un comando aislado a una sesión de terminal desde la que podamos enumerar el sistema. Al revisar los binarios de **/usr/bin**, habíamos comprobado que **Perl** estaba instalado. Por ese motivo elegimos la opción de Perl en **RevShells** para la conexión de retorno hacia Kali.

Recibimos en Kali una conexión procedente de **10.129.221.130**, la IP de Management. Esta vez ejecutamos **id** desde la propia shell y volvemos a obtener **uid=996(openam)**. Así comprobamos que la sesión remota conserva la identidad de la cuenta de servicio.

![Conexión recibida desde Management como openam](img/)

Al abrirse la shell, aparece un aviso que indica que la sesión carece de terminal de control. Pasamos al tratamiento de la **TTY** y ajustamos las variables del entorno: asignamos **xterm** a **TERM** y **bash** a **SHELL**. Desde esta sesión continuamos con la enumeración local.

![Ajuste del entorno de terminal en Management](img/tty.png)

## 🖥️ Acceso al servidor

Durante la enumeración identificamos **OpenAM Community Edition** y encontramos la referencia **16.0.5** en el código fuente del portal. Al investigar esa versión, encontramos **CVE-2026-33439**, una vulnerabilidad de deserialización de Java que afecta a la función de recuperación de contraseña y permite ejecutar comandos antes de autenticarse. [Ficha de CVE-2026-33439 en NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-33439)

Esta vulnerabilidad podemos explotarla a través del [siguiente repositorio](https://github.com/infernosalex/CVE-2026-33439-Python-PoC)

Para comprobar que realmente es vulnerable ejecutamos 
**python3 exploit.py \
  --url https://10.129.221.130/openam/ui/PWResetUserValidation \
  'id'**

Si nos devuelven los valores **uid=996(openam)** y **gid=987(openam)** confirman que el comando se ejecutó con la cuenta de servicio de OpenAM.

![PoC](img/poc.png)

Con el mismo comando se realizó ls /usr/bin y se encontró el binario perl, mediante [revshells](revshells.com) vamos a realizar una reverse shell con este lenguaje

![Preparación de la conexión de retorno](img/revshells.png)

Realizamos la prueba desde la terminal de Kali.

Antes de ejecutar la reverse shell, es necesario ponernos a escuchar al puerto 4445 con netcat, **nc -lvnp 4445**

![Conexión recibida desde Management](img/entrada-1.png)

Pegamos este comando reemplazando 'id' y ya hemos podido acceder al servidor

![Intruccion](img/Reverse.png)


![Conexión recibida desde Management](img/entrada.png)

Aplicamos tratamiento de tty para poder utilizar correctamente la shell

![Entorno de la terminal remota](img/tty.png)

## 🔓 Escalada de privilegios

Desde /opt se enumeran dos servicios

Una vez dentro del servidor como **openam**, revisamos el contenido de **/opt** e identificamos dos aplicaciones instaladas: **GLPI**, la plataforma de gestión de activos e incidencias, y **OpenAM**, el servicio de autenticación que habíamos identificado en el portal de clientes.

Desde la cuenta de servicio revisamos la configuración local de **OpenDS**. Encontramos la entrada LDAP de **Directory Manager**, cuyo atributo de contraseña utiliza el formato **SSHA512**. Se trata de un hash con sal asociado al administrador del directorio.

![Entrada de Directory Manager en OpenDS](img/ssha512.png)

No obstante, continuamos la enumeración en **GLPI**. La cuenta **openam** puede leer la configuración de conexión de esta aplicación. GLPI utiliza una base de datos local en **127.0.0.1** y se conecta con el usuario de base de datos **glpi**.

![Configuración de conexión de GLPI](img/configdb-detalle.png)

Durante la revisión de GLPI recuperamos en claro un valor que la aplicación almacenaba cifrado. La credencial recuperada corresponde, al usuario **owen**.

Descifrado mediante phg: php -r 'definde("GLPI_CONFIG_DIR","/opt/glpi/config"); require "vendor/autoload.php"; echo (new \GLPIKey()) ->decrypt("avrqW65aZWKzLAKWhPxZGn1eLj3yYAnwUp08mEazsJUWfI5cqbaP6vM12w0p/ykpmy03PW==") . "\n";'

![Sesión de openam en el directorio de GLPI](img/contrasena.png)

Contraseña: WpczC40GhTbk

Ya en la sesión de **owen**, ejecutamos **id** para comprobar el cambio de identidad. El sistema devuelve **uid=1000(owen)** y **gid=1000(owen)**. A partir de aquí trabajamos con los permisos de la cuenta local de Owen.

![Comprobación de la identidad de owen](img/image-1.png)

## 🔐 Escalada a root

Desde la sesión de **owen** comprobamos el alcance de la operación de copia de seguridad. **rdiff-backup** indica que está copiando el contenido de **/root** a **/tmp/root_backup**. Cuando listamos **/tmp**, encontramos el directorio que acaba de crear la herramienta.

![Origen y destino de la copia de seguridad](img/root-backup.png)

Entramos en la copia y encontramos **rdiff-backup-data**, que contiene los metadatos de la herramienta, y **root.txt**. Podemos leer la flag directamente desde el directorio de destino. El prompt sigue mostrando **owen**: la copia ha dejado un archivo privado de root al alcance de un usuario sin privilegios de administrador.

![Lectura de la flag de root desde la copia](img/flag_root.png)

## <img src="./img/logoactual.jpg" width=25 style="; border-radius:50%;">  ¡Hola! Me llamo Saúl Ruiz 
### Analista de Ciberseguridad | Seguridad Ofensiva y Pentesting


![YouTube](https://img.shields.io/youtube/channel/subscribers/UCcOkvgreZrXauRHyXlii0JA)
![Seguidores](https://img.shields.io/github/followers/saulruizplaza)
[![Twitter Follow](https://img.shields.io/twitter/follow/plasysx?style=social)](https://twitter.com/plasysx)


Soy Analista de Ciberseguridad y Técnico Superior en Administración de Sistemas Informáticos en Red. Actualmente desarrollo mi carrera en entornos SOC, participando en tareas de análisis, monitorización e investigación de eventos de seguridad.


Mi interés principal se orienta hacia la seguridad ofensiva, el pentesting y el análisis técnico, áreas en las que sigo formándome de manera constante para crecer profesionalmente dentro del sector.

A través de mi proyecto personal <b>[@PlaSysX](https://linktr.ee/PlaSysx)</b>, comparto contenido relacionado con informática, ciberseguridad y aprendizaje práctico, con el objetivo de aportar valor a quienes también quieren seguir creciendo en el mundo tecnológico.


[![Website](https://img.shields.io/badge/Website-plasysx.com-7B3FF2?style=for-the-badge&logo=google-chrome&logoColor=white&labelColor=101010)](https://plasysx.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Saúl_Ruiz_Plaza-0077B5?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=101010)](https://www.linkedin.com/in/saulruizplaza) [![Instagram](https://img.shields.io/badge/Instagram-@PlaSysX-E4405F?style=for-the-badge&logo=instagram&logoColor=white&labelColor=101010)](https://instagram.com/plasysx)
[![TikTok](https://img.shields.io/badge/TikTok-@plasysx_es-69C9D0?style=for-the-badge&logo=tiktok&logoColor=white&labelColor=101010)](https://tiktok.com/@plasysx_es)
[![YouTube](https://img.shields.io/badge/YouTube-Plasysx-FF0000?style=for-the-badge&logo=youtube&logoColor=white&labelColor=101010)](https://youtube.com/@Plasysx)
[![Twitter](https://img.shields.io/badge/Twitter-@plasysx-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white&labelColor=101010)](https://twitter.com/plasysx)

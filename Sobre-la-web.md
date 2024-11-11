# Sobre la web

## Introducción a Internet

Internet, la nube... Son términos que, si no estás muy familiarizado con el mundo de las redes, pueden parecer muy abstractos. Sin embargo, son más accesibles de lo que parece.

### Internet: Una Red de Ordenadores

Imagina que en tu ordenador tienes todo tipo de archivos: fotos, PDF, aplicaciones, etc.
Si conectásemos varios ordenadores por cable, podríamos crear una red Ethernet. Esta red permite que los ordenadores se comuniquen entre ellos e intercambien información.

#### Conceptos básicos de redes

<img src="https://github.com/user-attachments/assets/12f26218-5fc7-4b1d-920b-a0d14872105e" width="50%">

En este esquema vemos varios conceptos que vamos a introducir:

1. **Sistemas Finales:** Cualquier ordenador con una dirección IP conectado a la red.
    1. **Servidores:** Ordenadores que almacenan y proporcionan recursos y servicios a otros ordenadores en la red.  
     _Ejemplos comunes: servidores web, servidores de correo y servidores de archivos._
    1. **Clientes:** Acceden a los recursos y servicios proporcionados por los servidores. Los clientes son los dispositivos que utilizamos diariamente para navegar por Internet, enviar correos electrónicos, ver videos en streaming, etc.  
     _Ejemplos comunes: Ordenadores de escritorio, portátiles, móviles, Smart TV, impresoras..._
1. **Dispositivos que dirigen el tráfico de datos a través de la red**
    1. **Routers:** Conectan sub-redes entre sí. Los routers son responsables de dirigir el tráfico de datos entre diferentes redes, asegurando que los paquetes de datos lleguen a su destino correcto. En una red doméstica, el router conecta la red local a Internet.
    1. **Switches:** Conectan dispositivos entre sí dentro de una red. Los switches operan en la capa de enlace de datos del modelo OSI y son responsables de enviar datos solo al dispositivo de destino dentro de la misma red, reduciendo tráfico innecesario.
    1. **Módem:** El módem conecta tu red local al ISP y es esencial para la comunicación con Internet. A menudo aprovechamos el cable de la tele _cable coaxial_ o el teléfono _par de cobre_ para enviar también el tráfico de internet y el módem se encarga de juntar toda esta información al enviarla (y separarla al recibirla).
1. **Punto de acceso wifi:** Conectado a dispositivos por radio (sin cable) y a la red Ethernet por cable. Permite la conexión por wifi a la red Ethernet que luego se conecta a Internet a través de un router.
1. **IPS (Internet Service Provider):** Empresas que proporcionan acceso a Internet a usuarios y organizaciones. Por ejemplo Telefónica.

#### Internet: divide y conquistarás

Si visualizamos esa red pequeñita que se comunica por cable, **Internet no es más que eso, pero a lo grande**.
Está compuesta por millones de redes más pequeñas, incluyendo redes domésticas, empresariales y gubernamentales, todas interconectadas a través de una infraestructura de hardware y software.

Verlo todo a la vez es una locura, así que está **descentralizada**. En otras palabras, hacemos redes pequeñitas que se gestionan solas y las conectamos entre ellas para hacer una red global.

***

_Puedes conectarte por wifi al punto de acceso de tu casa, que suele estar pegado al router y este otro al módem de tu barrio. Tu mensaje llega por cable al router de tu proveedor de internet, pasa por muchos mas switches y routers, acaba en puntos de intercambio de internet (IXP), atraviesa continenetes por un cable submarino... Y de repente sacas de un servidor en Canadá una película para ver con tus amigos un domingo por la noche._

***

Es la **misma lógica** que si en esa red pequeñita inicial te enviase la peli el ordenador de tu vecino, pero al ser tan grande y usar los cables de muchas organizaciones distintas, metemos aparatos para conectar todos los cables entre sí de forma ordenada (switches y routers).  

Subdividimos las diferentes funciones en **"niveles de red"** para no liarnos y diseñamos todo un **sistema de direcciones IP** (Internet Protocol) para que cuando quieras conectarte a un ordenador/servidor puedas decir exactamente cuál. Igual que en correos cada casa tiene una dirección única, aquí en vez de país, municipio, calle y número tenemos números y cada ordenador conectado a internet del mundo necesita uno propio.

## Modelo OSI

Al enviar información por una red es más sencillo si lo vemos como una lista de tareas que hacer en orden.  
Tenemos por tanto modelos, formas de interpretar la red, que hacen nuestro trabajo de organizarla más asequible.

El modelo OSI (Open Systems Interconnection) es un marco conceptual que estandariza las funciones de un sistema de telecomunicaciones o de computación en siete capas distintas. Cada capa tiene una función específica y se comunica con las capas adyacentes.

NOTA: El modelo TCP/IP también es de interés.

![image](https://github.com/user-attachments/assets/666d20da-526b-4cec-83da-b45a28812640)

### Ejemplo ilustrativo

Digamos que quieres ver una película en Netflix:

1. **Abres tu navegador** _(Google Chrome, Mozilla Firefox, Internet Explorer)_
    - Tu navegador no es más que una herramienta para abrir archivos.

        ```markdown
        Hagamos un experimento:
        - Haz click derecho en un PDF.
        - Da en "Abrir con" y escoge Google Chrome / tu navegador habitual.
        - En la barra de búsqueda, observa como hay una dirección. En este caso local, en tu disco duro, la carpeta donde tengas guardado ese PDF.

        Puedes hacer lo mismo con fotos, vídeos...
        ```

1. **Abres tu buscador** _(Google, Ecosia, Duck Duck Go)_
    - Una herramienta que permite buscar información en Internet.
1. **Buscas netflix.com**
    - Este es un dominio. Es mucho más fácil recordar esa dirección, esas palabras, que alguna de las direcciones IP de los servidores de Netflix.
2. **Tu ordenador conecta con un servidor DNS**
   - Este servidor te devuelve la dirección IP con la que debes comunicarte para que te den esa página web.
3. **Se carga la página de Netflix y pides ver tu peli favorita.**
   - Tu ordenador envía una solicitud al servidor de Netflix.
4. **El servidor de Netflix responde enviando los datos de la serie.**
   - Estos datos viajan a través de la red, pasando por varios routers y switches.
5. **Tu navegador recibe los datos y los procesa para mostrar la serie en tu pantalla.**

Estos últimos tres pasos se repetirán en varias ocasiones para ir cargando datos de vídeo según los veas y reducir el tiempo de espera.

***

### Niveles de red

Este proceso se puede dividir en varias capas, según el modelo OSI (Open Systems Interconnection), que es un modelo conceptual que organiza las funciones de una red en siete capas distintas:

1. **Capa Física:** Transmite y recibe señales a través de un medio físico.
    - Ejemplo: Un cable que cambia entre -2,5V y 2,5V para transmitir 1s y 0s.
2. **Capa de Enlace de Datos:** Asegura la transferencia de datos sin errores entre dos nodos conectados directamente.
    - Ejemplo: Un punto de acceso wifi que se comunica con todos los dispositivos de su zona para evitar interferencias.
3. **Capa de Red:** Maneja la dirección y el encaminamiento de los datos.
    - Ejemplo: Un router que decide por dónde enviar los datos para llegar a su destino.
4. **Capa de Transporte:** Proporciona transferencia de datos confiable y recuperación de errores.
    - Ejemplo: TCP (Protocolo de Control de Transmisión) que asegura que los datos lleguen completos y en orden.
5. **Capa de Sesión:** Gestiona y controla las conexiones entre computadoras.
    - Ejemplo: Mantener una sesión abierta para una videollamada.
6. **Capa de Presentación:** Traduce los datos entre el formato de la red y el formato que puede usar una aplicación. También comprime y cifra datos para asegurar su transmisión
    - Ejemplo: Convertir datos cifrados en texto legible.
7. **Capa de Aplicación:** Proporciona servicios de red a las aplicaciones del usuario final.
    - Ejemplo: Un navegador web que permite acceder a páginas de Internet.


### Como preparamos un mensaje: añadir y quitar cabeceras

Todos los protocolos de internet se pueden clasificar entre estos niveles de red. Cada uno añadirá información al principio del mensaje: **una cabecera** según el protocolo que vayan a usar.

![image](https://github.com/user-attachments/assets/8fe5200f-71ba-4fc7-b346-78d4d7de775b)

Mientras que hay una comunicación entre niveles, también vemos una independencia entre sus funciones.

***

![image](https://github.com/user-attachments/assets/5402d865-f239-47d3-857d-7abdaa228ca5)

Vemos que un ordenador genera estos mensajes. Que las comprobaciones de que el mensaje llega bien (nivel transporte) se hacen extremo a extremo, en otras palabras: no lo comprobamos por el camino.  

En la cabecera del nivel red se indica el destino final y el siguiente destino. Por eso al llegar al router A, este debe actualizar la cabecera de red para que el destino final siga siendo el otro ordenador pero en siguiente destino esté la dirección del router B.  

Si hubiese un switch en este diagrama solo quitaría y actualizaría la cabecera del nivel enlace, sin tocar la de red.

***

Vemos como dependiendo de a qué nivel estemos trabajando ponemos o quitamos cabeceras de las cadenas de bits.

## Protocolos de Red

### ¿Qué es un protocolo?

Para estos intercambios de información existen protocolos.

Un **protocolo** es un conjunto de reglas y convenciones que permiten la comunicación entre dispositivos en una red. Los protocolos definen cómo se formatean, transmiten y reciben los datos, asegurando que los dispositivos puedan entenderse entre sí.

***

Podemos entender como estándares dentro de un idioma.
Cuando te cruzas con alguien, el curso lógico de una conversación podría ser:

- ¡Hola!  
  - Hola.  
- ¿Cómo estás?  
  - Cansado, no he dormido nada hoy.  
- ¿Por qué?  
  - Había un mosquito en mi habitación.  

Si no siguiese un orden similar, no os entenderíais:

- Hay un mosquito en mi habitación.  
  - ???  

O incluso, sin ese saludo inicial, es posible que pasaras de largo y ni siquiera supieses que la otra persona te está hablando a ti.

Por esa razón, se han diseñado unos protocolos que todos tenemos incorporados en nuestros ordenadores para poder participar de las redes, ya que nos interesan mucho los beneficios de la conectividad.

***

### Ejemplos de Protocolos por Capa del Modelo OSI

***

#### Capa Física (1)

En esta capa hablamos de estándares y tecnologías en vez de protocolos, ya que se encarga de la transmisión de bits por medios físicos como cable de cobre, fibra optica, etc.

_EJEMPLO_  
##### Ethernet (IEEE 802.3)
**Función:** Transmite y recibe señales a través de un cable Ethernet.

<img src="https://m.media-amazon.com/images/I/81eqMJ2lclL._AC_UF894,1000_QL80_.jpg" width="20%">

**Cabecera:** No aplica.

***

#### Capa de Enlace de Datos (2)

IEEE es una organización que ha creado estándares: conjuntos de protocolos para distintos tipos de comunicación en un tipo de enlace. Esos estándares establecen cómo establecer comunicación a nivel físico y enlace.

_EJEMPLOS_  
##### Ethernet(IEEE 802.3)

**Función:** Es un estándar para redes de área local (LAN) que define cómo los dispositivos en una red pueden comunicarse entre sí utilizando un medio físico como cables de cobre o fibra óptica.
**Cabecera:** Incluye direcciones MAC de origen y destino, un campo de tipo de protocolo, y un campo de control de errores (FCS - Frame Check Sequence).

Cabecera ethernet  
![image](https://github.com/user-attachments/assets/53d49aa0-42ef-4310-9841-e0880c50e5de) 
Ejemplos de protocolos del estandar:

- ARP (Address Resolution Protocol): Utilizado para mapear direcciones IP a direcciones MAC en una red local.
- RARP (Reverse Address Resolution Protocol): Utilizado para mapear direcciones MAC a direcciones IP.

##### Wi-Fi (IEEE 802.11)

**Función:**  Es un estándar para redes inalámbricas que define cómo los dispositivos pueden comunicarse entre sí utilizando ondas de radio.
**Cabecera:** Incluye direcciones MAC de origen y destino, un campo de control de trama, y un campo de control de errores.

Cabecera wifi  
![image](https://github.com/user-attachments/assets/e4f08a06-5012-45c0-9046-49d82ec79565)  
Frame control:  
![image](https://github.com/user-attachments/assets/f115d4c1-b34d-46e3-aa8d-18dba612215b) 

Ejemplos de protocolos del estandar:

- CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance): Utilizado en redes Wi-Fi para evitar colisiones al transmitir datos. Los dispositivos escuchan el canal antes de transmitir para asegurarse de que no está ocupado.

***

#### Capa de Red (3)

_EJEMPLO_  
##### IP (Internet Protocol)

La versión más utilizada de este protocolo es IPv4. Soporta unas 4.3 millones de direcciones únicas de 32 bits.
Sin embargo, cada vez usamos más dispositivos y no son suficientes.

La versión más reciente es IPv6, cuyas direcciones tienen 128 bits y soporta 340 undecillones (3.4 x 10^38) de direcciones únicas (de sobra).

Actualmente estamos transicionando a esta nueva versión y en ese proceso ambas coexisten en Internet en lo que se conoce cono "dual stack".

**Función:** Maneja la dirección y el encaminamiento de los datos.  
**Cabecera:** Incluye direcciones IP de origen y destino, longitud del paquete, y tiempo de vida (TTL).

Cabecera IP:
![image](https://github.com/user-attachments/assets/7d8be1ad-4c2f-4ec3-a5bf-a55206ecd94b)

Ejemplos de protocolos de IP:
- ICMP (Internet Control Message Protocol): Utilizado para enviar mensajes de control y error entre dispositivos de red.
- IGMP (Internet Group Management Protocol): Utilizado para gestionar la pertenencia a grupos multicast en redes IPv4.

***
#### Capa de Transporte (4)

_EJEMPLOS_
##### TCP (Transmission Control Protocol)

**Función:** Proporciona transferencia de datos confiable y recuperación de errores.

**Cabecera:** Incluye números de puerto de origen y destino, número de secuencia, y flags de control.
![image](https://github.com/user-attachments/assets/78da71cc-befd-465c-bea0-c9c4547ab4a5)

##### UDP (User Datagram Protocol)

**Función:** Proporciona transferencia rápida sin garantía de entrega.

**Cabecera:** Incluye números de puerto de origen y destino, longitud, y suma de verificación.
![image](https://github.com/user-attachments/assets/cea3d3e1-7e50-4d25-9ec4-9df031ecb79a)

***

#### Capa de Sesión (5)

Esta capa es muy relevante aunque difusa. El modelo OSI pretende por su importancia separar la función de establecer una conexión entre dispositivos, mantenerla abierta y sincronizada y cerrarla. La realidad es que a menudo es absorbida por otras capas como la capa transporte. TCP es un ejemplo de esto, ya que incluye mecanismos para establecer y mantener conexiones. 

Los siguientes ejemplos de protocolos aisladamente de sesión son meramente ilustrativos.

_EJEMPLOS_



##### NetBIOS (Network Basic Input/Output System)

NetBIOS es un conjunto de protocolos que permite a las aplicaciones en una red local comunicarse entre sí utilizando nombres simbólicos en lugar de direcciones de red. Aunque NetBIOS proporciona algunos servicios a nivel de sesión, como el establecimiento de sesiones y la gestión de nombres, también se encarga de funciones de la capa de transporte.

##### PPTP (Point-to-Point Tunneling Protocol)

PPTP es un protocolo utilizado para crear conexiones VPN seguras (ahora obsoleto) a través de redes públicas. Si bien encapsula los datos en un túnel seguro, también establece y gestiona la conexión, lo que lo ubica en la capa de sesión.

#### SCP (Session Control Protocol)

SCP es un protocolo utilizado en el sistema de archivos distribuido NFS (Network File System) para gestionar las sesiones de montaje de sistemas de archivos remotos.

***

### Capa de Presentación (6)

_EJEMPLOS_

#### SSL (Secure Sockets Layer)

**Función:** Proporciona cifrado y autenticación para asegurar la transmisión de datos entre aplicaciones. (Ya no se usa por vulnerabilidades de seguridad)

#### TLS (Transport Layer Security)

**Función:** Proporciona cifrado y autenticación para asegurar la transmisión de datos entre aplicaciones.  
TLS es la versión más reciente y segura del protocolo de seguridad, reemplazando a SSL.

#### JPEG (Joint Photographic Experts Group)
**Función:** Proporciona compresión de imágenes para reducir el tamaño de los archivos de imagen.

**Metadatos:** Incluye información de compresión y formato de imagen.

#### ASCII (American Standard Code for Information Interchange)
Función: Traduce caracteres alfanuméricos en códigos binarios que pueden ser transmitidos por la red.

**Metadatos:** Incluye información de codificación de caracteres.

#### Otros: PDF, XML, GIF, TIFF, MIME

***
### Capa de Aplicación (7)

_EJEMPLOS_

#### HTTP (HyperText Transfer Protocol)
**Función:** Proporciona un protocolo para la transferencia de páginas web y otros recursos en la web.

**Algunos métodos:**
- GET: Solicita datos de un servidor. Este método se utiliza para recuperar información de una URL específica. Los datos solicitados no se modifican en el servidor.  
_Es importante notar que los parámetros de la solicitud GET se envían en la URL, lo que puede no ser seguro para enviar información sensible, ya que la URL puede ser registrada en logs del servidor y del navegador._
`Ejemplo de uso: Recuperar una página web o una imagen.`
- POST: Envía datos al servidor para crear o actualizar un recurso. Este método se utiliza para enviar datos a un servidor, como datos de formularios.
_Los datos se envían en el cuerpo de la solicitud, lo que es más seguro que enviarlos en la URL._
`Ejemplo de uso: Enviar datos de un formulario de registro o de inicio de sesión.`
- DELETE: Solicita al servidor que elimine un recurso específico.
`Ejemplo de uso: Eliminar un usuario de una base de datos.`
- HEAD: Solicita los encabezados de una respuesta, sin el cuerpo. Útil para obtener metadatos sobre un recurso sin descargarlo.
`Ejemplo de uso: Verificar si un recurso ha cambiado sin descargarlo.`

**Cabecera:** La cabecera HTTP incluye información adicional sobre la solicitud o la respuesta. Aquí tienes algunos campos comunes de la cabecera HTTP:

- Host: Especifica el nombre de dominio del servidor (para solicitudes HTTP 1.1).
- User-Agent: Proporciona información sobre el cliente que realiza la solicitud (por ejemplo, el navegador web).
- Accept: Indica los tipos de contenido que el cliente puede procesar.
- Content-Type: Especifica el tipo de contenido del cuerpo de la solicitud (por ejemplo, application/json).
- Content-Length: Indica la longitud del cuerpo de la solicitud en bytes.
- Authorization: Contiene credenciales para autenticar al cliente con el servidor.
- Cookie: Envía cookies del cliente al servidor.

_Solicitud GET_
```
GET /index.html HTTP/1.1
Host: www.ejemplo.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.3
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
```
_Solicitud POST_
```
POST /formulario HTTP/1.1
Host: www.ejemplo.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 27

nombre=Juan&apellido=Pérez
```

#### FTP (File Transfer Protocol)
**Función:** Proporciona un protocolo para la transferencia de archivos entre sistemas.

**Algunos Métodos:**

- USER: Envía el nombre de usuario al servidor.
- PASS: Envía la contraseña del usuario al servidor.
- STOR: Envía un archivo al servidor para almacenarlo.
- RETR: Recupera un archivo del servidor.
- LIST: Lista los archivos en el directorio actual del servidor.
  
**Cabecera:** La cabecera FTP incluye comandos (los métodos previos) y respuestas para la transferencia de archivos.

_Ejemplo de una Sesión FTP:_
```
USER juan
    331 Password required for juan
PASS contraseña
    230 User juan logged in
STOR archivo.txt
    150 Opening data connection for archivo.txt
    226 Transfer complete
RETR archivo.txt
    150 Opening data connection for archivo.txt
    226 Transfer complete
LIST
    150 Opening data connection for directory listing
    226 Transfer complete
```

#### SMTP (Simple Mail Transfer Protocol)
**Función:** Proporciona un protocolo para el envío de correos electrónicos.

**Algunos Métodos:**

HELO: Inicia una conversación con el servidor de correo.
MAIL FROM: Especifica el remitente del correo electrónico.
RCPT TO: Especifica el destinatario del correo electrónico.
DATA: Inicia la transferencia del contenido del correo electrónico.
QUIT: Finaliza la conversación con el servidor de correo.

**Cabecera:** La cabecera SMTP incluye comandos y respuestas para el envío de correos electrónicos.  

_Ejemplo de una Sesión SMTP:_
```
HELO ejemplo.com
    250 Hello ejemplo.com
MAIL FROM:<juan@ejemplo.com>
    250 OK
RCPT TO:<maria@ejemplo.com>
    250 OK
DATA
    354 Start mail input; end with <CRLF>.<CRLF>
Subject: Hola

Este es un mensaje de prueba.
.
    250 OK
QUIT
    221 Bye
```

#### SSH (Secure Shell)
**Función:** Proporciona una conexión segura para la administración remota de sistemas y la transferencia de archivos. Iniciamos sesón y nos da acceso al terminal del ordenador al que nos hemos conectado.

``` 
NOTA: El terminal es la forma de interactuar de un usuario con el ordenador sin interfaz gráfica. Los comandos dependen del sistema operativo
```

**Cabecera:** La cabecera SSH incluye información de autenticación, cifrado y compresión. Aquí tienes algunos campos comunes de la cabecera SSH:
- Authentication: Especifica el método de autenticación (por ejemplo, contraseña, clave pública).
- Encryption: Especifica el algoritmo de cifrado utilizado para asegurar la conexión.
- Compression: Especifica el algoritmo de compresión utilizado para reducir el tamaño de los datos transmitidos.

Ejemplo de una Sesión SSH
``` 
ssh juan@ejemplo.com
juan@ejemplo.com's password: 
    Last login: Mon Sep 20 14:22:33 2021 from 192.168.1.2
$ ls
    archivo.txt  documento.pdf  imagen.jpg
$ cat archivo.txt
    Este es el contenido del archivo.
$ exit
    logout
    Connection to ejemplo.com closed.
```

***

## Conclusiones

No hace falta que recuerdes todo lo que has visto aquí.
El propósito de esta página es dar una visión general de cómo funciona una red y desmitificar el concepto de "la nube".
Es complejo pero al mismo tiempo está muy desmigado.

Para que funcione nuestra web vas a usar protocolos de varios de estos niveles y es bueno que sepas donde corresponde cada uno antes de que tu cabeza se convierta en un cajón desastre.

**¿La conclusión principal de hoy?  **
Ahora sabemos que la nube no es algo que vuela por el cielo sino que, dicho malamente, es abrir un PDF del ordenador de otro desde el tuyo.
# 🌐 Sobre la Web

## 📖 Sobre esta página

Esta será probablemente la **menos relacionada a la app en sí**, pero mi espíritu Teleco me dice que "¿Qué es internet?" es un contexto que será útil.

Gestionar la web del vampiro no es solo desarrollo de software (de hecho, si no quieres añadir cosas es lo único que no vas a hacer).
Te vas a encargar de **supervisar la infraestructura web** y qué menos que entender cómo funciona una red, dónde se ejecuta tu app _(será en Francia)_ y cómo puedes conectarte a ella desde tu móvil.

**¿Los esenciales para que no te quemes?**
> Aunque recomiendo leerlo todo porque es chulísimo.
- [Introducción a Internet](#💻-introducción-a-internet) : Párrafo introductorio.
- [Internet: Divide y Conquistarás](#🌍-internet-divide-y-conquistarás)
- [Niveles de Red](#🔄-niveles-de-red)
- [Protocolos de Red](#🔌-protocolos-de-red) : Introducción y de los ejemplos los niveles 6 y 7.



## 💻 Introducción a Internet

**Internet**, la **nube**... Son términos que, si no estás muy familiarizado con el mundo de las redes, pueden parecer abstractos. Sin embargo, son más accesibles de lo que parece.

### 🖧 Internet: Una Red de Ordenadores

Imagina que en tu ordenador tienes todo tipo de archivos: fotos, PDFs, aplicaciones, etc. Si conectásemos varios ordenadores por cable, podríamos crear una **red Ethernet**. Esta red permite que los ordenadores se comuniquen entre ellos e intercambien información.

### 🧑‍💻 Conceptos Básicos de Redes

<img src="https://github.com/user-attachments/assets/12f26218-5fc7-4b1d-920b-a0d14872105e" width="50%">

En este esquema vemos varios conceptos que vamos a introducir:

#### Sistemas Finales
- **Definición:** Cualquier ordenador con una dirección IP conectado a la red.

#### Servidores
- **Definición:** Ordenadores que almacenan y proporcionan recursos y servicios a otros ordenadores en la red.
- **Ejemplos comunes:** Servidores web, servidores de correo, servidores de archivos.

#### Clientes
- **Definición:** Dispositivos que acceden a los recursos y servicios proporcionados por los servidores. Los clientes son los dispositivos que utilizamos diariamente para navegar por Internet, enviar correos electrónicos, ver videos en streaming, etc.
- **Ejemplos comunes:** Ordenadores de escritorio, portátiles, móviles, Smart TVs, impresoras...

#### Dispositivos que Dirigen el Tráfico de Datos

- **Routers:** Conectan sub-redes entre sí. Son responsables de dirigir el tráfico de datos entre diferentes redes, asegurando que los paquetes de datos lleguen a su destino correcto. En una red doméstica, el router conecta la red local a Internet.
  
- **Switches:** Conectan dispositivos entre sí dentro de una red. Operan en la capa de enlace de datos del modelo OSI y son responsables de enviar datos solo al dispositivo de destino dentro de la misma red.

- **Módem:** El módem conecta tu red local al ISP y es esencial para la comunicación con Internet. A menudo, aprovecha el cable de la televisión o del teléfono para enviar también el tráfico de Internet.

- **Punto de acceso Wi-Fi:** Conectado a dispositivos por radio (sin cable) y a la red Ethernet por cable. Permite la conexión por Wi-Fi a la red Ethernet que luego se conecta a Internet a través de un router.

#### Proveedores
- **ISP (Internet Service Provider)** Empresas que proporcionan acceso a Internet a usuarios y organizaciones. Por ejemplo, Telefónica.

***

## 🌍 Internet: Divide y Conquistarás

Si visualizamos esa red pequeñita que se comunica por cable, **Internet** no es más que eso, pero a lo grande. Está compuesta por millones de redes más pequeñas, incluyendo redes domésticas, empresariales y gubernamentales, todas interconectadas a través de una infraestructura de hardware y software.

Verlo todo a la vez es una locura, así que está descentralizada. En otras palabras, hacemos redes pequeñitas que se gestionan solas y las conectamos entre ellas para hacer una red global.

> Puedes conectarte por **Wi-Fi** al punto de acceso de tu casa, que suele estar pegado al **router**, y este, a su vez, al **módem** de tu barrio. Tu mensaje llega por cable al **router** de tu proveedor de Internet, pasa por muchos más **switches** y **routers**, y acaba en puntos de intercambio de Internet (IXP). Luego, atraviesa continentes por un **cable submarino**... Y, de repente, sacas de un servidor en **Canadá** una película para ver con tus amigos un domingo por la noche.

Es la misma lógica que si en esa red pequeñita inicial te enviase la peli el ordenador de tu vecino, pero al ser tan grande y usar los cables de muchas organizaciones distintas, metemos aparatos para conectar todos los cables entre sí de forma ordenada (switches y routers).

---

## 📶 Subdivisiones en Niveles de Red

Para organizar el tráfico de datos, **Internet** utiliza un sistema de direcciones IP (Internet Protocol). Cada ordenador conectado a Internet necesita tener una dirección única, similar a cómo cada casa tiene una dirección postal.

A la hora de gestionar los datos y hacer que lleguen a su destino, la red se divide en **niveles**. Esto nos ayuda a mantener todo más ordenado.

---

## 🧑‍💻 Modelo OSI

> Al enviar información por una red es más sencillo si lo vemos como una lista de tareas que hacer en orden.  
> Tenemos por tanto modelos, formas de interpretar la red, que hacen nuestro trabajo de organizarla más asequible.

El **modelo OSI** (Open Systems Interconnection) es un marco conceptual que organiza las funciones de una red en siete capas distintas. Cada capa tiene una función específica y se comunica con las capas adyacentes.

_NOTA: El modelo TCP/IP también es de interés._

![image](https://github.com/user-attachments/assets/666d20da-526b-4cec-83da-b45a28812640)

---

### 📺 Ejemplo Ilustrativo: Ver una Película en Netflix

Supongamos que quieres ver una película en **Netflix**:

1. **Abres tu navegador** (Google Chrome, Mozilla Firefox, etc.)
    > Tu navegador no es más que una herramienta para abrir archivos, pero también te permite acceder a sitios web.

        ```markdown
        Hagamos un experimento:
        - Haz click derecho en un PDF.
        - Da en "Abrir con" y escoge Google Chrome / tu navegador habitual.
        - En la barra de búsqueda, observa como hay una dirección. En este caso local, en tu disco duro, la carpeta donde tengas guardado ese PDF.

        Puedes hacer lo mismo con fotos, vídeos...
        ```
3. **Busca "netflix.com"** en tu navegador.
    > Este es un **dominio**. Es mucho más fácil recordar esa dirección, esas palabras, que una dirección IP.
5. Tu ordenador conecta con un **servidor DNS** que te devuelve la dirección IP correspondiente.
    > Estos servidores son un paso previo al establecer una conexión. Tú te sabes el nombre bonito pero tu ordenador necesita el número larguísimo de dirección IP. Piensa en estos servidores como tu agenda de contactos. Tú llamas a "Lorena" y tu móvil marca el número que le has asociado.
6. Se carga la página de **Netflix** y pides ver tu película favorita.
7. Tu ordenador envía una solicitud al servidor de Netflix.
   > Recorrerá el cable de Telefónica y un montón de routers hasta un servidor que tengan en España. Como un disco duro lleno de pelis.
8. El servidor de Netflix responde enviando los datos de la serie.
9. Estos datos viajan a través de la red, pasando por varios **routers** y **switches**.
10. Finalmente, tu navegador recibe los datos y los procesa para mostrar la película en tu pantalla.

> Estos últimos tres pasos se repetirán en varias ocasiones para ir cargando datos de vídeo según los veas y reducir el tiempo de espera.
---
## 🔄 Niveles de Red

Este proceso se puede dividir en varias capas según el **modelo OSI**, que organiza las funciones de la red en siete capas:

### 1. **Capa Física**
- **Función:** Transmite y recibe señales a través de un medio físico (cable, fibra óptica, etc.).
- **Ejemplo:** Un cable que transmite 0s y 1s entre ordenadores.

### 2. **Capa de Enlace de Datos**
- **Función:** Asegura la transferencia de datos sin errores entre dispositivos conectados directamente.
- **Ejemplo:** Un punto de acceso Wi-Fi.

### 3. **Capa de Red**
- **Función:** Maneja la dirección y el encaminamiento de los datos.
- **Ejemplo:** Un router que decide por dónde enviar los datos para llegar a su destino.

### 4. **Capa de Transporte**
- **Función:** Proporciona transferencia de datos confiable y recuperación de errores.
- **Ejemplo:** TCP (Protocolo de Control de Transmisión) asegura que los datos lleguen completos y en orden.

### 5. **Capa de Sesión**
- **Función:** Gestiona y controla las conexiones entre computadoras.
- **Ejemplo:** Mantener una sesión abierta para una videollamada.

### 6. **Capa de Presentación**
- **Función:** Traduce los datos entre el formato de la red y el formato que puede usar una aplicación. También comprime y cifra los datos.
- **Ejemplo:** Convertir datos cifrados en texto legible.

### 7. **Capa de Aplicación**
- **Función:** Proporciona servicios de red a las aplicaciones del usuario final.
- **Ejemplo:** Un navegador web que permite acceder a páginas de Internet.

---
## 📨 Cómo Preparamos un Mensaje: Añadir y Quitar Cabeceras

![image](https://github.com/user-attachments/assets/8fe5200f-71ba-4fc7-b346-78d4d7de775b)

### 🛣️ Comunicación Entre Niveles y la Independencia de Funciones

La comunicación entre niveles de red es secuencial y organizada. Cada capa realiza su tarea de forma independiente, aunque exista una interdependencia ya que su forma de actuar es dependiente de los datos que reciba.

Cada nivel recibirá datos de un nivel anterior al que pondrá o quitará cabeceras según "baje" o "suba" en este modelo OSI.

Las cabeceras contienen información crucial para la transmisión, como:

1. **Capa de Red:** La cabecera incluye información sobre el destino final del mensaje y el siguiente "salto" o destino intermedio, que normalmente es un **router**.

2. **Capa de Enlace:** La cabecera de enlace incluye direcciones MAC de los dispositivos conectados directamente y controla el flujo de la comunicación dentro de una red local.

---

### 🛑 Ejemplo de cómo se gestionan las cabeceras

![image](https://github.com/user-attachments/assets/5402d865-f239-47d3-857d-7abdaa228ca5)

Imaginemos que un ordenador genera un mensaje y lo envía a través de la red:

1. **Nivel de Red:** La cabecera incluye la dirección IP de destino `ORDENADOR B` y el próximo salto `ROUTER A`. Al llegar al **Router A**, este actualizará la cabecera de nivel Red para que el **siguiente destino** sea el **Router B**.

2. **Switches:** Si el mensaje pasara por un **switch** antes de llegar al `ROUTER A`, este solo actualizaría la cabecera de la **Capa de Enlace**, modificando las direcciones MAC.
> El switch no toca la cabecera de la Capa de Red porque solo actúa dentro de una red local.

3. **Nivel de Transporte:** La **verificación de errores**, se realiza de **extremo a extremo**, es decir, entre el origen y el destino final, sin que se compruebe a lo largo del camino.

---

## 🔌 Protocolos de Red

Un **protocolo** es un conjunto de reglas que permiten la comunicación entre dispositivos en una red. Los protocolos definen cómo se formatean, transmiten y reciben los datos, asegurando que los dispositivos puedan entenderse entre sí.

***

Podemos entender como estándares dentro de un idioma.
Cuando te cruzas con alguien, el curso lógico de una conversación podría ser:

```markdown
- ¡Hola!  
  - Hola.  
- ¿Cómo estás?  
  - Cansado, no he dormido nada hoy.  
- ¿Por qué?  
  - Había un mosquito en mi habitación.  
```

Si no siguiese un orden similar, no os entenderíais:

``` markdown
- Hay un mosquito en mi habitación.  
  - ???  
```

O incluso, sin ese saludo inicial, es posible que pasaras de largo y ni siquiera supieses que la otra persona te está hablando a ti.

***

### 🌐 Ejemplos de Protocolos por Capa del Modelo OSI

---

#### 1. **Capa Física (1)**

En esta capa hablamos de **estándares** y **tecnologías** en vez de protocolos, ya que se encarga de la transmisión de bits por medios físicos como cable de cobre, fibra óptica, etc.

**_Ejemplo:_**  
##### **Ethernet (IEEE 802.3)**  
**Función:** Transmite y recibe señales a través de un cable Ethernet.

<img src="https://m.media-amazon.com/images/I/81eqMJ2lclL._AC_UF894,1000_QL80_.jpg" width="20%">

**Cabecera:** No aplica.

---

#### 2. **Capa de Enlace de Datos (2)**

IEEE es una organización que ha creado **estándares** para distintos tipos de comunicación en un tipo de enlace. Esos estándares establecen cómo establecer comunicación a nivel físico y de enlace.

**_Ejemplos:_**

##### **Ethernet (IEEE 802.3)**  
**Función:** Es un estándar para redes de área local (LAN) que define cómo los dispositivos en una red pueden comunicarse entre sí utilizando un medio físico como cables de cobre o fibra óptica.  
**Cabecera:** Incluye direcciones **MAC** de origen y destino, un campo de tipo de protocolo, y un campo de control de errores (FCS - Frame Check Sequence).  

**Cabecera Ethernet:**

![Cabecera Ethernet](https://github.com/user-attachments/assets/53d49aa0-42ef-4310-9841-e0880c50e5de)

**Ejemplos de protocolos del estándar:**
- **ARP** (Address Resolution Protocol): Utilizado para mapear direcciones IP a direcciones MAC en una red local.
- **RARP** (Reverse Address Resolution Protocol): Utilizado para mapear direcciones MAC a direcciones IP.

---

##### **Wi-Fi (IEEE 802.11)**  
**Función:** Es un estándar para redes inalámbricas que define cómo los dispositivos pueden comunicarse entre sí utilizando ondas de radio.  
**Cabecera:** Incluye direcciones **MAC** de origen y destino, un campo de control de trama, y un campo de control de errores.

**Cabecera Wi-Fi:**

![Cabecera Wi-Fi](https://github.com/user-attachments/assets/e4f08a06-5012-45c0-9046-49d82ec79565)  

**Frame Control:**  
![Frame Control](https://github.com/user-attachments/assets/f115d4c1-b34d-46e3-aa8d-18dba612215b)

**Ejemplo de protocolo del estándar:**
- **CSMA/CA** (Carrier Sense Multiple Access with Collision Avoidance): Utilizado en redes Wi-Fi para evitar colisiones al transmitir datos. Los dispositivos escuchan el canal antes de transmitir para asegurarse de que no está ocupado.

---

#### 3. **Capa de Red (3)**

**_Ejemplo:_**

##### **IP (Internet Protocol)**  
La versión más utilizada de este protocolo es **IPv4**. Soporta unas 4.3 millones de direcciones únicas de 32 bits. Sin embargo, debido al aumento de dispositivos conectados, se ha introducido **IPv6**, que tiene direcciones de 128 bits y soporta una cantidad prácticamente ilimitada de direcciones.

**Función:** Maneja la dirección y el encaminamiento de los datos.  
**Cabecera:** Incluye direcciones **IP** de origen y destino, longitud del paquete, y tiempo de vida (TTL).

**Cabecera IP:**

![Cabecera IP](https://github.com/user-attachments/assets/7d8be1ad-4c2f-4ec3-a5bf-a55206ecd94b)

**Ejemplos de protocolos de IP:**
- **ICMP** (Internet Control Message Protocol): Utilizado para enviar mensajes de control y error entre dispositivos de red.
- **IGMP** (Internet Group Management Protocol): Utilizado para gestionar la pertenencia a grupos multicast en redes IPv4.

---

#### 4. **Capa de Transporte (4)**

**_Ejemplos:_**

##### **TCP (Transmission Control Protocol)**  
**Función:** Proporciona transferencia de datos confiable y recuperación de errores.  
**Cabecera:** Incluye números de puerto de origen y destino, número de secuencia, y flags de control.

![Cabecera TCP](https://github.com/user-attachments/assets/78da71cc-befd-465c-bea0-c9c4547ab4a5)

##### **UDP (User Datagram Protocol)**  
**Función:** Proporciona transferencia rápida sin garantía de entrega.  
**Cabecera:** Incluye números de puerto de origen y destino, longitud, y suma de verificación.

![Cabecera UDP](https://github.com/user-attachments/assets/cea3d3e1-7e50-4d25-9ec4-9df031ecb79a)

---

#### 5. **Capa de Sesión (5)**

El modelo OSI la separa conceptualmente las tareas de establecer y mantener una conexión entre dispositivos. Esta capa es importante, pero a menudo se combina con otras capas como la de transporte, como TCP que incluye estas funciones.

**_Ejemplos:_**

##### **NetBIOS (Network Basic Input/Output System)**  
NetBIOS permite a las aplicaciones en una red local comunicarse utilizando nombres simbólicos en lugar de direcciones de red.

##### **PPTP (Point-to-Point Tunneling Protocol)**  
PPTP es utilizado para crear conexiones VPN seguras (ahora obsoleto) a través de redes públicas.

##### **SCP (Session Control Protocol)**  
SCP es utilizado en sistemas de archivos distribuidos NFS para gestionar las sesiones de montaje de sistemas de archivos remotos.

---

#### 6. **Capa de Presentación (6)**

**_Ejemplos:_**

##### **SSL (Secure Sockets Layer)**  
**Función:** Proporciona cifrado y autenticación para asegurar la transmisión de datos entre aplicaciones. (Ya no se usa por vulnerabilidades de seguridad).

##### **TLS (Transport Layer Security)**  
**Función:** Proporciona cifrado y autenticación para asegurar la transmisión de datos entre aplicaciones. TLS reemplaza a SSL.

##### **JPEG (Joint Photographic Experts Group)**  
**Función:** Comprime imágenes para reducir el tamaño de los archivos.

##### **ASCII (American Standard Code for Information Interchange)**  
**Función:** Traduce caracteres alfanuméricos a códigos binarios para transmitirlos por la red.

Otros formatos: **PDF**, **XML**, **GIF**, **TIFF**, **MIME**

---

#### 7. **Capa de Aplicación (7)**

**_Ejemplos:_**

##### **HTTP (HyperText Transfer Protocol)**  
**Función:** Permite la transferencia de páginas web y otros recursos en la web.

**Métodos más comunes:**
- **GET:** Solicita datos sin modificarlos.
> Es importante notar que los parámetros de la solicitud GET se envían en la URL, lo que puede no ser seguro para enviar información sensible, ya que la URL puede ser registrada en logs del servidor y del navegador.
- **POST:** Envía datos al servidor.
> Los datos se envían en el cuerpo de la solicitud, lo que es más seguro que enviarlos en la URL.
- **DELETE:** Elimina un recurso.
- **HEAD:** Solicita solo los encabezados de un recurso.

**Cabecera HTTP:**

- **Host:** Especifica el nombre de dominio del servidor.
- **User-Agent:** Información sobre el cliente.
- **Content-Type:** Especifica el tipo de contenido.
- **Authorization:** Contiene credenciales de autenticación.

**Ejemplo de solicitud GET:**
```
GET /index.html HTTP/1.1
Host: www.ejemplo.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.3
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
```
**Ejemplo de solicitud POST:**

```
POST /formulario HTTP/1.1
Host: www.ejemplo.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 27

nombre=Juan&apellido=Pérez
```
##### **FTP (File Transfer Protocol)**  
**Función:** Proporciona un protocolo para la transferencia de archivos.

**Algunos métodos:**  
- **USER:** Envía el nombre de usuario.
- **PASS:** Envía la contraseña.
- **STOR:** Envía un archivo al servidor.

**Ejemplo de sesión FTP:**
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

##### **SMTP (Simple Mail Transfer Protocol)**  
**Función:** Proporciona un protocolo para el envío de correos electrónicos.

**Algunos métodos:**
- **HELO:** Inicia la conversación.
- **MAIL FROM:** Especifica el remitente.
- **RCPT TO:** Especifica el destinatario.

**Ejemplo de sesión SMTP:**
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
##### **SSH (Secure Shell)**  
**Función:** Proporciona una conexión segura para la administración remota. Nos da acceso desde nuestro terminal al de otro sistema.

> El terminal es la forma de interactuar de un usuario con el ordenador sin interfaz gráfica. Los comandos dependen del sistema operativo

**Ejemplo de sesión SSH:**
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

## 📌 Conclusiones

No hace falta recordar cada detalle de lo que hemos visto aquí.  
El propósito de esta página es ofrecer una **visión general** de cómo funciona una red y ayudar a **desmitificar el concepto de "la nube"**. 

Al fin y al cabo, vas a hacer una app web. Utilizarás **protocolos de varios niveles** de la red, y es útil conocer dónde se sitúa cada uno para tener una referencia clara y evitar confusiones.

### 💡 ¿La conclusión principal de hoy?

La nube no es algo que vuela por el cielo. Dicho de forma sencilla, es como **abrir un PDF almacenado en el ordenador de otra persona** desde el tuyo. Solo que, en lugar de hacerlo físicamente, se logra mediante una red global interconectada. Internet se basa en infraestructuras físicas y procesos que ya conocemos.

--- 
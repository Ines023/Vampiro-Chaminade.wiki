# Sobre aplicaciones web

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

## Modelo OSI y Protocolos de Red

Al enviar información por una red es más sencillo si lo vemos como una lista de tareas que hacer en orden.  
Tenemos por tanto modelos, formas de interpretar la red, que hacen nuestro trabajo de organizarla más asequible.

### Modelo OSI

El modelo OSI (Open Systems Interconnection) es un marco conceptual que estandariza las funciones de un sistema de telecomunicaciones o de computación en siete capas distintas. Cada capa tiene una función específica y se comunica con las capas adyacentes.

![image](https://github.com/user-attachments/assets/666d20da-526b-4cec-83da-b45a28812640)

#### Ejemplo ilustrativo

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

#### Niveles de red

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
6. **Capa de Presentación:** Traduce los datos entre el formato de la red y el formato que puede usar una aplicación.
    - Ejemplo: Convertir datos cifrados en texto legible.
7. **Capa de Aplicación:** Proporciona servicios de red a las aplicaciones del usuario final.
    - Ejemplo: Un navegador web que permite acceder a páginas de Internet.


#### Como preparamos un mensaje: añadir y quitar cabeceras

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

### Protocolos de Red

#### ¿Qué es un protocolo?

Para estos intercambios de información existen protocolos, que podemos entender como estándares dentro de un idioma.
Cuando te cruzas con alguien, el curso lógico de una conversación podría ser:

-¡Hola!  
_Hola.  
-¿Cómo estás?  
_Cansado, no he dormido nada hoy.  
-¿Por qué?  
_Había un mosquito en mi habitación.  

Si no siguiese un orden similar, no os entenderíais:

_Hay un mosquito en mi habitación.  
-???  
O incluso, sin ese saludo inicial, es posible que pasaras de largo y ni siquiera supieses que la otra persona te está hablando a ti.

Por esa razón, se han diseñado unos protocolos que todos tenemos incorporados en nuestros ordenadores para poder participar de las redes, ya que nos interesan mucho los beneficios de la conectividad.

## Nivel de Aplicación

## Arquitectura de Aplicaciones web

## Tecnologías de Desarrollo Web

## Bases de Datos

## Despliegue de Aplicaciones Web

## Contenedores y Docker

## Seguridad en Aplicaciones Web

## Escalabilidad y Rendimiento

## Mantenimiento y Actualización

## Conclusiones
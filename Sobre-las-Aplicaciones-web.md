# Sobre aplicaciones web

## Introducción a Internet

Internet, la nube... Son términos que, si no estás muy familiarizado con el mundo de las redes, pueden parecer muy abstractos. Sin embargo, son más accesibles de lo que parece.

### Internet: Una Red de Ordenadores

Imagina que en tu ordenador tienes todo tipo de archivos: fotos, PDF, aplicaciones, etc.
Si conectásemos varios ordenadores por cable, podríamos crear una red Ethernet. Esta red permite que los ordenadores se comuniquen entre ellos e intercambien información.

<img src="https://github.com/user-attachments/assets/12f26218-5fc7-4b1d-920b-a0d14872105e" width="50%">

En este esquema vemos varios conceptos que vamos a introducir:

1. **Sistemas Finales:** Cualquier ordenador con una dirección IP conectado a la red.
    1. **Servidores:** Ordenadores que almacenan y proporcionan recursos y servicios a otros ordenadores en la red.  
     _Ejemplos comunes: servidores web, servidores de correo y servidores de archivos._
    1. **Clientes:** Acceden a los recursos y servicios proporcionados por los servidores. Los clientes son los dispositivos que utilizamos diariamente para navegar por Internet, enviar correos electrónicos, ver videos en streaming, etc.  
     _Ejemplos comunes: Ordenadores de escritorio, portátiles, móviles, Smart TV, impresoras..._
1. **Dispositivos que dirigen el tráfico de datos a través de la red**
    1. **Routers:** Conectan sub-redes entre sí. Los routers son responsables de dirigir el tráfico de datos entre diferentes redes, asegurando que los paquetes de datos lleguen a su destino correcto. En una red doméstica, el router conecta la red local a Internet.
    1. **Switches:** Conectan dispositivos entre sí dentro de una red. Los switches operan en la capa de enlace de datos del modelo OSI y son responsables de enviar datos solo al dispositivo de destino dentro de la misma red, reduciendo tráfico (envío de info) innecesario.
    1. **Módem:** El módem conecta tu red local al ISP y es esencial para la comunicación con Internet. A menudo aprovechamos el cable de la tele o el teléfono para enviar también el tráfico de internet y el módem se encarga de juntar toda esta información al enviarla (y separarla al recibirla).
1. **Punto de acceso wifi:** Conectado a dispositivos por radio (sin cable) y a la red Ethernet por cable. Permite la conexión por wifi a la red Ethernet que luego se conecta a Internet a través de un router.
1. **IPS (Internet Service Provider):** Empresas que proporcionan acceso a Internet a usuarios y organizaciones. Por ejemplo Telefónica.



Si visualizamos esa red pequeñita que se comunica por cable, Internet no es más que eso, pero a lo grande.
Está compuesta por millones de redes más pequeñas, incluyendo redes domésticas, empresariales y gubernamentales, todas interconectadas a través de una infraestructura de hardware y software.

Verlo todo a la vez es una locura, así que está descentralizada. En otras palabras, hacemos redes pequeñitas que se gestionan solas y las conectamos entre ellas para hacer una red global. De esa manera, puedes conectarte por wifi al punto de acceso de tu casa (suele estar pegado al router), que por cable está conectado al router de tu proveedor de internet, que luego está conectado a otro proveedor de un nivel superior de red. Y de repente, por cable submarino, sacas de un servidor en Canadá una película para ver con tus amigos un domingo por la noche.

Es la misma lógica que si en esa red pequeñita inicial te enviase la peli el ordenador de tu vecino, pero al ser tan grande y usar los cables de muchas organizaciones distintas, metemos aparatos para conectar todos los cables entre sí (switches y routers). Subdividimos las diferentes funciones en "niveles de red" para no liarnos y diseñamos todo un sistema de direcciones para que, igual que cuando mandas una carta necesitas una dirección única donde enviarla, cuando quieras conectarte a un ordenador/servidor puedas decir exactamente cuál.

Componentes Clave de Internet
Proveedores de Servicios de Internet (ISP): Empresas que proporcionan acceso a Internet a usuarios y organizaciones.
Routers y Switches: Dispositivos que dirigen el tráfico de datos a través de la red.
Servidores: Ordenadores que almacenan y proporcionan recursos y servicios a otros ordenadores en la red.
Clientes: Dispositivos como ordenadores, smartphones y tablets que acceden a los recursos y servicios proporcionados por los servidores.
Historia y Evolución de Internet
ARPANET: El precursor de Internet, desarrollado en la década de 1960 por el Departamento de Defensa de los Estados Unidos.
Expansión Global: En las décadas de 1980 y 1990, Internet se expandió más allá de las instituciones académicas y militares para incluir a empresas y usuarios domésticos.
World Wide Web: Introducida por Tim Berners-Lee en 1989, la web permitió la creación de páginas web accesibles a través de navegadores, revolucionando la forma en que accedemos y compartimos información.


## Modelo OSI y Protocolos de Red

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
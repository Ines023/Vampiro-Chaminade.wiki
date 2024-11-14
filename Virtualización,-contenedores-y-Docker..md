# Virtualización y Contenedores

## Introducción a la Virtualización

> Como los niños pedantes de una liga de debate de la ESO...

La DRAE define **virtual** como : `Que tiene existencia aparente y no real.`

> Creo que esta definición nos va a ayudar un poco. Pensemos esto como un problema de colegio, aunque la electrónica no sea algo tan sencillo.

Si yo tengo una memoria con 8 GB de espacio y la quiero repartir entre dos ordenadores a partes iguales puedo dar a cada uno una memoria de 4 GB.
O puedo querer que uno tenga 2 GB y el otro 6 GB. Ahora, mira cada una de las partes que hacen a un ordenador (CPU, GPU, RAM...) y aplica la misma lógica.

Vamos a crear "máquinas virtuales". Cada una tiene sus propios recursos, que los acabamos de repartir. También tienen su propio sistema operativo, sus propias aplicaciones... Esencialmente son ordenadores separados. Sin embargo, físicamente usan el mismo hardware. Por eso: `Que tiene existencia aparente y no real.`

Ahora 

![image](https://github.com/user-attachments/assets/591b8ea2-8ec9-4d40-a5e3-bf1a6f4ddc39)


La virtualización es una tecnología que permite crear múltiples entornos simulados o virtuales a partir de un único sistema físico. Esta tecnología ha revolucionado la forma en que gestionamos y utilizamos los recursos de hardware.

¿Qué es la Virtualización?
La virtualización consiste en crear una versión virtual de algo, como un sistema operativo, un servidor, un dispositivo de almacenamiento o recursos de red. Esto se logra mediante un software llamado hipervisor, que permite ejecutar múltiples máquinas virtuales (VMs) en un solo hardware físico.

Beneficios de la Virtualización
Eficiencia de Recursos: Permite utilizar al máximo los recursos del hardware físico.
Aislamiento: Cada VM opera de manera independiente, lo que mejora la seguridad y la estabilidad.
Flexibilidad: Facilita la creación y eliminación de entornos según sea necesario.
Evolución Histórica de la Virtualización a los Contenedores
La virtualización ha evolucionado significativamente desde sus inicios, y los contenedores son una de las innovaciones más recientes en esta área.

Máquinas Virtuales (VMs)
Las VMs fueron el primer paso importante en la virtualización. Cada VM incluye un sistema operativo completo, lo que puede llevar a un uso ineficiente de recursos debido a la sobrecarga de múltiples sistemas operativos.

Contenedores
Los contenedores son una evolución de la virtualización que permite empaquetar aplicaciones y sus dependencias en un solo contenedor. A diferencia de las VMs, los contenedores comparten el mismo núcleo del sistema operativo, lo que los hace más ligeros y eficientes.

Introducción a Docker y la Gestión de Contenedores
Docker es una plataforma que facilita la creación, despliegue y gestión de contenedores. Ha simplificado enormemente el uso de contenedores y ha ganado popularidad rápidamente.

¿Qué es Docker?
Docker es una herramienta que permite a los desarrolladores empaquetar aplicaciones en contenedores, que son entornos ligeros y portátiles que incluyen todo lo necesario para ejecutar una aplicación.

Beneficios de Docker
Portabilidad: Los contenedores Docker pueden ejecutarse en cualquier sistema que tenga Docker instalado.
Eficiencia: Los contenedores son más ligeros que las VMs, lo que permite ejecutar más contenedores en el mismo hardware.
Consistencia: Garantiza que la aplicación se ejecute de la misma manera en cualquier entorno, desde el desarrollo hasta la producción.
Conclusión
La virtualización y los contenedores han transformado la forma en que gestionamos y desplegamos aplicaciones. Docker, en particular, ha hecho que el uso de contenedores sea accesible y eficiente, facilitando el desarrollo y la operación de aplicaciones modernas.
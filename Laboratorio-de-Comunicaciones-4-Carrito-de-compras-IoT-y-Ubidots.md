**Elaborado por Sara María Sánchez Rey, Daniel Rodríguez Cuervo & Andres Juan Marin Contreras**

# Marco Teórico
* **WI-FI:** Se considera tecnología wi-fi a los dispositivos inalámbricos enfocados en el estándar  IEEE 802.11, siendo esta  la comunicación más utilizada con intercambio de datos en  IEEE.[1]

  Esta comunicación presenta grandes ventajas ante su competencia como es la compatibilidad con redes IP al ser de gran importancia en general para IOT, además se encuentra en gran medida expandido por redes LAN haciendo fácil la interacción con sistemas complejos.[1]

  La frecuencia de este protocolo se encuentra en las bandas de 2.4GHz y 5GHz, su alcance se establece para 100 en espacios abiertos o 20 en edificios, si se requiere más puede ser implementado repetidores y tiene aplicaciones en Routers, tablets, pc, etc.[1]

  ![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/imagen_2022-11-09_213154706.png)

Figura 1. WiFi.

* **RFID:** Sistema inalámbrico por radio frecuencias por medio de campos magnéticos para lectura e identificación por un lector, esta tecnología permite acoplar a objetos y a seres vivos para realizar seguimientos con transmisión unidireccional.
Los métodos de uso son por medio de campos electromagnéticos cercanos al emisor, uso de dispositivos como baterías, funcionan de forma pasiva a la espera al  usar la energía emitida por el lector.[1]

  Las frecuencias empleadas son las siguientes:20–150 kHz (LF), 13.56 MHz (HF), 433 MHz (UHF), 865-868 MHz (Europa)902-928, 2450-5800 MHz ,3.1–10 GHz, con un rango de 10 cm a 200m, con aplicaciones en inventarios, acceso presencial, peajes, ID de animales.[1] A continuacion se muestra el modulo RFID que usualmente se usa:

  ![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/imagen_2022-11-09_212750672.png)

Figura 2. RFID.

* **Protocolo HTTP:** Por sus siglas significa “Hypertext Transfer Protocol” y es que este protocolo consiste en la petición de datos y recursos por parte de un cliente, resaltando que este protocolo utiliza la estructura de cliente-servidor, es decir, que cuando el cliente inicia una petición de abrir una página web este protocolo lo que hace es obtener los recursos de dicha página como documentos html o subdocumentos que contienen las distintas partes que componen la página, un documento puede contener las imágenes, otro el estilo de la página en CSS, otro el texto, otro los vídeos y así sucesivamente. A continuación se puede mostrar una imagen que representa el funcionamiento de este protocolo de IoT y usado comúnmente en navegadores Web.[2] 

  ![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/imagen_2022-11-09_212622629.png)

Figura 3. HTTP.

  Ahora bien, si se observa a detalle se puede ver que el cliente y el servidor siempre van intercambiando información de manera que en este protocolo se le dice “petición” a todo aquello que envía el cliente mientras que lo que envía el servidor se llama “respuesta”. Cabe mencionar que en este protocolo existen varios intermediarios en esta estructura de cliente- servidor, dichos intermediarios se llaman proxys y ayudan a hacer gateways o caches de la información que se envía tanto en respuesta como en petición. [2]

  Por otra parte, cabe destacar que este protocolo es de los más usados a nivel mundial gracias a su sencillez, pues está pensado para ser de fácil interpretación y desarrollo, lo que permite una depuración más fácil de errores. Una característica importante de este protocolo también se ve reflejada en guardar datos, pues este protocolo al ser sencillo no es capaz de guardar datos por sí solo, no obstante existen las HTTP cookies que salen usualmente en las páginas web y permiten la conservación de información para que exista una interacción entre el usuario y la aplicación web. 

* **Seguridad IOT:**  La seguridad de IoT es crucial para todas las aplicaciones que constan de esta tecnología, pues es importante proteger tanto los dispositivos físicos, como computadores, teléfonos, elementos electrónicos u otros, como los medios o protocolos por los que se comunican como el bluetooth, wifi, las nueves en los servidores entre otros. Pues se dice que casi cualquier cosa que tenga un interruptor puede ser un medio para acceder a las redes del internet de las cosas, y esto es bastante peligroso puesto que allí se encuentra información personal de distintos individuos que puede ser hackeada y utilizada para cosas malas. Este robo de información es contraatacado con los métodos de seguridad de IoT, pues acercándolo al ámbito del proyecto la idea es proteger ese recorrido que ejerce la información, pues  si alguien se conecta al bluetooth del carro este puede hackear la información suministrada por los RFID y demás procesos para observar los productos que se compran e incluso el código de la tarjeta de membresía y así hackear tanto la información de la persona como la tarjeta en sí para su utilización. Asimismo, se podría hackear por wifi la nube en donde tendría acceso a todos los datos del almacén junto con sus clientes, generando robo de identidad y alterando las bases de datos del almacén. [3]

  Por otra parte, se pueden observar los problemas de la seguridad de IoT, pues estos se pueden dar por falta de pruebas en el desarrollo, pues algunas empresas por el afán de sacar un nuevo producto omiten ciertos pasos y pruebas en el ámbito de seguridad que terminan en actualizaciones de productos y que a veces no se dan bien. Otro factor a tener en cuenta es que algunos productos vienen con contraseñas por defecto, esto hace que se pueda hackear fácilmente el dispositivo en el caso de que el cliente no cambie dicha contraseña, por eso una buena práctica es cambiar esta contraseña a algo propio de cada persona que no sea fácil de descifrar para los demás. Seguidamente, aparecen problemas directos como el malware o ransomware que atacan a los dispositivos IoT de manera que pueden ser subidos por un ciberatacante y lograr hackear los datos e incluso el control del dispositivo. Por otro lado, también se encuentran las interfaces poco seguras que son proporcionadas por las empresas, pues el cifrado de la información es esencial para la correcta protección de la información, sin embargo, existen interfaces que tienen un cifrado débil o nulo, incluso en la autenticación de datos pueden fallar y es estos aspectos los que hacen la aplicación de IoT ser más vulnerable a ciberataques. 

  Ahora bien, algunos ejemplos de vulneración de seguridad de IoT que se han presenciado en el mundo en los últimos años es el de 2016, pues este ciberataque de la Botnet Mirai fue algo inesperado, este ataque fue básicamente la infección de computadores con malware para que los ciberatacantes pudieran realizar tareas automatizadas sin el consentimiento o permiso de los dueños de los computadores de manera que este malware se esparció generando como resultado la cancelación temporal de servicios comunes de web como Spotify, Paypal e incluso Netflix. Otro ejemplo es el de 2018 con el malware VPNFilter, pues este ataque fue devastador dado a que infectó a más de medio millón de enrutadores en 50 países de manera que a medida que pasaba la información por estos enrutadores este malware la bloqueaba y robaba contraseñas, generando robo de identidad y demás cosas. Por otro lado, se observa un ejemplo más reciente como el del Tesla Model X en 2020, un ciberatacante aprovechó una ventana de vulnerabilidad en el sistema de bluetooth del auto para hackearlo en menos de dos minutos y así poder encender el coche y arrancarlos. Finalmente, el año pasado hubo un ciberataque a Verkada cuando sus cámaras fueron hackeadas, esta empresa de cámaras fue atacada de manera que recolectaron 150 mil transmisiones en directo de cámaras ubicadas en lugares públicos como escuelas, hospitales e incluso prisiones y también en lugares privados como empresas.  [3]

  ![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/imagen_2022-11-09_213516528.png)

Figura 4. Seguridad Iot.

# Esquema

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/Esquema.png)

Fig 5. Esquema de Conexión.

# Materiales
A continuación se observa una tabla donde se expone el material necesario para la elaboración del laboratorio en donde se expresa cada material y la cantidad del mismo.

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/Materiales.png)

Fig 6. Tabla de Materiales.


# Propuesta

# Procedimiento

Para este proyecto se propone desarrollar un modelo similar al de las tiendas físicas de Amazon para compras en supermercados, específicamente el desarrollo de un carro de mercado que permita saber qué productos se encuentran dentro de este para así calcular el costo total del mercado. Este proyecto se hace con la finalidad de ahorrar tiempo y hacer más eficiente las compras de los usuarios que tengan vínculo con la marca, es decir los usuarios registrados con la tarjeta y cuenta de membresía podrán hacer uso de esta metodología de compra donde no tendrá que hacer filas de pago, ni tener contacto con algún personal para realizar su compra. El pago se puede generar con una tarjeta de membresía.

El carro tendrá comunicación Wi-Fi con la cual podrá enviar la información de cada compra  a bases de datos establecidas y dos módulos RFID (SPI) en cada extremo de las paredes del carro, uno interno encargado de realizar la lectura de los códigos de los productos y una lista con los productos almacenados, y otro de estos sensores para realizar la lectura de la tarjeta de la membresía. Cada vez que el cliente agregue algún producto al carro este presentará la lista junto al dinero acumulado de compra, además un testigo de luz, emitirá una señal verde de confirmación cada vez que ingrese un producto o en caso contrario una indicación roja para identificar que dicho producto fue retirado del carro. 

Con los materiales mostrados previemente se realiza la programación de los sensores RFID, los leds, los pulsadores y la LCD. Esto hace con tarjetas ESP32, una maestro y una esclavo.  










En primer lugar, se diseña en SolidWorks el carro de compras que se desea implementar, esto con el fin de que se tenga mejor manejo de los espacios, además el completo diseño del carro para ocultar circuitos y dejar lo más parecido a un prototipo real, por tanto se logra realizar el siguiente modelo 3D que consta de 16 piezas en total:

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/imagen_2022-11-09_225510396.png)

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/imagen_2022-11-09_225631440.png)

Luego de diseñar el carro en SolidWorks se procede a obtener planos en escala real que permitan cortar las piezas en láser en mdf de grosor de 5mm y 3mm para así poder ensamblar el carro y empezar a hacer el montaje físico. Posteriormente se realizan las conexiones eléctricas a medida que se arma el carro de manera que se ensamblan los módulos RFID tanto para los productos en la parte frontal como para el pago en la parte trasera donde se encuentran los controles, además se conectan dos pulsadores que permiten determinar si la compra esta realizada o para cancelar la compra, asimismo, se tienen dos leds de comprobación. Estos componentes se explicarán más adelante en el apartado de “Protocolos empleados”. 

Seguidamente una vez se tiene la parte física del carro ensamblada con los componentes se procede a realizar el circuito de control que irá en la parrilla de abajo para obtener un control y transmisión de datos totalmente inalámbrica. Inicialmente se conectan dos arduinos nano, un maestro y un esclavo, los cuales permitirán trabajar con los módulos RFID mencionados anteriormente a través de la comunicación SPI, además, el maestro tendrá el control de los demás elementos electrónicos como lo son los pulsadores y los leds. Por otra parte se usará una ESP32 -Wifi room para conectarse a Wifi y así lograr transferir los datos a la plataforma Ubidots a traves del protocolo HTTP, no obstante esta parte se explica más adelante cómo se logra trabajar el protocolo HTTP en Ubidots y cómo se diseña la plataforma de Ubidots para cumplir con los objetivos propuestos anteriormente. 

Finalmente,  se implementa una alerta automatizada a través de la plataforma de Telegram, de manera que se envía la información del valor de la compra y si se realizó exitosamente el pago. Para ello se crea el bot en Telegram con ayuda de la app Bot Father, allí se coloca el nombre de la empresa tal y como se muestra a continuación:

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/imagen_2022-11-09_230431549.png)

Como se observa en la figura anterior, con ayuda del comando /newbot se logra crear el bot de manera que sea único a nivel mundial en el servidor de Telegram, es por ello que se diseña la marca como “Amazing Fun Shop” con el fin de que sea única tanto para Telegram como para el carrito como tal. Posteriormente, con el comando /setuserpic se personaliza el bot poniendo una foto de perfil, es este caso se crea un Logotipo de la marca del carro y se pone de foto de perfil del bot como se ve a continuación:

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/imagen_2022-11-09_230235542.png)

Finalmente se añade un estado de bienvenida en la descripción del bot para una mejor personalización del producto y el enlace con los clientes para generar confianza del uso de Telegram. 

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/imagen_2022-11-09_230130860.png)

# Resultados

 
Se puede observar que se logra realizar la propuesta donde se obtiene un prototipo funcional para realizar compras autónomamente. Una de las cosas que se tuvo que plasmar en esta idea es que fuera de fácil uso para los usuarios, y que de forma intuitiva lograran realizar compras. Esto se logró con ayuda de elementos como la LCD, los pulsadores y los led. 

Estos elementos son de gran importancia ya que con cada acción se puede notificar al usuario como va con su compra, si se ingresó o se extrajo un producto del carrito, o simplemente para indicar si se está esperando el pago o puede seguir comprando. En esta aplicación es de gran importancia llegar a que los usuarios consideren que es fácil y útil su utilización. 

Al programar y hacer un desarrollo en el que las personas van a intervenir es bastante importante, como se mencionó anteriormente, que sea fácil de usar, pero también es importante prever el uso que los usuarios le van a dar al carrito. Por esto se ponen diversas soluciones en el código, por ejemplo, qué pasa si el usuario pone la tarjeta de pagar en el sensor RFID de los productos, no se va a ejecutar.  O que por ejemplo si en el lector de las tarjetas se pone un producto, no se va a efectuar la compra.

La pantalla LCD funciona con el protocolo I2C lo que permite controlarla únicamente con dos pines SDA y SCL. Esto se debe a que SCL es un reloj el cual marca el ritmo del envío de datos, mientras que el SDA recibe una cadena de pulsos lo cual define el carácter de la LCD. Este protocolo permite también que si se desea, más dispositivos en serie, se conecten a este mismo bus de datos. También permite optimizar el código, lo cual es importante al no tener el carro de mercado conectado a la red eléctrica, sino a baterías. 

Pudimos ver también el funcionamiento de los sensores RFID, se pudo ver que estos no tienen mucho alcance en cuanto a la distancia, pero que para la aplicación están bien, aunque si se hiciera el carro de mercado ya para el uso diario, sería óptimo tener unos sensores con mayor alcance y que no fueran tan frágiles. Se pudo ver cómo cada elemento con esta tecnología tuviera un código,  lo cual hace que se tenga un grado de seguridad, ya que cada código corresponde a un usuario. 

También se pudo ver que estos eran afectados por la corriente eléctrica ya que funcionan por acoplamiento electromagnético, cuando se pasaba un cable cerca, su lectura era modificada. Por esta razón la alimentación del circuito debe estar lo más lejana posible a estos sensores. 
En la implementación se necesitan dos sensores RFID, y por lo tanto se decide que otro sea controlado por la ESP32 esclavo. Esto se debe a que esta tarjeta de desarrollo tiene solo un par de pines SDA y SCL, pero que con la librería Wire.h se pueden tener dos canales, pero con RFID y la LCD, no había más pines para su conexión. Por esta razón y para no saturar más el código se decide utilizar otra tarjeta únicamente con este otro sensor.
Lo que hace esta ESP32 es que al realizar la lectura, y tener una coincidencia con las tarjetas de usuario, se manda un 1, el cual la ESP32 maestro recibe y lo toma como un pago. Esta comunicación es de tipo serial, y se da con la conexión entre el transmisor de la ESP esclavo y la recepción del maestro. Estos sensores RFID funcionan con el protocolo de comunicación SPI. Esta comunicación realiza un envío y recepción simultánea con el microcontrolador a un cierto reloj, mientras que se va multiplexando su dirección.

A comparación del SPI con el protocolo I2C, en el SPI hay una mayor utilización de pines, y el bus solo puede ser conectado a un elemento en SPI, mientras que en I2C, se pueden conectar más dispositivos. Una de sus ventajas es que tiene comunicación Full duplex es decir que tiene una comunicación bidireccional y simultánea. 

Este primer sensor se encuentra en una rampa de manera que al pasar el producto para introducir al carro de compras este pueda ser detectado y enviado a la factura para gestionar la sumatoria de precios y generar la compra de los distintos productos. Por otra parte, el segundo de ellos se utiliza en la parte trasera del carro donde se observa el mando de control, allí se encuentra el RFID encargado de detectar e identificar la tarjeta o el llavero de suscripción al almacén de manera que permitirá desde allí pagar la factura de las compras realizadas, permitiendo acumular puntos y dinero para la compra de productos del almacén. A continuación se muestra los respectivos RFID:

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/1.png)
Figura #. RFID rampa que lee los productos ingresados al carro de compras.

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/2.png)
Figura #.
# Conclusiones

En conclusión se obtuvo un prototipo de un carro de Mercado funcional y óptimo. Este es amigable con el usuario y su interacción con los clientes es sencilla. Y al realizar una aplicación que involucra al público es de gran importancia contemplar todos los caminos que una persona puede tomar con su utilización para que con la programación siempre se lleve a una compra exitosa. 

Se aplican diversos protocolos para conectar los elementos involucrados en el proceso. Se tiene la pantalla LCD con comunicación I2C, siendo muy eficiente y reduciendo el cableado, así como su fácil utilización y alta velocidad.

Se utiliza el protocolo SPI para la conexión de los sensores RFID, permitiendo una comunicación Dúplex rápida para la lectura y envío de los códigos. Al utilizar dos dispositivos con comunicación SPI y uno con I2C, fue necesario recurrir a otro microcontrolador para poder utilizarlos simultáneamente debido a los pines SDA y SCL. 

También se pudo ver que una de las desventajas de los RFID es que son muy frágiles y se dañan con facilidad, que el alcance en cuanto a distancia es pequeño y que su lectura se puede ver afectada por la alimentación. Para propuestas futuras, se podría tener en cuenta otra referencia de sensor, pero su tecnología es bastante óptima y segura permitiendo unicidad en la lectura de códigos y seguridad.

De igual forma se puede ver que la transmisión de forma serial también es aplicada para la comunicación entre los microcontroladores. Es una comunicación rápida si solo es para enviar un carácter y tomar una decisión lo que permite tener una eficiencia en el código sin saturar los microcontroladores. 

Se puede ver que también se realiza la comunicación WiFi la cual nos permite el envío de datos a la plataforma de Ubidots para crear una base de datos en un servidor en la nube. Este envío se hace de forma efectiva con el protocolo http, a partir del token y ID de el tablero. Es una plataforma robusta y direccionada al internet de las cosas que permite tener acceso a esta desde cualquier dispositivo y lugar.

También por WiFi se logra la comunicación por Telegram para notificar el estado de la tienda, pero si se quisiera escalar el proyecto, este envío de mensajes por telegram podría ser utilizado para notificar al usuario de su compra. 

Como propuesta futura se podría mejorar la programación para que fuera más eficiente y más robusta. También se podría realizar tener una base de datos con más información, que por ejemplo pudiera tener la información de los usuarios, sus respectivas tarjetas de membresía y su número de celular para identificar al usuario y notificarlo sobre promociones y compras. 


# Referencias

[1] Bliznakoff del Valle, D. (2014, 6 noviembre). IoT: TECNOLOGÍAS, usos, tendencias y desarrollo futuro. https://openaccess.uoc.edu/bitstream/10609/40044/6/dbliznakoffTFM0115memoria.pdf

[2] MDN Contributors. "Generalidades del protocolo HTTP - HTTP | MDN". MDN Web Docs. https://developer.mozilla.org/es/docs/Web/HTTP/Overview.

[3] "Los riesgos de seguridad y las buenas prácticas de la Internet de las cosas". www.kaspersky.es. https://www.kaspersky.es/resource-center/preemptive-safety/best-practices-for-iot-security 

[4] Rose, K., Eldridge, S. and Chapin, L., 2015. LA INTERNET DE LAS COSAS— UNA BREVE RESEÑA. [online] ˜ Internetsociety.org. Available at: ¡https://www.internetsociety.org/wpcontent/uploads/2017/09/report-InternetOfThings-20160817-es1.pdf¿

[5] Incibe.es. 2016. Seguridad en la instalación y  uso de dispositivos IoT:. [online] Available at: ¡https://www.incibe.es/sites/default/files/contenidos/guias/doc/guiadeseguridad-iot.pdf¿ 

[6] Cura, N., 2018. Transformación de Direcciones IP en Direcciones Fısicas (ARP Protocolo de Resolución de Direcciones. [online] Profesores.frc.utn.edu.ar. Available at: ¡https://www.profesores.frc.utn.edu.ar/sistemas/ingcura/archivos redes/arp.pdf¿

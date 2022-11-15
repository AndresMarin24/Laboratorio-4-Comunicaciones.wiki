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

Figura 5. Esquema de Conexión.

# Materiales
A continuación se observa una tabla donde se expone el material necesario para la elaboración del laboratorio en donde se expresa cada material y la cantidad del mismo.

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/Materiales.png)

Figura 6. Tabla de Materiales.


# Propuesta y Procedimiento

Para este proyecto se propone desarrollar un modelo similar al de las tiendas físicas de Amazon para compras en supermercados, específicamente el desarrollo de un carro de mercado que permita saber qué productos se encuentran dentro de este para así calcular el costo total del mercado. Este proyecto se hace con la finalidad de ahorrar tiempo y hacer más eficiente las compras de los usuarios que tengan vínculo con la marca, es decir los usuarios registrados con la tarjeta y cuenta de membresía podrán hacer uso de esta metodología de compra donde no tendrá que hacer filas de pago, ni tener contacto con algún personal para realizar su compra. El pago se puede generar con una tarjeta de membresía.

El carro tendrá comunicación Wi-Fi con la cual podrá enviar la información de cada compra  a bases de datos establecidas y dos módulos RFID (SPI) en cada extremo de las paredes del carro, uno interno encargado de realizar la lectura de los códigos de los productos y una lista con los productos almacenados, y otro de estos sensores para realizar la lectura de la tarjeta de la membresía. Cada vez que el cliente agregue algún producto al carro este presentará la lista junto al dinero acumulado de compra, además un testigo de luz, emitirá una señal verde de confirmación cada vez que ingrese un producto o en caso contrario una indicación roja para identificar que dicho producto fue retirado del carro. 

Con los materiales mostrados previemente se realiza la programación de los sensores RFID, los leds, los pulsadores y la LCD. Esto hace con tarjetas ESP32, una maestro y una esclavo. A la ESP32 maestro se conecta la LCD, donde se van a mostrar los mensajes al usuario mientras se van realizando las compras. Uno de los módulos RFID funciona para registrar los productos que se van introduciendo al carro de mercado, mientras que el otro módulo lee las tarjetas de membresía para realizar el pago. El RFID de lectura de los productos también va a la tarjeta Maestro, mientras que la de la lectura de las tarjetas va a la ESP32 que funciona como esclavo. Igualmente los pulsadores y los leds se configuran con la ESP32 Maestro.

Al llegar al carro de mercado se puede ver una pantalla LCD en la cual se puede ver el nombre de la tienda. Este carro tiene 2 botones, uno rojo y uno verde, los cuales sirven para iniciar con la compra (verde) y finalizarla (rojo).

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/11.png)

Figura 7. LCD Inicio.

Al oprimir el botón verde se iniciará la compra indicando esto con un led verde y con un aviso en la pantalla LCD. 

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/22.png)

Figura 8. Mensaje Bienvenida.

Los productos se van a reconocer con los sensores RFID, ya que estos tienen su propio sticker con su secuencia. Se tienen 12 objetos para la compra los cuales se identifican con 4 colores diferentes simulando los productos. Al registrar cada uno de estos aparece en la pantalla el nombre del producto y la cantidad que se va ingresando al carro. 

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/33.png)

Figura 9. RFID Lectura Producto.

Para esto, se registran previamente los códigos de estos stickers, para así reconocer cada uno de los productos.

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/4.png)

Figura 10. Códigos RFID.

Para trabajar con la pantalla LCD se utiliza la librería de LiquidCristal I2C, por lo tanto esta pantalla se trabaja con ese protocolo. Para los módulos RFID se trabaja con la librería MFRC522 ya que se tiene protocolo SPI para su comunicación con la ESP32. Cada vez que se ingresa un producto, el led verde parpadea, para que así el usuario sepa que se introdujo un producto al carro, si por el contrario, se desea retirar ese producto de la compra, se debe volver a pasar por el módulo RFID, y al reconocer que su código fue registrado previamente, este se retira de la compra, y se indica esto con el led rojo. 

El programa va contabilizando el número de unidades de cada color y por lo tanto también es capaz de realizar el total de la compra. Al oprimir el botón rojo se hace la finalización de la compra, por lo tanto la pantalla muestra el número total de productos y el costo total de la compra. 

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/5.png)

Figura 11. Total de la Compra. 

Posteriormente sale un anuncio que le dice al usuario que está esperando el pago, y por lo tanto se debe poner la tarjeta de usuario en el otro sensor RFID para su reconocimiento. Por lo tanto se utilizó comunicación serial entre estas dos tarjetas para así leer las tarjetas de usuario y comunicarle al la ESP32 Maestro que efectivamente se realizó el pago. 

Por lo tanto, cuando esta otra ESP32 lee las tarjetas de usuario se dirige a la base de datos para ver si el usuario está registrado, si es así se envía el número “1”,  si se pone en el lector una tarjeta no registrada se envía el “2”.  Cuando la ESP32 maestro recibe este número, si es “1” la pantalla muestra que la transacción fue exitosa. 

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/6.png)

Figura 12. Transacción Realizada.

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/7.png)

Figura 13. Pago Realizado.

Si por el contrario se envía un “2”, se tiene la opción de cancelar la compra con el botón rojo o volver a intentar con otra tarjeta. Al finalizar este proceso, el carrito queda mostrando el nombre de la tienda y queda listo para que otro comprador llegue a utilizarlo. 

Para la transmisión de datos con el comando Serial.write se escribe el valor en el buffer. Y desde este, el comando Serial.read lo toma en el arduino receptor. Cada vez que lee un “1” o un “2”, se pone un nuevo valor en el buffer para que logre identificar la siguiente tarjeta. También se tuvo en cuenta que al enviar estos números, el receptor recibe su valor en el código ASCII siendo estos 49 y 50 correspondientemente. 

En cuanto a la programación de los leds se declaran como salidas sus pines de control, y para los pulsadores se declaran como entradas para la lectura de la señal. Se utilizó la librería Wire.h para definir los pines del RFID y de la LCD como I2C, ya que como ambos necesitan pines de SDA y SCL, y por defecto este microcontrolador solo trae unos destinados para este propósito, por esto se deben activar otros con la librería. 

Al tener el circuito implementado se procede a diseñar en SolidWorks el carro de compras que se desea implementar, esto con el fin de que se tenga mejor manejo de los espacios, además el completo diseño del carro para ocultar circuitos y dejar lo más parecido a un prototipo real, por tanto se logra realizar el siguiente modelo 3D que consta de 16 piezas en total:


![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/8.png)

Figura 14. Vista 1 Carro Supermercado Prototipo.

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/9.png)

Figura 15. Vista 2 Carro Supermercado Prototipo.

Luego de diseñar el carro en SolidWorks se procede a obtener planos en escala real que permitan cortar las piezas en láser en mdf de grosor de 5mm y 3mm para así poder ensamblar el carro y empezar a hacer el montaje físico. Posteriormente se realizan las conexiones eléctricas a medida que se arma el carro de manera que se ensamblan los módulos RFID tanto para los productos en la parte frontal como para el pago en la parte trasera donde se encuentran los controles, además se conectan dos pulsadores que permiten determinar si la compra está realizada o para cancelar la compra, asimismo, se tienen dos leds de comprobación. 

Las tarjetas ESP 32 se utilizan con el propósito de conectarlas a la red WiFi, y así lograr transferir los datos a la plataforma Ubidots a través del protocolo HTTP y para el envío de mensajes a Telegram. 

En Ubidots se va a almacenar el valor de las unidades existentes en la tienda. Por lo tanto se utiliza este servidor como una base de datos. Con el protocolo HTTP se envían estos valores conectando la tarjeta al WiFi y posteriormente conociendo el ID y el Token de la sesión de dicho programa. Para esta comunicación se debe incluir la librería Ubidots.h. 

Para enviar los datos se utiliza el siguiente comando:

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/10.png)

Figura 16. Envio Datos a Ubidots.

Para el diseño de la interfaz en Ubidots se utilizan imágenes diseñadas previamente a las cuales se les asigna un link HTTP, y se programan en Javascript para sus funciones y en CSS para el texto y su ubicación. Mientras con HTML se realiza el llamado de las imágenes con el protocolo HTTP. 

Para cada imágen de la interfaz se debe incluir el ID de la variable que se le asigna. Esta interfaz se puede ver a continuación:

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/111.png)

Figura 17. Interfaz Ubidots.

Como se puede ver hay cuatro círculos de colores en la parte superior, los cuales muestran el inventario existente. Tenemos 4 productos de esos colores, y por lo tanto al realizar una compra exitosamente, se descuentan las unidades correspondientes. 

También el total de ventas se va acumulando entre las compras que se realizan y se envía esto a la interfaz. Cada vez que se realiza una compra la cual termina en una transacción, se realiza el envío de estos datos y se va sumando una unidad por cada usuario a esta variable, para poder observar cuántos usuarios han ido. 

Ubidots también permite crear eventos, y por lo tanto se crean 4 de estos para enviar un correo electrónico cuando un producto se agote. Cuando esto suceda, y pase un minuto, se va a enviar una notificación al correo y así el propietario de la tienda puede llevar más productos. 

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/12.png)

Figura 18. Notificación Ubidots.

Finalmente,  se implementa una alerta automatizada a través de la plataforma de Telegram, de manera que se envía la información de la base de datos, el valor total que se ha vendido y el número de usuarios. Para ello se crea el bot en Telegram con ayuda de la app Bot Father, allí se coloca el nombre de la empresa tal y como se muestra a continuación:

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/13.png)

Figura 19. BotFather Crear Bot. 

Como se observa en la figura anterior, con ayuda del comando /newbot se logra crear el bot de manera que sea único a nivel mundial en el servidor de Telegram, es por ello que se diseña la marca como “Amazing Fun Shop” con el fin de que sea única tanto para Telegram como para el carrito como tal. Posteriormente, con el comando /setuserpic se personaliza el bot poniendo una foto de perfil, es este caso se crea un Logotipo de la marca del carro y se pone de foto de perfil del bot como se ve a continuación:

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/14.png)

Figura 20. Foto de Perfil Bot.

Finalmente se añade un estado de bienvenida en la descripción del bot para una mejor personalización del producto y el enlace con los clientes para generar confianza del uso de Telegram. 

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/15.png)

Figura 21. Configuración Bot.

Con el bot creado se envían mensajes por telegram conectando la tarjeta a WiFi. Se utilizan las librerías <WiFiClientSecure.h>, <WiFi.h>, <UniversalTelegramBot.h> y <ArduinoJson.h>. Posteriormente se debe tener el token del bot el cual es único y por seguridad no se debe mostrar, ya que cualquiera que lo tenga puede alterar sus mensajes. También hay que tener el ID del chat al cual el bot va a enviar los mensajes, que sería el dueño de la tienda. 

El envío de mensajes se realiza con el siguiente código:

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/16.png)

Figura 22. Envio Datos Telegram.

Por lo tanto, al finalizar la compra se le envía por telegram al dueño del supermercado la base de datos para que pueda saber cuántos productos se han vendido, se le envía el total de las ventas y el número de usuarios que han realizado transacciones. 

Si algún producto se llega a agotar, también se envía una notificación diciendo qué producto se acabó para realizar su reabastecimiento. 

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/17.jpg)

Figura 23. Notificaciones Telegram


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

Figura 24. RFID rampa que lee los productos ingresados al carro de compras.

![](https://github.com/AndresMarin24/Laboratorio-4-Comunicaciones/blob/main/Imagenes/2.png)

Figura 25. RFID y mando de Control. Lector de tarjetas de Membresia.

Por otro lado tenemos la conexión a WiFi, la cual se hace con la ESP32 maestro que ya trae integrado su módulo. Al conectar a la red, lo que se hace es obtener una dirección IP, donde se puede enviar y recibir información. 

Con la plataforma Ubidots podemos hacer una transferencia de datos de forma inalámbrica gracias al WiFi y su funcionamiento por radiofrecuencia. Para el envío de datos a Ubidots se utiliza el protocolo HTTP, lo que hace que a partir del token y ID de la cuenta, se tome una url que es la dirección de envío de los datos. Es un poco más lenta, pero el envío se hace correctamente. 

Este protocolo HTTP también se utiliza en la interfaz de ubidots, ya que se crean imágenes a las cuales se les asignan url y lo que hace ubidots es tomarlas de cada dirección. Esto se realiza con el gadget de HTML Canvas en esta plataforma. Y para su programación se debe programar su función y comportamiento con CSS, JavaScript y html, indicando sus factores físicos y la dirección ID y token de la variable a mostrar. 

Ubidots funciona como un servidor en la nube lo que permite tener un acceso desde cualquier parte del mundo, se puede acceder también desde diversos dispositivos con su aplicación. Es una plataforma robusta que permite también la creación de eventos y notificaciones según los datos que envía. 

Finalmente, se hace también la comunicación con Telegram, para notificar al propietario de la tienda sobre sus ventas y base de datos. Esta comunicación se hace a partir de un ID del chat de destino y el token del bot, y se logra debido a las librerías que incluye el entorno de Arduino para su fácil utilización, donde únicamente se necesita la conexión a través de WiFi.

El internet de las cosas permite controlar diversos dispositivos como sensores, indicadores luminosos, botones y más para determinadas funciones, conectando a la red y permitiendo un acceso global este proyecto es un ejemplo del desarrollo IOT. 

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

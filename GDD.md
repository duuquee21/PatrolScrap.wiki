## Patrol Scrap
Patrol Scrap es un juego de aventura y gestion de negocio basado en un chatarrero que vive en medio del desierto gestionando una pequeña tienda de piezas de coches. El jugador debera salir por las mañanas en busca de nuevas piezas en campamentos abandonados o automóviles siniestrados en medio del peligro desierto. Además, deberá combatir a los saqueadores que intentaran robarle los recursos obtenidos mediante un combate estilo demolición. Una vez haber conseguido materiales volvera a su tienda para vender estos productos y con el dinero recaudado poder mejorar su auto en busca de poder descubrir nuevas zonas. 
## Sobre el proyecto
Sobre el proyecto: En esta sección se debe desarrollar una explicación
más amplia del proyecto a desarrollar y debe indicar:
###  Objetivos
El objetivo del proyecto es poder desarrollar un bucle jugable que no se vuelva repetitivo, aprender a programar mecánicas de conducción que se sientan satisfactorias y saber diseñar una buena gestión de tienda.
### Origen de la idea
 El origen de la idea llego gracias a una inquietud que tenia de programar una mecánica de conducción que fuese una mezcla de realismo con arcade y poder implementarlo en un juego que al final no se desarrolló. 
### Principales referencias 
El bucle jugable del juego tiene dos referencias bastante claras.
DAVE THE DIVER(MINTROCKET, 2023):

Sinopsis oficial (Steam): DAVE THE DIVER es un juego casual de rol y aventuras para un solo jugador que incluye elementos de pesca y exploración del fondo marino durante el día y de gestión de un restaurante de sushi durante la noche. Ayuda a Dave y a sus extraños amigos a destapar los secretos de la misteriosa Fosa Azul.

Aplicacion en el proyecto: Por un lado, las incursiones de recolección de recursos y saber gestionar el aire para no perder lo obtenido, en nuestro caso este sistema se vera reflejado en la gasolina. Po otro lado, saber gestionar estos recursos en la tienda para sacarles el mayor rendimiento posible. 

<img width="420" height="220" alt="image" src="https://github.com/user-attachments/assets/ea1da108-c6f0-4485-aea1-09b46a161ded" />
<img width="420" height="220" alt="image" src="https://github.com/user-attachments/assets/adb299d4-550d-4af2-9ecb-891f9f5de819" />


PAPER PLEASE(LUCAS POPE, 2013):

Sinopsis oficial (Steam):¡Enhorabuena!Su nombre ha salido elegido en la lotería de trabajo.Preséntese inmediatamente ante el Ministerio de Admisiones, en el puesto fronterizo de Grestin.Se le proporcionará una vivienda de clase 8 en Grestin Oriental, en la cual podrá alojarse junto a su familia.Gloria a Arstotzka.

Aplicacion en el proyecto: Se implementara una mecanica de dialogos parecida a la que aparece en este juego para negociar con los NPCs en la tienda. 

<img width="420" height="220" alt="image" src="https://github.com/user-attachments/assets/46063d56-c686-4f7f-a810-7c067366320f" />
<img width="420" height="220" alt="image" src="https://github.com/user-attachments/assets/4b943d6c-fde8-486c-b118-d195ca0ae298" />





## Overview
PatrolScrap es un videojuego que combina acción de combate vehicular y gestión de recursos. El jugador asume el rol de un superviviente que debe patrullar en su coche por las mañanas buscando materiales de chatarra y enfrentándose a saqueadores. Por las tardes, el ciclo de juego cambia a una fase de gestión donde el jugador regenta una casa de empeños para vender el botín obtenido mediante un sistema de regateo. El objetivo a largo plazo es acumular capital suficiente para costear el mantenimiento diario del vehículo (combustible) e instalar mejoras que alteren tanto su aspecto visual como sus capacidades mecánicas en la patrulla.
## Project Pillars

**Conducción inmersiva y satisfactoria:**

El pilar del juego es el "game feel" del vehiculo. La aceleración, el derrape y sentir que el coche pesa debe tener como resultado que le juego sea divertido, para que el hecho de conducir por el desierto sea la razón por la que jugar. El echo de mejorar el coche, hará que cada mejora se sienta y no sea un botón mas el cual pulsar.

**Gestión del Viaje**

La gasolina decide hasta cuando podrás explorar. Encontrar los mejores materiales obliga a alejarse de la base, provocando así la lucha mental de seguir explorando y arriesgar o ser mas seguro y volver a la base con gasolina de sobra. 

**Negociación**

La fase de negociación debe ser algo rápido para que no se vuelva aburrido, pero hay que mantener la tensión, creando una mecánica de "paciencia oculta" en los NPCs para simular la presión del regateo. Se crearan tres tipos de personajes especiales los cuales deberás de identificar para saber sus limites, previniendo así la monotonía de siempre atender a el mismo tipo de clientela.

## Project Flow

## Features y Sistemas
### Feature 1: Exploracion y Game Feel
Sistema principal de movimiento y recolección, centrado en fisicas de conducción. El objetivo sera que el desplazarse por el mapa sea la dinamica principal y mas atractiva del juego.

El coche responderá de forma precisa al terreno arenoso. Una mala conducción provocara que el coche vuelque dañando así la carrocería. Aun así, manejar el derrape o conducir a alta velocidad fomentara la experiencia para el jugador

Los puntos de interés estaran repartidos por el mapa. Se encontrarán coches abandonador, campamentos de saqueadores o caza recompensas. Al interactuar con ellos y chocar a altas velocidades, los destruira, consiguiendo asi varios materiales. 

Los materiales se recolectaran de forma fluida cuando se conduzca por encima de ellos, manteniendo el dinamismo de conducir sin tener que bajarte del coche y frenar asi el juego. 

### Feature 2: Eventos Saqueadores y Cazarecompensas. 
Apariciones aleatorias de vehiculos enemigos que interrumper la exploración.

Tiene como objetivo añadir frenetismo y tension a las exploraciones, obligando asi al jugador a combatir tomando decisiones rapidas mientras gestiona el uso de gasolina. 

Los saqueadores intentaran chocar contra el jugador para saquear al jugador. El vehiculo no tiene armas por lo que debera combatir a traves de choques usando el turbo. Como castigo, el uso exaerado del turbo gastara gasolina extra por lo que no podra atacar a lo loco. 

Si el jugador consigue batir a los enemigos, generara chatarra extra como recompensa. En caso de no tener recursos para combatir, el jugador podra huir si demuestra buenas dotes de conduccion.

### Feature 3: Sistema de Regateo y Garaje

Ciclo economico de venta e inversión. El objetivo sera generar una economia basado en el riesgo durante el dialogo y ofrecer una progresion mecanica del coche.

**Tienda: **Los clientes propondran un precio por las piezas que desean. El jugador podra "Aceptar", "Rechazar" o "Negociar". E n vaso de negociar el jugador podra ofrecer la cantidad deseada, con el riesgo de agotar la paciencia del cliente y que este decida irse. 

**Garaje: ** El dinero debera invertirse primeramente en gasolina para el dia siguiente. Lo que sobre, el jugador lo usara en las mejoras del coche:

Parachoques delantero: define el daño que haras a los enemigos.

Maletero: Capacidad de almacenaje.

Ruedas: Capacidad de agarre.

Turbo: Uso de gasolina.

Carroceria: Gestionara la cantidad de gasolina restada por colisión.



## Tutorializacion + Accesibilidad
El dia 0 se centrara en la conducción. Un seccion de mapa enseñara como conduccir, derrapar y recoger chatarra abandonada sin ningun tipo de presión. Apareceran cartelitos en la UI informandoles de los controles segun avance por el tutorial. Mas tarde, en el dia 1 se obligara mediante programacion a la aparicion de vente de saqueadores para enseñar las mecanicas de combate. Despues, llegara a la tienda para aprender las mecanicas de vendedor.

En cuanto a la accesibilidad, se utilizara un outline de contraste alto para poder ver la chatarra en conducciones rapidas, para que el jugador vea sin problemas la chatarra.

Por otro lado, en las opciones del juego podran activarse ayudas de conduccion para jugadores menos experimentados. 
## Objetivos usuario


Los objetivos de quien juega son:
Explorar eficientemente el mapa y dominar el control del vehículo para llenar el maletero de chatarra antes de que el nivel de combustible obligue a regresar.

Maximizar las ganancias en la casa de empeños leyendo el nivel de paciencia de los diferentes NPCs durante los regateos.

Mejorar las prestaciones de conducción del coche, invirtiendo en piezas que permitan llegar a zonas más lejanas y peligrosas del mapa para encontrar componentes de mayor rareza.
## Controles
Fase de Patrulla (Mando / Teclado):

Movimiento/Dirección: Joystick Izquierdo / Teclas A - D.

Acelerar/Frenar: Gatillos (RT / LT) con sensibilidad analógica para control preciso / W - S.

Freno de Mano: Botón B (Xbox) o Círculo (PlayStation) / Espacio.

Evasión/Embestida (Turbo): Botón A (Xbox) o X (PlayStation) / Shift.

Fase de Tienda y Garaje:

Navegación de UI mediante interfaz tipo Point & Click operada con ratón o Joystick derecho, utilizando clics o botones de acción principales para interactuar con los diálogos y menús de compra.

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

1. Objetivos técnicos   

Desarrollar unas físicas de conducción para el vehículo que sean satisfactorias (estilo arcade pero con peso) para la fase de exploración.

Crear un sistema de generación de escenarios procedural por chunks (bloques) para que el desierto y los eventos de saqueadores sean diferentes en cada incursión.

Implementar un sistema de guardado robusto para mantener el inventario de chatarra, el estado del garaje y la economía de la tienda entre partidas.

Diseñar una IA de persecución para los saqueadores: Programar un sistema de navegación  para que los vehículos enemigos puedan seguir y atacar al jugador en el desierto abierto sin quedarse atascados en el terreno generado proceduralmente.

2. Riesgos técnicos

  Riesgo: Que el mapa procedural del desierto genere zonas por las que el coche no puede pasar o se quede atascado.

Solución: En lugar de generación procedural pura, usar un sistema de chunks prediseñados a mano que se conectan de forma aleatoria, asegurando que los caminos son compatibles con el coche.

Riesgo: Que al guardar la partida se corrompa el inventario de la tienda o las mejoras del coche.

Solución: Serializar los datos del jugador (inventario, dinero, piezas del garaje) utilizando formato JSON  para asegurar que los datos se guardan y leen correctamente de forma estructurada.

Riesgo: Que al conducir a alta velocidad por el desierto, el coche atraviese elementos del entorno.

Solución: Cambiar el modo de Collision Detection del Rigidbody del coche a Continuous Dynamic en Unity, asegurando que el motor de físicas calcule las colisiones de forma anticipada.

## Guías de estilo
Nomenclatura: Las clases y los métodos se escribirán usando mayusculas en las primeras letras de las palabras (ej. CalcularImpacto). Las variables privadasse escribiran con la primera palabra en minusculas y la siguiente en mayusculas con una barra baja al inicio (ej. _velocidadCoche).   

Variables:  Para enseñar variables en el inspector de Unity y poder ajustarlas sin tocar el código, usaremos  [SerializeField] en lugar de declarar todo como público.   

Bucles (Loops): uso de for y foreach para recorrer arrays de jugadores o palas.   

Clases y Structs: Usaremos clases heredadas de MonoBehaviour para los scripts principales del juego, y structs para agrupar bloques de datos simples que no necesitan ejecutar código, como las estadísticas numéricas de cada pala en la tienda. 

## Librerias externas

Por determinar

## Organización de código (UML)
DIAGRAMA
## Política de ramas (git)

Aunque el proyecto se desarrolle de forma individual, se utilizara GitKraken para garantizar el control de versiones y evitar pérdidas de progreso.

Ramas principales: El repositorio contará con una rama master  y una rama develop la rama principal donde se irá juntando el trabajo diario.   

Ramas de trabajo: Para mantener el orden y aislar los errores, cada nueva mecánica grande se programará en una rama feature  que saldrá de develop. Una vez terminada y comprobado que compila en Unity, se hará un merge a develop.   

Ramas de corrección: Si se detecta un bug crítico en una versión ya estable de master, se creará una rama hotfix directa desde master para arreglarlo.

Commits: Los commits se realizarán de forma frecuente al terminar pequeñas tareas , acompañados de mensajes descriptivos, evitando acumular cambios en un solo commit.
7. Presupuesto de performance

   Framerate: Durante la fase de exploración en el desierto, el objetivo es mantener 60 FPS estables para que la conducción y el esquive de enemigos sean fluidos. En la tienda y el garaje no es tan crítico.  

 Memoria: Para que el desierto infinito no consuma toda la RAM, el ChunkManager reciclará los bloques de mapa que vayan quedando lejos detrás del jugador.

8. Método de entrega de builds

Se compilarán versiones ejecutables (.exe) para Windows en cada milestone del calendario.


9. Versionado(Planificación de releases)   

v0.1: Vehículo funcional (acelerar, frenar, girar) moviéndose por un terreno de pruebas plano.

v0.5: Generación de chunks del desierto, recolección de chatarra y eventos básicos de enemigos.

v1.0: Core loop completo integrado: salir al desierto, volver con botín, sistema de regateo en la tienda y mejoras en el garaje.   

10. Plataforma y requisitos

 Plataforma: PC (Windows).   

Requisitos: Ordenador de gama media (Procesador i5, 8GB de RAM, gráfica dedicada compatible con DirectX 11) para poder cargar los bloques del desierto en tiempo real sin lag.   

11. Elección de engine(Motor utilizado y justificación)  

 Se desarrollará en Unity (C#).

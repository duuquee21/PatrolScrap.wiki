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

3. Guías de estilo  Nomenclatura: Clases y métodos en PascalCase (ej. GenerarDesierto). Variables privadas en camelCase con barra baja (ej. _chatarraAcumulada).   Condiciones: Uso obligatorio de llaves {} en todos los if, incluso en los de una sola línea, para evitar errores de lectura rápida.   Bucles: Priorizar el uso de foreach para repasar los objetos del inventario en la tienda o las piezas en el garaje.   Clases y Structs: Usaremos structs o ScriptableObjects para definir las estadísticas de los objetos que vendemos y las piezas del coche, y clases normales (MonoBehaviour) para los controladores y gestores.   

4. Librerías externas(Paquetes adicionales para Unity)   Cinemachine: Para la cámara de seguimiento del coche durante las expediciones por el desierto.   DOTween: Para las animaciones de la interfaz en la fase de gestión (transiciones al regatear en la tienda, alertas de eventos de saqueadores, etc.).   Newtonsoft.Json: Para facilitar la lectura y escritura de los archivos de guardado del inventario y el progreso del jugador.

5. Organización de código (UML)(Estructura global de los scripts)   Tendremos un GameManager global que controle en qué estado del juego estamos (Exploración, Tienda, o Garaje).En la fase de acción, el ChunkManager se encargará de instanciar el desierto, y el VehicleController gestionará el input y las físicas del coche.En la fase de gestión, el EconomyManager controlará el sistema de regateo y el inventario, mientras que el GarageManager aplicará las mejoras al vehículo.

6. Política de ramas (git)(Reglas para el control de versiones individual)   Uso de Git Flow simplificado mediante GitKraken.Ramas principales: master (exclusiva para entregas estables) y develop (para juntar el trabajo diario).   Ramas de trabajo: Cada sistema grande se hará en una rama feature independiente (por ejemplo: feature/sistema-conduccion o feature/interfaz-tienda). Al terminar y comprobar que no hay errores, se hace merge a develop.   

7. Presupuesto de performance(Límites de rendimiento)   Framerate: Durante la fase de exploración en el desierto, el objetivo es mantener 60 FPS estables para que la conducción y el esquive de enemigos sean fluidos. En la tienda y el garaje no es tan crítico.   Memoria: Para que el desierto infinito no consuma toda la RAM, el ChunkManager destruirá o reciclará los bloques de mapa que vayan quedando lejos detrás del jugador (usando Object Pooling).

8. Método de entrega de builds(Cómo se compila y entrega el proyecto)   Se compilarán versiones ejecutables (.exe) para Windows en cada hito del calendario.Las builds se comprimirán en formato .zip y se subirán a Drive, nombradas con la versión y fecha correspondientes (ej. PatrolScrap_v0.5_Octubre.zip).

9. Versionado(Planificación de releases)   v0.1: Vehículo funcional (acelerar, frenar, girar) moviéndose por un terreno de pruebas plano.v0.5: Generación de chunks del desierto, recolección de chatarra y eventos básicos de enemigos.v1.0: Core loop completo integrado: salir al desierto, volver con botín, sistema de regateo en la tienda y mejoras en el garaje.   

10. Plataforma y requisitos(Dónde se va a ejecutar)   Plataforma: PC (Windows).   Requisitos: Ordenador de gama media (Procesador i5, 8GB de RAM, gráfica dedicada compatible con DirectX 11) para poder cargar los bloques del desierto en tiempo real sin lag.   

11. Elección de engine(Motor utilizado y justificación)   Se desarrollará en Unity (C#).   Unity es ideal por su sistema de físicas (WheelColliders para el coche), su facilidad para integrar interfaces de usuario complejas (necesarias para la parte de la tienda/garaje) y su versatilidad para crear el gameplay híbrido que mezcla conducción y gestión de inventario.  

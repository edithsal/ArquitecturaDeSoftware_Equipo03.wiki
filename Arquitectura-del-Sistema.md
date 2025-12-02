# a. Diagrama de componentes
<img width="1115" height="698" alt="Diagrama de Componentes de Juego Parchis" src="https://github.com/user-attachments/assets/4a126493-ec1f-4fca-a251-c2a340eed1f5" />

El diagrama de componentes muestra la arquitectura del sistema organizada en los módulos Vista, Controlador, Modelo, Blackboard y Red/Comunicación, que colaboran para manejar la interfaz, la lógica del juego y la comunicación externa. La Vista se conecta con el Controlador, que coordina las acciones y se comunica con el Modelo para gestionar el estado del juego, utilizando además el Blackboard para el intercambio de eventos y el módulo de Red para enviar y recibir información entre clientes.

# b. Diagrama de despliegue
<img width="1171" height="848" alt="Diagrama de Despliegue de Parchís" src="https://github.com/user-attachments/assets/82461355-bce3-4925-9ca3-33542d66a57b" />


El diagrama de despliegue muestra cómo el sistema se distribuye entre dos nodos: Servidor (Jugador 1) y Cliente (Jugador 2), conectados mediante una comunicación TCP/IP. Ambos nodos contienen los mismos componentes principales como FrmBlackboard, Blackboard, Juego, ReglasJuego, Tablero, JuegoControlador y PantallaTablero permitiendo que cada jugador ejecute su propia instancia del juego. El servidor y el cliente intercambian mensajes a través del DispatchProtocol, enviando la información del Blackboard por la red para sincronizar el estado del juego entre ambas máquinas.

# c. Descripción del estilo arquitectónico asignado
_**Estilo arquitectónico: Blackboard**_

El proyecto implementa el estilo arquitectónico Blackboard, el cual se basa en una estructura central llamada pizarra (blackboard), donde los distintos módulos del sistema comparten información de forma desacoplada.

En esta arquitectura, los componentes no se comunican directamente entre ellos, sino que publican mensajes en el Blackboard y otros componentes interesados se suscriben para recibir dichos mensajes. Esto permite flexibilidad, escalabilidad y bajo acoplamiento entre módulos.

<img width="883" height="607" alt="image" src="https://github.com/user-attachments/assets/0fdc82a1-dd92-4341-b52a-f6224fa8f52d" />

El diagrama muestra cómo varios jugadores (1 al 4) interactúan con un Blackboard central, el cual mantiene el estado global del juego incluyendo el tablero, los jugadores, el dado, el turno actual y las reglas. Cada jugador cuenta con sus propios módulos de Controlador (C), Vista (V) y Modelo (M), los cuales consultan (Get) y actualizan (Write) el Blackboard para sincronizar sus acciones con el resto del sistema. De esta forma, todos los jugadores comparten un mismo estado cohesivo del juego, garantizando que los cambios realizados por cualquiera de ellos se reflejen en los demás a través de operaciones de lectura y escritura sobre el Blackboard.


# d. Explicación del estilo arquitectónico asignado y cómo se aplica al proyecto

**Explicación**

El estilo arquitectónico Blackboard organiza el sistema alrededor de una estructura central que recibe y distribuye información entre los distintos componentes. En este enfoque, los módulos no se comunican directamente entre sí, sino a través de una pizarra central, lo que permite un diseño más flexible, desacoplado y fácil de mantener. Este estilo es ideal para sistemas basados en eventos, donde múltiples componentes reaccionan a cambios en el sistema.

**¿Cómo se aplica en el proyecto?**

En el proyecto del juego Parchís, el patrón Blackboard se implementa mediante la clase Blackboard, que actúa como una pizarra central de eventos y mensajes del sistema.

Cuando ocurre una acción importante (por ejemplo: tiro de dado, cambio de turno o movimiento de ficha), el controlador publica un mensaje en el Blackboard. A través del DispatchProtocol, los mensajes son distribuidos automáticamente a todos los módulos que estén registrados como listeners, como el controlador principal (JuegoControlador).

Esto permite que:

* El sistema sea reactivo a eventos.

* Los módulos estén desacoplados (no dependen directamente unos de otros).

* Se puedan agregar más módulos en el futuro sin modificar la lógica central.

* El sistema mantenga un historial de eventos en tiempo real (mostrado en FrmBlackboard).

En lugar de tener una comunicación directa y rígida, todos los eventos pasan por un solo canal central (Blackboard), lo cual mejora la mantenibilidad del sistema.

# e. Componentes principales y sus responsabilidades

| **Componente** | **Responsabilidad** | **Tecnología usada** |
| ------------- | ------------- | ------------- |
| Servidor de juego  | Controla la sincronización del juego, gestiona conexión por sockets y reenvía mensajes  | Java Sockets |
| Cliente de juego  | Conecta al servidor, recibe eventos y envía movimientos  | Java Sockets  |
| Controlador de juego  | Coordina lógica del juego entre vista y modelo  | Java  |
| Modelo del juego  | Contiene reglas, jugadores, tablero, fichas y dados  | Java  |
| PantallaTablero  | Interfaz gráfica del usuario  | Java Swing  |
| Blackboard  | Gestiona publicación central de mensajes  | Java  |
| DispatchProtocol  | Distribuye mensajes del Blackboard a suscriptores  | Java  |
| BlackboardListener  | Interfaz para módulos que escuchan eventos  | Java  |
| MensajeJuego  | Estructura de datos para eventos de red  | Java + Gson  |
| Servidor Socket  | Acepta clientes y retransmite mensajes  | Java  |
| Cliente Socket  | Envía y recibe mensajes JSON  | Java  |
| FrmBlackboard  | Visualiza los eventos en tiempo real  | Java Swing  |
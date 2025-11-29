
**b. Patrón Dispatcher**

**i. Diagrama de secuencia o flujo (opcional).**

<img width="1199" height="682" alt="image" src="https://github.com/user-attachments/assets/00b05768-a5bd-4118-b2ad-3a24b7630a57" />


Este diagrama muestra cómo todas las acciones del jugador pasan primero por el Cliente, luego al Servidor y finalmente llegan al Dispatcher. El Dispatcher identifica el tipo de solicitud y determina qué controlador debe manejarla. A partir de esto, se ejecuta la lógica correspondiente, como lanzar el dado y actualizar el estado del juego.


**ii. Descripción del componente Dispatcher o FrontController.**

El Dispatcher (o Front Controller) es un componente central del sistema que recibe todas las solicitudes del juego enviadas por los clientes (jugadores).
Su función principal es centralizar la lógica de entrada, validar la información y redirigir los mensajes al controlador correspondiente.

En el proyecto Parchís, el Dispatcher:

* Recibe los mensajes del cliente por socket (“TirarDado”).

* Identifica el tipo de acción solicitada.

* Llama al controlador correcto, como ControladorJuego.

* Gestiona la respuesta (movimientos, cambios de turno, actualizaciones).

* Reenvía el mensaje procesado a todos los clientes conectados.

Gracias a esto, el Dispatcher funciona como un punto único de entrada, manteniendo el sistema organizado y consistente.



**iii. Ejemplo de uso: "Cuando un jugador hace clic en Lanzar Dado….”**

1. Jugador hace clic en el botón tirar dado() en la interfaz.

2. La Pantalla Tablero envía la acción al Cliente.

3. El Cliente genera un mensaje de tipo:
MensajeJuego(TiroDado, jugador, valor?)

4. El Cliente envía este mensaje al Servidor.

5. El Servidor lo pasa al Dispatcher.

6. El Dispatcher identifica que es un evento TiroDado y llama al controlador del juego.

7. El Juego solicita al Dado que genere un valor aleatorio (1–6).

8. El resultado vuelve al Dispatcher.

9. El Dispatcher crea un mensaje global y lo reenvía a todos los clientes conectados.

  10. Cada cliente actualiza su interfaz:

* Se muestra el valor del dado

* Se actualiza el turno

* Se mueve la ficha si es necesario

* Se actualiza la vista del tablero


**iv. Beneficios: En términos de Centralización, Seguridad, Trazabilidad.**

> **Centralización**

Todas las solicitudes del juego pasan por un único punto de entrada.
Esto evita duplicación de lógica y facilita controlar el flujo del sistema de forma ordenada.

> **Seguridad**

El Dispatcher permite validar aspectos como:

* autenticación del jugador,

* tipo de mensaje,

* integridad de los datos,

* movimientos ilegales o no permitidos.

Estas validaciones se realizan antes de que la acción llegue al modelo del juego, reduciendo errores y comportamientos no deseados.

> **Trazabilidad**

Al centralizar todas las solicitudes, es posible registrar de manera sencilla qué jugador realizó cada acción.
Esto facilita la depuración, el análisis del comportamiento del sistema y el seguimiento de eventos durante una partida.

> **Escalabilidad**

Al tener un punto centralizado que maneja las solicitudes, es fácil agregar nuevas acciones o comandos del juego (por ejemplo, ComerFicha, Bloqueo, TurnoExtra).
Solo se requiere añadir un nuevo caso en el Dispatcher sin modificar la arquitectura global.
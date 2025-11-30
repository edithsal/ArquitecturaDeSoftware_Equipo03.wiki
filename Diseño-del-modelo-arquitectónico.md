# a. Diagrama de clases UML (mínimo: Jugador, Ficha, Tablero, Dado, Partida, Turno).

<img width="1268" height="1030" alt="Diagrama de Clases UML" src="https://github.com/user-attachments/assets/d07dcb4b-9b27-45c1-ab6a-a6e81de1578c" />

# b. Atributos y métodos clave de cada clase. 

## 1. Clase Casilla
La clase Casilla representa una posición del tablero, cuenta con un identificador único y puede encontrarse ocupada o libre.

### Atributos principales:
* id: número entero que identifica la casilla.
* ocupadaPor: referencia a la ficha que se encuentra en esta casilla, si existe.
* segura: indica si la casilla es segura (en estas casillas no se puede comer).
* esMeta: indica si esta casilla corresponde a la meta.

### Métodos principales:
* Permite verificar si la casilla está ocupada.
* Permite obtener y asignar la ficha que la ocupa.
* Permite marcar la casilla como segura o como parte de la meta.

## 2. Clase Ficha
La clase Ficha representa una pieza del jugador que se mueve en el tablero.

### Atributos principales:
* color: color asociado a la ficha.
* enBase: indica si la ficha está en la base del jugador.
* enMeta: indica si la ficha ha llegado a la meta.
* posicion: referencia a la casilla donde se encuentra la ficha.

### Métodos principales:
* avanzar: actualiza la posición actual.
* moverA: mueve la ficha a una casilla y marca que ha salido de la base.
* capturar: devuelve la ficha a la base.
* Getters y setters de estado.

## 3. Clase Dado
Representa el dado del juego.

### Atributos principales:
* valor: último valor lanzado.
* Internamente usa un generador aleatorio.

### Métodos principales:
* lanzar: obtiene un número entre 1 y 6.
* Métodos para obtener y actualizar el valor almacenado.


## 4. Clase Jugador
Representa a un jugador del sistema.

### Atributos principales:
* nombre: nombre del jugador.
* colorFicha: color asignado a sus fichas.
* fichas: lista de fichas que pertenecen al jugador.
* dado: cada jugador puede lanzar su propio dado.

### Métodos principales:
* tirarDado: ejecuta un lanzamiento del dado del jugador.
* moverFicha: mueve una ficha a una casilla dada (sin validar reglas).

## 5. Clase ReglasJuego
Contiene la lógica principal del juego y las restricciones del movimiento.

### Atributos principales:
* maxSeisConsecutivos: cantidad máxima de veces que un jugador puede obtener 6 consecutivos.
* obligarComer: indica si, de poder comer, el movimiento debe hacerse obligatoriamente.
* salidaCon5: indica si la salida de base se realiza exclusivamente con un 5.
* limite3Tiros6: indica si está activa la regla de perder turno tras tres 6 consecutivos.

### Métodos principales:
* puedeMover: determina si una ficha puede moverse con el valor dado.
* moverFicha: ejecuta el movimiento aplicando las reglas estándar.
* aplicarReglaCaptura: gestiona la mecánica de comer fichas.
* validarMovimiento: determina si un movimiento es válido (no caer sobre sí mismo).
* puedeSacarFicha: verifica si un jugador tiene fichas en base y puede sacarlas.

## 6. Clase Tablero
Representa el tablero del juego y todas sus casillas.

### Atributos principales:
* casillas: Lista de casillas del tablero.

### Métodos principales:
* actualizarPosicion: Permite actualizar la posición de una ficha.
* obtenerCasilla: Permite obtener una casilla a partir de un identificador.
* getCasillas y setCasillas: Métodos para obtener o configurar la lista de casillas.

## 7. Clase Juego
Controla el flujo general del juego.

### Atributos principales:
* jugadores: Lista de jugadores.
* jugadorActual: Referencia al jugador actual.
* dado: Dado del juego.
* reglas: Conjunto de reglas del juego.
* tablero: Referencia al tablero.
* TurnoActual: Índice de turno actual.

### Métodos principales:
* agregarJugador: Agregar jugadores.
* iniciarJuego: Iniciar el juego definiendo el primer turno.
* siguienteTurno: Cambiar al siguiente turno.
* lanzarDado: Lanzar el dado global del juego.


# c. Relaciones entre clases (asociación, composición, etc.).

1. Jugador – Ficha: Cada jugador posee una lista de fichas. La relación es uno a muchos.
2. Ficha – Casilla: Una ficha puede estar posicionada en una casilla. Es una asociación directa.
3. Tablero – Casillas: El tablero está compuesto por casillas. Esta es una relación de composición: el tablero existe mediante su conjunto de casillas.
4. ReglasJuego depende de:
* Ficha
* Casilla
* Jugador
* Tablero
5. Juego coordina todas las entidades: jugadores, dado, reglas y tablero.
6. Secuencia lógica del sistema: Juego → Jugador → Ficha → Casilla.


# d. Reglas de negocio implementadas (P. ej: "una ficha entra con 5", "no se puede mover si está en meta").

A continuación, se listan todas las reglas del juego observadas en el código:

1. Una ficha solo puede salir de base usando un 5: Si la ficha está en base y el número obtenido no es 5, el movimiento es inválido.
2. Al sacar una ficha con un 5, se coloca en la casilla inicial: La casilla inicial está definida como casillas.get(0).
3. Una ficha no puede moverse si ya está en meta: Cuando una ficha ha llegado a meta, ya no puede desplazarse más.
4. Si el movimiento excede la última casilla, la ficha llega directamente a meta: Cuando la suma de posición + dado supera el límite del tablero, la ficha se marca como en meta.
5. Regla de captura: Si una ficha cae en una casilla ocupada por otra ficha:
* La ficha ocupada regresa a su base.
* La casilla queda libre.
* La ficha nueva toma su lugar.
6. Un movimiento es inválido si una ficha intenta caer sobre sí misma: Implementado en el método validarMovimiento.
7. Un jugador puede sacar ficha si al menos una de sus fichas está en base: Regla simplificada aplicada en puedeSacarFicha.
8. Reglas configurables (aunque todavía no se aplican completamente)
* Forzar comer.
* Límite de tiros con 6.
* Salida con 5 personalizada.
* Límite de 6 consecutivos.
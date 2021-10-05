Este folder contiene las clase sque utiliza el juego para poder correr.
## **Map**

Esta clase crea el posisionamento de las casillas en el tablero utilizando el double linked list haciendo un add de 16 casillas random y las posx y posy predeterminadas para que estas sepan en cual parte de la casilla deben de estar.
## **Player**

Esta clase se encarga de crear todos los metodos que va a necesitar los jugadores como el del movimiento y el de creación general
## **Jmain**

Se encarga de crear la ventana principal de la pantalla de juego uniendo el tablero por medio de un panel. Tambien coloca los jugadores y llama a la casilla player para poder hacer que su movimiento funcione. Jmain tambien coloca el dado y el boton de roll para que este le diga al juego cuantos pasos se debe de mover el jugador
Dados

La clase tambien llama a la biblioteca random para crear un numero random de 1 a 4 que indica cunatas casillas se debe de mover el jugador. Esta clase tambien hace uso de imagenes para que parezca que uno si le esta dando vueltas a un dado verdadero en vez de darle un numero nada mas.
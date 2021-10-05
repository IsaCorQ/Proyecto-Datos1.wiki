## **Comparación de soluciones para el problema al implementar el chat**

Cuando implementamos el chat que utiliza sockets tuvimos tres opciones de como se implementaria.

La primera opción era hacer que uno tuviera que correr los dos ejecutables Frm1 y Frm2 desde el idle las ventajas de esto es que no habria que pelearse con el resto de codigo para que se ejecuten y es la manera mas simple de implementarlo; la desventaja de hacer esto es que hace que uno tenga 3 ejecutables en el idle lo cual hace que desde el juego no se pueda abrir y tampoco es una solución muy elegante.

la segunda opción era crear dos botones que cada uno abriera Frm1 y Frm2 las ventajas es que se puede ejecutar desde el juego cuando uno quiera pero de desventajas este metodo es que al presionar los bototnes el servidor nos causaba problemas y no lograba haber comunicacion entre los dos clients. Tambien nos tuvimos que agarrar con el codigo para darle las indicaciones de los botones para que se ejecutaran.

La tercera opcion era meter el ejecutable de las clases de Frm1 y Frm2 en el ejectubale de Main haciendo que al correr main tambien corra Frm1 y Frm2 al mismo tiempo. Las ventajas es que es una manera simple y medio elegante de ejecutar los chats pero de desventajas esta que el chat siempre tienen que estar abiertos ya que al cerrarlos no hay manera de volver a abrirlos.

Elejimos la tercera opcion por lo facil que fue y que se logra correr a la par del juego conectando a los dos clientes.
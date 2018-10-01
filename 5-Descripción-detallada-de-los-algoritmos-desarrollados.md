Interfaz

Main

Start(): la funcion de este metodo es la creacion del menu de seleccion del juego

setScene(): es una función que crea otra ventana donde se encontrara la malla de juego y esto sucede porque se encuentra asociada a un botón

Controller

OnExitButtonClicked(): esta se encuentra asociada a una imagen que en este caso hace la funcion de un boton, para asi poder cerrar la pantalla de juego.

Las tres funciones siguientes son para realizar ciertos “anchorepane” visibles o invisibles, dependiendo del boton que ha escogido

onOkButtonClicked()

onPlayButtonClicked()

onGame()

Sample

Game_Controller: es una clase la cual esta un poco del manejo de la interfaz en ella, como lo es la del juego.

Game_Controller()

onExitButton()

Coordinate ()

Fill

Fill()

Polygon()

Segmento

Segmento(): constructor

endVali(): verifica que la selección del segundo punto haya sido dentro del algún punto

verif(): recibe una variable del servidor donde dice si la línea que desea crear ya existe o no

drawLine(): verifica que la selección del primer punto haya sido dentro del algún punto
GameStart:
esta clase cuenta de un thread que se cumplira siempre que se inicie una conexion con alguno de los jugadores, ahi se llevara tanto la comunicacion como la logica del juego y estara en constante comunicacion con el cliente para estar actualizando su pantalla;

ClientPull
Clase donde cuenta con un thread que estara solicitando informacion para actualizar su pantalla y enviandola a los diferentes metodos necesariso para que se pueda actualizar o que necesiten de estos elementos.

ThreadedEcho 
Aqui se acepta la solicitud de conexion de los diferentes clientes que desean jugar y crea un hilo con esa conexion 

Queue
Clase que realiza una cola para el manejo de jugadores en espera

**Vertices **

Vertices(): crea un array de las coordenadas encontradas en los puntos Game

Node

Node(): crea nodos para luego estos ser agregados a una lista, ya sea doblemente enlazada o simple.

setLineas(): establece las lineas que involucran al nodo.

SimpleLinkedList

SimpleLinkedList(): crea listas simples enlazadas.

isEmpty(): boolean sobre la cantidad de elementos que contiene
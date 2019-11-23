# Listas enlazadas 
asdfgh
# Listas
asdfg
# Matrices 
Esta es una de las estructuras más importantes, se utilizó una matriz para manejar la interfaz gráfica del juego. La matriz de dimensiones 110x32, es la encargada de almacenar la distribución de los elementos a lo largo de la interfaz, esto mediante la utilización de enteros como identificadores, según sea el identificador que se encuentre en el espacio ese será el objeto colocado en la ubicación correspondiente de la pantalla. Se utilizan números como el 0 para espacios vacíos y del 1 al 6 para representar bloques, siendo los impares destructibles y los pares indestructibles. Además, del 7 al 10 representan enemigos y del 11 al 14 frutas y/o verduras.
# Arreglos
Los arreglos también toman un lugar relevante dentro del proyecto, estos son los encargados de realizar la transfernecia de información entre la lógica del juego y la interfaz a través de los sockets. Los arreglos contienen la información a enviar y recibir, mientras que los sockets se encarga de realizar el parsing de estos. Los datos alamcenados por estos arreglos abarcan desde identificadores hasta los distintos scores, pasando por las posiciones de los diferentes objetos del juego.

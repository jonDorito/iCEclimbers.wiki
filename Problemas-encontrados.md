## Pasar de Linux a Windows la interfaz

C como tal no tiene ninguna diferencia entre Linux y Windows, pero al entrar a las librerias se encontro de que la libreria _GTK3_, la cual es escargada de la interfaz, se especializa a Linux y las librerias de los Sockets usada se basa en Windows, por lo cual se tenia que pasar la interfaz, la cual se estaba trabajando en Linux, a Windows para que los Sockets se pudieran acoplar. Despues de invertigar se encontro la respuesta en la pagina ([Building a CLion + GTK3 environment under Windows](http://programmersought.com/article/6861129089/)) la cual nos une CLion, en donde se estan trabajando los Sockets, a _GTK3_.

### Tamaño de las trasmisiciones TCP
Debido a la naturaleza del protocolo TCP, los mensajes que se envian por medio de este protocolo, deben de avisar de antemano cual será la longitud de su mensaje por medio del socket, así se puede hacer un handshake. Si esto no se verifica el programa pondrá todo en esperaba para leer del socket.
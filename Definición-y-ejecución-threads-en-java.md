#### Existen 3 formas de crear un thread de las comunes:

- [x]  Haciendo una clase que haga la tarea deseada, que implemente la interfaz Runnable 
- [x]  Hacer una clase que haga la tarea deseada que herede la clase Thread
- [x]  Pasarle un Runnable al constructor de Thread creando una clase anonima

![Esta es una imagen](https://premaseem.files.wordpress.com/2014/09/thread.png)

## La clase Thread

Permite crear estos hilos de ejecucion, El constructor de esta clase permite especificar un nombre a cada nuevo hilo generado, un grupo (ThreadGroup) y un destino. El grupo es una denominación que permite gestionar hilos formando grupos de hilos. El destino es un objeto que implementa la clase Runnable y, cuando se ejecuta el metodo Star sobre el nuevo hilo, se ejecuta el metodo run, que contiene la clase al que pertenece el objeto destino.

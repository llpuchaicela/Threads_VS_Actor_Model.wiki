A continuación se muestran los métodos mas importantes o mas comunes al momento de implementar la clase Threads.
#### start()
Este método indica al interprete de Java que cree un contexto del hilo del sistema y comience a ejecutarlo. y consigo se ejecuta el método run() de el hilo invocado con este método start().
#### run()
El método run() constituye el cuerpo de un hilo en ejecución. El cual es único método del interfaz Runnable. El mismo que es llamado con el método Start() después de que haya iniciado la ejecución del hilo. 
#### stop() 
El cual provoca que el hilo se detenga de manera inmediata. El cual constituye una manera brusca de detener un hilo, especialmente si este método se ejecuta sobre el hilo en curso. Es decir la lineal posterior no llega a ejecutarse jamás.
#### suspend() 
Este es distinto al stop() ya que toma el hilo y provoca que se detenga su ejecución sin destruir el hilo de sistema subyacente, ni el estado del Thread anteriormente en ejecución. Si la ejecución de un Thread se suspende, puede llamarse a resume() sobre el mismo hilo para lograr que vuelva a ejecutarse de nuevo.

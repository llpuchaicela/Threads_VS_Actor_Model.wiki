# Threads VS Actor Model

## Threads 
Un hilo también se denomina proceso ligero. Los subprocesos proporcionan una forma de mejorar el rendimiento de las aplicaciones mediante el paralelismo. Los subprocesos representan un enfoque de software para mejorar el rendimiento del sistema operativo al reducir el subproceso de sobrecarga es equivalente a un proceso clásico.

### Threads in Java 
JVM La maquina virtual Java es un sistema multihilo, Por ende gestiona los detalles, asignación de tiempos de ejecución, prioridades de forma similar a como gestiona un sistema Operativo múltiples procesos. Sin embargo cabe recalcar la diferencia básica entre un proceso de Sistema Operativo y un Thread Java es que los hilos corren dentro del JVM.
Los Threads tambien permiten una enorme flexibilidad para los programadores a la hora de plantearse el desarollo de aplicaciones. 

Los Threads son utiles ya que permiten que el flujo de programas se pueda dividir en dos o mas partes, cada parte la cual se ocupa de alguna tarea de fora independiente. 
#### Metodos de Clase Threads
Los metodos estaticos que deben llamarse de manera directa en la calses Thread
##### CurrentHread()
Devuelve el objeto Thread que representa al hilo de ejecucion que se esta ejecutando acrualmente
##### yield()
Este metodo hace que el interprete cambie de contexto entre el hilo actual y el siguiente hilo ejecutable disponible. Es una manera de asegurar que los hilos de menor prioridad no sufran inanici+on.
##### sleep(longg)
Provoca que el interprete ponga al Thread en curso a dormir durante el numero de milisegundos que se indiquen en el parametro de invocacion.
#### Metodos de Instancia
A continuacion se muestran los metodos mas importantes o mas comunes al momento de implementar la clase Threads.
#### start()
Este metodo indica al interprete de Java que cree un contexto del hilo del sistema y comience a ejecutarlo. y consigo se ejecuta el metodo run() de el hilo envocado con este metodo start().
#### run()
El metodo run() constituye el cuerpo de un hilo en ejecucion. El cual es unico metodo del interfaz Runnable. El mismo que es llamado con el metodo Start() despues de que haya iniciado la ejecucion del hilo. 
#### stop() 
El cual provoca que el hilo se detenga de manera inmediata. El cual contituye una manera brusca de detener un hilo, especialmente si este metodo se ejecuta sobre el hilo en curso. Es decir la linea posterior no llega a ejecutarse jamas.
#### suspend() 
Este es distinto al stop() ya que toma el hilo y provoca que se detenga su ejecucion sin destruir el hilo de sistema subyacente, ni el estado del Thread anteriormente en ejecucion. Si la ejecucion de un Thread se suspende, puede llamarse a resume() sobre el mismo hilo para lograr que vuelva a ejecutarse de nuevo.

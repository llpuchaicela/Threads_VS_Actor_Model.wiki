| Diferencias entre Threads y Actor Model |
| --- |
|  En si los actores son livianos y es muy facil crear millones de ellos, debido a que requieren menos recursos que los subprocesos.  |
| Toda la computacion es afectuada dentro del actor |
| En respuesta a un mensaje recibido un actor puede: |
| :heavy_check_mark:  Cambiar su estado o comportamiento. |
| :heavy_check_mark:  Crear un numero infinito de actores hijos. |
| :heavy_check_mark:  Enviar mensajes a otros actores. |
| :heavy_check_mark:  El estado del actor esta aislado es decir nunca expuesto a mundo exterior. Este dato nos puede resultar interesante cuando estamos trabajando con aplicaciones ampliamente concurrentes, ya que no permitimos que los actores no puedan ver ni modificar el estado de otro actor. | 
| :heavy_check_mark: El actor no es igual a Thread. |
| :heavy_check_mark: El actor no retiene el hilo para siempre  |
| :heavy_check_mark: Cuando el actor obtiene alguna tarea, Thread trabaja para que Actor termine la tarea |
| :heavy_check_mark: Actor utiliza de manera eficiente hilos de Java |
| :heavy_check_mark: Puede crear miles de actores y hacer su trabajo al mismo tiempo |
| :heavy_check_mark: Cuando se usa Actor, no tiene que preocuparse por bloqueos y proteccion estatal. |
| :heavy_check_mark: Un actor es solo una abstracción para conectar procesos asincrónicos. |


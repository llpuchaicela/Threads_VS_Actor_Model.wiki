Los metodos estaticos que deben llamarse de manera directa en la calses Thread
##### CurrentHread()
Devuelve el objeto Thread que representa al hilo de ejecucion que se esta ejecutando acrualmente
##### yield()
Este metodo hace que el interprete cambie de contexto entre el hilo actual y el siguiente hilo ejecutable disponible. Es una manera de asegurar que los hilos de menor prioridad no sufran inanici+on.
##### sleep(longg)
Provoca que el interprete ponga al Thread en curso a dormir durante el numero de milisegundos que se indiquen en el parametro de invocacion.